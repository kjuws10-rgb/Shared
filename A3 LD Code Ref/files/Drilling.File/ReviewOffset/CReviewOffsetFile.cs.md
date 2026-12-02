# Drilling.File/ReviewOffset/CReviewOffsetFile.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | 56ebca90c0cd29ded87d6a41f9e6bacf7077baabbfd9371fbcad1f112aa7c1db |
| 파일 분류 | code |
| 원본 크기/행 | 50,251 bytes / 1,053 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs) |

## 파일의 역할과 읽는 순서

정의·설정·레시피·결과·스크립트의 파일 입출력과 데이터 형식을 담당합니다. 저장 필드를 통신 송신 필드로 단정하지 않습니다.

![파일 관계도](../../../diagrams/files/65da6aca58ad6467a3ff.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CReviewOffsetFile | ClassDeclaration | 10–1053 | CReviewOffsetFile: CReviewOffsetFileBase |
| ST_APPLY_HISTORY_CACHE | RecordDeclaration | 57–61 | ST_APPLY_HISTORY_CACHE |
| ST_RECIPE_APPLY_HISTORY_CACHE | RecordDeclaration | 63–64 | ST_RECIPE_APPLY_HISTORY_CACHE |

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
| _applyHistoryCache | FieldDeclaration | L52–53 | System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_APPLY_HISTORY_CACHE> Drilling.File.ReviewOffset.CReviewOffsetFile._applyHistoryCache |
| _recipeApplyHistoryCache | FieldDeclaration | L54–55 | System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE> Drilling.File.ReviewOffset.CReviewOffsetFile._recipeApplyHistoryCache |
| .ctor | ConstructorDeclaration | L66–73 | Drilling.File.ReviewOffset.CReviewOffsetFile.CReviewOffsetFile(string, System.Func<System.DateTimeOffset>?) |
| RootPath | PropertyDeclaration | L75–75 | string Drilling.File.ReviewOffset.CReviewOffsetFile.RootPath |
| LoadLatest | MethodDeclaration | L77–91 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.LoadLatest(string, System.Threading.CancellationToken) |
| LoadLatestCore | MethodDeclaration | L93–118 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.LoadLatestCore(string, System.Threading.CancellationToken) |
| SaveNew | MethodDeclaration | L120–124 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNew(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, System.Threading.CancellationToken) |
| SaveNewIfLatestUnchanged | MethodDeclaration | L126–129 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewIfLatestUnchanged(string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, System.Threading.CancellationToken) |
| SaveNewWithExpected | MethodDeclaration | L131–145 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewWithExpected(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?, System.Threading.CancellationToken) |
| FindSourceApplication | MethodDeclaration | L147–168 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?> Drilling.File.ReviewOffset.CReviewOffsetFile.FindSourceApplication(string, string, System.Threading.CancellationToken) |
| SaveNewFromSource | MethodDeclaration | L170–176 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewFromSource(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, bool, System.Threading.CancellationToken) |
| SaveNewFromSourceIfUnchanged | MethodDeclaration | L178–182 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewFromSourceIfUnchanged(string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, bool, System.Threading.CancellationToken) |
| SaveSourceWithExpected | MethodDeclaration | L184–255 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveSourceWithExpected(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, bool, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?, System.Threading.CancellationToken) |
| FindCommittedSourceApplication | MethodDeclaration | L258–277 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?> Drilling.File.ReviewOffset.CReviewOffsetFile.FindCommittedSourceApplication(string, string, System.Threading.CancellationToken) |
| SaveNewIfUnchanged | MethodDeclaration | L280–326 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewIfUnchanged(string, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, System.Threading.CancellationToken, string?) |
| Full | LocalFunctionStatement | L298–298 | string Full(string) |
| VerifyExpectedBasis | MethodDeclaration | L330–355 | System.IO.FileStream? Drilling.File.ReviewOffset.CReviewOffsetFile.VerifyExpectedBasis(string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Threading.CancellationToken) |
| Full | LocalFunctionStatement | L336–336 | string Full(string) |
| SaveNewCore | MethodDeclaration | L357–417 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewCore(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, System.Threading.CancellationToken, System.DateTimeOffset?) |
| RollbackLatest | MethodDeclaration | L419–559 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_ROLLBACK_RESULT> Drilling.File.ReviewOffset.CReviewOffsetFile.RollbackLatest(string, string, System.Threading.CancellationToken) |
| EnumerateActiveFiles | MethodDeclaration | L561–566 | System.Collections.Generic.IEnumerable<string> Drilling.File.ReviewOffset.CReviewOffsetFile.EnumerateActiveFiles(string) |
| AcquireProcessLease | MethodDeclaration | L568–584 | System.Threading.Tasks.Task<System.IO.FileStream> Drilling.File.ReviewOffset.CReviewOffsetFile.AcquireProcessLease(System.Threading.CancellationToken) |
| HistoryFingerprint | MethodDeclaration | L586–600 | string Drilling.File.ReviewOffset.CReviewOffsetFile.HistoryFingerprint(string, System.Threading.CancellationToken) |
| OpenStableRead | MethodDeclaration | L602–602 | System.IO.FileStream Drilling.File.ReviewOffset.CReviewOffsetFile.OpenStableRead(string) |
| Digest | MethodDeclaration | L603–603 | string Drilling.File.ReviewOffset.CReviewOffsetFile.Digest(System.IO.Stream) |
| FileDigest | MethodDeclaration | L604–604 | string Drilling.File.ReviewOffset.CReviewOffsetFile.FileDigest(string) |
| WrittenValue | MethodDeclaration | L605–605 | double Drilling.File.ReviewOffset.CReviewOffsetFile.WrittenValue(double) |
| FindSourceApplicationAcrossHistory | MethodDeclaration | L607–647 | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION? Drilling.File.ReviewOffset.CReviewOffsetFile.FindSourceApplicationAcrossHistory(string, string, System.Threading.CancellationToken) |
| UpdateRecipeApplyHistoryCache | MethodDeclaration | L649–669 | void Drilling.File.ReviewOffset.CReviewOffsetFile.UpdateRecipeApplyHistoryCache(string, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION) |
| LoadApplyHistory | MethodDeclaration | L671–748 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> Drilling.File.ReviewOffset.CReviewOffsetFile.LoadApplyHistory(string, System.Threading.CancellationToken) |
| AppendApplyHistory | MethodDeclaration | L750–761 | void Drilling.File.ReviewOffset.CReviewOffsetFile.AppendApplyHistory(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, System.Threading.CancellationToken) |
| WriteApplyHistory | MethodDeclaration | L763–790 | void Drilling.File.ReviewOffset.CReviewOffsetFile.WriteApplyHistory(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>, System.Threading.CancellationToken) |
| UpdateApplyHistoryCache | MethodDeclaration | L792–813 | void Drilling.File.ReviewOffset.CReviewOffsetFile.UpdateApplyHistoryCache(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>) |
| ToApplyHistoryCsvRow | MethodDeclaration | L815–824 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.File.ReviewOffset.CReviewOffsetFile.ToApplyHistoryCsvRow(Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION) |
| GetApplyHistoryPath | MethodDeclaration | L826–836 | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetApplyHistoryPath(string, System.DateTimeOffset) |
| NormalizeSourceIdentity | MethodDeclaration | L838–863 | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeSourceIdentity(string, bool) |
| NormalizeStoredSourceIdentity | MethodDeclaration | L865–871 | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeStoredSourceIdentity(string) |
| RequireRecipeId | MethodDeclaration | L873–882 | string Drilling.File.ReviewOffset.CReviewOffsetFile.RequireRecipeId(string, string) |
| CreateArchivePath | MethodDeclaration | L884–895 | string Drilling.File.ReviewOffset.CReviewOffsetFile.CreateArchivePath(string, string) |
| ReadSnapshotFile | MethodDeclaration | L899–906 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.ReadSnapshotFile(string, string, System.Threading.CancellationToken) |
| Load | MethodDeclaration | L908–950 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.Load(string, string, System.Threading.CancellationToken) |
| GetRecipeOffsetDirectory | MethodDeclaration | L952–955 | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetRecipeOffsetDirectory(string) |
| ToOffsetRow | MethodDeclaration | L957–999 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Drilling.File.ReviewOffset.CReviewOffsetFile.ToOffsetRow(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| Number | LocalFunctionStatement | L971–973 | double Number(string) |
| ToCsvRow | MethodDeclaration | L1001–1013 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.File.ReviewOffset.CReviewOffsetFile.ToCsvRow(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW) |
| TryParseSavedAt | MethodDeclaration | L1015–1032 | System.DateTimeOffset? Drilling.File.ReviewOffset.CReviewOffsetFile.TryParseSavedAt(string) |
| NormalizeRecipeId | MethodDeclaration | L1034–1037 | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeRecipeId(string) |
| FormatDouble | MethodDeclaration | L1039–1042 | string Drilling.File.ReviewOffset.CReviewOffsetFile.FormatDouble(double) |
| SanitizeFileName | MethodDeclaration | L1044–1052 | string Drilling.File.ReviewOffset.CReviewOffsetFile.SanitizeFileName(string) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `ApplyHistoryDirectoryName` · L12–12

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L12-L12)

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

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L13-L13)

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

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:14–23](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L14-L23)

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

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:25–31](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L25-L31)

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

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:33–38](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L33-L38)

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

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:40–45](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L40-L45)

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

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L47-L47)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.ReviewOffset.CReviewOffsetFile._applicationRoot |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_recipeRoot` · L48–48

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L48-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.ReviewOffset.CReviewOffsetFile._recipeRoot |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_now` · L49–49

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L49-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<System.DateTimeOffset> Drilling.File.ReviewOffset.CReviewOffsetFile._now |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Func<System.DateTimeOffset> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `StoreLocks` · L50–50

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L50-L50)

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

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:51–51](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L51-L51)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.SemaphoreSlim Drilling.File.ReviewOffset.CReviewOffsetFile._fileLock |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.SemaphoreSlim |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_applyHistoryCache` · L52–53

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:52–53](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L52-L53)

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
| 53 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_APPLY_HISTORY_CACHE>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: _applyHistoryCache = new(StringComparer.OrdinalIgnoreCase) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_recipeApplyHistoryCache` · L54–55

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:54–55](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L54-L55)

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
| 55 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: _recipeApplyHistoryCache = new(StringComparer.OrdinalIgnoreCase) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L66–73

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:66–73](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L66-L73)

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
| [Drilling.UI/CAppStartup.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/CAppStartup.cs#L30-L30) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs#L99-L99) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs#L41-L41) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs#L105-L105) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BackendReadHarness/Program.cs:348–348](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/Program.cs#L348-L348) | new | False |
| [tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs#L33-L33) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs#L44-L44) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs#L62-L62) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs#L70-L70) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs#L76-L76) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs#L84-L84) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs#L92-L92) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BridgeWriterHarness/Program.cs#L21-L21) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:157–157](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BridgeWriterHarness/Program.cs#L157-L157) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:208–208](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BridgeWriterHarness/Program.cs#L208-L208) | new | False |
| [tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs#L118-L118) | new | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 68 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 69 | Directory.GetParent | resolved | System.IO.DirectoryInfo? System.IO.Directory.GetParent(string) |
| 70 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 71 | StoreLocks.GetOrAdd | resolved | System.Threading.SemaphoreSlim System.Collections.Concurrent.ConcurrentDictionary<string, System.Threading.SemaphoreSlim>.GetOrAdd(string, System.Func<string, System.Threading.SemaphoreSlim>) |
| 71 | new SemaphoreSlim | resolved | System.Threading.SemaphoreSlim.SemaphoreSlim(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(configRoot) |
| 68 | local-declaration | 지역 변수를 선언합니다: var normalizedConfigRoot = Path.GetFullPath(configRoot); |
| 68 | variable-initializer | 변수의 초기값을 지정합니다: normalizedConfigRoot = Path.GetFullPath(configRoot) |
| 69 | assignment | 값을 대상에 대입합니다: _applicationRoot = Directory.GetParent(normalizedConfigRoot)?.FullName ?? normalizedConfigRoot |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetParent(normalizedConfigRoot) |
| 70 | assignment | 값을 대상에 대입합니다: _recipeRoot = Path.Combine(normalizedConfigRoot, "RECIPE") |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(normalizedConfigRoot, "RECIPE") |
| 71 | assignment | 값을 대상에 대입합니다: _fileLock = StoreLocks.GetOrAdd(_recipeRoot, _ => new SemaphoreSlim(1, 1)) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StoreLocks.GetOrAdd(_recipeRoot, _ => new SemaphoreSlim(1, 1)) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new SemaphoreSlim(1, 1) |
| 72 | assignment | 값을 대상에 대입합니다: _now = now ?? (() => DateTimeOffset.Now) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RootPath` · L75–75

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L75-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.ReviewOffset.CReviewOffsetFile.RootPath |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadLatest` · L77–91

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:77–91](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L77-L91)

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
| 81 | _fileLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 81 | _fileLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 84 | AcquireProcessLease(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<System.IO.FileStream> System.Threading.Tasks.Task<System.IO.FileStream>.ConfigureAwait(bool) |
| 84 | AcquireProcessLease | resolved | System.Threading.Tasks.Task<System.IO.FileStream> Drilling.File.ReviewOffset.CReviewOffsetFile.AcquireProcessLease(System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:568 |
| 85 | LoadLatestCore | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.LoadLatestCore(string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:93 |
| 89 | _fileLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 81 | await | 비동기 완료를 기다립니다: await _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken) |
| 82 | try | 예외 처리 범위입니다: try |
| 84 | await | 비동기 완료를 기다립니다: await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken) |
| 84 | using-declaration | 정리할 자원을 선언합니다: using var processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false); |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadLatestCore(recipeId, cancellationToken) |
| 85 | return | 호출자에게 값 또는 제어를 반환합니다: return LoadLatestCore(recipeId, cancellationToken); |
| 87 | finally | 종료 정리 구간입니다: finally |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LoadLatest"]
 N0["L82 try"]
 M -->|포함| N0
 N1["L87 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadLatestCore` · L93–118

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:93–118](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L93-L118)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L85-L85) | LoadLatestCore | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:290–290](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L290-L290) | LoadLatestCore | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:335–335](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L335-L335) | LoadLatestCore | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 97 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 99 | NormalizeRecipeId | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeRecipeId(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1034 |
| 100 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 102 | ST_REVIEW_OFFSET_FILE_DATA.Empty | candidate | OverloadResolutionFailure |
| 105 | GetRecipeOffsetDirectory | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetRecipeOffsetDirectory(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:952 |
| 106 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 108 | ST_REVIEW_OFFSET_FILE_DATA.Empty | candidate | OverloadResolutionFailure |
| 111 | EnumerateActiveFiles(directory).FirstOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string>.FirstOrDefault<string>() |
| 111 | EnumerateActiveFiles | resolved | System.Collections.Generic.IEnumerable<string> Drilling.File.ReviewOffset.CReviewOffsetFile.EnumerateActiveFiles(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:561 |
| 112 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 114 | ST_REVIEW_OFFSET_FILE_DATA.Empty | candidate | OverloadResolutionFailure |
| 117 | Load | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.Load(string, string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:908 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeRecipeId(recipeId) |
| 99 | local-declaration | 지역 변수를 선언합니다: var normalizedRecipeId = NormalizeRecipeId(recipeId); |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: normalizedRecipeId = NormalizeRecipeId(recipeId) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(normalizedRecipeId) |
| 100 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(normalizedRecipeId)) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_REVIEW_OFFSET_FILE_DATA.Empty("") |
| 102 | return | 호출자에게 값 또는 제어를 반환합니다: return ST_REVIEW_OFFSET_FILE_DATA.Empty(""); |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetRecipeOffsetDirectory(normalizedRecipeId) |
| 105 | local-declaration | 지역 변수를 선언합니다: var directory = GetRecipeOffsetDirectory(normalizedRecipeId); |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: directory = GetRecipeOffsetDirectory(normalizedRecipeId) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(directory) |
| 106 | if | 조건에 따라 분기합니다: if (!Directory.Exists(directory)) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_REVIEW_OFFSET_FILE_DATA.Empty(normalizedRecipeId) |
| 108 | return | 호출자에게 값 또는 제어를 반환합니다: return ST_REVIEW_OFFSET_FILE_DATA.Empty(normalizedRecipeId); |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateActiveFiles(directory).FirstOrDefault() |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateActiveFiles(directory) |
| 111 | local-declaration | 지역 변수를 선언합니다: var latestFile = EnumerateActiveFiles(directory).FirstOrDefault(); |
| 111 | variable-initializer | 변수의 초기값을 지정합니다: latestFile = EnumerateActiveFiles(directory).FirstOrDefault() |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(latestFile) |
| 112 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(latestFile)) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_REVIEW_OFFSET_FILE_DATA.Empty(normalizedRecipeId) |
| 114 | return | 호출자에게 값 또는 제어를 반환합니다: return ST_REVIEW_OFFSET_FILE_DATA.Empty(normalizedRecipeId); |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Load(normalizedRecipeId, latestFile, cancellationToken) |
| 117 | return | 호출자에게 값 또는 제어를 반환합니다: return Load(normalizedRecipeId, latestFile, cancellationToken); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LoadLatestCore"]
 N0["L100 if"]
 M -->|포함| N0
 N1["L106 if"]
 M -->|포함| N1
 N2["L112 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveNew` · L120–124

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:120–124](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L120-L124)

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
| 124 | SaveNewWithExpected | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewWithExpected(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:131 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveNewWithExpected(recipeId,rows,null,cancellationToken) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveNewIfLatestUnchanged` · L126–129

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:126–129](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L126-L129)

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
| 129 | SaveNewWithExpected | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewWithExpected(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:131 |
| 129 | new ArgumentNullException | resolved | System.ArgumentNullException.ArgumentNullException(string?) |
| 129 | nameof | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveNewWithExpected(recipeId,rows,expected ?? throw new ArgumentNullException(nameof(expected)),cancellationToken) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentNullException(nameof(expected)) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(expected) |
| 129 | throw | 예외를 발생/전달합니다: throw new ArgumentNullException(nameof(expected)) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveNewWithExpected` · L131–145

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:131–145](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L131-L145)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:124–124](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L124-L124) | SaveNewWithExpected | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:129–129](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L129-L129) | SaveNewWithExpected | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 134 | _fileLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 134 | _fileLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 137 | AcquireProcessLease(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<System.IO.FileStream> System.Threading.Tasks.Task<System.IO.FileStream>.ConfigureAwait(bool) |
| 137 | AcquireProcessLease | resolved | System.Threading.Tasks.Task<System.IO.FileStream> Drilling.File.ReviewOffset.CReviewOffsetFile.AcquireProcessLease(System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:568 |
| 138 | VerifyExpectedBasis | resolved | System.IO.FileStream? Drilling.File.ReviewOffset.CReviewOffsetFile.VerifyExpectedBasis(string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:330 |
| 139 | SaveNewCore | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewCore(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, System.Threading.CancellationToken, System.DateTimeOffset?) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:357 |
| 143 | _fileLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 134 | await | 비동기 완료를 기다립니다: await _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken) |
| 135 | try | 예외 처리 범위입니다: try |
| 137 | await | 비동기 완료를 기다립니다: await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken) |
| 137 | using-declaration | 정리할 자원을 선언합니다: using var processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false); |
| 137 | variable-initializer | 변수의 초기값을 지정합니다: processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VerifyExpectedBasis(recipeId,expected,cancellationToken) |
| 138 | conditional-expression | 조건에 따라 결과식을 선택합니다: expected is null ? null : VerifyExpectedBasis(recipeId,expected,cancellationToken) |
| 138 | using-declaration | 정리할 자원을 선언합니다: using var activeLease = expected is null ? null : VerifyExpectedBasis(recipeId,expected,cancellationToken); |
| 138 | variable-initializer | 변수의 초기값을 지정합니다: activeLease = expected is null ? null : VerifyExpectedBasis(recipeId,expected,cancellationToken) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveNewCore(recipeId, rows, cancellationToken) |
| 139 | return | 호출자에게 값 또는 제어를 반환합니다: return SaveNewCore(recipeId, rows, cancellationToken); |
| 141 | finally | 종료 정리 구간입니다: finally |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SaveNewWithExpected"]
 N0["L135 try"]
 M -->|포함| N0
 N1["L141 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindSourceApplication` · L147–168

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:147–168](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L147-L168)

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
| 152 | _fileLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 152 | _fileLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 155 | AcquireProcessLease(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<System.IO.FileStream> System.Threading.Tasks.Task<System.IO.FileStream>.ConfigureAwait(bool) |
| 155 | AcquireProcessLease | resolved | System.Threading.Tasks.Task<System.IO.FileStream> Drilling.File.ReviewOffset.CReviewOffsetFile.AcquireProcessLease(System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:568 |
| 156 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 157 | RequireRecipeId | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.RequireRecipeId(string, string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:873 |
| 158 | NormalizeSourceIdentity | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeSourceIdentity(string, bool) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:838 |
| 159 | FindSourceApplicationAcrossHistory | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION? Drilling.File.ReviewOffset.CReviewOffsetFile.FindSourceApplicationAcrossHistory(string, string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:607 |
| 166 | _fileLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 152 | await | 비동기 완료를 기다립니다: await _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken) |
| 153 | try | 예외 처리 범위입니다: try |
| 155 | await | 비동기 완료를 기다립니다: await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken) |
| 155 | using-declaration | 정리할 자원을 선언합니다: using var processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false); |
| 155 | variable-initializer | 변수의 초기값을 지정합니다: processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireRecipeId(recipeId, "Review Offset 적용 이력 조회") |
| 157 | local-declaration | 지역 변수를 선언합니다: var normalizedRecipeId = RequireRecipeId(recipeId, "Review Offset 적용 이력 조회"); |
| 157 | variable-initializer | 변수의 초기값을 지정합니다: normalizedRecipeId = RequireRecipeId(recipeId, "Review Offset 적용 이력 조회") |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeSourceIdentity(sourceResultFile, requireExistingFile: false) |
| 158 | local-declaration | 지역 변수를 선언합니다: var sourceIdentity = NormalizeSourceIdentity(sourceResultFile, requireExistingFile: false); |
| 158 | variable-initializer | 변수의 초기값을 지정합니다: sourceIdentity = NormalizeSourceIdentity(sourceResultFile, requireExistingFile: false) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindSourceApplicationAcrossHistory( normalizedRecipeId, sourceIdentity, cancellationToken) |
| 159 | return | 호출자에게 값 또는 제어를 반환합니다: return FindSourceApplicationAcrossHistory( normalizedRecipeId, sourceIdentity, cancellationToken); |
| 164 | finally | 종료 정리 구간입니다: finally |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FindSourceApplication"]
 N0["L153 try"]
 M -->|포함| N0
 N1["L164 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveNewFromSource` · L170–176

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:170–176](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L170-L176)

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
| 176 | SaveSourceWithExpected | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveSourceWithExpected(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, bool, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:184 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveSourceWithExpected(recipeId,rows,sourceResultFile,allowDuplicate,null,cancellationToken) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveNewFromSourceIfUnchanged` · L178–182

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:178–182](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L178-L182)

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
| 181 | SaveSourceWithExpected | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveSourceWithExpected(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, bool, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:184 |
| 182 | new ArgumentNullException | resolved | System.ArgumentNullException.ArgumentNullException(string?) |
| 182 | nameof | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveSourceWithExpected(recipeId,rows,sourceResultFile,allowDuplicate, expected ?? throw new ArgumentNullException(nameof(expected)),cancellationToken) |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentNullException(nameof(expected)) |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(expected) |
| 182 | throw | 예외를 발생/전달합니다: throw new ArgumentNullException(nameof(expected)) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveSourceWithExpected` · L184–255

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:184–255](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L184-L255)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:176–176](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L176-L176) | SaveSourceWithExpected | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:181–182](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L181-L182) | SaveSourceWithExpected | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 188 | _fileLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 188 | _fileLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 191 | AcquireProcessLease(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<System.IO.FileStream> System.Threading.Tasks.Task<System.IO.FileStream>.ConfigureAwait(bool) |
| 191 | AcquireProcessLease | resolved | System.Threading.Tasks.Task<System.IO.FileStream> Drilling.File.ReviewOffset.CReviewOffsetFile.AcquireProcessLease(System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:568 |
| 193 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 194 | RequireRecipeId | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.RequireRecipeId(string, string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:873 |
| 195 | VerifyExpectedBasis | resolved | System.IO.FileStream? Drilling.File.ReviewOffset.CReviewOffsetFile.VerifyExpectedBasis(string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:330 |
| 196 | NormalizeSourceIdentity | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeSourceIdentity(string, bool) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:838 |
| 197 | _now | resolved · 동적 구현 선택 가능 | System.DateTimeOffset System.Func<System.DateTimeOffset>.Invoke() |
| 198 | FindSourceApplicationAcrossHistory | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION? Drilling.File.ReviewOffset.CReviewOffsetFile.FindSourceApplicationAcrossHistory(string, string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:607 |
| 204 | new CReviewOffsetDuplicateSourceException | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 207 | SaveNewCore | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewCore(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, System.Threading.CancellationToken, System.DateTimeOffset?) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:357 |
| 214 | GetApplyHistoryPath | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetApplyHistoryPath(string, System.DateTimeOffset) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:826 |
| 215 | LoadApplyHistory | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> Drilling.File.ReviewOffset.CReviewOffsetFile.LoadApplyHistory(string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:671 |
| 216 | new ST_REVIEW_OFFSET_SOURCE_APPLICATION | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 220 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 221 | AppendApplyHistory | resolved | void Drilling.File.ReviewOffset.CReviewOffsetFile.AppendApplyHistory(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:750 |
| 226 | UpdateRecipeApplyHistoryCache | resolved | void Drilling.File.ReviewOffset.CReviewOffsetFile.UpdateRecipeApplyHistoryCache(string, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:649 |
| 233 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 235 | System.IO.File.Delete | resolved | void System.IO.File.Delete(string) |
| 240 | new AggregateException | resolved | System.AggregateException.AggregateException(string?, params System.Exception[]) |
| 246 | new IOException | resolved | System.IO.IOException.IOException(string?, System.Exception?) |
| 253 | _fileLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 188 | await | 비동기 완료를 기다립니다: await _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken) |
| 189 | try | 예외 처리 범위입니다: try |
| 191 | await | 비동기 완료를 기다립니다: await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken) |
| 191 | using-declaration | 정리할 자원을 선언합니다: using var processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false); |
| 191 | variable-initializer | 변수의 초기값을 지정합니다: processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireRecipeId(recipeId, "Review Offset 저장") |
| 194 | local-declaration | 지역 변수를 선언합니다: var normalizedRecipeId = RequireRecipeId(recipeId, "Review Offset 저장"); |
| 194 | variable-initializer | 변수의 초기값을 지정합니다: normalizedRecipeId = RequireRecipeId(recipeId, "Review Offset 저장") |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VerifyExpectedBasis(normalizedRecipeId,expected,cancellationToken) |
| 195 | conditional-expression | 조건에 따라 결과식을 선택합니다: expected is null ? null : VerifyExpectedBasis(normalizedRecipeId,expected,cancellationToken) |
| 195 | using-declaration | 정리할 자원을 선언합니다: using var activeLease = expected is null ? null : VerifyExpectedBasis(normalizedRecipeId,expected,cancellationToken); |
| 195 | variable-initializer | 변수의 초기값을 지정합니다: activeLease = expected is null ? null : VerifyExpectedBasis(normalizedRecipeId,expected,cancellationToken) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeSourceIdentity(sourceResultFile, requireExistingFile: true) |
| 196 | local-declaration | 지역 변수를 선언합니다: var sourceIdentity = NormalizeSourceIdentity(sourceResultFile, requireExistingFile: true); |
| 196 | variable-initializer | 변수의 초기값을 지정합니다: sourceIdentity = NormalizeSourceIdentity(sourceResultFile, requireExistingFile: true) |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _now() |
| 197 | local-declaration | 지역 변수를 선언합니다: var appliedAt = _now(); |
| 197 | variable-initializer | 변수의 초기값을 지정합니다: appliedAt = _now() |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindSourceApplicationAcrossHistory( normalizedRecipeId, sourceIdentity, cancellationToken) |
| 198 | local-declaration | 지역 변수를 선언합니다: var existing = FindSourceApplicationAcrossHistory( normalizedRecipeId, sourceIdentity, cancellationToken); |
| 198 | variable-initializer | 변수의 초기값을 지정합니다: existing = FindSourceApplicationAcrossHistory( normalizedRecipeId, sourceIdentity, cancellationToken) |
| 202 | if | 조건에 따라 분기합니다: if (existing is not null && !allowDuplicate) |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetDuplicateSourceException(existing) |
| 204 | throw | 예외를 발생/전달합니다: throw new CReviewOffsetDuplicateSourceException(existing); |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveNewCore( normalizedRecipeId, rows, cancellationToken, appliedAt) |
| 207 | local-declaration | 지역 변수를 선언합니다: var saved = SaveNewCore( normalizedRecipeId, rows, cancellationToken, appliedAt); |
| 207 | variable-initializer | 변수의 초기값을 지정합니다: saved = SaveNewCore( normalizedRecipeId, rows, cancellationToken, appliedAt) |
| 212 | try | 예외 처리 범위입니다: try |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetApplyHistoryPath(normalizedRecipeId, saved.SavedAt) |
| 214 | local-declaration | 지역 변수를 선언합니다: var historyPath = GetApplyHistoryPath(normalizedRecipeId, saved.SavedAt); |
| 214 | variable-initializer | 변수의 초기값을 지정합니다: historyPath = GetApplyHistoryPath(normalizedRecipeId, saved.SavedAt) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadApplyHistory(historyPath, cancellationToken) |
| 215 | local-declaration | 지역 변수를 선언합니다: var historyRows = LoadApplyHistory(historyPath, cancellationToken); |
| 215 | variable-initializer | 변수의 초기값을 지정합니다: historyRows = LoadApplyHistory(historyPath, cancellationToken) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_OFFSET_SOURCE_APPLICATION( sourceIdentity, saved.FileName, saved.SavedAt, Path.GetFullPath(historyPath)) |
| 216 | local-declaration | 지역 변수를 선언합니다: var application = new ST_REVIEW_OFFSET_SOURCE_APPLICATION( sourceIdentity, saved.FileName, saved.SavedAt, Path.GetFullPath(historyPath)); |
| 216 | variable-initializer | 변수의 초기값을 지정합니다: application = new ST_REVIEW_OFFSET_SOURCE_APPLICATION( sourceIdentity, saved.FileName, saved.SavedAt, Path.GetFullPath(historyPath)) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(historyPath) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppendApplyHistory( historyPath, historyRows, application, cancellationToken) |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateRecipeApplyHistoryCache(normalizedRecipeId, application) |
| 227 | return | 호출자에게 값 또는 제어를 반환합니다: return saved; |
| 229 | catch | 지정 예외를 처리합니다: catch (Exception historyError) |
| 231 | try | 예외 처리 범위입니다: try |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(saved.FilePath) |
| 233 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(saved.FilePath)) |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Delete(saved.FilePath) |
| 238 | catch | 지정 예외를 처리합니다: catch (Exception cleanupError) |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new AggregateException( "Review Offset 적용 이력 저장 실패 후 신규 Offset 파일 정리에도 실패했습니다.", historyError, cleanupError) |
| 240 | throw | 예외를 발생/전달합니다: throw new AggregateException( "Review Offset 적용 이력 저장 실패 후 신규 Offset 파일 정리에도 실패했습니다.", historyError, cleanupError); |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException( "Review Offset 적용 이력을 저장하지 못해 신규 Offset 파일 생성을 취소했습니다.", historyError) |
| 246 | throw | 예외를 발생/전달합니다: throw new IOException( "Review Offset 적용 이력을 저장하지 못해 신규 Offset 파일 생성을 취소했습니다.", historyError); |
| 251 | finally | 종료 정리 구간입니다: finally |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SaveSourceWithExpected"]
 N0["L189 try"]
 M -->|포함| N0
 N1["L202 if"]
 N0 -->|포함| N1
 N2["L212 try"]
 N0 -->|포함| N2
 N3["L229 catch"]
 N2 -->|포함| N3
 N4["L231 try"]
 N3 -->|포함| N4
 N5["L233 if"]
 N4 -->|포함| N5
 N6["L238 catch"]
 N4 -->|포함| N6
 N7["L251 finally"]
 N0 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindCommittedSourceApplication` · L258–277

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:258–277](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L258-L277)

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
| 261 | _fileLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 261 | _fileLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 264 | AcquireProcessLease(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<System.IO.FileStream> System.Threading.Tasks.Task<System.IO.FileStream>.ConfigureAwait(bool) |
| 264 | AcquireProcessLease | resolved | System.Threading.Tasks.Task<System.IO.FileStream> Drilling.File.ReviewOffset.CReviewOffsetFile.AcquireProcessLease(System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:568 |
| 265 | RequireRecipeId | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.RequireRecipeId(string, string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:873 |
| 266 | NormalizeSourceIdentity | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeSourceIdentity(string, bool) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:838 |
| 267 | FindSourceApplicationAcrossHistory | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION? Drilling.File.ReviewOffset.CReviewOffsetFile.FindSourceApplicationAcrossHistory(string, string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:607 |
| 269 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 269 | GetRecipeOffsetDirectory | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetRecipeOffsetDirectory(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:952 |
| 270 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 271 | Directory.EnumerateFiles(archive, "*.csv", SearchOption.TopDirectoryOnly) .SelectMany(path => LoadApplyHistory(path, cancellationToken)) .Where(row => row.SourceResultFile.Equals(source, StringComparison.OrdinalIgnoreCase)) .OrderByDescending(row => row.AppliedAt).FirstOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION? System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.FirstOrDefault<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>() |
| 271 | Directory.EnumerateFiles(archive, "*.csv", SearchOption.TopDirectoryOnly) .SelectMany(path => LoadApplyHistory(path, cancellationToken)) .Where(row => row.SourceResultFile.Equals(source, StringComparison.OrdinalIgnoreCase)) .OrderByDescending | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.OrderByDescending<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, System.DateTimeOffset>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, System.DateTimeOffset>) |
| 271 | Directory.EnumerateFiles(archive, "*.csv", SearchOption.TopDirectoryOnly) .SelectMany(path => LoadApplyHistory(path, cancellationToken)) .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.Where<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, bool>) |
| 271 | Directory.EnumerateFiles(archive, "*.csv", SearchOption.TopDirectoryOnly) .SelectMany | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> System.Collections.Generic.IEnumerable<string>.SelectMany<string, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>(System.Func<string, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>>) |
| 271 | Directory.EnumerateFiles | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateFiles(string, string, System.IO.SearchOption) |
| 272 | LoadApplyHistory | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> Drilling.File.ReviewOffset.CReviewOffsetFile.LoadApplyHistory(string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:671 |
| 273 | row.SourceResultFile.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 276 | _fileLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 261 | await | 비동기 완료를 기다립니다: await _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken) |
| 262 | try | 예외 처리 범위입니다: try |
| 264 | await | 비동기 완료를 기다립니다: await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken) |
| 264 | using-declaration | 정리할 자원을 선언합니다: using var processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false); |
| 264 | variable-initializer | 변수의 초기값을 지정합니다: processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireRecipeId(recipeId, "Review Offset 저장 증거 조회") |
| 265 | local-declaration | 지역 변수를 선언합니다: var id = RequireRecipeId(recipeId, "Review Offset 저장 증거 조회"); |
| 265 | variable-initializer | 변수의 초기값을 지정합니다: id = RequireRecipeId(recipeId, "Review Offset 저장 증거 조회") |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeSourceIdentity(sourceResultFile, requireExistingFile: false) |
| 266 | local-declaration | 지역 변수를 선언합니다: var source = NormalizeSourceIdentity(sourceResultFile, requireExistingFile: false); |
| 266 | variable-initializer | 변수의 초기값을 지정합니다: source = NormalizeSourceIdentity(sourceResultFile, requireExistingFile: false) |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindSourceApplicationAcrossHistory(id, source, cancellationToken) |
| 267 | local-declaration | 지역 변수를 선언합니다: var current = FindSourceApplicationAcrossHistory(id, source, cancellationToken); |
| 267 | variable-initializer | 변수의 초기값을 지정합니다: current = FindSourceApplicationAcrossHistory(id, source, cancellationToken) |
| 268 | if | 조건에 따라 분기합니다: if (current is not null) |
| 268 | return | 호출자에게 값 또는 제어를 반환합니다: return current; |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(GetRecipeOffsetDirectory(id), "_committed") |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetRecipeOffsetDirectory(id) |
| 269 | local-declaration | 지역 변수를 선언합니다: var archive = Path.Combine(GetRecipeOffsetDirectory(id), "_committed"); |
| 269 | variable-initializer | 변수의 초기값을 지정합니다: archive = Path.Combine(GetRecipeOffsetDirectory(id), "_committed") |
| 270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(archive) |
| 270 | if | 조건에 따라 분기합니다: if (!Directory.Exists(archive)) |
| 270 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(archive, "*.csv", SearchOption.TopDirectoryOnly) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(archive, "*.csv", SearchOption.TopDirectoryOnly) .SelectMany(path => LoadApplyHistory(path, cancellationToken)) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(archive, "*.csv", SearchOption.TopDirectoryOnly) .SelectMany(path => LoadApplyHistory(path, cancellationToken)) .Where(row => row.SourceResultFile.Equals(source, StringComparison.OrdinalIgnoreCas… |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(archive, "*.csv", SearchOption.TopDirectoryOnly) .SelectMany(path => LoadApplyHistory(path, cancellationToken)) .Where(row => row.SourceResultFile.Equals(source, StringComparison.OrdinalIgnoreCas… |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(archive, "*.csv", SearchOption.TopDirectoryOnly) .SelectMany(path => LoadApplyHistory(path, cancellationToken)) .Where(row => row.SourceResultFile.Equals(source, StringComparison.OrdinalIgnoreCas… |
| 271 | return | 호출자에게 값 또는 제어를 반환합니다: return Directory.EnumerateFiles(archive, "*.csv", SearchOption.TopDirectoryOnly) .SelectMany(path => LoadApplyHistory(path, cancellationToken)) .Where(row => row.SourceResultFile.Equals(source, StringComparison.OrdinalIgnoreCase)) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadApplyHistory(path, cancellationToken) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.SourceResultFile.Equals(source, StringComparison.OrdinalIgnoreCase) |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.Release() |
| 276 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FindCommittedSourceApplication"]
 N0["L262 try"]
 M -->|포함| N0
 N1["L268 if"]
 N0 -->|포함| N1
 N2["L270 if"]
 N0 -->|포함| N2
 N3["L276 finally"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveNewIfUnchanged` · L280–326

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:280–326](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L280-L326)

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
| 285 | _fileLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 285 | _fileLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 288 | AcquireProcessLease(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<System.IO.FileStream> System.Threading.Tasks.Task<System.IO.FileStream>.ConfigureAwait(bool) |
| 288 | AcquireProcessLease | resolved | System.Threading.Tasks.Task<System.IO.FileStream> Drilling.File.ReviewOffset.CReviewOffsetFile.AcquireProcessLease(System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:568 |
| 289 | RequireRecipeId | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.RequireRecipeId(string, string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:873 |
| 290 | LoadLatestCore | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.LoadLatestCore(string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:93 |
| 293 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 293 | OpenStableRead | resolved | System.IO.FileStream Drilling.File.ReviewOffset.CReviewOffsetFile.OpenStableRead(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:602 |
| 294 | Digest | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.Digest(System.IO.Stream) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:603 |
| 296 | activeSha.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 297 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 299 | Full(latest.FilePath).Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 299 | Full | resolved | string Full(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:298 |
| 299 | Full | resolved | string Full(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:298 |
| 300 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 301 | NormalizeSourceIdentity | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeSourceIdentity(string, bool) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:838 |
| 302 | FindSourceApplicationAcrossHistory | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION? Drilling.File.ReviewOffset.CReviewOffsetFile.FindSourceApplicationAcrossHistory(string, string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:607 |
| 303 | new CReviewOffsetDuplicateSourceException | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 304 | _now | resolved · 동적 구현 선택 가능 | System.DateTimeOffset System.Func<System.DateTimeOffset>.Invoke() |
| 305 | SaveNewCore | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewCore(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, System.Threading.CancellationToken, System.DateTimeOffset?) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:357 |
| 308 | GetApplyHistoryPath | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetApplyHistoryPath(string, System.DateTimeOffset) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:826 |
| 309 | LoadApplyHistory | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> Drilling.File.ReviewOffset.CReviewOffsetFile.LoadApplyHistory(string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:671 |
| 310 | new ST_REVIEW_OFFSET_SOURCE_APPLICATION | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 310 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 311 | AppendApplyHistory | resolved | void Drilling.File.ReviewOffset.CReviewOffsetFile.AppendApplyHistory(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:750 |
| 312 | UpdateRecipeApplyHistoryCache | resolved | void Drilling.File.ReviewOffset.CReviewOffsetFile.UpdateRecipeApplyHistoryCache(string, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:649 |
| 319 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 319 | System.IO.File.Delete | resolved | void System.IO.File.Delete(string) |
| 321 | new AggregateException | resolved | System.AggregateException.AggregateException(string?, params System.Exception[]) |
| 322 | new IOException | resolved | System.IO.IOException.IOException(string?, System.Exception?) |
| 325 | _fileLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 285 | await | 비동기 완료를 기다립니다: await _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken) |
| 286 | try | 예외 처리 범위입니다: try |
| 288 | await | 비동기 완료를 기다립니다: await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken) |
| 288 | using-declaration | 정리할 자원을 선언합니다: using var processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false); |
| 288 | variable-initializer | 변수의 초기값을 지정합니다: processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireRecipeId(recipeId, "Manual Inspection 저장") |
| 289 | local-declaration | 지역 변수를 선언합니다: var id = RequireRecipeId(recipeId, "Manual Inspection 저장"); |
| 289 | variable-initializer | 변수의 초기값을 지정합니다: id = RequireRecipeId(recipeId, "Manual Inspection 저장") |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadLatestCore(id, cancellationToken) |
| 290 | local-declaration | 지역 변수를 선언합니다: var latest = LoadLatestCore(id, cancellationToken); |
| 290 | variable-initializer | 변수의 초기값을 지정합니다: latest = LoadLatestCore(id, cancellationToken) |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(latest.FilePath) |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenStableRead(latest.FilePath) |
| 293 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(latest.FilePath) ? null : OpenStableRead(latest.FilePath) |
| 293 | using-declaration | 정리할 자원을 선언합니다: using var activeLease = string.IsNullOrWhiteSpace(latest.FilePath) ? null : OpenStableRead(latest.FilePath); |
| 293 | variable-initializer | 변수의 초기값을 지정합니다: activeLease = string.IsNullOrWhiteSpace(latest.FilePath) ? null : OpenStableRead(latest.FilePath) |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(activeLease) |
| 294 | conditional-expression | 조건에 따라 결과식을 선택합니다: activeLease is null ? "" : Digest(activeLease) |
| 294 | local-declaration | 지역 변수를 선언합니다: var activeSha = activeLease is null ? "" : Digest(activeLease); |
| 294 | variable-initializer | 변수의 초기값을 지정합니다: activeSha = activeLease is null ? "" : Digest(activeLease) |
| 295 | if | 조건에 따라 분기합니다: if (activeSha != latest.ContentSha256 &#124;&#124; expectedLatestContentSha256 is not null && !activeSha.Equals(expectedLatestContentSha256, StringComparison.OrdinalIgnoreCase)) |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeSha.Equals(expectedLatestContentSha256, StringComparison.OrdinalIgnoreCase) |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("활성 Review Offset 파일 내용이 변경되었습니다. 최신 기준을 다시 불러오세요.") |
| 297 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("활성 Review Offset 파일 내용이 변경되었습니다. 최신 기준을 다시 불러오세요."); |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Full(latest.FilePath).Equals(Full(expectedLatestFilePath), StringComparison.OrdinalIgnoreCase) |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Full(latest.FilePath) |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Full(expectedLatestFilePath) |
| 299 | if | 조건에 따라 분기합니다: if (!Full(latest.FilePath).Equals(Full(expectedLatestFilePath), StringComparison.OrdinalIgnoreCase)) |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("활성 Review Offset이 변경되었습니다. 최신 기준으로 다시 계산하세요.") |
| 300 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("활성 Review Offset이 변경되었습니다. 최신 기준으로 다시 계산하세요."); |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeSourceIdentity(sourceResultFile, requireExistingFile: true) |
| 301 | local-declaration | 지역 변수를 선언합니다: var source = NormalizeSourceIdentity(sourceResultFile, requireExistingFile: true); |
| 301 | variable-initializer | 변수의 초기값을 지정합니다: source = NormalizeSourceIdentity(sourceResultFile, requireExistingFile: true) |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindSourceApplicationAcrossHistory(id, source, cancellationToken) |
| 302 | local-declaration | 지역 변수를 선언합니다: var existing = FindSourceApplicationAcrossHistory(id, source, cancellationToken); |
| 302 | variable-initializer | 변수의 초기값을 지정합니다: existing = FindSourceApplicationAcrossHistory(id, source, cancellationToken) |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetDuplicateSourceException(existing) |
| 303 | if | 조건에 따라 분기합니다: if (existing is not null) |
| 303 | throw | 예외를 발생/전달합니다: throw new CReviewOffsetDuplicateSourceException(existing); |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _now() |
| 304 | local-declaration | 지역 변수를 선언합니다: var at = _now(); |
| 304 | variable-initializer | 변수의 초기값을 지정합니다: at = _now() |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveNewCore(id, rows, cancellationToken, at) |
| 305 | local-declaration | 지역 변수를 선언합니다: var saved = SaveNewCore(id, rows, cancellationToken, at); |
| 305 | variable-initializer | 변수의 초기값을 지정합니다: saved = SaveNewCore(id, rows, cancellationToken, at) |
| 306 | try | 예외 처리 범위입니다: try |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetApplyHistoryPath(id, saved.SavedAt) |
| 308 | local-declaration | 지역 변수를 선언합니다: var historyPath = GetApplyHistoryPath(id, saved.SavedAt); |
| 308 | variable-initializer | 변수의 초기값을 지정합니다: historyPath = GetApplyHistoryPath(id, saved.SavedAt) |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadApplyHistory(historyPath, cancellationToken) |
| 309 | local-declaration | 지역 변수를 선언합니다: var history = LoadApplyHistory(historyPath, cancellationToken); |
| 309 | variable-initializer | 변수의 초기값을 지정합니다: history = LoadApplyHistory(historyPath, cancellationToken) |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_OFFSET_SOURCE_APPLICATION(source, saved.FileName, saved.SavedAt, Path.GetFullPath(historyPath)) |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(historyPath) |
| 310 | local-declaration | 지역 변수를 선언합니다: var application = new ST_REVIEW_OFFSET_SOURCE_APPLICATION(source, saved.FileName, saved.SavedAt, Path.GetFullPath(historyPath)); |
| 310 | variable-initializer | 변수의 초기값을 지정합니다: application = new ST_REVIEW_OFFSET_SOURCE_APPLICATION(source, saved.FileName, saved.SavedAt, Path.GetFullPath(historyPath)) |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppendApplyHistory(historyPath, history, application, cancellationToken) |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateRecipeApplyHistoryCache(id, application) |
| 315 | return | 호출자에게 값 또는 제어를 반환합니다: return saved; |
| 317 | catch | 지정 예외를 처리합니다: catch (Exception historyError) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(saved.FilePath) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Delete(saved.FilePath) |
| 319 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(saved.FilePath)) |
| 319 | try | 예외 처리 범위입니다: try |
| 320 | catch | 지정 예외를 처리합니다: catch (Exception cleanupError) |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new AggregateException("Manual Inspection 이력 실패 후 신규 Offset 정리에도 실패했습니다.", historyError, cleanupError) |
| 321 | throw | 예외를 발생/전달합니다: throw new AggregateException("Manual Inspection 이력 실패 후 신규 Offset 정리에도 실패했습니다.", historyError, cleanupError); |
| 322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("적용 이력 저장 실패로 신규 Offset을 취소했습니다.", historyError) |
| 322 | throw | 예외를 발생/전달합니다: throw new IOException("적용 이력 저장 실패로 신규 Offset을 취소했습니다.", historyError); |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.Release() |
| 325 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SaveNewIfUnchanged"]
 N0["L286 try"]
 M -->|포함| N0
 N1["L295 if"]
 N0 -->|포함| N1
 N2["L299 if"]
 N0 -->|포함| N2
 N3["L303 if"]
 N0 -->|포함| N3
 N4["L306 try"]
 N0 -->|포함| N4
 N5["L317 catch"]
 N4 -->|포함| N5
 N6["L319 if"]
 N7 -->|포함| N6
 N7["L319 try"]
 N5 -->|포함| N7
 N8["L320 catch"]
 N7 -->|포함| N8
 N9["L325 finally"]
 N0 -->|포함| N9
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Full` · L298–298

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:298–298](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L298-L298)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:299–299](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L299-L299) | Full | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:299–299](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L299-L299) | Full | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 298 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 298 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(path) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 298 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(path) ? "" : Path.GetFullPath(path) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `VerifyExpectedBasis` · L330–355

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:330–355](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L330-L355)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:138–138](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L138-L138) | VerifyExpectedBasis | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L195-L195) | VerifyExpectedBasis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 332 | RequireRecipeId | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.RequireRecipeId(string, string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:873 |
| 333 | expected.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 334 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 335 | LoadLatestCore | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.LoadLatestCore(string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:93 |
| 337 | Full(latest.FilePath).Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 337 | Full | resolved | string Full(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:336 |
| 337 | Full | resolved | string Full(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:336 |
| 338 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 339 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 342 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 345 | OpenStableRead | resolved | System.IO.FileStream Drilling.File.ReviewOffset.CReviewOffsetFile.OpenStableRead(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:602 |
| 348 | Digest | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.Digest(System.IO.Stream) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:603 |
| 349 | digest.Equals | candidate | OverloadResolutionFailure |
| 350 | digest.Equals | candidate | OverloadResolutionFailure |
| 351 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 354 | lease.Dispose | resolved | void System.IO.Stream.Dispose() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireRecipeId(recipeId,"Review Offset 저장 기준") |
| 332 | local-declaration | 지역 변수를 선언합니다: var id=RequireRecipeId(recipeId,"Review Offset 저장 기준"); |
| 332 | variable-initializer | 변수의 초기값을 지정합니다: id=RequireRecipeId(recipeId,"Review Offset 저장 기준") |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: expected.RecipeId.Equals(id,StringComparison.OrdinalIgnoreCase) |
| 333 | if | 조건에 따라 분기합니다: if (!expected.RecipeId.Equals(id,StringComparison.OrdinalIgnoreCase)) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Review Offset 계산 기준의 Recipe가 다릅니다.") |
| 334 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Review Offset 계산 기준의 Recipe가 다릅니다."); |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadLatestCore(id,token) |
| 335 | local-declaration | 지역 변수를 선언합니다: var latest=LoadLatestCore(id,token); |
| 335 | variable-initializer | 변수의 초기값을 지정합니다: latest=LoadLatestCore(id,token) |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Full(latest.FilePath).Equals(Full(expected.FilePath),StringComparison.OrdinalIgnoreCase) |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Full(latest.FilePath) |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Full(expected.FilePath) |
| 337 | if | 조건에 따라 분기합니다: if (!Full(latest.FilePath).Equals(Full(expected.FilePath),StringComparison.OrdinalIgnoreCase)) |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("활성 Review Offset이 변경되었습니다. 최신 기준으로 다시 계산하세요.") |
| 338 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("활성 Review Offset이 변경되었습니다. 최신 기준으로 다시 계산하세요."); |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(latest.FilePath) |
| 339 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(latest.FilePath)) |
| 341 | if | 조건에 따라 분기합니다: if (expected.ContentSha256.Length!=0 &#124;&#124; expected.Rows.Count!=0) |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("비어 있는 Review Offset 계산 기준이 실제 파일과 다릅니다.") |
| 342 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("비어 있는 Review Offset 계산 기준이 실제 파일과 다릅니다."); |
| 343 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenStableRead(latest.FilePath) |
| 345 | local-declaration | 지역 변수를 선언합니다: var lease=OpenStableRead(latest.FilePath); |
| 345 | variable-initializer | 변수의 초기값을 지정합니다: lease=OpenStableRead(latest.FilePath) |
| 346 | try | 예외 처리 범위입니다: try |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(lease) |
| 348 | local-declaration | 지역 변수를 선언합니다: var digest=Digest(lease); |
| 348 | variable-initializer | 변수의 초기값을 지정합니다: digest=Digest(lease) |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: digest.Equals(latest.ContentSha256,StringComparison.OrdinalIgnoreCase) |
| 349 | if | 조건에 따라 분기합니다: if (!digest.Equals(latest.ContentSha256,StringComparison.OrdinalIgnoreCase) &#124;&#124; !digest.Equals(expected.ContentSha256,StringComparison.OrdinalIgnoreCase)) |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: digest.Equals(expected.ContentSha256,StringComparison.OrdinalIgnoreCase) |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("활성 Review Offset 파일 내용이 변경되었습니다. 최신 기준으로 다시 계산하세요.") |
| 351 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("활성 Review Offset 파일 내용이 변경되었습니다. 최신 기준으로 다시 계산하세요."); |
| 352 | return | 호출자에게 값 또는 제어를 반환합니다: return lease; |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lease.Dispose() |
| 354 | catch | 지정 예외를 처리합니다: catch  |
| 354 | throw | 예외를 발생/전달합니다: throw; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["VerifyExpectedBasis"]
 N0["L333 if"]
 M -->|포함| N0
 N1["L337 if"]
 M -->|포함| N1
 N2["L339 if"]
 M -->|포함| N2
 N3["L341 if"]
 N2 -->|포함| N3
 N4["L346 try"]
 M -->|포함| N4
 N5["L349 if"]
 N4 -->|포함| N5
 N6["L354 catch"]
 N4 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Full` · L336–336

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:336–336](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L336-L336)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:337–337](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L337-L337) | Full | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:337–337](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L337-L337) | Full | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 336 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 336 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(path) |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 336 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(path)?"":Path.GetFullPath(path) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveNewCore` · L357–417

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:357–417](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L357-L417)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:139–139](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L139-L139) | SaveNewCore | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:207–211](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L207-L211) | SaveNewCore | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:305–305](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L305-L305) | SaveNewCore | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 363 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 365 | NormalizeRecipeId | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeRecipeId(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1034 |
| 366 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 368 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 372 | CReviewOffsetData.ValidateRows(rows, $"{normalizedRecipeId} (저장할 Review Offset)", token: cancellationToken) .Select(row => row with { ReviewOffsetX = WrittenValue(row.ReviewOffsetX), ReviewOffsetY = WrittenValue(row.ReviewOffsetY) }).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToArray<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>() |
| 372 | CReviewOffsetData.ValidateRows(rows, $"{normalizedRecipeId} (저장할 Review Offset)", token: cancellationToken) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Select<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>) |
| 372 | CReviewOffsetData.ValidateRows | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] Drilling.Common.Recipe.CReviewOffsetData.ValidateRows(System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, System.Collections.Generic.IReadOnlyList<int>?, System.Threading.CancellationToken) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1164 |
| 374 | WrittenValue | resolved | double Drilling.File.ReviewOffset.CReviewOffsetFile.WrittenValue(double) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:605 |
| 374 | WrittenValue | resolved | double Drilling.File.ReviewOffset.CReviewOffsetFile.WrittenValue(double) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:605 |
| 375 | rows.Any | candidate | OverloadResolutionFailure |
| 376 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 377 | (fixedSavedAt ?? _now()).ToLocalTime | resolved | System.DateTimeOffset System.DateTimeOffset.ToLocalTime() |
| 377 | _now | resolved · 동적 구현 선택 가능 | System.DateTimeOffset System.Func<System.DateTimeOffset>.Invoke() |
| 378 | GetRecipeOffsetDirectory | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetRecipeOffsetDirectory(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:952 |
| 379 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 380 | EnumerateActiveFiles(directory).Select(Path.GetFileName).FirstOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string?>.FirstOrDefault<string?>() |
| 380 | EnumerateActiveFiles(directory).Select | resolved | System.Collections.Generic.IEnumerable<string?> System.Collections.Generic.IEnumerable<string>.Select<string, string?>(System.Func<string, string?>) |
| 380 | EnumerateActiveFiles | resolved | System.Collections.Generic.IEnumerable<string> Drilling.File.ReviewOffset.CReviewOffsetFile.EnumerateActiveFiles(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:561 |
| 381 | TryParseSavedAt | resolved | System.DateTimeOffset? Drilling.File.ReviewOffset.CReviewOffsetFile.TryParseSavedAt(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1015 |
| 382 | StringComparer.OrdinalIgnoreCase.Compare | resolved | int System.StringComparer.Compare(string?, string?) |
| 383 | latestAt.Value.AddMilliseconds | resolved | System.DateTimeOffset System.DateTimeOffset.AddMilliseconds(double) |
| 384 | StringComparer.OrdinalIgnoreCase.Compare | resolved | int System.StringComparer.Compare(string?, string?) |
| 385 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 386 | normalizedRows.Select(row => row with { MeasurementInitializedAt = row.IsMeasurementOffsetInitialized ? row.MeasurementInitializedAt ?? savedAt : null }).ToArray | unresolved | None |
| 386 | normalizedRows.Select | candidate | OverloadResolutionFailure |
| 390 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 390 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 395 | CCsvParser.Write | resolved | void Drilling.File.Parser.CCsvParser.Write(string, System.Collections.Generic.IReadOnlyList<string>, System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyDictionary<string, string>>) · Drilling.File/Parser/CCsvParser.cs:58 |
| 395 | normalizedRows.OrderBy(row => row.CellId) .ThenBy(row => row.ShotId, StringComparer.OrdinalIgnoreCase).Select | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyDictionary<string, string>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Select<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, System.Collections.Generic.IReadOnlyDictionary<string, string>>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| 395 | normalizedRows.OrderBy(row => row.CellId) .ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ThenBy<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>, System.Collections.Generic.IComparer<string>?) |
| 395 | normalizedRows.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.OrderBy<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, int>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, int>) |
| 397 | OpenStableRead | resolved | System.IO.FileStream Drilling.File.ReviewOffset.CReviewOffsetFile.OpenStableRead(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:602 |
| 397 | Digest | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.Digest(System.IO.Stream) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:603 |
| 400 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 401 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 402 | System.IO.File.Move | resolved | void System.IO.File.Move(string, string, bool) |
| 403 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 403 | savedAt.AddMilliseconds | resolved | System.DateTimeOffset System.DateTimeOffset.AddMilliseconds(double) |
| 408 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 408 | System.IO.File.Delete | resolved | void System.IO.File.Delete(string) |
| 411 | new ST_REVIEW_OFFSET_FILE_DATA | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 413 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 414 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeRecipeId(recipeId) |
| 365 | local-declaration | 지역 변수를 선언합니다: var normalizedRecipeId = NormalizeRecipeId(recipeId); |
| 365 | variable-initializer | 변수의 초기값을 지정합니다: normalizedRecipeId = NormalizeRecipeId(recipeId) |
| 366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(normalizedRecipeId) |
| 366 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(normalizedRecipeId)) |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("Review Offset save failed. Recipe ID is empty.") |
| 368 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("Review Offset save failed. Recipe ID is empty."); |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.ValidateRows(rows, $"{normalizedRecipeId} (저장할 Review Offset)", token: cancellationToken) |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.ValidateRows(rows, $"{normalizedRecipeId} (저장할 Review Offset)", token: cancellationToken) .Select(row => row with { ReviewOffsetX = WrittenValue(row.ReviewOffsetX), ReviewOffsetY = WrittenValue(row.Revi… |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.ValidateRows(rows, $"{normalizedRecipeId} (저장할 Review Offset)", token: cancellationToken) .Select(row => row with { ReviewOffsetX = WrittenValue(row.ReviewOffsetX), ReviewOffsetY = WrittenValue(row.Revi… |
| 372 | local-declaration | 지역 변수를 선언합니다: var normalizedRows = CReviewOffsetData.ValidateRows(rows, $"{normalizedRecipeId} (저장할 Review Offset)", token: cancellationToken) .Select(row => row with { ReviewOffsetX = WrittenValue(row.ReviewOffsetX), ReviewOffsetY = WrittenVal |
| 372 | variable-initializer | 변수의 초기값을 지정합니다: normalizedRows = CReviewOffsetData.ValidateRows(rows, $"{normalizedRecipeId} (저장할 Review Offset)", token: cancellationToken) .Select(row => row with { ReviewOffsetX = WrittenValue(row.ReviewOffsetX), ReviewOffsetY = WrittenValue(r |
| 374 | assignment | 값을 대상에 대입합니다: ReviewOffsetX = WrittenValue(row.ReviewOffsetX) |
| 374 | assignment | 값을 대상에 대입합니다: ReviewOffsetY = WrittenValue(row.ReviewOffsetY) |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WrittenValue(row.ReviewOffsetX) |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WrittenValue(row.ReviewOffsetY) |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Any(row => row.IsMeasurementOffsetInitialized && (row.ReviewOffsetX != 0 &#124;&#124; row.ReviewOffsetY != 0)) |
| 375 | if | 조건에 따라 분기합니다: if (rows.Any(row => row.IsMeasurementOffsetInitialized && (row.ReviewOffsetX != 0 &#124;&#124; row.ReviewOffsetY != 0))) |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("초기화된 측정 Offset은 X/Y 모두 0이어야 합니다.") |
| 376 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("초기화된 측정 Offset은 X/Y 모두 0이어야 합니다."); |
| 377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (fixedSavedAt ?? _now()).ToLocalTime() |
| 377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _now() |
| 377 | local-declaration | 지역 변수를 선언합니다: var savedAt = (fixedSavedAt ?? _now()).ToLocalTime(); |
| 377 | variable-initializer | 변수의 초기값을 지정합니다: savedAt = (fixedSavedAt ?? _now()).ToLocalTime() |
| 378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetRecipeOffsetDirectory(normalizedRecipeId) |
| 378 | local-declaration | 지역 변수를 선언합니다: var directory = GetRecipeOffsetDirectory(normalizedRecipeId); |
| 378 | variable-initializer | 변수의 초기값을 지정합니다: directory = GetRecipeOffsetDirectory(normalizedRecipeId) |
| 379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateActiveFiles(directory).Select(Path.GetFileName).FirstOrDefault() |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateActiveFiles(directory).Select(Path.GetFileName) |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateActiveFiles(directory) |
| 380 | local-declaration | 지역 변수를 선언합니다: var latestName = EnumerateActiveFiles(directory).Select(Path.GetFileName).FirstOrDefault(); |
| 380 | variable-initializer | 변수의 초기값을 지정합니다: latestName = EnumerateActiveFiles(directory).Select(Path.GetFileName).FirstOrDefault() |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryParseSavedAt(latestName) |
| 381 | conditional-expression | 조건에 따라 결과식을 선택합니다: latestName is null ? null : TryParseSavedAt(latestName) |
| 381 | local-declaration | 지역 변수를 선언합니다: var latestAt = latestName is null ? null : TryParseSavedAt(latestName); |
| 381 | variable-initializer | 변수의 초기값을 지정합니다: latestAt = latestName is null ? null : TryParseSavedAt(latestName) |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StringComparer.OrdinalIgnoreCase.Compare($"{savedAt:yyyyMMdd_HHmmss_fff}_reviewoffset.csv", latestName) |
| 382 | if | 조건에 따라 분기합니다: if (latestAt.HasValue && StringComparer.OrdinalIgnoreCase.Compare($"{savedAt:yyyyMMdd_HHmmss_fff}_reviewoffset.csv", latestName) <= 0) |
| 383 | assignment | 값을 대상에 대입합니다: savedAt = latestAt.Value.AddMilliseconds(1) |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: latestAt.Value.AddMilliseconds(1) |
| 384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StringComparer.OrdinalIgnoreCase.Compare($"{savedAt:yyyyMMdd_HHmmss_fff}_reviewoffset.csv", latestName) |
| 384 | if | 조건에 따라 분기합니다: if (latestName is not null && StringComparer.OrdinalIgnoreCase.Compare($"{savedAt:yyyyMMdd_HHmmss_fff}_reviewoffset.csv", latestName) <= 0) |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("현재 활성 Offset 파일명으로 신규 버전 순서를 확인할 수 없습니다. 파일명을 확인하세요.") |
| 385 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("현재 활성 Offset 파일명으로 신규 버전 순서를 확인할 수 없습니다. 파일명을 확인하세요."); |
| 386 | assignment | 값을 대상에 대입합니다: normalizedRows = normalizedRows.Select(row => row with { MeasurementInitializedAt = row.IsMeasurementOffsetInitialized ? row.MeasurementInitializedAt ?? savedAt : null }).ToArray() |
| 386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalizedRows.Select(row => row with { MeasurementInitializedAt = row.IsMeasurementOffsetInitialized ? row.MeasurementInitializedAt ?? savedAt : null }).ToArray() |
| 386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalizedRows.Select(row => row with { MeasurementInitializedAt = row.IsMeasurementOffsetInitialized ? row.MeasurementInitializedAt ?? savedAt : null }) |
| 388 | assignment | 값을 대상에 대입합니다: MeasurementInitializedAt = row.IsMeasurementOffsetInitialized ? row.MeasurementInitializedAt ?? savedAt : null |
| 388 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.IsMeasurementOffsetInitialized ? row.MeasurementInitializedAt ?? savedAt : null |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, $".{Guid.NewGuid():N}.tmp") |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 390 | local-declaration | 지역 변수를 선언합니다: var temporary = Path.Combine(directory, $".{Guid.NewGuid():N}.tmp"); |
| 390 | variable-initializer | 변수의 초기값을 지정합니다: temporary = Path.Combine(directory, $".{Guid.NewGuid():N}.tmp") |
| 391 | local-declaration | 지역 변수를 선언합니다: string contentSha256; |
| 392 | local-declaration | 지역 변수를 선언합니다: string path; |
| 393 | try | 예외 처리 범위입니다: try |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalizedRows.OrderBy(row => row.CellId) |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Write(temporary, Headers, normalizedRows.OrderBy(row => row.CellId) .ThenBy(row => row.ShotId, StringComparer.OrdinalIgnoreCase).Select(ToCsvRow)) |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalizedRows.OrderBy(row => row.CellId) .ThenBy(row => row.ShotId, StringComparer.OrdinalIgnoreCase).Select(ToCsvRow) |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalizedRows.OrderBy(row => row.CellId) .ThenBy(row => row.ShotId, StringComparer.OrdinalIgnoreCase) |
| 397 | assignment | 값을 대상에 대입합니다: contentSha256 = Digest(immutable) |
| 397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenStableRead(temporary) |
| 397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(immutable) |
| 397 | using | 자원 사용과 정리 범위를 지정합니다: using (var immutable = OpenStableRead(temporary)) |
| 397 | variable-initializer | 변수의 초기값을 지정합니다: immutable = OpenStableRead(temporary) |
| 398 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 401 | assignment | 값을 대상에 대입합니다: path = Path.Combine(directory, $"{savedAt:yyyyMMdd_HHmmss_fff}_reviewoffset.csv") |
| 401 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, $"{savedAt:yyyyMMdd_HHmmss_fff}_reviewoffset.csv") |
| 402 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Move(temporary, path, overwrite: false) |
| 402 | try | 예외 처리 범위입니다: try |
| 403 | assignment | 값을 대상에 대입합니다: savedAt = savedAt.AddMilliseconds(1) |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: savedAt.AddMilliseconds(1) |
| 403 | catch | 지정 예외를 처리합니다: catch (IOException) when (System.IO.File.Exists(path)) |
| 406 | finally | 종료 정리 구간입니다: finally |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(temporary) |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Delete(temporary) |
| 408 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(temporary)) |
| 411 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_OFFSET_FILE_DATA( normalizedRecipeId, Path.GetFullPath(path), Path.GetFileName(path), savedAt, normalizedRows) { ContentSha256 = contentSha256, HasMeasurementStateMetadata = true } |
| 411 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_REVIEW_OFFSET_FILE_DATA( normalizedRecipeId, Path.GetFullPath(path), Path.GetFileName(path), savedAt, normalizedRows) { ContentSha256 = contentSha256, HasMeasurementStateMetadata = true }; |
| 413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(path) |
| 416 | assignment | 값을 대상에 대입합니다: ContentSha256 = contentSha256 |
| 416 | assignment | 값을 대상에 대입합니다: HasMeasurementStateMetadata = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SaveNewCore"]
 N0["L366 if"]
 M -->|포함| N0
 N1["L375 if"]
 M -->|포함| N1
 N2["L382 if"]
 M -->|포함| N2
 N3["L384 if"]
 M -->|포함| N3
 N4["L393 try"]
 M -->|포함| N4
 N5["L397 using"]
 N4 -->|포함| N5
 N6["L398 while"]
 N4 -->|포함| N6
 N7["L402 try"]
 N6 -->|포함| N7
 N8["L403 catch"]
 N7 -->|포함| N8
 N9["L406 finally"]
 N4 -->|포함| N9
 N10["L408 if"]
 N9 -->|포함| N10
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RollbackLatest` · L419–559

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:419–559](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L419-L559)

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
| 424 | _fileLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 424 | _fileLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 427 | AcquireProcessLease(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<System.IO.FileStream> System.Threading.Tasks.Task<System.IO.FileStream>.ConfigureAwait(bool) |
| 427 | AcquireProcessLease | resolved | System.Threading.Tasks.Task<System.IO.FileStream> Drilling.File.ReviewOffset.CReviewOffsetFile.AcquireProcessLease(System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:568 |
| 429 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 430 | NormalizeRecipeId | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeRecipeId(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1034 |
| 431 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 433 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 436 | GetRecipeOffsetDirectory | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetRecipeOffsetDirectory(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:952 |
| 437 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 438 | EnumerateActiveFiles(directory).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 438 | EnumerateActiveFiles | resolved | System.Collections.Generic.IEnumerable<string> Drilling.File.ReviewOffset.CReviewOffsetFile.EnumerateActiveFiles(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:561 |
| 442 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 445 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 446 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 448 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 449 | latestPath.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 451 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 454 | Load | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.Load(string, string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:908 |
| 456 | Load | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.Load(string, string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:908 |
| 457 | ST_REVIEW_OFFSET_FILE_DATA.Empty | candidate | OverloadResolutionFailure |
| 459 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 460 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 461 | CreateArchivePath | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.CreateArchivePath(string, string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:884 |
| 462 | GetApplyHistoryPath | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetApplyHistoryPath(string, System.DateTimeOffset) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:826 |
| 463 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 464 | LoadApplyHistory | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> Drilling.File.ReviewOffset.CReviewOffsetFile.LoadApplyHistory(string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:671 |
| 465 | originalHistory .Where(row => !row.OffsetFile.Equals(removed.FileName, StringComparison.OrdinalIgnoreCase)) .ToArray | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.ToArray<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>() |
| 465 | originalHistory .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.Where<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, bool>) |
| 466 | row.OffsetFile.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 473 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 473 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 474 | WriteApplyHistory | resolved | void Drilling.File.ReviewOffset.CReviewOffsetFile.WriteApplyHistory(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:763 |
| 474 | originalHistory.Where(row => row.OffsetFile.Equals(removed.FileName, StringComparison.OrdinalIgnoreCase)).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.ToArray<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>() |
| 474 | originalHistory.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.Where<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, bool>) |
| 474 | row.OffsetFile.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 479 | System.IO.File.Move | resolved | void System.IO.File.Move(string, string, bool) |
| 483 | WriteApplyHistory | resolved | void Drilling.File.ReviewOffset.CReviewOffsetFile.WriteApplyHistory(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:763 |
| 486 | _recipeApplyHistoryCache.Remove | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE>.Remove(string) |
| 488 | EnumerateActiveFiles(directory).FirstOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string>.FirstOrDefault<string>() |
| 488 | EnumerateActiveFiles | resolved | System.Collections.Generic.IEnumerable<string> Drilling.File.ReviewOffset.CReviewOffsetFile.EnumerateActiveFiles(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:561 |
| 490 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 491 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 491 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 495 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 500 | new List<Exception> | resolved | System.Collections.Generic.List<System.Exception>.List() |
| 505 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 505 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 507 | System.IO.File.Move | resolved | void System.IO.File.Move(string, string, bool) |
| 512 | recoveryErrors.Add | resolved | void System.Collections.Generic.List<System.Exception>.Add(System.Exception) |
| 522 | WriteApplyHistory | resolved | void Drilling.File.ReviewOffset.CReviewOffsetFile.WriteApplyHistory(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:763 |
| 524 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 526 | System.IO.File.Delete | resolved | void System.IO.File.Delete(string) |
| 527 | _applyHistoryCache.Remove | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_APPLY_HISTORY_CACHE>.Remove(string) |
| 527 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 532 | recoveryErrors.Add | resolved | void System.Collections.Generic.List<System.Exception>.Add(System.Exception) |
| 538 | _recipeApplyHistoryCache.Remove | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE>.Remove(string) |
| 539 | new AggregateException | resolved | System.AggregateException.AggregateException(string?, System.Collections.Generic.IEnumerable<System.Exception>) |
| 541 | new[] { rollbackError }.Concat | resolved | System.Collections.Generic.IEnumerable<System.Exception> System.Collections.Generic.IEnumerable<System.Exception>.Concat<System.Exception>(System.Collections.Generic.IEnumerable<System.Exception>) |
| 544 | _recipeApplyHistoryCache.Remove | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE>.Remove(string) |
| 548 | new ST_REVIEW_OFFSET_ROLLBACK_RESULT | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 552 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 557 | _fileLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 424 | await | 비동기 완료를 기다립니다: await _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken) |
| 425 | try | 예외 처리 범위입니다: try |
| 427 | await | 비동기 완료를 기다립니다: await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken) |
| 427 | using-declaration | 정리할 자원을 선언합니다: using var processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false); |
| 427 | variable-initializer | 변수의 초기값을 지정합니다: processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeRecipeId(recipeId) |
| 430 | local-declaration | 지역 변수를 선언합니다: var normalizedRecipeId = NormalizeRecipeId(recipeId); |
| 430 | variable-initializer | 변수의 초기값을 지정합니다: normalizedRecipeId = NormalizeRecipeId(recipeId) |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(normalizedRecipeId) |
| 431 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(normalizedRecipeId)) |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Review Offset rollback failed. Recipe ID is empty.") |
| 433 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Review Offset rollback failed. Recipe ID is empty."); |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetRecipeOffsetDirectory(normalizedRecipeId) |
| 436 | local-declaration | 지역 변수를 선언합니다: var directory = GetRecipeOffsetDirectory(normalizedRecipeId); |
| 436 | variable-initializer | 변수의 초기값을 지정합니다: directory = GetRecipeOffsetDirectory(normalizedRecipeId) |
| 437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(directory) |
| 437 | conditional-expression | 조건에 따라 결과식을 선택합니다: Directory.Exists(directory) ? EnumerateActiveFiles(directory).ToArray() : [] |
| 437 | local-declaration | 지역 변수를 선언합니다: var activeFiles = Directory.Exists(directory) ? EnumerateActiveFiles(directory).ToArray() : []; |
| 437 | variable-initializer | 변수의 초기값을 지정합니다: activeFiles = Directory.Exists(directory) ? EnumerateActiveFiles(directory).ToArray() : [] |
| 438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateActiveFiles(directory).ToArray() |
| 438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateActiveFiles(directory) |
| 440 | if | 조건에 따라 분기합니다: if (activeFiles.Length == 0) |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{normalizedRecipeId} 레시피에 되돌릴 Review Offset 파일이 없습니다.") |
| 442 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{normalizedRecipeId} 레시피에 되돌릴 Review Offset 파일이 없습니다."); |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(activeFiles[0]) |
| 445 | local-declaration | 지역 변수를 선언합니다: var latestPath = Path.GetFullPath(activeFiles[0]); |
| 445 | variable-initializer | 변수의 초기값을 지정합니다: latestPath = Path.GetFullPath(activeFiles[0]) |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(expectedLatestFilePath) |
| 446 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(expectedLatestFilePath) ? "" : Path.GetFullPath(expectedLatestFilePath) |
| 446 | local-declaration | 지역 변수를 선언합니다: var expectedPath = string.IsNullOrWhiteSpace(expectedLatestFilePath) ? "" : Path.GetFullPath(expectedLatestFilePath); |
| 446 | variable-initializer | 변수의 초기값을 지정합니다: expectedPath = string.IsNullOrWhiteSpace(expectedLatestFilePath) ? "" : Path.GetFullPath(expectedLatestFilePath) |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(expectedLatestFilePath) |
| 449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: latestPath.Equals(expectedPath, StringComparison.OrdinalIgnoreCase) |
| 449 | if | 조건에 따라 분기합니다: if (!latestPath.Equals(expectedPath, StringComparison.OrdinalIgnoreCase)) |
| 451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("확인 중 최신 Review Offset 파일이 변경되었습니다. 현재 값을 다시 확인한 뒤 롤백해 주세요.") |
| 451 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("확인 중 최신 Review Offset 파일이 변경되었습니다. 현재 값을 다시 확인한 뒤 롤백해 주세요."); |
| 454 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Load(normalizedRecipeId, latestPath, cancellationToken) |
| 454 | local-declaration | 지역 변수를 선언합니다: var removed = Load(normalizedRecipeId, latestPath, cancellationToken); |
| 454 | variable-initializer | 변수의 초기값을 지정합니다: removed = Load(normalizedRecipeId, latestPath, cancellationToken) |
| 455 | conditional-expression | 조건에 따라 결과식을 선택합니다: activeFiles.Length > 1 ? Load(normalizedRecipeId, activeFiles[1], cancellationToken) : ST_REVIEW_OFFSET_FILE_DATA.Empty(normalizedRecipeId) |
| 455 | local-declaration | 지역 변수를 선언합니다: var current = activeFiles.Length > 1 ? Load(normalizedRecipeId, activeFiles[1], cancellationToken) : ST_REVIEW_OFFSET_FILE_DATA.Empty(normalizedRecipeId); |
| 455 | variable-initializer | 변수의 초기값을 지정합니다: current = activeFiles.Length > 1 ? Load(normalizedRecipeId, activeFiles[1], cancellationToken) : ST_REVIEW_OFFSET_FILE_DATA.Empty(normalizedRecipeId) |
| 456 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Load(normalizedRecipeId, activeFiles[1], cancellationToken) |
| 457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_REVIEW_OFFSET_FILE_DATA.Empty(normalizedRecipeId) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, "Rollback") |
| 459 | local-declaration | 지역 변수를 선언합니다: var rollbackDirectory = Path.Combine(directory, "Rollback"); |
| 459 | variable-initializer | 변수의 초기값을 지정합니다: rollbackDirectory = Path.Combine(directory, "Rollback") |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(rollbackDirectory) |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateArchivePath(rollbackDirectory, removed.FileName) |
| 461 | local-declaration | 지역 변수를 선언합니다: var archivedPath = CreateArchivePath(rollbackDirectory, removed.FileName); |
| 461 | variable-initializer | 변수의 초기값을 지정합니다: archivedPath = CreateArchivePath(rollbackDirectory, removed.FileName) |
| 462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetApplyHistoryPath(normalizedRecipeId, removed.SavedAt) |
| 462 | local-declaration | 지역 변수를 선언합니다: var historyPath = GetApplyHistoryPath(normalizedRecipeId, removed.SavedAt); |
| 462 | variable-initializer | 변수의 초기값을 지정합니다: historyPath = GetApplyHistoryPath(normalizedRecipeId, removed.SavedAt) |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(historyPath) |
| 463 | local-declaration | 지역 변수를 선언합니다: var historyExisted = System.IO.File.Exists(historyPath); |
| 463 | variable-initializer | 변수의 초기값을 지정합니다: historyExisted = System.IO.File.Exists(historyPath) |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadApplyHistory(historyPath, cancellationToken) |
| 464 | local-declaration | 지역 변수를 선언합니다: var originalHistory = LoadApplyHistory(historyPath, cancellationToken); |
| 464 | variable-initializer | 변수의 초기값을 지정합니다: originalHistory = LoadApplyHistory(historyPath, cancellationToken) |
| 465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: originalHistory .Where(row => !row.OffsetFile.Equals(removed.FileName, StringComparison.OrdinalIgnoreCase)) |
| 465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: originalHistory .Where(row => !row.OffsetFile.Equals(removed.FileName, StringComparison.OrdinalIgnoreCase)) .ToArray() |
| 465 | local-declaration | 지역 변수를 선언합니다: var retainedHistory = originalHistory .Where(row => !row.OffsetFile.Equals(removed.FileName, StringComparison.OrdinalIgnoreCase)) .ToArray(); |
| 465 | variable-initializer | 변수의 초기값을 지정합니다: retainedHistory = originalHistory .Where(row => !row.OffsetFile.Equals(removed.FileName, StringComparison.OrdinalIgnoreCase)) .ToArray() |
| 466 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.OffsetFile.Equals(removed.FileName, StringComparison.OrdinalIgnoreCase) |
| 468 | local-declaration | 지역 변수를 선언합니다: var historyChanged = retainedHistory.Length != originalHistory.Count; |
| 468 | variable-initializer | 변수의 초기값을 지정합니다: historyChanged = retainedHistory.Length != originalHistory.Count |
| 469 | if | 조건에 따라 분기합니다: if (historyChanged) |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, "_committed", $"{Guid.NewGuid():N}.csv") |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 473 | local-declaration | 지역 변수를 선언합니다: var auditPath = Path.Combine(directory, "_committed", $"{Guid.NewGuid():N}.csv"); |
| 473 | variable-initializer | 변수의 초기값을 지정합니다: auditPath = Path.Combine(directory, "_committed", $"{Guid.NewGuid():N}.csv") |
| 474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WriteApplyHistory(auditPath, originalHistory.Where(row => row.OffsetFile.Equals(removed.FileName, StringComparison.OrdinalIgnoreCase)).ToArray(), cancellationToken) |
| 474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: originalHistory.Where(row => row.OffsetFile.Equals(removed.FileName, StringComparison.OrdinalIgnoreCase)).ToArray() |
| 474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: originalHistory.Where(row => row.OffsetFile.Equals(removed.FileName, StringComparison.OrdinalIgnoreCase)) |
| 474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.OffsetFile.Equals(removed.FileName, StringComparison.OrdinalIgnoreCase) |
| 476 | local-declaration | 지역 변수를 선언합니다: var offsetMoved = false; |
| 476 | variable-initializer | 변수의 초기값을 지정합니다: offsetMoved = false |
| 477 | try | 예외 처리 범위입니다: try |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Move(latestPath, archivedPath, overwrite: false) |
| 480 | assignment | 값을 대상에 대입합니다: offsetMoved = true |
| 481 | if | 조건에 따라 분기합니다: if (historyChanged) |
| 483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WriteApplyHistory(historyPath, retainedHistory, cancellationToken) |
| 486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _recipeApplyHistoryCache.Remove(normalizedRecipeId) |
| 488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateActiveFiles(directory).FirstOrDefault() |
| 488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateActiveFiles(directory) |
| 488 | local-declaration | 지역 변수를 선언합니다: var latestAfterRollback = EnumerateActiveFiles(directory).FirstOrDefault(); |
| 488 | variable-initializer | 변수의 초기값을 지정합니다: latestAfterRollback = EnumerateActiveFiles(directory).FirstOrDefault() |
| 489 | local-declaration | 지역 변수를 선언합니다: var expectedCurrentPath = current.FilePath; |
| 489 | variable-initializer | 변수의 초기값을 지정합니다: expectedCurrentPath = current.FilePath |
| 490 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals( string.IsNullOrWhiteSpace(latestAfterRollback) ? "" : Path.GetFullPath(latestAfterRollback), expectedCurrentPath, StringComparison.OrdinalIgnoreCase) |
| 490 | if | 조건에 따라 분기합니다: if (!string.Equals( string.IsNullOrWhiteSpace(latestAfterRollback) ? "" : Path.GetFullPath(latestAfterRollback), expectedCurrentPath, StringComparison.OrdinalIgnoreCase)) |
| 491 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(latestAfterRollback) |
| 491 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(latestAfterRollback) |
| 491 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(latestAfterRollback) ? "" : Path.GetFullPath(latestAfterRollback) |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("Review Offset 롤백 후 활성 파일 검증에 실패했습니다.") |
| 495 | throw | 예외를 발생/전달합니다: throw new IOException("Review Offset 롤백 후 활성 파일 검증에 실패했습니다."); |
| 498 | catch | 지정 예외를 처리합니다: catch (Exception rollbackError) |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<Exception>() |
| 500 | local-declaration | 지역 변수를 선언합니다: var recoveryErrors = new List<Exception>(); |
| 500 | variable-initializer | 변수의 초기값을 지정합니다: recoveryErrors = new List<Exception>() |
| 501 | if | 조건에 따라 분기합니다: if (offsetMoved) |
| 503 | try | 예외 처리 범위입니다: try |
| 505 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(archivedPath) |
| 505 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(latestPath) |
| 505 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(archivedPath) && !System.IO.File.Exists(latestPath)) |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Move(archivedPath, latestPath, overwrite: false) |
| 510 | catch | 지정 예외를 처리합니다: catch (Exception recoveryError) |
| 512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recoveryErrors.Add(recoveryError) |
| 516 | if | 조건에 따라 분기합니다: if (historyChanged) |
| 518 | try | 예외 처리 범위입니다: try |
| 520 | if | 조건에 따라 분기합니다: if (historyExisted) |
| 522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WriteApplyHistory(historyPath, originalHistory, CancellationToken.None) |
| 524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(historyPath) |
| 524 | else | 앞 조건이 거짓인 경로입니다: else |
| 524 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(historyPath)) |
| 526 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Delete(historyPath) |
| 527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _applyHistoryCache.Remove(Path.GetFullPath(historyPath)) |
| 527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(historyPath) |
| 530 | catch | 지정 예외를 처리합니다: catch (Exception recoveryError) |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recoveryErrors.Add(recoveryError) |
| 536 | if | 조건에 따라 분기합니다: if (recoveryErrors.Count > 0) |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _recipeApplyHistoryCache.Remove(normalizedRecipeId) |
| 539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new AggregateException( "Review Offset 롤백 실패 후 파일 상태 복구에도 실패했습니다.", new[] { rollbackError }.Concat(recoveryErrors)) |
| 539 | throw | 예외를 발생/전달합니다: throw new AggregateException( "Review Offset 롤백 실패 후 파일 상태 복구에도 실패했습니다.", new[] { rollbackError }.Concat(recoveryErrors)); |
| 541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { rollbackError }.Concat(recoveryErrors) |
| 544 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _recipeApplyHistoryCache.Remove(normalizedRecipeId) |
| 545 | throw | 예외를 발생/전달합니다: throw; |
| 548 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_OFFSET_ROLLBACK_RESULT( normalizedRecipeId, removed.FileName, removed.SavedAt, Path.GetFullPath(archivedPath), current) |
| 548 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_REVIEW_OFFSET_ROLLBACK_RESULT( normalizedRecipeId, removed.FileName, removed.SavedAt, Path.GetFullPath(archivedPath), current); |
| 552 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(archivedPath) |
| 555 | finally | 종료 정리 구간입니다: finally |
| 557 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RollbackLatest"]
 N0["L425 try"]
 M -->|포함| N0
 N1["L431 if"]
 N0 -->|포함| N1
 N2["L440 if"]
 N0 -->|포함| N2
 N3["L449 if"]
 N0 -->|포함| N3
 N4["L469 if"]
 N0 -->|포함| N4
 N5["L477 try"]
 N0 -->|포함| N5
 N6["L481 if"]
 N5 -->|포함| N6
 N7["L490 if"]
 N5 -->|포함| N7
 N8["L498 catch"]
 N5 -->|포함| N8
 N9["L501 if"]
 N8 -->|포함| N9
 N10["L503 try"]
 N9 -->|포함| N10
 N11["L505 if"]
 N10 -->|포함| N11
 N12["L510 catch"]
 N10 -->|포함| N12
 N13["L516 if"]
 N8 -->|포함| N13
 N14["L518 try"]
 N13 -->|포함| N14
 N15["L520 if"]
 N14 -->|포함| N15
 N16["L524 else"]
 N15 -->|포함| N16
 N17["L524 if"]
 N15 -->|포함| N17
 N18["L530 catch"]
 N14 -->|포함| N18
 N19["L536 if"]
 N8 -->|포함| N19
 N20["L555 finally"]
 N0 -->|포함| N20
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnumerateActiveFiles` · L561–566

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:561–566](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L561-L566)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L111-L111) | EnumerateActiveFiles | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:380–380](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L380-L380) | EnumerateActiveFiles | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:438–438](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L438-L438) | EnumerateActiveFiles | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:488–488](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L488-L488) | EnumerateActiveFiles | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 563 | Directory .EnumerateFiles(directory, "*_reviewoffset.csv", SearchOption.TopDirectoryOnly) .OrderByDescending | resolved | System.Linq.IOrderedEnumerable<string> System.Collections.Generic.IEnumerable<string>.OrderByDescending<string, string?>(System.Func<string, string?>, System.Collections.Generic.IComparer<string?>?) |
| 563 | Directory .EnumerateFiles | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateFiles(string, string, System.IO.SearchOption) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory .EnumerateFiles(directory, "*_reviewoffset.csv", SearchOption.TopDirectoryOnly) |
| 563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory .EnumerateFiles(directory, "*_reviewoffset.csv", SearchOption.TopDirectoryOnly) .OrderByDescending(Path.GetFileName, StringComparer.OrdinalIgnoreCase) |
| 563 | return | 호출자에게 값 또는 제어를 반환합니다: return Directory .EnumerateFiles(directory, "*_reviewoffset.csv", SearchOption.TopDirectoryOnly) .OrderByDescending(Path.GetFileName, StringComparer.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AcquireProcessLease` · L568–584

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:568–584](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L568-L584)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L84-L84) | AcquireProcessLease | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:137–137](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L137-L137) | AcquireProcessLease | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:155–155](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L155-L155) | AcquireProcessLease | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:191–191](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L191-L191) | AcquireProcessLease | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:264–264](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L264-L264) | AcquireProcessLease | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:288–288](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L288-L288) | AcquireProcessLease | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:427–427](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L427-L427) | AcquireProcessLease | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 570 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 571 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 572 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 575 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 578 | new FileStream | resolved | System.IO.FileStream.FileStream(string, System.IO.FileMode, System.IO.FileAccess, System.IO.FileShare, int, System.IO.FileOptions) |
| 582 | Task.Delay(25, token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 582 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 570 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(_applicationRoot) |
| 572 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_applicationRoot, ".reviewoffset.lock.tmp") |
| 572 | local-declaration | 지역 변수를 선언합니다: var path = Path.Combine(_applicationRoot, ".reviewoffset.lock.tmp"); |
| 572 | variable-initializer | 변수의 초기값을 지정합니다: path = Path.Combine(_applicationRoot, ".reviewoffset.lock.tmp") |
| 573 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 575 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 576 | try | 예외 처리 범위입니다: try |
| 578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileStream(path, FileMode.OpenOrCreate, FileAccess.ReadWrite, FileShare.None, 1, FileOptions.DeleteOnClose &#124; FileOptions.Asynchronous) |
| 578 | return | 호출자에게 값 또는 제어를 반환합니다: return new FileStream(path, FileMode.OpenOrCreate, FileAccess.ReadWrite, FileShare.None, 1, FileOptions.DeleteOnClose &#124; FileOptions.Asynchronous); |
| 581 | catch | 지정 예외를 처리합니다: catch (IOException error) when ((error.HResult & 0xffff) is 32 or 33 or 11) |
| 582 | await | 비동기 완료를 기다립니다: await Task.Delay(25, token).ConfigureAwait(false) |
| 582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(25, token).ConfigureAwait(false) |
| 582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(25, token) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AcquireProcessLease"]
 N0["L573 while"]
 M -->|포함| N0
 N1["L576 try"]
 N0 -->|포함| N1
 N2["L581 catch"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HistoryFingerprint` · L586–600

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:586–600](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L586-L600)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:612–612](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L612-L612) | HistoryFingerprint | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:640–640](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L640-L640) | HistoryFingerprint | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:661–661](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L661-L661) | HistoryFingerprint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 588 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 588 | GetRecipeOffsetDirectory | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetRecipeOffsetDirectory(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:952 |
| 589 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 590 | Directory.EnumerateFiles(directory, ApplyHistoryFileName, SearchOption.AllDirectories) .OrderBy(path => path, StringComparer.OrdinalIgnoreCase).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 590 | Directory.EnumerateFiles(directory, ApplyHistoryFileName, SearchOption.AllDirectories) .OrderBy | resolved | System.Linq.IOrderedEnumerable<string> System.Collections.Generic.IEnumerable<string>.OrderBy<string, string>(System.Func<string, string>, System.Collections.Generic.IComparer<string>?) |
| 590 | Directory.EnumerateFiles | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateFiles(string, string, System.IO.SearchOption) |
| 592 | new List<string> | resolved | System.Collections.Generic.List<string>.List(int) |
| 595 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 596 | new FileInfo | resolved | System.IO.FileInfo.FileInfo(string) |
| 597 | stamps.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 597 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 597 | FileDigest | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.FileDigest(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:604 |
| 599 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 588 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(GetRecipeOffsetDirectory(recipeId), ApplyHistoryDirectoryName) |
| 588 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetRecipeOffsetDirectory(recipeId) |
| 588 | local-declaration | 지역 변수를 선언합니다: var directory = Path.Combine(GetRecipeOffsetDirectory(recipeId), ApplyHistoryDirectoryName); |
| 588 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.Combine(GetRecipeOffsetDirectory(recipeId), ApplyHistoryDirectoryName) |
| 589 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(directory) |
| 589 | if | 조건에 따라 분기합니다: if (!Directory.Exists(directory)) |
| 589 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |
| 590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(directory, ApplyHistoryFileName, SearchOption.AllDirectories) |
| 590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(directory, ApplyHistoryFileName, SearchOption.AllDirectories) .OrderBy(path => path, StringComparer.OrdinalIgnoreCase).ToArray() |
| 590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(directory, ApplyHistoryFileName, SearchOption.AllDirectories) .OrderBy(path => path, StringComparer.OrdinalIgnoreCase) |
| 590 | local-declaration | 지역 변수를 선언합니다: var files = Directory.EnumerateFiles(directory, ApplyHistoryFileName, SearchOption.AllDirectories) .OrderBy(path => path, StringComparer.OrdinalIgnoreCase).ToArray(); |
| 590 | variable-initializer | 변수의 초기값을 지정합니다: files = Directory.EnumerateFiles(directory, ApplyHistoryFileName, SearchOption.AllDirectories) .OrderBy(path => path, StringComparer.OrdinalIgnoreCase).ToArray() |
| 592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>(files.Length) |
| 592 | local-declaration | 지역 변수를 선언합니다: var stamps = new List<string>(files.Length); |
| 592 | variable-initializer | 변수의 초기값을 지정합니다: stamps = new List<string>(files.Length) |
| 593 | foreach | 컬렉션 요소를 순회합니다: foreach (var path in files) |
| 595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileInfo(path) |
| 596 | local-declaration | 지역 변수를 선언합니다: var info = new FileInfo(path); |
| 596 | variable-initializer | 변수의 초기값을 지정합니다: info = new FileInfo(path) |
| 597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stamps.Add(Path.GetFullPath(path) + "&#124;" + info.Length + "&#124;" + info.LastWriteTimeUtc.Ticks + "&#124;" + FileDigest(path)) |
| 597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FileDigest(path) |
| 599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n", stamps) |
| 599 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join("\n", stamps); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["HistoryFingerprint"]
 N0["L589 if"]
 M -->|포함| N0
 N1["L593 foreach"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OpenStableRead` · L602–602

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:602–602](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L602-L602)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:293–293](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L293-L293) | OpenStableRead | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:345–345](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L345-L345) | OpenStableRead | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:397–397](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L397-L397) | OpenStableRead | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:604–604](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L604-L604) | OpenStableRead | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:682–682](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L682-L682) | OpenStableRead | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:914–914](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L914-L914) | OpenStableRead | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 602 | new | resolved | System.IO.FileStream.FileStream(string, System.IO.FileMode, System.IO.FileAccess, System.IO.FileShare) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 602 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(path, FileMode.Open, FileAccess.Read, FileShare.Read) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Digest` · L603–603

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:603–603](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L603-L603)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:294–294](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L294-L294) | Digest | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:348–348](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L348-L348) | Digest | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:397–397](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L397-L397) | Digest | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:604–604](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L604-L604) | Digest | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:683–683](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L683-L683) | Digest | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:915–915](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L915-L915) | Digest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 603 | Convert.ToHexString(SHA256.HashData(stream)).ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 603 | Convert.ToHexString | resolved | string System.Convert.ToHexString(byte[]) |
| 603 | SHA256.HashData | resolved | byte[] System.Security.Cryptography.SHA256.HashData(System.IO.Stream) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 603 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(stream)).ToLowerInvariant() |
| 603 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(stream)) |
| 603 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(stream) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FileDigest` · L604–604

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:604–604](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L604-L604)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:597–597](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L597-L597) | FileDigest | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:804–804](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L804-L804) | FileDigest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 604 | OpenStableRead | resolved | System.IO.FileStream Drilling.File.ReviewOffset.CReviewOffsetFile.OpenStableRead(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:602 |
| 604 | Digest | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.Digest(System.IO.Stream) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:603 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 604 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenStableRead(path) |
| 604 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(immutable) |
| 604 | return | 호출자에게 값 또는 제어를 반환합니다: return Digest(immutable); |
| 604 | using-declaration | 정리할 자원을 선언합니다: using var immutable = OpenStableRead(path); |
| 604 | variable-initializer | 변수의 초기값을 지정합니다: immutable = OpenStableRead(path) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WrittenValue` · L605–605

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:605–605](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L605-L605)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:374–374](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L374-L374) | WrittenValue | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:374–374](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L374-L374) | WrittenValue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 605 | double.Parse | resolved | double double.Parse(string, System.IFormatProvider?) |
| 605 | FormatDouble | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.FormatDouble(double) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1039 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.Parse(FormatDouble(value), CultureInfo.InvariantCulture) |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatDouble(value) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindSourceApplicationAcrossHistory` · L607–647

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:607–647](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L607-L647)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:159–162](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L159-L162) | FindSourceApplicationAcrossHistory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:198–201](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L198-L201) | FindSourceApplicationAcrossHistory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:267–267](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L267-L267) | FindSourceApplicationAcrossHistory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:302–302](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L302-L302) | FindSourceApplicationAcrossHistory | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 612 | HistoryFingerprint | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.HistoryFingerprint(string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:586 |
| 613 | _recipeApplyHistoryCache.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE>.TryGetValue(string, out Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE) |
| 616 | new Dictionary<string, ST_REVIEW_OFFSET_SOURCE_APPLICATION> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 618 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 619 | GetRecipeOffsetDirectory | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetRecipeOffsetDirectory(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:952 |
| 621 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 623 | Directory.EnumerateFiles | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateFiles(string, string, System.IO.SearchOption) |
| 628 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 629 | LoadApplyHistory | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> Drilling.File.ReviewOffset.CReviewOffsetFile.LoadApplyHistory(string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:671 |
| 631 | latestBySource.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.TryGetValue(string, out Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION) |
| 640 | HistoryFingerprint | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.HistoryFingerprint(string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:586 |
| 641 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 642 | new ST_RECIPE_APPLY_HISTORY_CACHE | resolved | Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE.ST_RECIPE_APPLY_HISTORY_CACHE(string, System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:63 |
| 646 | cache.LatestBySource.GetValueOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.GetValueOrDefault<string, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HistoryFingerprint(recipeId, cancellationToken) |
| 612 | local-declaration | 지역 변수를 선언합니다: var fingerprint = HistoryFingerprint(recipeId, cancellationToken); |
| 612 | variable-initializer | 변수의 초기값을 지정합니다: fingerprint = HistoryFingerprint(recipeId, cancellationToken) |
| 613 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _recipeApplyHistoryCache.TryGetValue(recipeId, out var cache) |
| 613 | if | 조건에 따라 분기합니다: if (!_recipeApplyHistoryCache.TryGetValue(recipeId, out var cache) &#124;&#124; cache.Fingerprint != fingerprint) |
| 616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_REVIEW_OFFSET_SOURCE_APPLICATION>( StringComparer.OrdinalIgnoreCase) |
| 616 | local-declaration | 지역 변수를 선언합니다: var latestBySource = new Dictionary<string, ST_REVIEW_OFFSET_SOURCE_APPLICATION>( StringComparer.OrdinalIgnoreCase); |
| 616 | variable-initializer | 변수의 초기값을 지정합니다: latestBySource = new Dictionary<string, ST_REVIEW_OFFSET_SOURCE_APPLICATION>( StringComparer.OrdinalIgnoreCase) |
| 618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine( GetRecipeOffsetDirectory(recipeId), ApplyHistoryDirectoryName) |
| 618 | local-declaration | 지역 변수를 선언합니다: var applyDirectory = Path.Combine( GetRecipeOffsetDirectory(recipeId), ApplyHistoryDirectoryName); |
| 618 | variable-initializer | 변수의 초기값을 지정합니다: applyDirectory = Path.Combine( GetRecipeOffsetDirectory(recipeId), ApplyHistoryDirectoryName) |
| 619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetRecipeOffsetDirectory(recipeId) |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(applyDirectory) |
| 621 | if | 조건에 따라 분기합니다: if (Directory.Exists(applyDirectory)) |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles( applyDirectory, ApplyHistoryFileName, SearchOption.AllDirectories) |
| 623 | foreach | 컬렉션 요소를 순회합니다: foreach (var historyPath in Directory.EnumerateFiles( applyDirectory, ApplyHistoryFileName, SearchOption.AllDirectories)) |
| 628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadApplyHistory(historyPath, cancellationToken) |
| 629 | foreach | 컬렉션 요소를 순회합니다: foreach (var application in LoadApplyHistory(historyPath, cancellationToken)) |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: latestBySource.TryGetValue(application.SourceResultFile, out var current) |
| 631 | if | 조건에 따라 분기합니다: if (!latestBySource.TryGetValue(application.SourceResultFile, out var current) &#124;&#124; application.AppliedAt > current.AppliedAt) |
| 634 | assignment | 값을 대상에 대입합니다: latestBySource[application.SourceResultFile] = application |
| 640 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HistoryFingerprint(recipeId, cancellationToken) |
| 640 | if | 조건에 따라 분기합니다: if (HistoryFingerprint(recipeId, cancellationToken) != fingerprint) |
| 641 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("Review Offset 적용 이력이 읽는 중 변경되었습니다. 다시 조회하세요.") |
| 641 | throw | 예외를 발생/전달합니다: throw new IOException("Review Offset 적용 이력이 읽는 중 변경되었습니다. 다시 조회하세요."); |
| 642 | assignment | 값을 대상에 대입합니다: cache = new ST_RECIPE_APPLY_HISTORY_CACHE(fingerprint, latestBySource) |
| 642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_RECIPE_APPLY_HISTORY_CACHE(fingerprint, latestBySource) |
| 643 | assignment | 값을 대상에 대입합니다: _recipeApplyHistoryCache[recipeId] = cache |
| 646 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cache.LatestBySource.GetValueOrDefault(sourceIdentity) |
| 646 | return | 호출자에게 값 또는 제어를 반환합니다: return cache.LatestBySource.GetValueOrDefault(sourceIdentity); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FindSourceApplicationAcrossHistory"]
 N0["L613 if"]
 M -->|포함| N0
 N1["L621 if"]
 N0 -->|포함| N1
 N2["L623 foreach"]
 N1 -->|포함| N2
 N3["L629 foreach"]
 N2 -->|포함| N3
 N4["L631 if"]
 N3 -->|포함| N4
 N5["L640 if"]
 N0 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateRecipeApplyHistoryCache` · L649–669

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:649–669](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L649-L669)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:226–226](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L226-L226) | UpdateRecipeApplyHistoryCache | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:312–312](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L312-L312) | UpdateRecipeApplyHistoryCache | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 655 | _recipeApplyHistoryCache.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE>.TryGetValue(string, out Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE) |
| 661 | HistoryFingerprint | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.HistoryFingerprint(string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:586 |
| 667 | _recipeApplyHistoryCache.Remove | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE>.Remove(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 653 | try | 예외 처리 범위입니다: try |
| 655 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _recipeApplyHistoryCache.TryGetValue(recipeId, out var cache) |
| 655 | if | 조건에 따라 분기합니다: if (!_recipeApplyHistoryCache.TryGetValue(recipeId, out var cache)) |
| 657 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 660 | assignment | 값을 대상에 대입합니다: cache.LatestBySource[application.SourceResultFile] = application |
| 661 | assignment | 값을 대상에 대입합니다: _recipeApplyHistoryCache[recipeId] = cache with { Fingerprint = HistoryFingerprint(recipeId, CancellationToken.None) } |
| 661 | assignment | 값을 대상에 대입합니다: Fingerprint = HistoryFingerprint(recipeId, CancellationToken.None) |
| 661 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HistoryFingerprint(recipeId, CancellationToken.None) |
| 663 | catch | 지정 예외를 처리합니다: catch  |
| 667 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _recipeApplyHistoryCache.Remove(recipeId) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateRecipeApplyHistoryCache"]
 N0["L653 try"]
 M -->|포함| N0
 N1["L655 if"]
 N0 -->|포함| N1
 N2["L663 catch"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadApplyHistory` · L671–748

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:671–748](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L671-L748)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:215–215](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L215-L215) | LoadApplyHistory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:272–272](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L272-L272) | LoadApplyHistory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:309–309](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L309-L309) | LoadApplyHistory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:464–464](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L464-L464) | LoadApplyHistory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:629–629](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L629-L629) | LoadApplyHistory | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 675 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 676 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 678 | _applyHistoryCache.Remove | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_APPLY_HISTORY_CACHE>.Remove(string) |
| 682 | OpenStableRead | resolved | System.IO.FileStream Drilling.File.ReviewOffset.CReviewOffsetFile.OpenStableRead(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:602 |
| 683 | Digest | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.Digest(System.IO.Stream) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:603 |
| 684 | new FileInfo | resolved | System.IO.FileInfo.FileInfo(string) |
| 686 | _applyHistoryCache.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_APPLY_HISTORY_CACHE>.TryGetValue(string, out Drilling.File.ReviewOffset.CReviewOffsetFile.ST_APPLY_HISTORY_CACHE) |
| 694 | CCsvParser.ValidateRequiredHeaders | resolved | void Drilling.File.Parser.CCsvParser.ValidateRequiredHeaders(string, string, System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<string>>) · Drilling.File/Parser/CCsvParser.cs:280 |
| 698 | new List<int> | resolved | System.Collections.Generic.List<int>.List() |
| 699 | CCsvParser.Read | resolved | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>> Drilling.File.Parser.CCsvParser.Read(string, System.Collections.Generic.IList<int>?) · Drilling.File/Parser/CCsvParser.cs:15 |
| 700 | new List<ST_REVIEW_OFFSET_SOURCE_APPLICATION> | resolved | System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.List(int) |
| 703 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 706 | NormalizeStoredSourceIdentity | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeStoredSourceIdentity(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:865 |
| 706 | CCsvParser.RequireText | resolved | string Drilling.File.Parser.CCsvParser.RequireText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, int, params string[]) · Drilling.File/Parser/CCsvParser.cs:187 |
| 711 | CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "OFFSET_FILE").Trim | resolved | string string.Trim() |
| 711 | CCsvParser.RequireText | resolved | string Drilling.File.Parser.CCsvParser.RequireText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, int, params string[]) · Drilling.File/Parser/CCsvParser.cs:187 |
| 716 | offsetFile.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 716 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 717 | offsetFile.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |
| 719 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 723 | CCsvParser.RequireText | resolved | string Drilling.File.Parser.CCsvParser.RequireText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, int, params string[]) · Drilling.File/Parser/CCsvParser.cs:187 |
| 728 | DateTimeOffset.TryParse | resolved | bool System.DateTimeOffset.TryParse(string?, System.IFormatProvider?, System.Globalization.DateTimeStyles, out System.DateTimeOffset) |
| 734 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 738 | rows.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.Add(Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION) |
| 738 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 745 | rows.ToArray | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION[] System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.ToArray() |
| 746 | UpdateApplyHistoryCache | resolved | void Drilling.File.ReviewOffset.CReviewOffsetFile.UpdateApplyHistoryCache(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:792 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 675 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(historyPath) |
| 675 | local-declaration | 지역 변수를 선언합니다: var fullPath = Path.GetFullPath(historyPath); |
| 675 | variable-initializer | 변수의 초기값을 지정합니다: fullPath = Path.GetFullPath(historyPath) |
| 676 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(fullPath) |
| 676 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(fullPath)) |
| 678 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _applyHistoryCache.Remove(fullPath) |
| 679 | return | 호출자에게 값 또는 제어를 반환합니다: return []; |
| 682 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenStableRead(fullPath) |
| 682 | using-declaration | 정리할 자원을 선언합니다: using var immutable = OpenStableRead(fullPath); |
| 682 | variable-initializer | 변수의 초기값을 지정합니다: immutable = OpenStableRead(fullPath) |
| 683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(immutable) |
| 683 | local-declaration | 지역 변수를 선언합니다: var contentSha256 = Digest(immutable); |
| 683 | variable-initializer | 변수의 초기값을 지정합니다: contentSha256 = Digest(immutable) |
| 684 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileInfo(fullPath) |
| 684 | local-declaration | 지역 변수를 선언합니다: var fileInfo = new FileInfo(fullPath); |
| 684 | variable-initializer | 변수의 초기값을 지정합니다: fileInfo = new FileInfo(fullPath) |
| 686 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _applyHistoryCache.TryGetValue(fullPath, out var cached) |
| 686 | if | 조건에 따라 분기합니다: if (_applyHistoryCache.TryGetValue(fullPath, out var cached) && cached.Length == fileInfo.Length && cached.LastWriteTimeUtc == fileInfo.LastWriteTimeUtc && cached.ContentSha256 == contentSha256) |
| 691 | return | 호출자에게 값 또는 제어를 반환합니다: return cached.Rows; |
| 694 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.ValidateRequiredHeaders( fullPath, "Review Offset 적용 이력", ApplyHistoryRequiredHeaderGroups) |
| 698 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<int>() |
| 698 | local-declaration | 지역 변수를 선언합니다: var lineNumbers = new List<int>(); |
| 698 | variable-initializer | 변수의 초기값을 지정합니다: lineNumbers = new List<int>() |
| 699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Read(fullPath, lineNumbers) |
| 699 | local-declaration | 지역 변수를 선언합니다: var sourceRows = CCsvParser.Read(fullPath, lineNumbers); |
| 699 | variable-initializer | 변수의 초기값을 지정합니다: sourceRows = CCsvParser.Read(fullPath, lineNumbers) |
| 700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_REVIEW_OFFSET_SOURCE_APPLICATION>(sourceRows.Count) |
| 700 | local-declaration | 지역 변수를 선언합니다: var rows = new List<ST_REVIEW_OFFSET_SOURCE_APPLICATION>(sourceRows.Count); |
| 700 | variable-initializer | 변수의 초기값을 지정합니다: rows = new List<ST_REVIEW_OFFSET_SOURCE_APPLICATION>(sourceRows.Count) |
| 701 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 701 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < sourceRows.Count; index++) |
| 703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 704 | local-declaration | 지역 변수를 선언합니다: var row = sourceRows[index]; |
| 704 | variable-initializer | 변수의 초기값을 지정합니다: row = sourceRows[index] |
| 705 | local-declaration | 지역 변수를 선언합니다: var lineNo = lineNumbers[index]; |
| 705 | variable-initializer | 변수의 초기값을 지정합니다: lineNo = lineNumbers[index] |
| 706 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeStoredSourceIdentity(CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "SOURCE_RESULT_FILE")) |
| 706 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "SOURCE_RESULT_FILE") |
| 706 | local-declaration | 지역 변수를 선언합니다: var source = NormalizeStoredSourceIdentity(CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "SOURCE_RESULT_FILE")); |
| 706 | variable-initializer | 변수의 초기값을 지정합니다: source = NormalizeStoredSourceIdentity(CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "SOURCE_RESULT_FILE")) |
| 711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "OFFSET_FILE").Trim() |
| 711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "OFFSET_FILE") |
| 711 | local-declaration | 지역 변수를 선언합니다: var offsetFile = CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "OFFSET_FILE").Trim(); |
| 711 | variable-initializer | 변수의 초기값을 지정합니다: offsetFile = CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "OFFSET_FILE").Trim() |
| 716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetFile.Equals(Path.GetFileName(offsetFile), StringComparison.Ordinal) |
| 716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(offsetFile) |
| 716 | if | 조건에 따라 분기합니다: if (!offsetFile.Equals(Path.GetFileName(offsetFile), StringComparison.Ordinal) &#124;&#124; !offsetFile.EndsWith("_reviewoffset.csv", StringComparison.OrdinalIgnoreCase)) |
| 717 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetFile.EndsWith("_reviewoffset.csv", StringComparison.OrdinalIgnoreCase) |
| 719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException( $"Review Offset 적용 이력 {lineNo}행의 OFFSET_FILE이 올바르지 않습니다: {offsetFile}") |
| 719 | throw | 예외를 발생/전달합니다: throw new InvalidDataException( $"Review Offset 적용 이력 {lineNo}행의 OFFSET_FILE이 올바르지 않습니다: {offsetFile}"); |
| 723 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "APPLIED_AT") |
| 723 | local-declaration | 지역 변수를 선언합니다: var appliedAtText = CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "APPLIED_AT"); |
| 723 | variable-initializer | 변수의 초기값을 지정합니다: appliedAtText = CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "APPLIED_AT") |
| 728 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.TryParse( appliedAtText, CultureInfo.InvariantCulture, DateTimeStyles.RoundtripKind, out var appliedAt) |
| 728 | if | 조건에 따라 분기합니다: if (!DateTimeOffset.TryParse( appliedAtText, CultureInfo.InvariantCulture, DateTimeStyles.RoundtripKind, out var appliedAt)) |
| 734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException( $"Review Offset 적용 이력 {lineNo}행의 APPLIED_AT이 올바르지 않습니다: {appliedAtText}") |
| 734 | throw | 예외를 발생/전달합니다: throw new InvalidDataException( $"Review Offset 적용 이력 {lineNo}행의 APPLIED_AT이 올바르지 않습니다: {appliedAtText}"); |
| 738 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Add(new( source, offsetFile, appliedAt, fullPath)) |
| 738 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new( source, offsetFile, appliedAt, fullPath) |
| 745 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.ToArray() |
| 745 | local-declaration | 지역 변수를 선언합니다: var result = rows.ToArray(); |
| 745 | variable-initializer | 변수의 초기값을 지정합니다: result = rows.ToArray() |
| 746 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateApplyHistoryCache(fullPath, result) |
| 747 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LoadApplyHistory"]
 N0["L676 if"]
 M -->|포함| N0
 N1["L686 if"]
 M -->|포함| N1
 N2["L701 for"]
 M -->|포함| N2
 N3["L716 if"]
 N2 -->|포함| N3
 N4["L728 if"]
 N2 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AppendApplyHistory` · L750–761

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:750–761](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L750-L761)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:221–225](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L221-L225) | AppendApplyHistory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:311–311](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L311-L311) | AppendApplyHistory | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 757 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 760 | WriteApplyHistory | resolved | void Drilling.File.ReviewOffset.CReviewOffsetFile.WriteApplyHistory(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:763 |
| 760 | existingRows.Concat([application]).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.ToArray<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>() |
| 760 | existingRows.Concat | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.Concat<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 760 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WriteApplyHistory(historyPath, existingRows.Concat([application]).ToArray(), cancellationToken) |
| 760 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: existingRows.Concat([application]).ToArray() |
| 760 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: existingRows.Concat([application]) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WriteApplyHistory` · L763–790

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:763–790](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L763-L790)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:474–474](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L474-L474) | WriteApplyHistory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:483–483](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L483-L483) | WriteApplyHistory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:522–522](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L522-L522) | WriteApplyHistory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:760–760](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L760-L760) | WriteApplyHistory | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 768 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 769 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 770 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 771 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 772 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 772 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 775 | CCsvParser.Write | resolved | void Drilling.File.Parser.CCsvParser.Write(string, System.Collections.Generic.IReadOnlyList<string>, System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyDictionary<string, string>>) · Drilling.File/Parser/CCsvParser.cs:58 |
| 778 | rows.OrderBy(row => row.AppliedAt).Select | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyDictionary<string, string>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.Select<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, System.Collections.Generic.IReadOnlyDictionary<string, string>>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| 778 | rows.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.OrderBy<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, System.DateTimeOffset>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, System.DateTimeOffset>) |
| 779 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 780 | System.IO.File.Move | resolved | void System.IO.File.Move(string, string, bool) |
| 781 | UpdateApplyHistoryCache | resolved | void Drilling.File.ReviewOffset.CReviewOffsetFile.UpdateApplyHistoryCache(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:792 |
| 781 | rows.ToArray | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.ToArray<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>() |
| 785 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 787 | System.IO.File.Delete | resolved | void System.IO.File.Delete(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 769 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(historyPath) |
| 769 | local-declaration | 지역 변수를 선언합니다: var directory = Path.GetDirectoryName(historyPath) ?? throw new InvalidOperationException("Review Offset 적용 이력 경로가 올바르지 않습니다."); |
| 769 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.GetDirectoryName(historyPath) ?? throw new InvalidOperationException("Review Offset 적용 이력 경로가 올바르지 않습니다.") |
| 770 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Review Offset 적용 이력 경로가 올바르지 않습니다.") |
| 770 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Review Offset 적용 이력 경로가 올바르지 않습니다.") |
| 771 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 772 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, $".{Guid.NewGuid():N}.tmp") |
| 772 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 772 | local-declaration | 지역 변수를 선언합니다: var temporary = Path.Combine(directory, $".{Guid.NewGuid():N}.tmp"); |
| 772 | variable-initializer | 변수의 초기값을 지정합니다: temporary = Path.Combine(directory, $".{Guid.NewGuid():N}.tmp") |
| 773 | try | 예외 처리 범위입니다: try |
| 775 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Write( temporary, ApplyHistoryHeaders, rows.OrderBy(row => row.AppliedAt).Select(ToApplyHistoryCsvRow)) |
| 778 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.OrderBy(row => row.AppliedAt).Select(ToApplyHistoryCsvRow) |
| 778 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.OrderBy(row => row.AppliedAt) |
| 779 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 780 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Move(temporary, historyPath, overwrite: true) |
| 781 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateApplyHistoryCache(historyPath, rows.ToArray()) |
| 781 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.ToArray() |
| 783 | finally | 종료 정리 구간입니다: finally |
| 785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(temporary) |
| 785 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(temporary)) |
| 787 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Delete(temporary) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["WriteApplyHistory"]
 N0["L773 try"]
 M -->|포함| N0
 N1["L783 finally"]
 N0 -->|포함| N1
 N2["L785 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateApplyHistoryCache` · L792–813

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:792–813](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L792-L813)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:746–746](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L746-L746) | UpdateApplyHistoryCache | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:781–781](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L781-L781) | UpdateApplyHistoryCache | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 796 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 799 | new FileInfo | resolved | System.IO.FileInfo.FileInfo(string) |
| 800 | fileInfo.Refresh | resolved | void System.IO.FileSystemInfo.Refresh() |
| 801 | new | resolved | Drilling.File.ReviewOffset.CReviewOffsetFile.ST_APPLY_HISTORY_CACHE.ST_APPLY_HISTORY_CACHE(long, System.DateTime, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:57 |
| 804 | FileDigest | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.FileDigest(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:604 |
| 811 | _applyHistoryCache.Remove | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_APPLY_HISTORY_CACHE>.Remove(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 796 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(historyPath) |
| 796 | local-declaration | 지역 변수를 선언합니다: var fullPath = Path.GetFullPath(historyPath); |
| 796 | variable-initializer | 변수의 초기값을 지정합니다: fullPath = Path.GetFullPath(historyPath) |
| 797 | try | 예외 처리 범위입니다: try |
| 799 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileInfo(fullPath) |
| 799 | local-declaration | 지역 변수를 선언합니다: var fileInfo = new FileInfo(fullPath); |
| 799 | variable-initializer | 변수의 초기값을 지정합니다: fileInfo = new FileInfo(fullPath) |
| 800 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fileInfo.Refresh() |
| 801 | assignment | 값을 대상에 대입합니다: _applyHistoryCache[fullPath] = new( fileInfo.Length, fileInfo.LastWriteTimeUtc, FileDigest(fullPath), rows) |
| 801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new( fileInfo.Length, fileInfo.LastWriteTimeUtc, FileDigest(fullPath), rows) |
| 804 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FileDigest(fullPath) |
| 807 | catch | 지정 예외를 처리합니다: catch  |
| 811 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _applyHistoryCache.Remove(fullPath) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateApplyHistoryCache"]
 N0["L797 try"]
 M -->|포함| N0
 N1["L807 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToApplyHistoryCsvRow` · L815–824

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:815–824](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L815-L824)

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
| 818 | new Dictionary<string, string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 822 | row.AppliedAt.ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 818 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase) { ["SOURCE_RESULT_FILE"] = row.SourceResultFile, ["OFFSET_FILE"] = row.OffsetFile, ["APPLIED_AT"] = row.AppliedAt.ToString("O", CultureInfo.InvariantCultur… |
| 818 | return | 호출자에게 값 또는 제어를 반환합니다: return new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase) { ["SOURCE_RESULT_FILE"] = row.SourceResultFile, ["OFFSET_FILE"] = row.OffsetFile, ["APPLIED_AT"] = row.AppliedAt.ToString("O", CultureInfo.InvariantCulture)  |
| 820 | assignment | 값을 대상에 대입합니다: ["SOURCE_RESULT_FILE"] = row.SourceResultFile |
| 821 | assignment | 값을 대상에 대입합니다: ["OFFSET_FILE"] = row.OffsetFile |
| 822 | assignment | 값을 대상에 대입합니다: ["APPLIED_AT"] = row.AppliedAt.ToString("O", CultureInfo.InvariantCulture) |
| 822 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.AppliedAt.ToString("O", CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetApplyHistoryPath` · L826–836

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:826–836](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L826-L836)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:214–214](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L214-L214) | GetApplyHistoryPath | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:308–308](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L308-L308) | GetApplyHistoryPath | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:462–462](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L462-L462) | GetApplyHistoryPath | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 828 | appliedAt.ToLocalTime | resolved | System.DateTimeOffset System.DateTimeOffset.ToLocalTime() |
| 829 | Path.Combine | resolved | string System.IO.Path.Combine(params System.ReadOnlySpan<string>) |
| 830 | GetRecipeOffsetDirectory | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetRecipeOffsetDirectory(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:952 |
| 832 | local.Year.ToString | resolved | string int.ToString(string?, System.IFormatProvider?) |
| 833 | local.Month.ToString | resolved | string int.ToString(string?, System.IFormatProvider?) |
| 834 | local.Day.ToString | resolved | string int.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 828 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: appliedAt.ToLocalTime() |
| 828 | local-declaration | 지역 변수를 선언합니다: var local = appliedAt.ToLocalTime(); |
| 828 | variable-initializer | 변수의 초기값을 지정합니다: local = appliedAt.ToLocalTime() |
| 829 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine( GetRecipeOffsetDirectory(recipeId), ApplyHistoryDirectoryName, local.Year.ToString("0000", CultureInfo.InvariantCulture), local.Month.ToString("00", CultureInfo.InvariantCulture), local.Day.ToString("00", C… |
| 829 | return | 호출자에게 값 또는 제어를 반환합니다: return Path.Combine( GetRecipeOffsetDirectory(recipeId), ApplyHistoryDirectoryName, local.Year.ToString("0000", CultureInfo.InvariantCulture), local.Month.ToString("00", CultureInfo.InvariantCulture), local.Day.ToString("00", Cult |
| 830 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetRecipeOffsetDirectory(recipeId) |
| 832 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: local.Year.ToString("0000", CultureInfo.InvariantCulture) |
| 833 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: local.Month.ToString("00", CultureInfo.InvariantCulture) |
| 834 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: local.Day.ToString("00", CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeSourceIdentity` · L838–863

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:838–863](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L838-L863)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:158–158](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L158-L158) | NormalizeSourceIdentity | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:196–196](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L196-L196) | NormalizeSourceIdentity | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:266–266](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L266-L266) | NormalizeSourceIdentity | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:301–301](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L301-L301) | NormalizeSourceIdentity | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 840 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 842 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 845 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 845 | sourceResultFile.Trim | resolved | string string.Trim() |
| 846 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 848 | new FileNotFoundException | resolved | System.IO.FileNotFoundException.FileNotFoundException(string?, string?) |
| 853 | Path.GetRelativePath | resolved | string System.IO.Path.GetRelativePath(string, string) |
| 854 | Path.IsPathRooted | resolved | bool System.IO.Path.IsPathRooted(string?) |
| 855 | relativePath.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 856 | relativePath.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 857 | relativePath.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 859 | relativePath.Replace | resolved | string string.Replace(char, char) |
| 862 | fullPath.Replace | resolved | string string.Replace(char, char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 840 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(sourceResultFile) |
| 840 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(sourceResultFile)) |
| 842 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("Review Offset 적용 출처 파일이 비어 있습니다.") |
| 842 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("Review Offset 적용 출처 파일이 비어 있습니다."); |
| 845 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(sourceResultFile.Trim()) |
| 845 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sourceResultFile.Trim() |
| 845 | local-declaration | 지역 변수를 선언합니다: var fullPath = Path.GetFullPath(sourceResultFile.Trim()); |
| 845 | variable-initializer | 변수의 초기값을 지정합니다: fullPath = Path.GetFullPath(sourceResultFile.Trim()) |
| 846 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(fullPath) |
| 846 | if | 조건에 따라 분기합니다: if (requireExistingFile && !System.IO.File.Exists(fullPath)) |
| 848 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileNotFoundException( "Review Offset 적용 출처 파일을 찾을 수 없습니다.", fullPath) |
| 848 | throw | 예외를 발생/전달합니다: throw new FileNotFoundException( "Review Offset 적용 출처 파일을 찾을 수 없습니다.", fullPath); |
| 853 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetRelativePath(_applicationRoot, fullPath) |
| 853 | local-declaration | 지역 변수를 선언합니다: var relativePath = Path.GetRelativePath(_applicationRoot, fullPath); |
| 853 | variable-initializer | 변수의 초기값을 지정합니다: relativePath = Path.GetRelativePath(_applicationRoot, fullPath) |
| 854 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.IsPathRooted(relativePath) |
| 854 | if | 조건에 따라 분기합니다: if (!Path.IsPathRooted(relativePath) && !relativePath.Equals("..", StringComparison.Ordinal) && !relativePath.StartsWith($"..{Path.DirectorySeparatorChar}", StringComparison.Ordinal) && !relativePath.StartsWith($"..{Path.Alt…) |
| 855 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: relativePath.Equals("..", StringComparison.Ordinal) |
| 856 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: relativePath.StartsWith($"..{Path.DirectorySeparatorChar}", StringComparison.Ordinal) |
| 857 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: relativePath.StartsWith($"..{Path.AltDirectorySeparatorChar}", StringComparison.Ordinal) |
| 859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: relativePath.Replace('\\', '/') |
| 859 | return | 호출자에게 값 또는 제어를 반환합니다: return relativePath.Replace('\\', '/'); |
| 862 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fullPath.Replace('\\', '/') |
| 862 | return | 호출자에게 값 또는 제어를 반환합니다: return fullPath.Replace('\\', '/'); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NormalizeSourceIdentity"]
 N0["L840 if"]
 M -->|포함| N0
 N1["L846 if"]
 M -->|포함| N1
 N2["L854 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeStoredSourceIdentity` · L865–871

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:865–871](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L865-L871)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:706–710](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L706-L710) | NormalizeStoredSourceIdentity | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 867 | sourceResultFile.Trim().Replace | resolved | string string.Replace(char, char) |
| 867 | sourceResultFile.Trim | resolved | string string.Trim() |
| 868 | Path.IsPathRooted | resolved | bool System.IO.Path.IsPathRooted(string?) |
| 869 | Path.GetFullPath(normalized).Replace | resolved | string string.Replace(char, char) |
| 869 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 867 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sourceResultFile.Trim().Replace('\\', '/') |
| 867 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sourceResultFile.Trim() |
| 867 | local-declaration | 지역 변수를 선언합니다: var normalized = sourceResultFile.Trim().Replace('\\', '/'); |
| 867 | variable-initializer | 변수의 초기값을 지정합니다: normalized = sourceResultFile.Trim().Replace('\\', '/') |
| 868 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.IsPathRooted(normalized) |
| 868 | conditional-expression | 조건에 따라 결과식을 선택합니다: Path.IsPathRooted(normalized) ? Path.GetFullPath(normalized).Replace('\\', '/') : normalized |
| 868 | return | 호출자에게 값 또는 제어를 반환합니다: return Path.IsPathRooted(normalized) ? Path.GetFullPath(normalized).Replace('\\', '/') : normalized; |
| 869 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(normalized).Replace('\\', '/') |
| 869 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(normalized) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RequireRecipeId` · L873–882

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:873–882](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L873-L882)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:157–157](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L157-L157) | RequireRecipeId | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:194–194](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L194-L194) | RequireRecipeId | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:265–265](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L265-L265) | RequireRecipeId | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:289–289](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L289-L289) | RequireRecipeId | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:332–332](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L332-L332) | RequireRecipeId | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 875 | NormalizeRecipeId | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeRecipeId(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1034 |
| 876 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 878 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 875 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeRecipeId(recipeId) |
| 875 | local-declaration | 지역 변수를 선언합니다: var normalized = NormalizeRecipeId(recipeId); |
| 875 | variable-initializer | 변수의 초기값을 지정합니다: normalized = NormalizeRecipeId(recipeId) |
| 876 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(normalized) |
| 876 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(normalized)) |
| 878 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{operation} 실패. Recipe ID가 비어 있습니다.") |
| 878 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{operation} 실패. Recipe ID가 비어 있습니다."); |
| 881 | return | 호출자에게 값 또는 제어를 반환합니다: return normalized; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RequireRecipeId"]
 N0["L876 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateArchivePath` · L884–895

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:884–895](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L884-L895)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:461–461](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L461-L461) | CreateArchivePath | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 886 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 887 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 892 | Path.GetFileNameWithoutExtension | resolved | string? System.IO.Path.GetFileNameWithoutExtension(string?) |
| 893 | Path.GetExtension | resolved | string? System.IO.Path.GetExtension(string?) |
| 894 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 894 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 886 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(rollbackDirectory, fileName) |
| 886 | local-declaration | 지역 변수를 선언합니다: var path = Path.Combine(rollbackDirectory, fileName); |
| 886 | variable-initializer | 변수의 초기값을 지정합니다: path = Path.Combine(rollbackDirectory, fileName) |
| 887 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 887 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(path)) |
| 889 | return | 호출자에게 값 또는 제어를 반환합니다: return path; |
| 892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileNameWithoutExtension(fileName) |
| 892 | local-declaration | 지역 변수를 선언합니다: var name = Path.GetFileNameWithoutExtension(fileName); |
| 892 | variable-initializer | 변수의 초기값을 지정합니다: name = Path.GetFileNameWithoutExtension(fileName) |
| 893 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetExtension(fileName) |
| 893 | local-declaration | 지역 변수를 선언합니다: var extension = Path.GetExtension(fileName); |
| 893 | variable-initializer | 변수의 초기값을 지정합니다: extension = Path.GetExtension(fileName) |
| 894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(rollbackDirectory, $"{name}_{DateTimeOffset.Now:yyyyMMdd_HHmmss_fff}_{Guid.NewGuid():N}{extension}") |
| 894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 894 | return | 호출자에게 값 또는 제어를 반환합니다: return Path.Combine(rollbackDirectory, $"{name}_{DateTimeOffset.Now:yyyyMMdd_HHmmss_fff}_{Guid.NewGuid():N}{extension}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateArchivePath"]
 N0["L887 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadSnapshotFile` · L899–906

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:899–906](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L899-L906)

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
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1300–1300](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1300-L1300) | Drilling.File.ReviewOffset.CReviewOffsetFile.ReadSnapshotFile | False |
| [tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs#L32-L32) | CReviewOffsetFile.ReadSnapshotFile | False |
| [tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs:179–179](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs#L179-L179) | CReviewOffsetFile.ReadSnapshotFile | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 901 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 901 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 902 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 903 | Path.GetExtension(full).Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 903 | Path.GetExtension | resolved | string? System.IO.Path.GetExtension(string?) |
| 904 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 905 | Load | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.Load(string, string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:908 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(recipeId) |
| 901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("Review CSV의 현재 모델을 확인하세요.") |
| 901 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(recipeId)) |
| 901 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("Review CSV의 현재 모델을 확인하세요."); |
| 902 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 902 | local-declaration | 지역 변수를 선언합니다: var full = Path.GetFullPath(path); |
| 902 | variable-initializer | 변수의 초기값을 지정합니다: full = Path.GetFullPath(path) |
| 903 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetExtension(full).Equals(".csv", StringComparison.OrdinalIgnoreCase) |
| 903 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetExtension(full) |
| 903 | if | 조건에 따라 분기합니다: if (!Path.GetExtension(full).Equals(".csv", StringComparison.OrdinalIgnoreCase)) |
| 904 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("Review Offset CSV 파일을 선택하세요.") |
| 904 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("Review Offset CSV 파일을 선택하세요."); |
| 905 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Load(recipeId, full, token) |
| 905 | return | 호출자에게 값 또는 제어를 반환합니다: return Load(recipeId, full, token); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadSnapshotFile"]
 N0["L901 if"]
 M -->|포함| N0
 N1["L903 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Load` · L908–950

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:908–950](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L908-L950)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L117-L117) | Load | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:454–454](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L454-L454) | Load | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:456–456](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L456-L456) | Load | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:905–905](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L905-L905) | Load | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 914 | OpenStableRead | resolved | System.IO.FileStream Drilling.File.ReviewOffset.CReviewOffsetFile.OpenStableRead(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:602 |
| 915 | Digest | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.Digest(System.IO.Stream) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:603 |
| 916 | CCsvParser.ValidateRequiredHeaders | resolved | void Drilling.File.Parser.CCsvParser.ValidateRequiredHeaders(string, string, System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<string>>) · Drilling.File/Parser/CCsvParser.cs:280 |
| 921 | new List<int> | resolved | System.Collections.Generic.List<int>.List() |
| 922 | CCsvParser.ReadHeaders(path) .Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>(System.Func<string, bool>) |
| 922 | CCsvParser.ReadHeaders | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Parser.CCsvParser.ReadHeaders(string) · Drilling.File/Parser/CCsvParser.cs:253 |
| 923 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 923 | header.Trim | resolved | string string.Trim() |
| 924 | CCsvParser.Read | resolved | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>> Drilling.File.Parser.CCsvParser.Read(string, System.Collections.Generic.IList<int>?) · Drilling.File/Parser/CCsvParser.cs:15 |
| 928 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 929 | ToOffsetRow | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Drilling.File.ReviewOffset.CReviewOffsetFile.ToOffsetRow(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:957 |
| 932 | new CReviewOffsetValidationException | resolved | Drilling.Common.Recipe.CReviewOffsetValidationException.CReviewOffsetValidationException(string, int, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1247 |
| 935 | CReviewOffsetData.ValidateRows | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] Drilling.Common.Recipe.CReviewOffsetData.ValidateRows(System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, System.Collections.Generic.IReadOnlyList<int>?, System.Threading.CancellationToken) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1164 |
| 936 | new FileInfo | resolved | System.IO.FileInfo.FileInfo(string) |
| 937 | TryParseSavedAt | resolved | System.DateTimeOffset? Drilling.File.ReviewOffset.CReviewOffsetFile.TryParseSavedAt(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1015 |
| 940 | rows.Select(row => row.IsMeasurementOffsetInitialized && !row.MeasurementInitializedAt.HasValue ? row with { MeasurementInitializedAt = savedAt } : row).ToArray | unresolved | None |
| 940 | rows.Select | candidate | OverloadResolutionFailure |
| 942 | new ST_REVIEW_OFFSET_FILE_DATA | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 949 | new CReviewOffsetValidationException | resolved | Drilling.Common.Recipe.CReviewOffsetValidationException.CReviewOffsetValidationException(string, int, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1247 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 910 | try | 예외 처리 범위입니다: try |
| 914 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenStableRead(path) |
| 914 | using-declaration | 정리할 자원을 선언합니다: using var immutable = OpenStableRead(path); |
| 914 | variable-initializer | 변수의 초기값을 지정합니다: immutable = OpenStableRead(path) |
| 915 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(immutable) |
| 915 | local-declaration | 지역 변수를 선언합니다: var contentSha256 = Digest(immutable); |
| 915 | variable-initializer | 변수의 초기값을 지정합니다: contentSha256 = Digest(immutable) |
| 916 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.ValidateRequiredHeaders( path, "Review Offset", RequiredHeaderGroups) |
| 921 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<int>() |
| 921 | local-declaration | 지역 변수를 선언합니다: var lineNumbers = new List<int>(); |
| 921 | variable-initializer | 변수의 초기값을 지정합니다: lineNumbers = new List<int>() |
| 922 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.ReadHeaders(path) |
| 922 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.ReadHeaders(path) .Any(header => string.Equals(header.Trim(), "MEASUREMENT_STATE", StringComparison.OrdinalIgnoreCase)) |
| 922 | local-declaration | 지역 변수를 선언합니다: var hasMeasurementState = CCsvParser.ReadHeaders(path) .Any(header => string.Equals(header.Trim(), "MEASUREMENT_STATE", StringComparison.OrdinalIgnoreCase)); |
| 922 | variable-initializer | 변수의 초기값을 지정합니다: hasMeasurementState = CCsvParser.ReadHeaders(path) .Any(header => string.Equals(header.Trim(), "MEASUREMENT_STATE", StringComparison.OrdinalIgnoreCase)) |
| 923 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(header.Trim(), "MEASUREMENT_STATE", StringComparison.OrdinalIgnoreCase) |
| 923 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: header.Trim() |
| 924 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Read(path, lineNumbers) |
| 924 | local-declaration | 지역 변수를 선언합니다: var sourceRows = CCsvParser.Read(path, lineNumbers); |
| 924 | variable-initializer | 변수의 초기값을 지정합니다: sourceRows = CCsvParser.Read(path, lineNumbers) |
| 925 | local-declaration | 지역 변수를 선언합니다: var parsed = new ST_REVIEW_OFFSET_ROW[sourceRows.Count]; |
| 925 | variable-initializer | 변수의 초기값을 지정합니다: parsed = new ST_REVIEW_OFFSET_ROW[sourceRows.Count] |
| 926 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 926 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < sourceRows.Count; index++) |
| 928 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 929 | assignment | 값을 대상에 대입합니다: parsed[index] = ToOffsetRow(sourceRows[index], lineNumbers[index]) |
| 929 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToOffsetRow(sourceRows[index], lineNumbers[index]) |
| 929 | try | 예외 처리 범위입니다: try |
| 930 | catch | 지정 예외를 처리합니다: catch (InvalidDataException error) |
| 932 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetValidationException(path, lineNumbers[index], error.Message) |
| 932 | throw | 예외를 발생/전달합니다: throw new CReviewOffsetValidationException(path, lineNumbers[index], error.Message); |
| 935 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.ValidateRows(parsed, path, lineNumbers, token) |
| 935 | local-declaration | 지역 변수를 선언합니다: var rows = CReviewOffsetData.ValidateRows(parsed, path, lineNumbers, token); |
| 935 | variable-initializer | 변수의 초기값을 지정합니다: rows = CReviewOffsetData.ValidateRows(parsed, path, lineNumbers, token) |
| 936 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileInfo(path) |
| 936 | local-declaration | 지역 변수를 선언합니다: var fileInfo = new FileInfo(path); |
| 936 | variable-initializer | 변수의 초기값을 지정합니다: fileInfo = new FileInfo(path) |
| 937 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryParseSavedAt(fileInfo.Name) |
| 937 | local-declaration | 지역 변수를 선언합니다: var savedAt = TryParseSavedAt(fileInfo.Name) ?? fileInfo.LastWriteTime; |
| 937 | variable-initializer | 변수의 초기값을 지정합니다: savedAt = TryParseSavedAt(fileInfo.Name) ?? fileInfo.LastWriteTime |
| 940 | assignment | 값을 대상에 대입합니다: rows = rows.Select(row => row.IsMeasurementOffsetInitialized && !row.MeasurementInitializedAt.HasValue ? row with { MeasurementInitializedAt = savedAt } : row).ToArray() |
| 940 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Select(row => row.IsMeasurementOffsetInitialized && !row.MeasurementInitializedAt.HasValue ? row with { MeasurementInitializedAt = savedAt } : row).ToArray() |
| 940 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Select(row => row.IsMeasurementOffsetInitialized && !row.MeasurementInitializedAt.HasValue ? row with { MeasurementInitializedAt = savedAt } : row) |
| 940 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.IsMeasurementOffsetInitialized && !row.MeasurementInitializedAt.HasValue ? row with { MeasurementInitializedAt = savedAt } : row |
| 941 | assignment | 값을 대상에 대입합니다: MeasurementInitializedAt = savedAt |
| 942 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_OFFSET_FILE_DATA( recipeId, fileInfo.FullName, fileInfo.Name, savedAt, rows) { ContentSha256 = contentSha256, HasMeasurementStateMetadata = hasMeasurementState } |
| 942 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_REVIEW_OFFSET_FILE_DATA( recipeId, fileInfo.FullName, fileInfo.Name, savedAt, rows) { ContentSha256 = contentSha256, HasMeasurementStateMetadata = hasMeasurementState }; |
| 947 | assignment | 값을 대상에 대입합니다: ContentSha256 = contentSha256 |
| 947 | assignment | 값을 대상에 대입합니다: HasMeasurementStateMetadata = hasMeasurementState |
| 949 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetValidationException(path, 0, error.Message) |
| 949 | catch | 지정 예외를 처리합니다: catch (InvalidDataException error) |
| 949 | throw | 예외를 발생/전달합니다: throw new CReviewOffsetValidationException(path, 0, error.Message); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Load"]
 N0["L910 try"]
 M -->|포함| N0
 N1["L926 for"]
 N0 -->|포함| N1
 N2["L929 try"]
 N1 -->|포함| N2
 N3["L930 catch"]
 N2 -->|포함| N3
 N4["L949 catch"]
 N0 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetRecipeOffsetDirectory` · L952–955

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:952–955](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L952-L955)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L105-L105) | GetRecipeOffsetDirectory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:269–269](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L269-L269) | GetRecipeOffsetDirectory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:378–378](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L378-L378) | GetRecipeOffsetDirectory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:436–436](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L436-L436) | GetRecipeOffsetDirectory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:588–588](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L588-L588) | GetRecipeOffsetDirectory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:619–619](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L619-L619) | GetRecipeOffsetDirectory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:830–830](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L830-L830) | GetRecipeOffsetDirectory | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 954 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 954 | SanitizeFileName | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.SanitizeFileName(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1044 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 954 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_recipeRoot, $"{SanitizeFileName(recipeId)}_reviewoffset") |
| 954 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SanitizeFileName(recipeId) |
| 954 | return | 호출자에게 값 또는 제어를 반환합니다: return Path.Combine(_recipeRoot, $"{SanitizeFileName(recipeId)}_reviewoffset"); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToOffsetRow` · L957–999

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:957–999](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L957-L999)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Drilling.File.ReviewOffset.CReviewOffsetFile.ToOffsetRow(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| rowNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:929–929](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L929-L929) | ToOffsetRow | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 961 | CCsvParser.ReadRequiredInt | resolved | int Drilling.File.Parser.CCsvParser.ReadRequiredInt(string, string, int, string, bool) · Drilling.File/Parser/CCsvParser.cs:208 |
| 962 | CCsvParser.Get | resolved | string Drilling.File.Parser.CCsvParser.Get(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.File/Parser/CCsvParser.cs:168 |
| 966 | CCsvParser.RequireText( row, "Review Offset", rowNo, "SHOTID").Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 966 | CCsvParser.RequireText( row, "Review Offset", rowNo, "SHOTID").Trim | resolved | string string.Trim() |
| 966 | CCsvParser.RequireText | resolved | string Drilling.File.Parser.CCsvParser.RequireText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, int, params string[]) · Drilling.File/Parser/CCsvParser.cs:187 |
| 974 | Number | resolved | double Number(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:971 |
| 975 | Number | resolved | double Number(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:971 |
| 976 | CCsvParser.Get(row, "COORDINATE_SPACE").Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 976 | CCsvParser.Get(row, "COORDINATE_SPACE").Trim | resolved | string string.Trim() |
| 976 | CCsvParser.Get | resolved | string Drilling.File.Parser.CCsvParser.Get(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.File/Parser/CCsvParser.cs:168 |
| 978 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 979 | CCsvParser.Get(row, "MEASUREMENT_STATE").Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 979 | CCsvParser.Get(row, "MEASUREMENT_STATE").Trim | resolved | string string.Trim() |
| 979 | CCsvParser.Get | resolved | string Drilling.File.Parser.CCsvParser.Get(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.File/Parser/CCsvParser.cs:168 |
| 981 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 983 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 984 | CCsvParser.Get(row, "MEASUREMENT_INITIALIZED_AT").Trim | resolved | string string.Trim() |
| 984 | CCsvParser.Get | resolved | string Drilling.File.Parser.CCsvParser.Get(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.File/Parser/CCsvParser.cs:168 |
| 988 | DateTimeOffset.TryParseExact | resolved | bool System.DateTimeOffset.TryParseExact(string?, string?, System.IFormatProvider?, System.Globalization.DateTimeStyles, out System.DateTimeOffset) |
| 990 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 993 | new ST_REVIEW_OFFSET_ROW | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 961 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.ReadRequiredInt( CCsvParser.Get(row, "CELLID"), "Review Offset", rowNo, "CELLID") |
| 961 | local-declaration | 지역 변수를 선언합니다: var cellId = CCsvParser.ReadRequiredInt( CCsvParser.Get(row, "CELLID"), "Review Offset", rowNo, "CELLID"); |
| 961 | variable-initializer | 변수의 초기값을 지정합니다: cellId = CCsvParser.ReadRequiredInt( CCsvParser.Get(row, "CELLID"), "Review Offset", rowNo, "CELLID") |
| 962 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "CELLID") |
| 966 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.RequireText( row, "Review Offset", rowNo, "SHOTID").Trim().ToUpperInvariant() |
| 966 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.RequireText( row, "Review Offset", rowNo, "SHOTID").Trim() |
| 966 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.RequireText( row, "Review Offset", rowNo, "SHOTID") |
| 966 | local-declaration | 지역 변수를 선언합니다: var shotId = CCsvParser.RequireText( row, "Review Offset", rowNo, "SHOTID").Trim().ToUpperInvariant(); |
| 966 | variable-initializer | 변수의 초기값을 지정합니다: shotId = CCsvParser.RequireText( row, "Review Offset", rowNo, "SHOTID").Trim().ToUpperInvariant() |
| 974 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number("REVIEWOFFSETX") |
| 974 | local-declaration | 지역 변수를 선언합니다: var offsetX = Number("REVIEWOFFSETX"); |
| 974 | variable-initializer | 변수의 초기값을 지정합니다: offsetX = Number("REVIEWOFFSETX") |
| 975 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number("REVIEWOFFSETY") |
| 975 | local-declaration | 지역 변수를 선언합니다: var offsetY = Number("REVIEWOFFSETY"); |
| 975 | variable-initializer | 변수의 초기값을 지정합니다: offsetY = Number("REVIEWOFFSETY") |
| 976 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "COORDINATE_SPACE").Trim().ToUpperInvariant() |
| 976 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "COORDINATE_SPACE").Trim() |
| 976 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "COORDINATE_SPACE") |
| 976 | local-declaration | 지역 변수를 선언합니다: var space = CCsvParser.Get(row, "COORDINATE_SPACE").Trim().ToUpperInvariant(); |
| 976 | variable-initializer | 변수의 초기값을 지정합니다: space = CCsvParser.Get(row, "COORDINATE_SPACE").Trim().ToUpperInvariant() |
| 977 | if | 조건에 따라 분기합니다: if (space is not ("" or "SCANNER" or "DESIGN")) |
| 978 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"Review Offset row {rowNo}: invalid COORDINATE_SPACE {space}.") |
| 978 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"Review Offset row {rowNo}: invalid COORDINATE_SPACE {space}."); |
| 979 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "MEASUREMENT_STATE").Trim().ToUpperInvariant() |
| 979 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "MEASUREMENT_STATE").Trim() |
| 979 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "MEASUREMENT_STATE") |
| 979 | local-declaration | 지역 변수를 선언합니다: var state = CCsvParser.Get(row, "MEASUREMENT_STATE").Trim().ToUpperInvariant(); |
| 979 | variable-initializer | 변수의 초기값을 지정합니다: state = CCsvParser.Get(row, "MEASUREMENT_STATE").Trim().ToUpperInvariant() |
| 980 | if | 조건에 따라 분기합니다: if (state is not ("" or "MEASURED" or "INITIALIZED")) |
| 981 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"Review Offset row {rowNo}: invalid MEASUREMENT_STATE {state}.") |
| 981 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"Review Offset row {rowNo}: invalid MEASUREMENT_STATE {state}."); |
| 982 | if | 조건에 따라 분기합니다: if (state == "INITIALIZED" && (offsetX != 0 &#124;&#124; offsetY != 0)) |
| 983 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"Review Offset row {rowNo}: 초기화된 측정 Offset은 X/Y 모두 0이어야 합니다.") |
| 983 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"Review Offset row {rowNo}: 초기화된 측정 Offset은 X/Y 모두 0이어야 합니다."); |
| 984 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "MEASUREMENT_INITIALIZED_AT").Trim() |
| 984 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "MEASUREMENT_INITIALIZED_AT") |
| 984 | local-declaration | 지역 변수를 선언합니다: var initializedAtText = CCsvParser.Get(row, "MEASUREMENT_INITIALIZED_AT").Trim(); |
| 984 | variable-initializer | 변수의 초기값을 지정합니다: initializedAtText = CCsvParser.Get(row, "MEASUREMENT_INITIALIZED_AT").Trim() |
| 985 | local-declaration | 지역 변수를 선언합니다: DateTimeOffset? initializedAt = null; |
| 985 | variable-initializer | 변수의 초기값을 지정합니다: initializedAt = null |
| 986 | if | 조건에 따라 분기합니다: if (initializedAtText.Length > 0) |
| 988 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.TryParseExact(initializedAtText, "O", CultureInfo.InvariantCulture, DateTimeStyles.None, out var parsedAt) |
| 988 | if | 조건에 따라 분기합니다: if (state != "INITIALIZED" &#124;&#124; !DateTimeOffset.TryParseExact(initializedAtText, "O", CultureInfo.InvariantCulture, DateTimeStyles.None, out var parsedAt)) |
| 990 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"Review Offset row {rowNo}: invalid MEASUREMENT_INITIALIZED_AT.") |
| 990 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"Review Offset row {rowNo}: invalid MEASUREMENT_INITIALIZED_AT."); |
| 991 | assignment | 값을 대상에 대입합니다: initializedAt = parsedAt |
| 993 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_OFFSET_ROW(cellId, shotId, offsetX, offsetY) { IsDesignCoordinate = space == "DESIGN", IsMeasurementOffsetInitialized = state == "INITIALIZED", MeasurementInitializedAt = initializedAt } |
| 993 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_REVIEW_OFFSET_ROW(cellId, shotId, offsetX, offsetY) { IsDesignCoordinate = space == "DESIGN", IsMeasurementOffsetInitialized = state == "INITIALIZED", MeasurementInitializedAt = initializedAt }; |
| 995 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate = space == "DESIGN" |
| 996 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = state == "INITIALIZED" |
| 997 | assignment | 값을 대상에 대입합니다: MeasurementInitializedAt = initializedAt |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ToOffsetRow"]
 N0["L977 if"]
 M -->|포함| N0
 N1["L980 if"]
 M -->|포함| N1
 N2["L982 if"]
 M -->|포함| N2
 N3["L986 if"]
 M -->|포함| N3
 N4["L988 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Number` · L971–973

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:971–973](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L971-L973)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Number(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:974–974](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L974-L974) | Number | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:975–975](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L975-L975) | Number | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 971 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 971 | CCsvParser.Get | resolved | string Drilling.File.Parser.CCsvParser.Get(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.File/Parser/CCsvParser.cs:168 |
| 973 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 973 | CCsvParser.Get | resolved | string Drilling.File.Parser.CCsvParser.Get(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.File/Parser/CCsvParser.cs:168 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 971 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, name) |
| 971 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(CCsvParser.Get(row, name), NumberStyles.Float, CultureInfo.InvariantCulture, out var value) |
| 971 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.TryParse(CCsvParser.Get(row, name), NumberStyles.Float, CultureInfo.InvariantCulture, out var value) ? value : throw new InvalidDataException($"{name} 값이 숫자가 아닙니다: '{CCsvParser.Get(row, name)}'.") |
| 973 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{name} 값이 숫자가 아닙니다: '{CCsvParser.Get(row, name)}'.") |
| 973 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, name) |
| 973 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{name} 값이 숫자가 아닙니다: '{CCsvParser.Get(row, name)}'.") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToCsvRow` · L1001–1013

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1001–1013](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1001-L1013)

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
| 1003 | new Dictionary<string, string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 1005 | row.CellId.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 1007 | FormatDouble | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.FormatDouble(double) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1039 |
| 1008 | FormatDouble | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.FormatDouble(double) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1039 |
| 1011 | .ToString | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase) { ["CELLID"] = row.CellId.ToString(CultureInfo.InvariantCulture), ["SHOTID"] = row.ShotId, ["REVIEWOFFSETX"] = FormatDouble(row.ReviewOffsetX), ["REVIEWOFF… |
| 1003 | return | 호출자에게 값 또는 제어를 반환합니다: return new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase) { ["CELLID"] = row.CellId.ToString(CultureInfo.InvariantCulture), ["SHOTID"] = row.ShotId, ["REVIEWOFFSETX"] = FormatDouble(row.ReviewOffsetX), ["REVIEWOFFSET |
| 1005 | assignment | 값을 대상에 대입합니다: ["CELLID"] = row.CellId.ToString(CultureInfo.InvariantCulture) |
| 1005 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.CellId.ToString(CultureInfo.InvariantCulture) |
| 1006 | assignment | 값을 대상에 대입합니다: ["SHOTID"] = row.ShotId |
| 1007 | assignment | 값을 대상에 대입합니다: ["REVIEWOFFSETX"] = FormatDouble(row.ReviewOffsetX) |
| 1007 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatDouble(row.ReviewOffsetX) |
| 1008 | assignment | 값을 대상에 대입합니다: ["REVIEWOFFSETY"] = FormatDouble(row.ReviewOffsetY) |
| 1008 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatDouble(row.ReviewOffsetY) |
| 1009 | assignment | 값을 대상에 대입합니다: ["COORDINATE_SPACE"] = row.IsDesignCoordinate ? "DESIGN" : "SCANNER" |
| 1009 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.IsDesignCoordinate ? "DESIGN" : "SCANNER" |
| 1010 | assignment | 값을 대상에 대입합니다: ["MEASUREMENT_STATE"] = row.IsMeasurementOffsetInitialized ? "INITIALIZED" : "MEASURED" |
| 1010 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.IsMeasurementOffsetInitialized ? "INITIALIZED" : "MEASURED" |
| 1011 | assignment | 값을 대상에 대입합니다: ["MEASUREMENT_INITIALIZED_AT"] = row.IsMeasurementOffsetInitialized ? row.MeasurementInitializedAt?.ToString("O", CultureInfo.InvariantCulture) ?? "" : "" |
| 1011 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString("O", CultureInfo.InvariantCulture) |
| 1011 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.IsMeasurementOffsetInitialized ? row.MeasurementInitializedAt?.ToString("O", CultureInfo.InvariantCulture) ?? "" : "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryParseSavedAt` · L1015–1032

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1015–1032](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1015-L1032)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:381–381](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L381-L381) | TryParseSavedAt | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:937–937](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L937-L937) | TryParseSavedAt | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1017 | Path.GetFileNameWithoutExtension | resolved | string? System.IO.Path.GetFileNameWithoutExtension(string?) |
| 1019 | name.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |
| 1024 | DateTimeOffset.TryParseExact | resolved | bool System.DateTimeOffset.TryParseExact(string?, string?, System.IFormatProvider?, System.Globalization.DateTimeStyles, out System.DateTimeOffset) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileNameWithoutExtension(fileName) |
| 1017 | local-declaration | 지역 변수를 선언합니다: var name = Path.GetFileNameWithoutExtension(fileName); |
| 1017 | variable-initializer | 변수의 초기값을 지정합니다: name = Path.GetFileNameWithoutExtension(fileName) |
| 1018 | local-declaration | 지역 변수를 선언합니다: var marker = "_reviewoffset"; |
| 1018 | variable-initializer | 변수의 초기값을 지정합니다: marker = "_reviewoffset" |
| 1019 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: name.EndsWith(marker, StringComparison.OrdinalIgnoreCase) |
| 1019 | if | 조건에 따라 분기합니다: if (name.EndsWith(marker, StringComparison.OrdinalIgnoreCase)) |
| 1021 | assignment | 값을 대상에 대입합니다: name = name[..^marker.Length] |
| 1024 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.TryParseExact( name, "yyyyMMdd_HHmmss_fff", CultureInfo.InvariantCulture, DateTimeStyles.AssumeLocal, out var savedAt) |
| 1024 | conditional-expression | 조건에 따라 결과식을 선택합니다: DateTimeOffset.TryParseExact( name, "yyyyMMdd_HHmmss_fff", CultureInfo.InvariantCulture, DateTimeStyles.AssumeLocal, out var savedAt) ? savedAt : null |
| 1024 | return | 호출자에게 값 또는 제어를 반환합니다: return DateTimeOffset.TryParseExact( name, "yyyyMMdd_HHmmss_fff", CultureInfo.InvariantCulture, DateTimeStyles.AssumeLocal, out var savedAt) ? savedAt : null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryParseSavedAt"]
 N0["L1019 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeRecipeId` · L1034–1037

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1034–1037](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1034-L1037)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L99-L99) | NormalizeRecipeId | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:365–365](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L365-L365) | NormalizeRecipeId | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:430–430](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L430-L430) | NormalizeRecipeId | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:875–875](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L875-L875) | NormalizeRecipeId | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1036 | Path.GetFileNameWithoutExtension | resolved | string? System.IO.Path.GetFileNameWithoutExtension(string?) |
| 1036 | .Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1036 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileNameWithoutExtension(value?.Trim() ?? "") |
| 1036 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Trim() |
| 1036 | return | 호출자에게 값 또는 제어를 반환합니다: return Path.GetFileNameWithoutExtension(value?.Trim() ?? ""); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatDouble` · L1039–1042

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1039–1042](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1039-L1042)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:605–605](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L605-L605) | FormatDouble | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1007–1007](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1007-L1007) | FormatDouble | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1008–1008](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1008-L1008) | FormatDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1041 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1041 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("0.000000", CultureInfo.InvariantCulture) |
| 1041 | return | 호출자에게 값 또는 제어를 반환합니다: return value.ToString("0.000000", CultureInfo.InvariantCulture); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SanitizeFileName` · L1044–1052

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1044–1052](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1044-L1052)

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
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:954–954](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L954-L954) | SanitizeFileName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1046 | Path.GetInvalidFileNameChars | resolved | char[] System.IO.Path.GetInvalidFileNameChars() |
| 1047 | new string | resolved | string.String(char[]?) |
| 1047 | value .Select(character => invalidChars.Contains(character) ? '_' : character) .ToArray | resolved | char[] System.Collections.Generic.IEnumerable<char>.ToArray<char>() |
| 1047 | value .Select | resolved | System.Collections.Generic.IEnumerable<char> System.Collections.Generic.IEnumerable<char>.Select<char, char>(System.Func<char, char>) |
| 1048 | invalidChars.Contains | resolved | bool System.ReadOnlySpan<char>.Contains<char>(char) |
| 1051 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1046 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetInvalidFileNameChars() |
| 1046 | local-declaration | 지역 변수를 선언합니다: var invalidChars = Path.GetInvalidFileNameChars(); |
| 1046 | variable-initializer | 변수의 초기값을 지정합니다: invalidChars = Path.GetInvalidFileNameChars() |
| 1047 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value .Select(character => invalidChars.Contains(character) ? '_' : character) |
| 1047 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new string(value .Select(character => invalidChars.Contains(character) ? '_' : character) .ToArray()) |
| 1047 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value .Select(character => invalidChars.Contains(character) ? '_' : character) .ToArray() |
| 1047 | local-declaration | 지역 변수를 선언합니다: var sanitized = new string(value .Select(character => invalidChars.Contains(character) ? '_' : character) .ToArray()); |
| 1047 | variable-initializer | 변수의 초기값을 지정합니다: sanitized = new string(value .Select(character => invalidChars.Contains(character) ? '_' : character) .ToArray()) |
| 1048 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: invalidChars.Contains(character) |
| 1048 | conditional-expression | 조건에 따라 결과식을 선택합니다: invalidChars.Contains(character) ? '_' : character |
| 1051 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(sanitized) |
| 1051 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(sanitized) ? "UNLINKED" : sanitized |
| 1051 | return | 호출자에게 값 또는 제어를 반환합니다: return string.IsNullOrWhiteSpace(sanitized) ? "UNLINKED" : sanitized; |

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
