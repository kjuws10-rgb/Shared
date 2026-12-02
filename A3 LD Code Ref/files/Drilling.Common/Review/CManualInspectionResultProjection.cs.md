# Drilling.Common/Review/CManualInspectionResultProjection.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | da154b91bd124476ac7e3d06d2fa35ae4275249b1e814f0a55d61239822cb8de |
| 파일 분류 | code |
| 원본 크기/행 | 5,803 bytes / 87 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CManualInspectionResultProjection.cs) |

## 파일의 역할과 읽는 순서

리뷰 계획·측정·결과 해석 계층입니다. 물리 이동 좌표와 Vision 식별 패킷, 측정 저장의 역할을 별도로 확인합니다.

![파일 관계도](../../../diagrams/files/36dae99cc5d70e574f1f.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| ST_MANUAL_RESULT_FRAME | RecordDeclaration | 10–18 | ST_MANUAL_RESULT_FRAME |
| ST_MANUAL_EXTERNAL_RESULT | RecordDeclaration | 20–20 | ST_MANUAL_EXTERNAL_RESULT |
| ST_MANUAL_IMPORTED_OBSERVATION | RecordDeclaration | 21–22 | ST_MANUAL_IMPORTED_OBSERVATION |
| ST_MANUAL_RESULT_PROJECTION | RecordDeclaration | 23–25 | ST_MANUAL_RESULT_PROJECTION |
| CManualInspectionResultProjection | ClassDeclaration | 28–87 | CManualInspectionResultProjection |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| IsLinked | PropertyDeclaration | L13–14 | bool Drilling.Common.Review.ST_MANUAL_RESULT_FRAME.IsLinked |
| IsKnownGlass | MethodDeclaration | L16–17 | bool Drilling.Common.Review.ST_MANUAL_RESULT_FRAME.IsKnownGlass(string) |
| RowKey | MethodDeclaration | L30–31 | string Drilling.Common.Review.CManualInspectionResultProjection.RowKey(int, string, int) |
| IsSameFrame | MethodDeclaration | L33–41 | bool Drilling.Common.Review.CManualInspectionResultProjection.IsSameFrame(Drilling.Common.Review.ST_MANUAL_RESULT_FRAME, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA) |
| Merge | MethodDeclaration | L43–84 | Drilling.Common.Review.ST_MANUAL_RESULT_PROJECTION Drilling.Common.Review.CManualInspectionResultProjection.Merge(Drilling.Common.Review.ST_MANUAL_RESULT_FRAME, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>) |
| Normalize | MethodDeclaration | L86–86 | string Drilling.Common.Review.CManualInspectionResultProjection.Normalize(string) |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `IsLinked` · L13–14

[Drilling.Common/Review/CManualInspectionResultProjection.cs:13–14](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CManualInspectionResultProjection.cs#L13-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ST_MANUAL_RESULT_FRAME.IsLinked |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/CManualInspectionResultProjection.cs:420:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 13 | IsKnownGlass | resolved | bool Drilling.Common.Review.ST_MANUAL_RESULT_FRAME.IsKnownGlass(string) · Drilling.Common/Review/CManualInspectionResultProjection.cs:16 |
| 14 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 14 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(RecipeId) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsKnownGlass(GlassId) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(ShiftXmm) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(ShiftYmm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsKnownGlass` · L16–17

[Drilling.Common/Review/CManualInspectionResultProjection.cs:16–17](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CManualInspectionResultProjection.cs#L16-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ST_MANUAL_RESULT_FRAME.IsKnownGlass(string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/CManualInspectionResultProjection.cs:420:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| glass | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CManualInspectionResultProjection.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CManualInspectionResultProjection.cs#L13-L13) | IsKnownGlass | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 17 | glass.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 17 | glass.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(glass) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: glass.Trim().ToUpperInvariant() |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: glass.Trim() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RowKey` · L30–31

[Drilling.Common/Review/CManualInspectionResultProjection.cs:30–31](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CManualInspectionResultProjection.cs#L30-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.CManualInspectionResultProjection.RowKey(int, string, int) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/CManualInspectionResultProjection.cs:1539:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cell | int | None | False /  |
| matrixName | string | None | False /  |
| beam | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CManualInspectionResultProjection.cs:46–47](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CManualInspectionResultProjection.cs#L46-L47) | RowKey | False |
| [Drilling.Common/Review/CManualInspectionResultProjection.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CManualInspectionResultProjection.cs#L55-L55) | RowKey | False |
| [Drilling.Common/Review/CManualInspectionResultProjection.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CManualInspectionResultProjection.cs#L65-L65) | RowKey | False |
| [tests/ManualInspection/ExternalResultsHarness/HardeningCases.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ExternalResultsHarness/HardeningCases.cs#L16-L16) | CManualInspectionResultProjection.RowKey | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 31 | Normalize | resolved | string Drilling.Common.Review.CManualInspectionResultProjection.Normalize(string) · Drilling.Common/Review/CManualInspectionResultProjection.cs:86 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(matrixName) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsSameFrame` · L33–41

[Drilling.Common/Review/CManualInspectionResultProjection.cs:33–41](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CManualInspectionResultProjection.cs#L33-L41)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.CManualInspectionResultProjection.IsSameFrame(Drilling.Common.Review.ST_MANUAL_RESULT_FRAME, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/CManualInspectionResultProjection.cs:1539:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.Common.Review.ST_MANUAL_RESULT_FRAME | None | False /  |
| file | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CManualInspectionResultProjection.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CManualInspectionResultProjection.cs#L54-L54) | IsSameFrame | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:267–267](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L267-L267) | CManualInspectionResultProjection.IsSameFrame | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 35 | file.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 36 | file.GlassId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 39 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 39 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 40 | Math.Abs | resolved | double System.Math.Abs(double) |
| 41 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.RecipeId.Equals(frame.RecipeId, StringComparison.OrdinalIgnoreCase) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.GlassId.Equals(frame.GlassId, StringComparison.OrdinalIgnoreCase) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(file.ShiftOffsetX) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(file.ShiftOffsetY) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(file.ShiftOffsetX - frame.ShiftXmm) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(file.ShiftOffsetY - frame.ShiftYmm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Merge` · L43–84

[Drilling.Common/Review/CManualInspectionResultProjection.cs:43–84](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CManualInspectionResultProjection.cs#L43-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_MANUAL_RESULT_PROJECTION Drilling.Common.Review.CManualInspectionResultProjection.Merge(Drilling.Common.Review.ST_MANUAL_RESULT_FRAME, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Review.ST_MANUAL_RESULT_PROJECTION |
| 소속 타입 | source:Drilling.Common/Review/CManualInspectionResultProjection.cs:1539:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.Common.Review.ST_MANUAL_RESULT_FRAME | None | False /  |
| files | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT> | None | False /  |
| actualTargets | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:316–316](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L316-L316) | CManualInspectionResultProjection.Merge | False |
| [tests/ManualInspection/ExternalResultsHarness/HardeningCases.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ExternalResultsHarness/HardeningCases.cs#L48-L48) | CManualInspectionResultProjection.Merge | False |
| [tests/ManualInspection/ExternalResultsHarness/HardeningCases.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ExternalResultsHarness/HardeningCases.cs#L53-L53) | CManualInspectionResultProjection.Merge | False |
| [tests/ManualInspection/ExternalResultsHarness/HardeningCases.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ExternalResultsHarness/HardeningCases.cs#L59-L59) | CManualInspectionResultProjection.Merge | False |
| [tests/ManualInspection/ExternalResultsHarness/HardeningCases.cs:75–77](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ExternalResultsHarness/HardeningCases.cs#L75-L77) | CManualInspectionResultProjection.Merge | False |
| [tests/ManualInspection/ExternalResultsHarness/HardeningCases.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ExternalResultsHarness/HardeningCases.cs#L83-L83) | CManualInspectionResultProjection.Merge | False |
| [tests/ManualInspection/ExternalResultsHarness/Program.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ExternalResultsHarness/Program.cs#L20-L20) | CManualInspectionResultProjection.Merge | False |
| [tests/ManualInspection/ExternalResultsHarness/Program.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ExternalResultsHarness/Program.cs#L41-L41) | CManualInspectionResultProjection.Merge | False |
| [tests/ManualInspection/ExternalResultsHarness/Program.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ExternalResultsHarness/Program.cs#L42-L42) | CManualInspectionResultProjection.Merge | False |
| [tests/ManualInspection/ExternalResultsHarness/Program.cs:52–53](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ExternalResultsHarness/Program.cs#L52-L53) | CManualInspectionResultProjection.Merge | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 46 | actualTargets.ToDictionary | candidate | OverloadResolutionFailure |
| 46 | RowKey | resolved | string Drilling.Common.Review.CManualInspectionResultProjection.RowKey(int, string, int) · Drilling.Common/Review/CManualInspectionResultProjection.cs:30 |
| 47 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 48 | new Dictionary<string, ST_MANUAL_IMPORTED_OBSERVATION> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 50 | files.OrderByDescending(f => f.File.SavedAt) .ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT> System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>.ThenBy<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT, string>(System.Func<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT, string>, System.Collections.Generic.IComparer<string>?) |
| 50 | files.OrderByDescending | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>.OrderByDescending<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT, System.DateTimeOffset>(System.Func<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT, System.DateTimeOffset>) |
| 54 | IsSameFrame | resolved | bool Drilling.Common.Review.CManualInspectionResultProjection.IsSameFrame(Drilling.Common.Review.ST_MANUAL_RESULT_FRAME, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA) · Drilling.Common/Review/CManualInspectionResultProjection.cs:33 |
| 55 | file.Rows.GroupBy(r => RowKey(r.CellNo, r.ShotName, r.BeamNo > 0 ? r.BeamNo : file.BeamNo), StringComparer.OrdinalIgnoreCase).Any | resolved | bool System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>>.Any<System.Linq.IGrouping<string, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>>(System.Func<System.Linq.IGrouping<string, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>, bool>) |
| 55 | file.Rows.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.GroupBy<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW, string>(System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 55 | RowKey | resolved | string Drilling.Common.Review.CManualInspectionResultProjection.RowKey(int, string, int) · Drilling.Common/Review/CManualInspectionResultProjection.cs:30 |
| 56 | g.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.Count<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>() |
| 58 | file.Rows.OrderByDescending | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.OrderByDescending<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW, System.DateTimeOffset>(System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW, System.DateTimeOffset>) |
| 65 | RowKey | resolved | string Drilling.Common.Review.CManualInspectionResultProjection.RowKey(int, string, int) · Drilling.Common/Review/CManualInspectionResultProjection.cs:30 |
| 68 | row.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 70 | targets.TryGetValue | unresolved | None |
| 72 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 72 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 73 | Math.Abs | candidate | OverloadResolutionFailure |
| 73 | Math.Abs | candidate | OverloadResolutionFailure |
| 76 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 76 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 78 | new ST_MANUAL_IMPORTED_OBSERVATION | resolved | Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION.ST_MANUAL_IMPORTED_OBSERVATION(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW, string, string) · Drilling.Common/Review/CManualInspectionResultProjection.cs:21 |
| 79 | direct.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>.TryGetValue(string, out Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION) |
| 83 | new | resolved | Drilling.Common.Review.ST_MANUAL_RESULT_PROJECTION.ST_MANUAL_RESULT_PROJECTION(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>, int, int, int) · Drilling.Common/Review/CManualInspectionResultProjection.cs:23 |
| 83 | new ReadOnlyDictionary<string, ST_MANUAL_IMPORTED_OBSERVATION> | resolved | System.Collections.ObjectModel.ReadOnlyDictionary<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>.ReadOnlyDictionary(System.Collections.Generic.IDictionary<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: actualTargets.ToDictionary(p => RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo, p.PixelCountX), p.BeamNo), StringComparer.OrdinalIgnoreCase) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo, p.PixelCountX), p.BeamNo) |
| 46 | local-declaration | 지역 변수를 선언합니다: var targets = actualTargets.ToDictionary(p => RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo, p.PixelCountX), p.BeamNo), StringComparer.OrdinalIgnoreCase); |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: targets = actualTargets.ToDictionary(p => RowKey(p.CellNo, CReviewShotNameFormatter.ToMatrixName(p.ShotNo, p.PixelCountX), p.BeamNo), StringComparer.OrdinalIgnoreCase) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(p.ShotNo, p.PixelCountX) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_MANUAL_IMPORTED_OBSERVATION>(StringComparer.OrdinalIgnoreCase) |
| 48 | local-declaration | 지역 변수를 선언합니다: var direct = new Dictionary<string, ST_MANUAL_IMPORTED_OBSERVATION>(StringComparer.OrdinalIgnoreCase); |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: direct = new Dictionary<string, ST_MANUAL_IMPORTED_OBSERVATION>(StringComparer.OrdinalIgnoreCase) |
| 49 | local-declaration | 지역 변수를 선언합니다: var rejectedFiles = 0; |
| 49 | local-declaration | 지역 변수를 선언합니다: var rejectedRows = 0; |
| 49 | local-declaration | 지역 변수를 선언합니다: var unmeasured = 0; |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: rejectedFiles = 0 |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: rejectedRows = 0 |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: unmeasured = 0 |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: files.OrderByDescending(f => f.File.SavedAt) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: files.OrderByDescending(f => f.File.SavedAt) .ThenBy(f => f.File.FilePath, StringComparer.OrdinalIgnoreCase) |
| 50 | foreach | 컬렉션 요소를 순회합니다: foreach (var item in files.OrderByDescending(f => f.File.SavedAt) .ThenBy(f => f.File.FilePath, StringComparer.OrdinalIgnoreCase)) |
| 53 | local-declaration | 지역 변수를 선언합니다: var file = item.File; |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: file = item.File |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsSameFrame(frame, file) |
| 54 | continue | 다음 반복으로 진행합니다: continue; |
| 54 | if | 조건에 따라 분기합니다: if (!IsSameFrame(frame, file)) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RowKey(r.CellNo, r.ShotName, r.BeamNo > 0 ? r.BeamNo : file.BeamNo) |
| 55 | conditional-expression | 조건에 따라 결과식을 선택합니다: r.BeamNo > 0 ? r.BeamNo : file.BeamNo |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Rows.GroupBy(r => RowKey(r.CellNo, r.ShotName, r.BeamNo > 0 ? r.BeamNo : file.BeamNo), StringComparer.OrdinalIgnoreCase).Any(g => g.Count() > 1) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Rows.GroupBy(r => RowKey(r.CellNo, r.ShotName, r.BeamNo > 0 ? r.BeamNo : file.BeamNo), StringComparer.OrdinalIgnoreCase) |
| 55 | local-declaration | 지역 변수를 선언합니다: var duplicate = file.Rows.GroupBy(r => RowKey(r.CellNo, r.ShotName, r.BeamNo > 0 ? r.BeamNo : file.BeamNo), StringComparer.OrdinalIgnoreCase).Any(g => g.Count() > 1); |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: duplicate = file.Rows.GroupBy(r => RowKey(r.CellNo, r.ShotName, r.BeamNo > 0 ? r.BeamNo : file.BeamNo), StringComparer.OrdinalIgnoreCase).Any(g => g.Count() > 1) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Count() |
| 57 | continue | 다음 반복으로 진행합니다: continue; |
| 57 | if | 조건에 따라 분기합니다: if (duplicate) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Rows.OrderByDescending(r => r.SavedAt) |
| 58 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in file.Rows.OrderByDescending(r => r.SavedAt)) |
| 60 | if | 조건에 따라 분기합니다: if (row.Judge is "UNMEASURED" or "UNKNOWN" or "WAIT" or "미검사" &#124;&#124; row.ResultSource == "UNMEASURED") |
| 61 | continue | 다음 반복으로 진행합니다: continue; |
| 64 | continue | 다음 반복으로 진행합니다: continue; |
| 64 | if | 조건에 따라 분기합니다: if (row.ResultSource == "RETAINED") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RowKey(row.CellNo, row.ShotName, row.BeamNo > 0 ? row.BeamNo : file.BeamNo) |
| 65 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.BeamNo > 0 ? row.BeamNo : file.BeamNo |
| 65 | local-declaration | 지역 변수를 선언합니다: var key = RowKey(row.CellNo, row.ShotName, row.BeamNo > 0 ? row.BeamNo : file.BeamNo); |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: key = RowKey(row.CellNo, row.ShotName, row.BeamNo > 0 ? row.BeamNo : file.BeamNo) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.RecipeId.Equals(frame.RecipeId, StringComparison.OrdinalIgnoreCase) |
| 68 | if | 조건에 따라 분기합니다: if (!row.RecipeId.Equals(frame.RecipeId, StringComparison.OrdinalIgnoreCase) &#124;&#124; row.SavedAt < frame.EarliestSavedAt &#124;&#124; row.SavedAt > file.SavedAt &#124;&#124; !targets.TryGetValue(key, out var target) &#124;&#124; row.HeadNo != target.HeadNo &#124;&#124;…) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.TryGetValue(key, out var target) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(x) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(y) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(x - target.DesignX) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(y - target.DesignY) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(row.ErrorX) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(row.ErrorY) |
| 77 | continue | 다음 반복으로 진행합니다: continue; |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_IMPORTED_OBSERVATION(row, file.FilePath, item.Origin) |
| 78 | local-declaration | 지역 변수를 선언합니다: var observation = new ST_MANUAL_IMPORTED_OBSERVATION(row, file.FilePath, item.Origin); |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: observation = new ST_MANUAL_IMPORTED_OBSERVATION(row, file.FilePath, item.Origin) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: direct.TryGetValue(key, out var previous) |
| 79 | if | 조건에 따라 분기합니다: if (!direct.TryGetValue(key, out var previous) &#124;&#124; previous.Row.SavedAt < row.SavedAt) |
| 80 | assignment | 값을 대상에 대입합니다: direct[key] = observation |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(new ReadOnlyDictionary<string, ST_MANUAL_IMPORTED_OBSERVATION>(direct), rejectedFiles, rejectedRows, unmeasured) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReadOnlyDictionary<string, ST_MANUAL_IMPORTED_OBSERVATION>(direct) |
| 83 | return | 호출자에게 값 또는 제어를 반환합니다: return new(new ReadOnlyDictionary<string, ST_MANUAL_IMPORTED_OBSERVATION>(direct), rejectedFiles, rejectedRows, unmeasured); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Merge"]
 N0["L50 foreach"]
 M -->|포함| N0
 N1["L54 if"]
 N0 -->|포함| N1
 N2["L57 if"]
 N0 -->|포함| N2
 N3["L58 foreach"]
 N0 -->|포함| N3
 N4["L60 if"]
 N3 -->|포함| N4
 N5["L64 if"]
 N3 -->|포함| N5
 N6["L68 if"]
 N3 -->|포함| N6
 N7["L79 if"]
 N3 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Normalize` · L86–86

[Drilling.Common/Review/CManualInspectionResultProjection.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CManualInspectionResultProjection.cs#L86-L86)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.CManualInspectionResultProjection.Normalize(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/CManualInspectionResultProjection.cs:1539:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CManualInspectionResultProjection.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CManualInspectionResultProjection.cs#L31-L31) | Normalize | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 86 | new | resolved | string.String(char[]?) |
| 86 | value.Where(char.IsLetterOrDigit).Select(char.ToUpperInvariant).ToArray | resolved | char[] System.Collections.Generic.IEnumerable<char>.ToArray<char>() |
| 86 | value.Where(char.IsLetterOrDigit).Select | resolved | System.Collections.Generic.IEnumerable<char> System.Collections.Generic.IEnumerable<char>.Select<char, char>(System.Func<char, char>) |
| 86 | value.Where | resolved | System.Collections.Generic.IEnumerable<char> System.Collections.Generic.IEnumerable<char>.Where<char>(System.Func<char, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(value.Where(char.IsLetterOrDigit).Select(char.ToUpperInvariant).ToArray()) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Where(char.IsLetterOrDigit).Select(char.ToUpperInvariant).ToArray() |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Where(char.IsLetterOrDigit).Select(char.ToUpperInvariant) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Where(char.IsLetterOrDigit) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.Common/Review/CManualInspectionResultProjection.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
