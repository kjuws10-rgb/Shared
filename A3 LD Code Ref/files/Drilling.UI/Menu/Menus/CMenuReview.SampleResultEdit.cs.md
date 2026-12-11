# Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 4b1079e7130dc3cfc14db6d2ae338da6e615fe67567f0ae6513ff77352e02d2c |
| 파일 분류 | code |
| 원본 크기/행 | 31,977 bytes / 501 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/002b7439d3a1a75bd5cc.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CMenuReview | ClassDeclaration | 11–501 | CMenuReview |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| SampleResultFile | PropertyDeclaration | L13–13 | Drilling.Common.Review.CReviewResultFileBase? Drilling.UI.Menu.Menus.CMenuReview.SampleResultFile |
| get_SampleResultFile | GetAccessorDeclaration | L13–13 | Drilling.Common.Review.CReviewResultFileBase? Drilling.UI.Menu.Menus.CMenuReview.SampleResultFile.get |
| set_SampleResultFile | SetAccessorDeclaration | L13–13 | void Drilling.UI.Menu.Menus.CMenuReview.SampleResultFile.set |
| SampleResultDirectory | PropertyDeclaration | L14–14 | string Drilling.UI.Menu.Menus.CMenuReview.SampleResultDirectory |
| _sampleResultMotion | FieldDeclaration | L15–15 | Drilling.UI.Views.CSampleResultMotionProgress? Drilling.UI.Menu.Menus.CMenuReview._sampleResultMotion |
| SampleResultMotion | PropertyDeclaration | L16–16 | Drilling.UI.Views.CSampleResultMotionProgress? Drilling.UI.Menu.Menus.CMenuReview.SampleResultMotion |
| OpenSampleResultAsync | MethodDeclaration | L18–32 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Menu.Menus.CMenuReview.OpenSampleResultAsync(string?, string, string) |
| CalculateSampleOffsetPreviewAsync | MethodDeclaration | L34–84 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>> Drilling.UI.Menu.Menus.CMenuReview.CalculateSampleOffsetPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.ENSampleOffsetMethod, System.Threading.CancellationToken) |
| EditSampleResultAsync | MethodDeclaration | L86–107 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Menu.Menus.CMenuReview.EditSampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, double, double) |
| SetSampleResultJudgeAsync | MethodDeclaration | L109–131 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Menu.Menus.CMenuReview.SetSampleResultJudgeAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, string) |
| CopySampleResultAsync | MethodDeclaration | L133–162 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Menu.Menus.CMenuReview.CopySampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleReviewPointId, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, Drilling.UI.Views.ENSampleResultCopyAxes) |
| MoveSampleResultShotAsync | MethodDeclaration | L164–165 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuReview.MoveSampleResultShotAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleReviewPointId) |
| ReinspectSampleResultAsync | MethodDeclaration | L167–169 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Menu.Menus.CMenuReview.ReinspectSampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>) |
| FindSampleResultMarkAsync | MethodDeclaration | L171–172 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Menu.Menus.CMenuReview.FindSampleResultMarkAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleReviewPointId) |
| RunSampleResultMotionAsync | MethodDeclaration | L174–178 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Menu.Menus.CMenuReview.RunSampleResultMotionAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, bool, System.Func<bool, string, int, int?>?) |
| RunSampleResultInspectionAsync | MethodDeclaration | L180–359 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Menu.Menus.CMenuReview.RunSampleResultInspectionAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, Drilling.Common.Review.EN_ONE_SHOT_ACTION, System.Func<bool, string, int, int?>?) |
| RequireDirectlyInspectedShots | MethodDeclaration | L361–365 | void Drilling.UI.Menu.Menus.CMenuReview.RequireDirectlyInspectedShots(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>) |
| GetSampleResultMaxBeam | MethodDeclaration | L367–371 | int Drilling.UI.Menu.Menus.CMenuReview.GetSampleResultMaxBeam(Drilling.Common.Managers.ST_RECIPE_DEFINITION) |
| ReadSampleResult | MethodDeclaration | L373–436 | System.Threading.Tasks.Task<(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA Source, System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW> Rows, Drilling.UI.Views.CSampleReviewResultFrame Frame)> Drilling.UI.Menu.Menus.CMenuReview.ReadSampleResult(string, string, string, System.Threading.CancellationToken) |
| SampleResultType | MethodDeclaration | L438–454 | string Drilling.UI.Menu.Menus.CMenuReview.SampleResultType(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA) |
| DescribeSampleResultInspection | MethodDeclaration | L456–481 | string Drilling.UI.Menu.Menus.CMenuReview.DescribeSampleResultInspection(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, System.Collections.Generic.IReadOnlyList<int>) |
| MatchesResultGeometry | MethodDeclaration | L483–486 | bool Drilling.UI.Menu.Menus.CMenuReview.MatchesResultGeometry(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW, Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| MatchesStoredDesignCoordinate | MethodDeclaration | L489–490 | bool Drilling.UI.Menu.Menus.CMenuReview.MatchesStoredDesignCoordinate(double?, double, bool) |
| SampleResultCoordinateParameters | MethodDeclaration | L492–500 | System.Collections.Generic.Dictionary<string, string> Drilling.UI.Menu.Menus.CMenuReview.SampleResultCoordinateParameters(Drilling.Common.Managers.ST_RECIPE_DEFINITION) |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `SampleResultFile` · L13–13

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.CReviewResultFileBase? Drilling.UI.Menu.Menus.CMenuReview.SampleResultFile |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | Drilling.Common.Review.CReviewResultFileBase? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SampleResultFile` · L13–13

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.CReviewResultFileBase? Drilling.UI.Menu.Menus.CMenuReview.SampleResultFile.get |
| 접근/수식자 | Internal / get |
| 반환/값 타입 | Drilling.Common.Review.CReviewResultFileBase? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_SampleResultFile` · L13–13

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuReview.SampleResultFile.set |
| 접근/수식자 | Internal / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.Common.Review.CReviewResultFileBase? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SampleResultDirectory` · L14–14

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CMenuReview.SampleResultDirectory |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleResultMotion` · L15–15

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleResultMotionProgress? Drilling.UI.Menu.Menus.CMenuReview._sampleResultMotion |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleResultMotionProgress? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SampleResultMotion` · L16–16

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleResultMotionProgress? Drilling.UI.Menu.Menus.CMenuReview.SampleResultMotion |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Views.CSampleResultMotionProgress? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | Volatile.Read | resolved | Drilling.UI.Views.CSampleResultMotionProgress? System.Threading.Volatile.Read<Drilling.UI.Views.CSampleResultMotionProgress?>(ref readonly Drilling.UI.Views.CSampleResultMotionProgress?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref _sampleResultMotion) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OpenSampleResultAsync` · L18–32

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:18–32](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L18-L32)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Menu.Menus.CMenuReview.OpenSampleResultAsync(string?, string, string) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string? | None | False /  |
| recipeId | string | None | False /  |
| runId | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:106–106](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L106-L106) | OpenSampleResultAsync | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:130–130](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L130-L130) | OpenSampleResultAsync | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:161–161](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L161-L161) | OpenSampleResultAsync | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:334–334](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L334-L334) | OpenSampleResultAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 20 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 21 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 23 | store.ListCorrectionResults | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>> Drilling.Common.Review.CReviewResultFileBase.ListCorrectionResults(System.Threading.CancellationToken) · Drilling.Common/Review/CReviewManager.cs:4340 |
| 24 | catalog.FirstOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM? System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>.FirstOrDefault<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>(System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM, bool>) |
| 25 | item.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 28 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 30 | ReadSampleResult | resolved | System.Threading.Tasks.Task<(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA Source, System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW> Rows, Drilling.UI.Views.CSampleReviewResultFrame Frame)> Drilling.UI.Menu.Menus.CMenuReview.ReadSampleResult(string, string, string, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:373 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("검사 결과 저장소가 연결되지 않았습니다.") |
| 20 | local-declaration | 지역 변수를 선언합니다: var store = SampleResultFile ?? throw new InvalidOperationException("검사 결과 저장소가 연결되지 않았습니다."); |
| 20 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("검사 결과 저장소가 연결되지 않았습니다.") |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: store = SampleResultFile ?? throw new InvalidOperationException("검사 결과 저장소가 연결되지 않았습니다.") |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(path) |
| 21 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(path)) |
| 23 | await | 비동기 완료를 기다립니다: await store.ListCorrectionResults() |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.ListCorrectionResults() |
| 23 | local-declaration | 지역 변수를 선언합니다: var catalog = await store.ListCorrectionResults(); |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: catalog = await store.ListCorrectionResults() |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: catalog.FirstOrDefault(item => item.RecipeId.Equals(recipeId, StringComparison.OrdinalIgnoreCase) && item.ResultStatus == "COMPLETED" && item.ResultType != "BEAM_INSPECTION") |
| 24 | assignment | 값을 대상에 대입합니다: path = catalog.FirstOrDefault(item => item.RecipeId.Equals(recipeId, StringComparison.OrdinalIgnoreCase) && item.ResultStatus == "COMPLETED" && item.ResultType != "BEAM_INSPECTION")?.FilePath ?? throw new InvalidOperationException |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.RecipeId.Equals(recipeId, StringComparison.OrdinalIgnoreCase) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Recipe의 완료된 검사 결과가 없습니다.") |
| 28 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Recipe의 완료된 검사 결과가 없습니다.") |
| 30 | assignment | 값을 대상에 대입합니다: var (_, _, frame) = await ReadSampleResult(path, recipeId, runId) |
| 30 | await | 비동기 완료를 기다립니다: await ReadSampleResult(path, recipeId, runId) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSampleResult(path, recipeId, runId) |
| 31 | return | 호출자에게 값 또는 제어를 반환합니다: return frame; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OpenSampleResultAsync"]
 N0["L21 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CalculateSampleOffsetPreviewAsync` · L34–84

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:34–84](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L34-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>> Drilling.UI.Menu.Menus.CMenuReview.CalculateSampleOffsetPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.ENSampleOffsetMethod, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| method | Drilling.UI.Views.ENSampleOffsetMethod | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 38 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 39 | frame.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 40 | frame.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 40 | _selectedRecipeIdProvider | resolved · 동적 구현 선택 가능 | string System.Func<string>.Invoke() |
| 41 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 43 | Task.Run<IReadOnlyDictionary<CSampleReviewPointId, CManualInspectionUiOffset>> | resolved | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>> System.Threading.Tasks.Task.Run<System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>>(System.Func<System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>>, System.Threading.CancellationToken) |
| 45 | plan.Points.Where(IsSampleReviewTarget).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ToArray<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 45 | plan.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Where<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 46 | new List<ST_REVIEW_PLAN_POINT> | resolved | System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.List() |
| 49 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 50 | frame.Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 50 | new | resolved | Drilling.UI.Views.CSampleReviewPointId.CSampleReviewPointId(int, int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:30 |
| 51 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 51 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 53 | measured.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Add(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| 57 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 58 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 62 | CReviewManager.CalculateFineOffsets | candidate | OverloadResolutionFailure |
| 69 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 71 | measured.GroupBy(point => (point.HeadNo, scope == EN_REVIEW_CORRECTION_SCOPE.HeadCell ? point.CellNo : 0)) .Any | resolved | bool System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int HeadNo, int), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.Any<System.Linq.IGrouping<(int HeadNo, int), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>(System.Func<System.Linq.IGrouping<(int HeadNo, int), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, bool>) |
| 71 | measured.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int HeadNo, int), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.GroupBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int HeadNo, int)>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int HeadNo, int)>) |
| 72 | group.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Count<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 73 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 74 | new | resolved | Drilling.Common.Review.ST_REVIEW_CORRECTION_PLAN.ST_REVIEW_CORRECTION_PLAN(Drilling.Common.Review.EN_REVIEW_CORRECTION_RULE, Drilling.Common.Review.EN_REVIEW_CORRECTION_SCOPE, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE, int) · Drilling.Common/Review/CReviewManager.cs:4220 |
| 75 | CReviewManager.ProjectCorrectionRows(rough, measured) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_FINE_OFFSET_DELTA> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.Common.Review.ST_FINE_OFFSET_DELTA>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.Common.Review.ST_FINE_OFFSET_DELTA>) |
| 75 | CReviewManager.ProjectCorrectionRows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | new ST_FINE_OFFSET_DELTA | resolved | Drilling.Common.Review.ST_FINE_OFFSET_DELTA.ST_FINE_OFFSET_DELTA(Drilling.Common.Review.ST_REVIEW_PLAN_POINT, double, double) · Drilling.Common/Review/CReviewManager.cs:3753 |
| 78 | measured.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_FINE_OFFSET_DELTA> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.Common.Review.ST_FINE_OFFSET_DELTA>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.Common.Review.ST_FINE_OFFSET_DELTA>) |
| 78 | new ST_FINE_OFFSET_DELTA | resolved | Drilling.Common.Review.ST_FINE_OFFSET_DELTA.ST_FINE_OFFSET_DELTA(Drilling.Common.Review.ST_REVIEW_PLAN_POINT, double, double) · Drilling.Common/Review/CReviewManager.cs:3753 |
| 80 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 81 | deltas.ToDictionary | resolved | System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_FINE_OFFSET_DELTA>.ToDictionary<Drilling.Common.Review.ST_FINE_OFFSET_DELTA, Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>(System.Func<Drilling.Common.Review.ST_FINE_OFFSET_DELTA, Drilling.UI.Views.CSampleReviewPointId>, System.Func<Drilling.Common.Review.ST_FINE_OFFSET_DELTA, Drilling.UI.Views.CManualInspectionUiOffset>) |
| 81 | new CSampleReviewPointId | resolved | Drilling.UI.Views.CSampleReviewPointId.CSampleReviewPointId(int, int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:30 |
| 82 | new CManualInspectionUiOffset | resolved | Drilling.UI.Views.CManualInspectionUiOffset.CManualInspectionUiOffset(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:28 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 37 | if | 조건에 따라 분기합니다: if (method != frame.NativeOffsetMethod) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("이 검사 결과에서 사용할 수 없는 계산 방식입니다.") |
| 38 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("이 검사 결과에서 사용할 수 없는 계산 방식입니다."); |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.RecipeId.Equals(plan.RecipeId, StringComparison.OrdinalIgnoreCase) |
| 39 | if | 조건에 따라 분기합니다: if (_lastAllPlan is not { } plan &#124;&#124; !frame.RecipeId.Equals(plan.RecipeId, StringComparison.OrdinalIgnoreCase) &#124;&#124; !frame.RecipeId.Equals(_selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase)) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.RecipeId.Equals(_selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selectedRecipeIdProvider() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Recipe의 검사 결과를 다시 열어 주세요.") |
| 41 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Recipe의 검사 결과를 다시 열어 주세요."); |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run<IReadOnlyDictionary<CSampleReviewPointId, CManualInspectionUiOffset>>(() => { var targets = plan.Points.Where(IsSampleReviewTarget).ToArray(); var measured = new List<ST_REVIEW_PLAN_POINT>(); foreach (var point … |
| 43 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.Run<IReadOnlyDictionary<CSampleReviewPointId, CManualInspectionUiOffset>>(() => { var targets = plan.Points.Where(IsSampleReviewTarget).ToArray(); var measured = new List<ST_REVIEW_PLAN_POINT>(); foreach (var point in  |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(IsSampleReviewTarget).ToArray() |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(IsSampleReviewTarget) |
| 45 | local-declaration | 지역 변수를 선언합니다: var targets = plan.Points.Where(IsSampleReviewTarget).ToArray(); |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: targets = plan.Points.Where(IsSampleReviewTarget).ToArray() |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_REVIEW_PLAN_POINT>() |
| 46 | local-declaration | 지역 변수를 선언합니다: var measured = new List<ST_REVIEW_PLAN_POINT>(); |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: measured = new List<ST_REVIEW_PLAN_POINT>() |
| 47 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in targets) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Shots.GetValueOrDefault(new(point.CellNo, point.ShotNo, point.HeadNo)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.CellNo, point.ShotNo, point.HeadNo) |
| 50 | if | 조건에 따라 분기합니다: if (frame.Shots.GetValueOrDefault(new(point.CellNo, point.ShotNo, point.HeadNo)) is not { Judge: "OK", XUm: double x, YUm: double y } &#124;&#124; !double.IsFinite(x) &#124;&#124; !double.IsFinite(y)) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(x) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(y) |
| 51 | continue | 다음 반복으로 진행합니다: continue; |
| 53 | assignment | 값을 대상에 대입합니다: Judge = "OK" |
| 53 | assignment | 값을 대상에 대입합니다: State = EN_REVIEW_POINT_STATE.Ok |
| 53 | assignment | 값을 대상에 대입합니다: ErrorX = x / 1000 |
| 53 | assignment | 값을 대상에 대입합니다: ErrorY = y / 1000 |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measured.Add(point with { Judge = "OK", State = EN_REVIEW_POINT_STATE.Ok, ErrorX = x / 1000, ErrorY = y / 1000 }) |
| 56 | if | 조건에 따라 분기합니다: if (method == ENSampleOffsetMethod.Fine && measured.Count != frame.Shots.Count) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("FINE 보간은 유효한 OK 결과만 있을 때 가능합니다. 검사 결과를 확인하고 수정하거나 재검사해 주세요.") |
| 57 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("FINE 보간은 유효한 OK 결과만 있을 때 가능합니다. 검사 결과를 확인하고 수정하거나 재검사해 주세요."); |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Offset을 계산할 OK SHOT이 없습니다.") |
| 58 | if | 조건에 따라 분기합니다: if (measured.Count == 0) |
| 58 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Offset을 계산할 OK SHOT이 없습니다."); |
| 60 | local-declaration | 지역 변수를 선언합니다: IEnumerable<ST_FINE_OFFSET_DELTA> deltas; |
| 61 | if | 조건에 따라 분기합니다: if (method == ENSampleOffsetMethod.Fine) |
| 62 | assignment | 값을 대상에 대입합니다: deltas = CReviewManager.CalculateFineOffsets(targets, measured, EN_VISION_FLIP_TYPE.Normal) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewManager.CalculateFineOffsets(targets, measured, EN_VISION_FLIP_TYPE.Normal) |
| 63 | else | 앞 조건이 거짓인 경로입니다: else |
| 63 | if | 조건에 따라 분기합니다: if (method == ENSampleOffsetMethod.Rough) |
| 65 | local-declaration | 지역 변수를 선언합니다: var scope = frame.RoughScope switch { "HEAD" => EN_REVIEW_CORRECTION_SCOPE.Head, "HEAD_CELL" => EN_REVIEW_CORRECTION_SCOPE.HeadCell, _ => throw new InvalidDataException("ROUGH 결과에 HEAD 또는 HEAD + CELL 기준이 없습니다.") }; |
| 65 | switch-expression | 값별 결과식을 선택합니다: frame.RoughScope switch { "HEAD" => EN_REVIEW_CORRECTION_SCOPE.Head, "HEAD_CELL" => EN_REVIEW_CORRECTION_SCOPE.HeadCell, _ => throw new InvalidDataException("ROUGH 결과에 HEAD 또는 HEAD + CELL 기준이 없습니다.") } |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: scope = frame.RoughScope switch { "HEAD" => EN_REVIEW_CORRECTION_SCOPE.Head, "HEAD_CELL" => EN_REVIEW_CORRECTION_SCOPE.HeadCell, _ => throw new InvalidDataException("ROUGH 결과에 HEAD 또는 HEAD + CELL 기준이 없습니다.") } |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("ROUGH 결과에 HEAD 또는 HEAD + CELL 기준이 없습니다.") |
| 69 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("ROUGH 결과에 HEAD 또는 HEAD + CELL 기준이 없습니다.") |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measured.GroupBy(point => (point.HeadNo, scope == EN_REVIEW_CORRECTION_SCOPE.HeadCell ? point.CellNo : 0)) |
| 71 | conditional-expression | 조건에 따라 결과식을 선택합니다: scope == EN_REVIEW_CORRECTION_SCOPE.HeadCell ? point.CellNo : 0 |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measured.GroupBy(point => (point.HeadNo, scope == EN_REVIEW_CORRECTION_SCOPE.HeadCell ? point.CellNo : 0)) .Any(group => group.Count() > 1) |
| 71 | if | 조건에 따라 분기합니다: if (measured.GroupBy(point => (point.HeadNo, scope == EN_REVIEW_CORRECTION_SCOPE.HeadCell ? point.CellNo : 0)) .Any(group => group.Count() > 1)) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Count() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("ROUGH 적용 범위에 기준 SHOT이 여러 개 있습니다. 검사 결과와 HEAD/CELL 기준을 확인해 주세요.") |
| 73 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("ROUGH 적용 범위에 기준 SHOT이 여러 개 있습니다. 검사 결과와 HEAD/CELL 기준을 확인해 주세요."); |
| 74 | assignment | 값을 대상에 대입합니다: CorrectionPlan = new(EN_REVIEW_CORRECTION_RULE.Rough, scope, targets) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(EN_REVIEW_CORRECTION_RULE.Rough, scope, targets) |
| 74 | local-declaration | 지역 변수를 선언합니다: var rough = plan with { CorrectionPlan = new(EN_REVIEW_CORRECTION_RULE.Rough, scope, targets) }; |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: rough = plan with { CorrectionPlan = new(EN_REVIEW_CORRECTION_RULE.Rough, scope, targets) } |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewManager.ProjectCorrectionRows(rough, measured) |
| 75 | assignment | 값을 대상에 대입합니다: deltas = CReviewManager.ProjectCorrectionRows(rough, measured) .Select(point => new ST_FINE_OFFSET_DELTA(point, point.ErrorX, point.ErrorY)) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewManager.ProjectCorrectionRows(rough, measured) .Select(point => new ST_FINE_OFFSET_DELTA(point, point.ErrorX, point.ErrorY)) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_FINE_OFFSET_DELTA(point, point.ErrorX, point.ErrorY) |
| 78 | assignment | 값을 대상에 대입합니다: deltas = measured.Select(point => new ST_FINE_OFFSET_DELTA(point, point.ErrorX, point.ErrorY)) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measured.Select(point => new ST_FINE_OFFSET_DELTA(point, point.ErrorX, point.ErrorY)) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_FINE_OFFSET_DELTA(point, point.ErrorX, point.ErrorY) |
| 78 | else | 앞 조건이 거짓인 경로입니다: else |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSampleReviewPointId(delta.Shot.CellNo, delta.Shot.ShotNo, delta.Shot.HeadNo) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: deltas.ToDictionary(delta => new CSampleReviewPointId(delta.Shot.CellNo, delta.Shot.ShotNo, delta.Shot.HeadNo), delta => new CManualInspectionUiOffset(delta.X * 1000, delta.Y * 1000)) |
| 81 | return | 호출자에게 값 또는 제어를 반환합니다: return deltas.ToDictionary(delta => new CSampleReviewPointId(delta.Shot.CellNo, delta.Shot.ShotNo, delta.Shot.HeadNo), delta => new CManualInspectionUiOffset(delta.X * 1000, delta.Y * 1000)); |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiOffset(delta.X * 1000, delta.Y * 1000) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CalculateSampleOffsetPreviewAsync"]
 N0["L37 if"]
 M -->|포함| N0
 N1["L39 if"]
 M -->|포함| N1
 N2["L47 foreach"]
 M -->|포함| N2
 N3["L50 if"]
 N2 -->|포함| N3
 N4["L56 if"]
 M -->|포함| N4
 N5["L58 if"]
 M -->|포함| N5
 N6["L61 if"]
 M -->|포함| N6
 N7["L63 else"]
 N6 -->|포함| N7
 N8["L63 if"]
 N6 -->|포함| N8
 N9["L65 switch-expression"]
 N7 -->|포함| N9
 N10["L71 if"]
 N7 -->|포함| N10
 N11["L78 else"]
 N7 -->|포함| N11
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EditSampleResultAsync` · L86–107

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:86–107](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L86-L107)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Menu.Menus.CMenuReview.EditSampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, double, double) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| points | System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId> | None | False /  |
| xMm | double | None | False /  |
| yMm | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 89 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 89 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 90 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?) |
| 92 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?, string?) |
| 92 | nameof | unresolved | None |
| 93 | ReadSampleResult | resolved | System.Threading.Tasks.Task<(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA Source, System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW> Rows, Drilling.UI.Views.CSampleReviewResultFrame Frame)> Drilling.UI.Menu.Menus.CMenuReview.ReadSampleResult(string, string, string, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:373 |
| 94 | RequireDirectlyInspectedShots | resolved | void Drilling.UI.Menu.Menus.CMenuReview.RequireDirectlyInspectedShots(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:361 |
| 95 | SampleResultCoordinateParameters | resolved | System.Collections.Generic.Dictionary<string, string> Drilling.UI.Menu.Menus.CMenuReview.SampleResultCoordinateParameters(Drilling.Common.Managers.ST_RECIPE_DEFINITION) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:492 |
| 96 | CScannerAxisTransform.ReadStageDirection | resolved | double Drilling.Common.Recipe.CScannerAxisTransform.ReadStageDirection(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1279 |
| 97 | points.Distinct().Select(point => { if (!rows.TryGetValue(point, out var row)) throw new InvalidOperationException("결과 파일에서 선택한 SHOT을 찾을 수 없습니다."); return new ST_REVIEW_RESULT_EDIT_UPDATE(row.CellNo, row.ShotKey, row.ShotName, loaded.GetShotBeam(point), xMm, stageY, row.Judge); }).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE>.ToArray<Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE>() |
| 97 | points.Distinct().Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Select<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE>(System.Func<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE>) |
| 97 | points.Distinct | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Distinct<Drilling.UI.Views.CSampleReviewPointId>() |
| 99 | rows.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.TryGetValue(Drilling.UI.Views.CSampleReviewPointId, out Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW) |
| 100 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 101 | new ST_REVIEW_RESULT_EDIT_UPDATE | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE.ST_REVIEW_RESULT_EDIT_UPDATE(int, string, string, int, double, double, string) · Drilling.Common/Review/CReviewManager.cs:4289 |
| 102 | loaded.GetShotBeam | resolved | int Drilling.UI.Views.CSampleReviewResultFrame.GetShotBeam(Drilling.UI.Views.CSampleReviewPointId) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:63 |
| 105 | Task.Run | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task.Run<string>(System.Func<System.Threading.Tasks.Task<string>?>) |
| 105 | store.SaveEditedRevision | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string> Drilling.Common.Review.CReviewResultFileBase.SaveEditedRevision(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE>, System.DateTimeOffset, System.Threading.CancellationToken) · Drilling.Common/Review/CReviewManager.cs:4335 |
| 106 | OpenSampleResultAsync | resolved | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Menu.Menus.CMenuReview.OpenSampleResultAsync(string?, string, string) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:18 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(xMm) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(yMm) |
| 89 | if | 조건에 따라 분기합니다: if (!double.IsFinite(xMm) &#124;&#124; !double.IsFinite(yMm)) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("결과값을 유효한 숫자로 입력해 주세요.") |
| 90 | throw | 예외를 발생/전달합니다: throw new ArgumentException("결과값을 유효한 숫자로 입력해 주세요."); |
| 91 | if | 조건에 따라 분기합니다: if (points.Count == 0) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("결과값을 수정할 SHOT을 선택해 주세요.", nameof(points)) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(points) |
| 92 | throw | 예외를 발생/전달합니다: throw new ArgumentException("결과값을 수정할 SHOT을 선택해 주세요.", nameof(points)); |
| 93 | assignment | 값을 대상에 대입합니다: var (source, rows, loaded) = await ReadSampleResult(frame.FilePath, frame.RecipeId, frame.RunId) |
| 93 | await | 비동기 완료를 기다립니다: await ReadSampleResult(frame.FilePath, frame.RecipeId, frame.RunId) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSampleResult(frame.FilePath, frame.RecipeId, frame.RunId) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireDirectlyInspectedShots(loaded, points) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleResultCoordinateParameters(_lastRecipe!) |
| 95 | local-declaration | 지역 변수를 선언합니다: var parameters = SampleResultCoordinateParameters(_lastRecipe!); |
| 95 | variable-initializer | 변수의 초기값을 지정합니다: parameters = SampleResultCoordinateParameters(_lastRecipe!) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisTransform.ReadStageDirection(parameters) |
| 96 | local-declaration | 지역 변수를 선언합니다: var stageY = yMm * CScannerAxisTransform.ReadStageDirection(parameters); |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: stageY = yMm * CScannerAxisTransform.ReadStageDirection(parameters) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Distinct() |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Distinct().Select(point => { if (!rows.TryGetValue(point, out var row)) throw new InvalidOperationException("결과 파일에서 선택한 SHOT을 찾을 수 없습니다."); return new ST_REVIEW_RESULT_EDIT_UPDATE(row.CellNo, row.ShotKey, row.Sho… |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Distinct().Select(point => { if (!rows.TryGetValue(point, out var row)) throw new InvalidOperationException("결과 파일에서 선택한 SHOT을 찾을 수 없습니다."); return new ST_REVIEW_RESULT_EDIT_UPDATE(row.CellNo, row.ShotKey, row.Sho… |
| 97 | local-declaration | 지역 변수를 선언합니다: var updates = points.Distinct().Select(point => { if (!rows.TryGetValue(point, out var row)) throw new InvalidOperationException("결과 파일에서 선택한 SHOT을 찾을 수 없습니다."); return new ST_REVIEW_RESULT_EDIT_UPDATE(row.CellNo, row.ShotKey, row |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: updates = points.Distinct().Select(point => { if (!rows.TryGetValue(point, out var row)) throw new InvalidOperationException("결과 파일에서 선택한 SHOT을 찾을 수 없습니다."); return new ST_REVIEW_RESULT_EDIT_UPDATE(row.CellNo, row.ShotKey, row.Sho |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.TryGetValue(point, out var row) |
| 99 | if | 조건에 따라 분기합니다: if (!rows.TryGetValue(point, out var row)) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("결과 파일에서 선택한 SHOT을 찾을 수 없습니다.") |
| 100 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("결과 파일에서 선택한 SHOT을 찾을 수 없습니다."); |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_RESULT_EDIT_UPDATE(row.CellNo, row.ShotKey, row.ShotName, loaded.GetShotBeam(point), xMm, stageY, row.Judge) |
| 101 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_REVIEW_RESULT_EDIT_UPDATE(row.CellNo, row.ShotKey, row.ShotName, loaded.GetShotBeam(point), xMm, stageY, row.Judge); |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.GetShotBeam(point) |
| 104 | local-declaration | 지역 변수를 선언합니다: var store = SampleResultFile!; |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: store = SampleResultFile! |
| 105 | await | 비동기 완료를 기다립니다: await Task.Run(() => store.SaveEditedRevision(source, updates, DateTimeOffset.Now)) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => store.SaveEditedRevision(source, updates, DateTimeOffset.Now)) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.SaveEditedRevision(source, updates, DateTimeOffset.Now) |
| 105 | local-declaration | 지역 변수를 선언합니다: var path = await Task.Run(() => store.SaveEditedRevision(source, updates, DateTimeOffset.Now)); |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: path = await Task.Run(() => store.SaveEditedRevision(source, updates, DateTimeOffset.Now)) |
| 106 | await | 비동기 완료를 기다립니다: await OpenSampleResultAsync(path, frame.RecipeId, frame.RunId) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenSampleResultAsync(path, frame.RecipeId, frame.RunId) |
| 106 | return | 호출자에게 값 또는 제어를 반환합니다: return await OpenSampleResultAsync(path, frame.RecipeId, frame.RunId); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EditSampleResultAsync"]
 N0["L89 if"]
 M -->|포함| N0
 N1["L91 if"]
 M -->|포함| N1
 N2["L99 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetSampleResultJudgeAsync` · L109–131

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:109–131](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L109-L131)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Menu.Menus.CMenuReview.SetSampleResultJudgeAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, string) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| points | System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId> | None | False /  |
| judge | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 113 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?, string?) |
| 113 | nameof | unresolved | None |
| 114 | ReadSampleResult | resolved | System.Threading.Tasks.Task<(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA Source, System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW> Rows, Drilling.UI.Views.CSampleReviewResultFrame Frame)> Drilling.UI.Menu.Menus.CMenuReview.ReadSampleResult(string, string, string, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:373 |
| 115 | new List<ST_REVIEW_RESULT_JUDGE_UPDATE> | resolved | System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_JUDGE_UPDATE>.List() |
| 116 | RequireDirectlyInspectedShots | resolved | void Drilling.UI.Menu.Menus.CMenuReview.RequireDirectlyInspectedShots(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:361 |
| 117 | points.Distinct | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Distinct<Drilling.UI.Views.CSampleReviewPointId>() |
| 119 | rows.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.TryGetValue(Drilling.UI.Views.CSampleReviewPointId, out Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW) |
| 120 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 122 | loaded.Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 123 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 123 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 124 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 125 | updates.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_JUDGE_UPDATE>.Add(Drilling.Common.Review.ST_REVIEW_RESULT_JUDGE_UPDATE) |
| 125 | new | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_JUDGE_UPDATE.ST_REVIEW_RESULT_JUDGE_UPDATE(int, string, string, int, string) · Drilling.Common/Review/CReviewManager.cs:4298 |
| 125 | loaded.GetShotBeam | resolved | int Drilling.UI.Views.CSampleReviewResultFrame.GetShotBeam(Drilling.UI.Views.CSampleReviewPointId) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:63 |
| 129 | Task.Run | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task.Run<string>(System.Func<System.Threading.Tasks.Task<string>?>) |
| 129 | store.SaveJudgeRevision | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string> Drilling.Common.Review.CReviewResultFileBase.SaveJudgeRevision(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_JUDGE_UPDATE>, System.DateTimeOffset, System.Threading.CancellationToken) · Drilling.Common/Review/CReviewManager.cs:4336 |
| 130 | OpenSampleResultAsync | resolved | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Menu.Menus.CMenuReview.OpenSampleResultAsync(string?, string, string) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:18 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 112 | if | 조건에 따라 분기합니다: if (judge is not ("OK" or "NG")) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("OK 또는 NG를 선택해 주세요.", nameof(judge)) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(judge) |
| 113 | throw | 예외를 발생/전달합니다: throw new ArgumentException("OK 또는 NG를 선택해 주세요.", nameof(judge)); |
| 114 | assignment | 값을 대상에 대입합니다: var (source, rows, loaded) = await ReadSampleResult(frame.FilePath, frame.RecipeId, frame.RunId) |
| 114 | await | 비동기 완료를 기다립니다: await ReadSampleResult(frame.FilePath, frame.RecipeId, frame.RunId) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSampleResult(frame.FilePath, frame.RecipeId, frame.RunId) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_REVIEW_RESULT_JUDGE_UPDATE>() |
| 115 | local-declaration | 지역 변수를 선언합니다: var updates = new List<ST_REVIEW_RESULT_JUDGE_UPDATE>(); |
| 115 | variable-initializer | 변수의 초기값을 지정합니다: updates = new List<ST_REVIEW_RESULT_JUDGE_UPDATE>() |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireDirectlyInspectedShots(loaded, points) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Distinct() |
| 117 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in points.Distinct()) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.TryGetValue(point, out var row) |
| 119 | if | 조건에 따라 분기합니다: if (!rows.TryGetValue(point, out var row)) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("판정을 변경할 SHOT을 결과 파일에서 찾을 수 없습니다.") |
| 120 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("판정을 변경할 SHOT을 결과 파일에서 찾을 수 없습니다."); |
| 121 | continue | 다음 반복으로 진행합니다: continue; |
| 121 | if | 조건에 따라 분기합니다: if (row.Judge == judge) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.Shots.GetValueOrDefault(point) |
| 122 | local-declaration | 지역 변수를 선언합니다: var measurement = loaded.Shots.GetValueOrDefault(point); |
| 122 | variable-initializer | 변수의 초기값을 지정합니다: measurement = loaded.Shots.GetValueOrDefault(point) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(measurement?.XUm) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(measurement?.YUm) |
| 123 | if | 조건에 따라 분기합니다: if (judge == "OK" && (!CManualInspectionUiPoint.Finite(measurement?.XUm) &#124;&#124; !CManualInspectionUiPoint.Finite(measurement?.YUm))) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("X/Y 값이 없는 SHOT은 결과값을 먼저 입력해 주세요.") |
| 124 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("X/Y 값이 없는 SHOT은 결과값을 먼저 입력해 주세요."); |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: updates.Add(new(row.CellNo, row.ShotKey, row.ShotName, loaded.GetShotBeam(point), judge)) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(row.CellNo, row.ShotKey, row.ShotName, loaded.GetShotBeam(point), judge) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.GetShotBeam(point) |
| 127 | if | 조건에 따라 분기합니다: if (updates.Count == 0) |
| 127 | return | 호출자에게 값 또는 제어를 반환합니다: return loaded; |
| 128 | local-declaration | 지역 변수를 선언합니다: var store = SampleResultFile!; |
| 128 | variable-initializer | 변수의 초기값을 지정합니다: store = SampleResultFile! |
| 129 | await | 비동기 완료를 기다립니다: await Task.Run(() => store.SaveJudgeRevision(source, updates, DateTimeOffset.Now)) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => store.SaveJudgeRevision(source, updates, DateTimeOffset.Now)) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.SaveJudgeRevision(source, updates, DateTimeOffset.Now) |
| 129 | local-declaration | 지역 변수를 선언합니다: var path = await Task.Run(() => store.SaveJudgeRevision(source, updates, DateTimeOffset.Now)); |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: path = await Task.Run(() => store.SaveJudgeRevision(source, updates, DateTimeOffset.Now)) |
| 130 | await | 비동기 완료를 기다립니다: await OpenSampleResultAsync(path, frame.RecipeId, frame.RunId) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenSampleResultAsync(path, frame.RecipeId, frame.RunId) |
| 130 | return | 호출자에게 값 또는 제어를 반환합니다: return await OpenSampleResultAsync(path, frame.RecipeId, frame.RunId); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetSampleResultJudgeAsync"]
 N0["L112 if"]
 M -->|포함| N0
 N1["L117 foreach"]
 M -->|포함| N1
 N2["L119 if"]
 N1 -->|포함| N2
 N3["L121 if"]
 N1 -->|포함| N3
 N4["L123 if"]
 N1 -->|포함| N4
 N5["L127 if"]
 M -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CopySampleResultAsync` · L133–162

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:133–162](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L133-L162)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Menu.Menus.CMenuReview.CopySampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleReviewPointId, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, Drilling.UI.Views.ENSampleResultCopyAxes) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| reference | Drilling.UI.Views.CSampleReviewPointId | None | False /  |
| targets | System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId> | None | False /  |
| axes | Drilling.UI.Views.ENSampleResultCopyAxes | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 136 | Enum.IsDefined | resolved | bool System.Enum.IsDefined<Drilling.UI.Views.ENSampleResultCopyAxes>(Drilling.UI.Views.ENSampleResultCopyAxes) |
| 137 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?) |
| 137 | nameof | unresolved | None |
| 138 | ReadSampleResult | resolved | System.Threading.Tasks.Task<(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA Source, System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW> Rows, Drilling.UI.Views.CSampleReviewResultFrame Frame)> Drilling.UI.Menu.Menus.CMenuReview.ReadSampleResult(string, string, string, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:373 |
| 139 | RequireDirectlyInspectedShots | resolved | void Drilling.UI.Menu.Menus.CMenuReview.RequireDirectlyInspectedShots(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:361 |
| 139 | targets.Append | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Append<Drilling.UI.Views.CSampleReviewPointId>(Drilling.UI.Views.CSampleReviewPointId) |
| 140 | rows.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.TryGetValue(Drilling.UI.Views.CSampleReviewPointId, out Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW) |
| 141 | loaded.Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 142 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 142 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 143 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 144 | targets.Where(target => target != reference).Distinct().Select(target => { if (!rows.TryGetValue(target, out var row)) throw new InvalidOperationException("복사할 SHOT을 결과 파일에서 찾을 수 없습니다."); var measurement = loaded.Shots.GetValueOrDefault(target); if (axes == ENSampleResultCopyAxes.X && !CManualInspectionUiPoint.Finite(measurement?.YUm) &#124;&#124; axes == EN… | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE>.ToArray<Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE>() |
| 144 | targets.Where(target => target != reference).Distinct().Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Select<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE>(System.Func<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE>) |
| 144 | targets.Where(target => target != reference).Distinct | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Distinct<Drilling.UI.Views.CSampleReviewPointId>() |
| 144 | targets.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Where<Drilling.UI.Views.CSampleReviewPointId>(System.Func<Drilling.UI.Views.CSampleReviewPointId, bool>) |
| 146 | rows.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.TryGetValue(Drilling.UI.Views.CSampleReviewPointId, out Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW) |
| 147 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 148 | loaded.Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 149 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 150 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 151 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 152 | new ST_REVIEW_RESULT_EDIT_UPDATE | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE.ST_REVIEW_RESULT_EDIT_UPDATE(int, string, string, int, double, double, string) · Drilling.Common/Review/CReviewManager.cs:4289 |
| 152 | loaded.GetShotBeam | resolved | int Drilling.UI.Views.CSampleReviewResultFrame.GetShotBeam(Drilling.UI.Views.CSampleReviewPointId) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:63 |
| 158 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 160 | Task.Run | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task.Run<string>(System.Func<System.Threading.Tasks.Task<string>?>) |
| 160 | store.SaveEditedRevision | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string> Drilling.Common.Review.CReviewResultFileBase.SaveEditedRevision(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE>, System.DateTimeOffset, System.Threading.CancellationToken) · Drilling.Common/Review/CReviewManager.cs:4335 |
| 161 | OpenSampleResultAsync | resolved | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Menu.Menus.CMenuReview.OpenSampleResultAsync(string?, string, string) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:18 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enum.IsDefined(axes) |
| 136 | if | 조건에 따라 분기합니다: if (!Enum.IsDefined(axes)) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(axes)) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(axes) |
| 137 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(axes)); |
| 138 | assignment | 값을 대상에 대입합니다: var (source, rows, loaded) = await ReadSampleResult(frame.FilePath, frame.RecipeId, frame.RunId) |
| 138 | await | 비동기 완료를 기다립니다: await ReadSampleResult(frame.FilePath, frame.RecipeId, frame.RunId) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSampleResult(frame.FilePath, frame.RecipeId, frame.RunId) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireDirectlyInspectedShots(loaded, targets.Append(reference)) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Append(reference) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.TryGetValue(reference, out var referenceRow) |
| 140 | if | 조건에 따라 분기합니다: if (!rows.TryGetValue(reference, out var referenceRow) &#124;&#124; loaded.Shots.GetValueOrDefault(reference) is not { XUm: double x, YUm: double y } &#124;&#124; !double.IsFinite(x) &#124;&#124; !double.IsFinite(y)) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.Shots.GetValueOrDefault(reference) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(x) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(y) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("복사 기준 SHOT에 유효한 X/Y 값이 없습니다.") |
| 143 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("복사 기준 SHOT에 유효한 X/Y 값이 없습니다."); |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Where(target => target != reference).Distinct() |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Where(target => target != reference) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Where(target => target != reference).Distinct().Select(target => { if (!rows.TryGetValue(target, out var row)) throw new InvalidOperationException("복사할 SHOT을 결과 파일에서 찾을 수 없습니다."); var measurement = loaded.Shots.G… |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Where(target => target != reference).Distinct().Select(target => { if (!rows.TryGetValue(target, out var row)) throw new InvalidOperationException("복사할 SHOT을 결과 파일에서 찾을 수 없습니다."); var measurement = loaded.Shots.G… |
| 144 | local-declaration | 지역 변수를 선언합니다: var updates = targets.Where(target => target != reference).Distinct().Select(target => { if (!rows.TryGetValue(target, out var row)) throw new InvalidOperationException("복사할 SHOT을 결과 파일에서 찾을 수 없습니다."); var measurement = loaded.Sho |
| 144 | variable-initializer | 변수의 초기값을 지정합니다: updates = targets.Where(target => target != reference).Distinct().Select(target => { if (!rows.TryGetValue(target, out var row)) throw new InvalidOperationException("복사할 SHOT을 결과 파일에서 찾을 수 없습니다."); var measurement = loaded.Shots.G |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.TryGetValue(target, out var row) |
| 146 | if | 조건에 따라 분기합니다: if (!rows.TryGetValue(target, out var row)) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("복사할 SHOT을 결과 파일에서 찾을 수 없습니다.") |
| 147 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("복사할 SHOT을 결과 파일에서 찾을 수 없습니다."); |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.Shots.GetValueOrDefault(target) |
| 148 | local-declaration | 지역 변수를 선언합니다: var measurement = loaded.Shots.GetValueOrDefault(target); |
| 148 | variable-initializer | 변수의 초기값을 지정합니다: measurement = loaded.Shots.GetValueOrDefault(target) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(measurement?.YUm) |
| 149 | if | 조건에 따라 분기합니다: if (axes == ENSampleResultCopyAxes.X && !CManualInspectionUiPoint.Finite(measurement?.YUm) &#124;&#124; axes == ENSampleResultCopyAxes.Y && !CManualInspectionUiPoint.Finite(measurement?.XUm)) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(measurement?.XUm) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("유지할 축의 값이 없는 SHOT에는 X/Y/결과값 복사를 사용해 주세요.") |
| 151 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("유지할 축의 값이 없는 SHOT에는 X/Y/결과값 복사를 사용해 주세요."); |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.GetShotBeam(target) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_RESULT_EDIT_UPDATE(row.CellNo, row.ShotKey, row.ShotName, loaded.GetShotBeam(target), axes == ENSampleResultCopyAxes.Y ? row.ErrorX : referenceRow.ErrorX, axes == ENSampleResultCopyAxes.X ? row.ErrorY : ref… |
| 152 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_REVIEW_RESULT_EDIT_UPDATE(row.CellNo, row.ShotKey, row.ShotName, loaded.GetShotBeam(target), axes == ENSampleResultCopyAxes.Y ? row.ErrorX : referenceRow.ErrorX, axes == ENSampleResultCopyAxes.X ? row.ErrorY : refere |
| 153 | conditional-expression | 조건에 따라 결과식을 선택합니다: axes == ENSampleResultCopyAxes.Y ? row.ErrorX : referenceRow.ErrorX |
| 154 | conditional-expression | 조건에 따라 결과식을 선택합니다: axes == ENSampleResultCopyAxes.X ? row.ErrorY : referenceRow.ErrorY |
| 155 | conditional-expression | 조건에 따라 결과식을 선택합니다: axes == ENSampleResultCopyAxes.XY ? referenceRow.Judge : row.Judge |
| 157 | if | 조건에 따라 분기합니다: if (updates.Length == 0) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("기준 SHOT 외에 복사할 SHOT을 선택해 주세요.") |
| 158 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("기준 SHOT 외에 복사할 SHOT을 선택해 주세요."); |
| 159 | local-declaration | 지역 변수를 선언합니다: var store = SampleResultFile!; |
| 159 | variable-initializer | 변수의 초기값을 지정합니다: store = SampleResultFile! |
| 160 | await | 비동기 완료를 기다립니다: await Task.Run(() => store.SaveEditedRevision(source, updates, DateTimeOffset.Now)) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => store.SaveEditedRevision(source, updates, DateTimeOffset.Now)) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.SaveEditedRevision(source, updates, DateTimeOffset.Now) |
| 160 | local-declaration | 지역 변수를 선언합니다: var path = await Task.Run(() => store.SaveEditedRevision(source, updates, DateTimeOffset.Now)); |
| 160 | variable-initializer | 변수의 초기값을 지정합니다: path = await Task.Run(() => store.SaveEditedRevision(source, updates, DateTimeOffset.Now)) |
| 161 | await | 비동기 완료를 기다립니다: await OpenSampleResultAsync(path, frame.RecipeId, frame.RunId) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenSampleResultAsync(path, frame.RecipeId, frame.RunId) |
| 161 | return | 호출자에게 값 또는 제어를 반환합니다: return await OpenSampleResultAsync(path, frame.RecipeId, frame.RunId); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CopySampleResultAsync"]
 N0["L136 if"]
 M -->|포함| N0
 N1["L140 if"]
 M -->|포함| N1
 N2["L146 if"]
 M -->|포함| N2
 N3["L149 if"]
 M -->|포함| N3
 N4["L157 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MoveSampleResultShotAsync` · L164–165

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:164–165](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L164-L165)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuReview.MoveSampleResultShotAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleReviewPointId) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| point | Drilling.UI.Views.CSampleReviewPointId | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 165 | RunSampleResultMotionAsync | resolved | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Menu.Menus.CMenuReview.RunSampleResultMotionAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, bool, System.Func<bool, string, int, int?>?) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:174 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 165 | await | 비동기 완료를 기다립니다: await RunSampleResultMotionAsync(frame, [point], moveOnly: true) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSampleResultMotionAsync(frame, [point], moveOnly: true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReinspectSampleResultAsync` · L167–169

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:167–169](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L167-L169)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Menu.Menus.CMenuReview.ReinspectSampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| points | System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 169 | RunSampleResultMotionAsync | resolved | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Menu.Menus.CMenuReview.RunSampleResultMotionAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, bool, System.Func<bool, string, int, int?>?) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:174 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSampleResultMotionAsync(frame, points, moveOnly: false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindSampleResultMarkAsync` · L171–172

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:171–172](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L171-L172)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Menu.Menus.CMenuReview.FindSampleResultMarkAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleReviewPointId) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| point | Drilling.UI.Views.CSampleReviewPointId | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 172 | RunSampleResultInspectionAsync | resolved | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Menu.Menus.CMenuReview.RunSampleResultInspectionAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, Drilling.Common.Review.EN_ONE_SHOT_ACTION, System.Func<bool, string, int, int?>?) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:180 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSampleResultInspectionAsync(frame, [point], EN_ONE_SHOT_ACTION.Inspection) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunSampleResultMotionAsync` · L174–178

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:174–178](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L174-L178)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Menu.Menus.CMenuReview.RunSampleResultMotionAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, bool, System.Func<bool, string, int, int?>?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| points | System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId> | None | False /  |
| moveOnly | bool | None | False /  |
| showBeamChoice | System.Func<bool, string, int, int?>? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:165–165](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L165-L165) | RunSampleResultMotionAsync | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:169–169](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L169-L169) | RunSampleResultMotionAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 177 | RunSampleResultInspectionAsync | resolved | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Menu.Menus.CMenuReview.RunSampleResultInspectionAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, Drilling.Common.Review.EN_ONE_SHOT_ACTION, System.Func<bool, string, int, int?>?) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:180 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSampleResultInspectionAsync(frame, points, moveOnly ? EN_ONE_SHOT_ACTION.Move : EN_ONE_SHOT_ACTION.MoveAndInspection, showBeamChoice) |
| 178 | conditional-expression | 조건에 따라 결과식을 선택합니다: moveOnly ? EN_ONE_SHOT_ACTION.Move : EN_ONE_SHOT_ACTION.MoveAndInspection |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunSampleResultInspectionAsync` · L180–359

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:180–359](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L180-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Menu.Menus.CMenuReview.RunSampleResultInspectionAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, Drilling.Common.Review.EN_ONE_SHOT_ACTION, System.Func<bool, string, int, int?>?) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| points | System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId> | None | False /  |
| action | Drilling.Common.Review.EN_ONE_SHOT_ACTION | None | False /  |
| showBeamChoice | System.Func<bool, string, int, int?>? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:172–172](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L172-L172) | RunSampleResultInspectionAsync | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:177–178](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L177-L178) | RunSampleResultInspectionAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 185 | RequireDirectlyInspectedShots | resolved | void Drilling.UI.Menu.Menus.CMenuReview.RequireDirectlyInspectedShots(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:361 |
| 189 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 190 | CanStartSampleReview | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.CanStartSampleReview() · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:147 |
| 192 | frame.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 193 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 194 | GetSampleResultMaxBeam | resolved | int Drilling.UI.Menu.Menus.CMenuReview.GetSampleResultMaxBeam(Drilling.Common.Managers.ST_RECIPE_DEFINITION) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:367 |
| 198 | string.Join | resolved | string string.Join<int>(string?, System.Collections.Generic.IEnumerable<int>) |
| 198 | points.Select(frame.GetShotBeam).Distinct().Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 198 | points.Select(frame.GetShotBeam).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 198 | points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Select<Drilling.UI.Views.CSampleReviewPointId, int>(System.Func<Drilling.UI.Views.CSampleReviewPointId, int>) |
| 203 | CRecipeConfirmDialog.ShowConfirmation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 204 | CRecipeConfirmDialog.ShowReinspectionBeamChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 205 | showBeamChoice | resolved · 동적 구현 선택 가능 | int? System.Func<bool, string, int, int?>.Invoke(bool, string, int) |
| 205 | CanStartSampleReview | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.CanStartSampleReview() · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:147 |
| 210 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 213 | new CSampleResultMotionProgress | resolved | Drilling.UI.Views.CSampleResultMotionProgress.CSampleResultMotionProgress(string, string, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionShot>, Drilling.UI.Views.CSampleInspectionShot?, int?) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:19 |
| 214 | points.Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)).Distinct().ToArray | resolved | Drilling.UI.Views.CSampleInspectionShot[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.ToArray<Drilling.UI.Views.CSampleInspectionShot>() |
| 214 | points.Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)).Distinct | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.Distinct<Drilling.UI.Views.CSampleInspectionShot>() |
| 214 | points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Select<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleInspectionShot>(System.Func<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleInspectionShot>) |
| 214 | new CSampleInspectionShot | resolved | Drilling.UI.Views.CSampleInspectionShot.CSampleInspectionShot(int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:18 |
| 215 | Volatile.Write | resolved | void System.Threading.Volatile.Write<Drilling.UI.Views.CSampleResultMotionProgress?>(ref Drilling.UI.Views.CSampleResultMotionProgress?, Drilling.UI.Views.CSampleResultMotionProgress?) |
| 218 | NotifySampleReviewStateChanged | resolved | void Drilling.UI.Menu.Menus.CMenuReview.NotifySampleReviewStateChanged() · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:156 |
| 219 | Dispatcher.Yield | unresolved | None |
| 220 | ReadSampleResult | resolved | System.Threading.Tasks.Task<(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA Source, System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW> Rows, Drilling.UI.Views.CSampleReviewResultFrame Frame)> Drilling.UI.Menu.Menus.CMenuReview.ReadSampleResult(string, string, string, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:373 |
| 221 | RequireDirectlyInspectedShots | resolved | void Drilling.UI.Menu.Menus.CMenuReview.RequireDirectlyInspectedShots(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:361 |
| 223 | _reviewManager.ReadReviewSimulationModes | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 225 | (await _recipeManager.LoadRecipes(token)).FirstOrDefault | resolved | Drilling.Common.Managers.ST_RECIPE_DEFINITION? System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_DEFINITION>.FirstOrDefault<Drilling.Common.Managers.ST_RECIPE_DEFINITION>(System.Func<Drilling.Common.Managers.ST_RECIPE_DEFINITION, bool>) |
| 225 | _recipeManager.LoadRecipes | resolved | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>> Drilling.Common.Managers.CRecipeManager.LoadRecipes(System.Threading.CancellationToken) · Drilling.Common/Managers/CRecipeManager.cs:40 |
| 226 | item.Id.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 227 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 228 | GetSampleResultMaxBeam | resolved | int Drilling.UI.Menu.Menus.CMenuReview.GetSampleResultMaxBeam(Drilling.Common.Managers.ST_RECIPE_DEFINITION) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:367 |
| 230 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 231 | Task.Run | resolved | System.Threading.Tasks.Task<(Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam)[]> System.Threading.Tasks.Task.Run<(Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam)[]>(System.Func<(Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam)[]>, System.Threading.CancellationToken) |
| 233 | new Dictionary<int, ST_REVIEW_PLAN> | resolved | System.Collections.Generic.Dictionary<int, Drilling.Common.Review.ST_REVIEW_PLAN>.Dictionary() |
| 234 | points.Distinct().Select(id => { token.ThrowIfCancellationRequested(); var sourceBeam = loaded.GetShotBeam(id); var beam = selectedBeam == 0 ? sourceBeam : selectedBeam; if (sourceBeam != frame.GetShotBeam(id) &#124;&#124; beam < 1 &#124;&#124; beam > maxCurrentBeam) throw new InvalidOperationException("SHOT의 원본 또는 검사 Beam이 변경됐습니다. 결과를 다시 열어 주세요."); if (!plans.TryGetV… | resolved | (Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam)[] System.Collections.Generic.IEnumerable<(Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam)>.ToArray<(Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam)>() |
| 234 | points.Distinct().Select(id => { token.ThrowIfCancellationRequested(); var sourceBeam = loaded.GetShotBeam(id); var beam = selectedBeam == 0 ? sourceBeam : selectedBeam; if (sourceBeam != frame.GetShotBeam(id) &#124;&#124; beam < 1 &#124;&#124; beam > maxCurrentBeam) throw new InvalidOperationException("SHOT의 원본 또는 검사 Beam이 변경됐습니다. 결과를 다시 열어 주세요."); if (!plans.TryGetV… | resolved | System.Linq.IOrderedEnumerable<(Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam)> System.Collections.Generic.IEnumerable<(Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam)>.OrderBy<(Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam), int>(System.Func<(Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam), int>) |
| 234 | points.Distinct().Select | resolved | System.Collections.Generic.IEnumerable<(Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Select<Drilling.UI.Views.CSampleReviewPointId, (Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam)>(System.Func<Drilling.UI.Views.CSampleReviewPointId, (Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam)>) |
| 234 | points.Distinct | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Distinct<Drilling.UI.Views.CSampleReviewPointId>() |
| 236 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 237 | loaded.GetShotBeam | resolved | int Drilling.UI.Views.CSampleReviewResultFrame.GetShotBeam(Drilling.UI.Views.CSampleReviewPointId) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:63 |
| 239 | frame.GetShotBeam | resolved | int Drilling.UI.Views.CSampleReviewResultFrame.GetShotBeam(Drilling.UI.Views.CSampleReviewPointId) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:63 |
| 240 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 241 | plans.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<int, Drilling.Common.Review.ST_REVIEW_PLAN>.TryGetValue(int, out Drilling.Common.Review.ST_REVIEW_PLAN) |
| 242 | _reviewManager.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 243 | plan.FindPoint | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT? Drilling.Common.Review.ST_REVIEW_PLAN.FindPoint(int, int) · Drilling.Common/Review/CReviewManager.cs:4177 |
| 244 | IsSampleReviewTarget | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.IsSampleReviewTarget(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:353 |
| 245 | rows.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.TryGetValue(Drilling.UI.Views.CSampleReviewPointId, out Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW) |
| 245 | MatchesResultGeometry | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.MatchesResultGeometry(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW, Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:483 |
| 246 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 250 | frame.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 250 | _selectedRecipeIdProvider | resolved · 동적 구현 선택 가능 | string System.Func<string>.Invoke() |
| 251 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 252 | CheckOperationAlarm | resolved | bool Drilling.UI.Menu.Menus.CMenuBase.CheckOperationAlarm(string) · Drilling.UI/Menu/Menus/CMenuBase.cs:15 |
| 254 | new List<ST_REVIEW_REINSPECTION_UPDATE> | resolved | System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_REINSPECTION_UPDATE>.List(int) |
| 255 | new Dictionary<CSampleReviewPointId, CSampleReviewMeasurement?> | resolved | System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.Dictionary(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>>) |
| 256 | SampleResultCoordinateParameters | resolved | System.Collections.Generic.Dictionary<string, string> Drilling.UI.Menu.Menus.CMenuReview.SampleResultCoordinateParameters(Drilling.Common.Managers.ST_RECIPE_DEFINITION) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:492 |
| 262 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 263 | frame.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 263 | _selectedRecipeIdProvider | resolved · 동적 구현 선택 가능 | string System.Func<string>.Invoke() |
| 264 | _reviewManager.ReadReviewSimulationModes | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 265 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 269 | new | resolved | Drilling.UI.Views.CSampleInspectionShot.CSampleInspectionShot(int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:18 |
| 272 | Volatile.Write | resolved | void System.Threading.Volatile.Write<Drilling.UI.Views.CSampleResultMotionProgress>(ref Drilling.UI.Views.CSampleResultMotionProgress, Drilling.UI.Views.CSampleResultMotionProgress) |
| 273 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_ONE_SHOT_RESULT> System.Threading.Tasks.Task.Run<Drilling.Common.Review.ST_ONE_SHOT_RESULT>(System.Func<System.Threading.Tasks.Task<Drilling.Common.Review.ST_ONE_SHOT_RESULT>?>, System.Threading.CancellationToken) |
| 273 | _reviewManager.ExecuteOneShot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 276 | Volatile.Write | resolved | void System.Threading.Volatile.Write<Drilling.UI.Views.CSampleResultMotionProgress>(ref Drilling.UI.Views.CSampleResultMotionProgress, Drilling.UI.Views.CSampleResultMotionProgress) |
| 279 | _reviewManager.ReadReviewSimulationModes | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 280 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 283 | _statusReporter | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 287 | CReviewManager.VisionErrorToStageOffset | candidate | OverloadResolutionFailure |
| 288 | updates.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_REINSPECTION_UPDATE>.Add(Drilling.Common.Review.ST_REVIEW_REINSPECTION_UPDATE) |
| 288 | new | resolved | Drilling.Common.Review.ST_REVIEW_REINSPECTION_UPDATE.ST_REVIEW_REINSPECTION_UPDATE(int, string, string, int, int, double, double, double, double, string) · Drilling.Common/Review/CReviewManager.cs:4272 |
| 291 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 296 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 300 | HasReviewLevelResult | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.HasReviewLevelResult(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.cs:5024 |
| 302 | CManualInspectionCoordinateBridge.FromStage | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromStage(double, double, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:27 |
| 306 | new | resolved | Drilling.UI.Views.CSampleReviewPointId.CSampleReviewPointId(int, int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:30 |
| 306 | new | resolved | Drilling.UI.Views.CSampleReviewMeasurement.CSampleReviewMeasurement(string, double?, double?) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:31 |
| 311 | Volatile.Write | resolved | void System.Threading.Volatile.Write<Drilling.UI.Views.CSampleResultMotionProgress>(ref Drilling.UI.Views.CSampleResultMotionProgress, Drilling.UI.Views.CSampleResultMotionProgress) |
| 313 | new Dictionary<CSampleReviewPointId, CSampleReviewMeasurement?> | resolved | System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.Dictionary(System.Collections.Generic.IDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>) |
| 315 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 316 | Dispatcher.Yield | unresolved | None |
| 318 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 320 | updates.Where(update => !string.Equals(update.Judge, "OK", StringComparison.OrdinalIgnoreCase)).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_REINSPECTION_UPDATE[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_REINSPECTION_UPDATE>.ToArray<Drilling.Common.Review.ST_REVIEW_REINSPECTION_UPDATE>() |
| 320 | updates.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_REINSPECTION_UPDATE> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_REINSPECTION_UPDATE>.Where<Drilling.Common.Review.ST_REVIEW_REINSPECTION_UPDATE>(System.Func<Drilling.Common.Review.ST_REVIEW_REINSPECTION_UPDATE, bool>) |
| 320 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 323 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 323 | rejected.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_REINSPECTION_UPDATE>.Select<Drilling.Common.Review.ST_REVIEW_REINSPECTION_UPDATE, string>(System.Func<Drilling.Common.Review.ST_REVIEW_REINSPECTION_UPDATE, string>) |
| 325 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 328 | Volatile.Write | resolved | void System.Threading.Volatile.Write<Drilling.UI.Views.CSampleResultMotionProgress>(ref Drilling.UI.Views.CSampleResultMotionProgress, Drilling.UI.Views.CSampleResultMotionProgress) |
| 329 | NotifySampleReviewStateChanged | resolved | void Drilling.UI.Menu.Menus.CMenuReview.NotifySampleReviewStateChanged() · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:156 |
| 330 | Task.Run | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task.Run<string>(System.Func<System.Threading.Tasks.Task<string>?>) |
| 330 | store.SaveReinspectionRevision | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string> Drilling.Common.Review.CReviewResultFileBase.SaveReinspectionRevision(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_REINSPECTION_UPDATE>, System.DateTimeOffset, System.Threading.CancellationToken) · Drilling.Common/Review/CReviewManager.cs:4334 |
| 334 | OpenSampleResultAsync | resolved | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Menu.Menus.CMenuReview.OpenSampleResultAsync(string?, string, string) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:18 |
| 338 | new CSampleReinspectionReloadException | resolved | Drilling.UI.Views.CSampleReinspectionReloadException.CSampleReinspectionReloadException(string, System.Exception) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:25 |
| 340 | _statusReporter | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 345 | _statusReporter | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 355 | Volatile.Write | resolved | void System.Threading.Volatile.Write<Drilling.UI.Views.CSampleResultMotionProgress?>(ref Drilling.UI.Views.CSampleResultMotionProgress?, Drilling.UI.Views.CSampleResultMotionProgress?) |
| 356 | NotifySampleReviewStateChanged | resolved | void Drilling.UI.Menu.Menus.CMenuReview.NotifySampleReviewStateChanged() · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:156 |
| 357 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 184 | if | 조건에 따라 분기합니다: if (points.Count == 0) |
| 184 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireDirectlyInspectedShots(frame, points) |
| 186 | local-declaration | 지역 변수를 선언합니다: var moveOnly = action == EN_ONE_SHOT_ACTION.Move; |
| 186 | variable-initializer | 변수의 초기값을 지정합니다: moveOnly = action == EN_ONE_SHOT_ACTION.Move |
| 187 | local-declaration | 지역 변수를 선언합니다: var findMark = action == EN_ONE_SHOT_ACTION.Inspection; |
| 187 | variable-initializer | 변수의 초기값을 지정합니다: findMark = action == EN_ONE_SHOT_ACTION.Inspection |
| 188 | if | 조건에 따라 분기합니다: if (moveOnly && points.Count != 1) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("이동만 하려면 SHOT 하나를 선택해 주세요.") |
| 189 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("이동만 하려면 SHOT 하나를 선택해 주세요."); |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CanStartSampleReview() |
| 190 | if | 조건에 따라 분기합니다: if (!CanStartSampleReview()) |
| 190 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 191 | local-declaration | 지역 변수를 선언합니다: var currentRecipe = _lastRecipe; |
| 191 | variable-initializer | 변수의 초기값을 지정합니다: currentRecipe = _lastRecipe |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.RecipeId.Equals(currentRecipe.Id, StringComparison.OrdinalIgnoreCase) |
| 192 | if | 조건에 따라 분기합니다: if (currentRecipe is null &#124;&#124; !frame.RecipeId.Equals(currentRecipe.Id, StringComparison.OrdinalIgnoreCase)) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Recipe를 먼저 불러와 주세요.") |
| 193 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Recipe를 먼저 불러와 주세요."); |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetSampleResultMaxBeam(currentRecipe) |
| 194 | local-declaration | 지역 변수를 선언합니다: var maxBeamNo = GetSampleResultMaxBeam(currentRecipe); |
| 194 | variable-initializer | 변수의 초기값을 지정합니다: maxBeamNo = GetSampleResultMaxBeam(currentRecipe) |
| 195 | local-declaration | 지역 변수를 선언합니다: var selectedBeam = 0; |
| 195 | variable-initializer | 변수의 초기값을 지정합니다: selectedBeam = 0 |
| 196 | if | 조건에 따라 분기합니다: if (!findMark) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", points.Select(frame.GetShotBeam).Distinct().Order()) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(frame.GetShotBeam).Distinct().Order() |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(frame.GetShotBeam).Distinct() |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(frame.GetShotBeam) |
| 198 | local-declaration | 지역 변수를 선언합니다: var originalBeams = string.Join(", ", points.Select(frame.GetShotBeam).Distinct().Order()); |
| 198 | variable-initializer | 변수의 초기값을 지정합니다: originalBeams = string.Join(", ", points.Select(frame.GetShotBeam).Distinct().Order()) |
| 199 | conditional-expression | 조건에 따라 결과식을 선택합니다: moveOnly ? $"선택한 SHOT으로 이동합니다. Beam {originalBeams} 기준이며 검사 결과는 바뀌지 않습니다." : $"선택한 {points.Count:N0}개 SHOT을 PtoP로 재검사합니다. 기존 Beam: {originalBeams}\n원본은 보존하고 재검사한 SHOT만 새 결과에 반영합니다." |
| 199 | local-declaration | 지역 변수를 선언합니다: var message = moveOnly ? $"선택한 SHOT으로 이동합니다. Beam {originalBeams} 기준이며 검사 결과는 바뀌지 않습니다." : $"선택한 {points.Count:N0}개 SHOT을 PtoP로 재검사합니다. 기존 Beam: {originalBeams}\n원본은 보존하고 재검사한 SHOT만 새 결과에 반영합니다."; |
| 199 | variable-initializer | 변수의 초기값을 지정합니다: message = moveOnly ? $"선택한 SHOT으로 이동합니다. Beam {originalBeams} 기준이며 검사 결과는 바뀌지 않습니다." : $"선택한 {points.Count:N0}개 SHOT을 PtoP로 재검사합니다. 기존 Beam: {originalBeams}\n원본은 보존하고 재검사한 SHOT만 새 결과에 반영합니다." |
| 202 | assignment | 값을 대상에 대입합니다: showBeamChoice ??= (move, text, maximum) => move ? CRecipeConfirmDialog.ShowConfirmation("이동만", text, "이동") ? 0 : null : CRecipeConfirmDialog.ShowReinspectionBeamChoice(text, maximum) |
| 202 | conditional-expression | 조건에 따라 결과식을 선택합니다: move ? CRecipeConfirmDialog.ShowConfirmation("이동만", text, "이동") ? 0 : null : CRecipeConfirmDialog.ShowReinspectionBeamChoice(text, maximum) |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowConfirmation("이동만", text, "이동") |
| 203 | conditional-expression | 조건에 따라 결과식을 선택합니다: CRecipeConfirmDialog.ShowConfirmation("이동만", text, "이동") ? 0 : null |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowReinspectionBeamChoice(text, maximum) |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: showBeamChoice(moveOnly, message, maxBeamNo) |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CanStartSampleReview() |
| 205 | if | 조건에 따라 분기합니다: if (showBeamChoice(moveOnly, message, maxBeamNo) is not int beam &#124;&#124; !CanStartSampleReview()) |
| 205 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 206 | assignment | 값을 대상에 대입합니다: selectedBeam = beam |
| 208 | conditional-expression | 조건에 따라 결과식을 선택합니다: findMark ? "Find Mark" : moveOnly ? "이동만" : "이동 후 검사" |
| 208 | conditional-expression | 조건에 따라 결과식을 선택합니다: moveOnly ? "이동만" : "이동 후 검사" |
| 208 | local-declaration | 지역 변수를 선언합니다: var operation = findMark ? "Find Mark" : moveOnly ? "이동만" : "이동 후 검사"; |
| 208 | variable-initializer | 변수의 초기값을 지정합니다: operation = findMark ? "Find Mark" : moveOnly ? "이동만" : "이동 후 검사" |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 210 | using-declaration | 정리할 자원을 선언합니다: using var cancellation = new CancellationTokenSource(); |
| 210 | variable-initializer | 변수의 초기값을 지정합니다: cancellation = new CancellationTokenSource() |
| 211 | assignment | 값을 대상에 대입합니다: _sampleReviewCancellation = cancellation |
| 212 | local-declaration | 지역 변수를 선언합니다: var token = cancellation.Token; |
| 212 | variable-initializer | 변수의 초기값을 지정합니다: token = cancellation.Token |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSampleResultMotionProgress(operation, "준비 중", points.Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)).Distinct().ToArray()) |
| 213 | local-declaration | 지역 변수를 선언합니다: var progress = new CSampleResultMotionProgress(operation, "준비 중", points.Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)).Distinct().ToArray()); |
| 213 | variable-initializer | 변수의 초기값을 지정합니다: progress = new CSampleResultMotionProgress(operation, "준비 중", points.Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)).Distinct().ToArray()) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)).Distinct().ToArray() |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)).Distinct() |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSampleInspectionShot(point.CellNo, point.ShotNo) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Write(ref _sampleResultMotion, progress) |
| 216 | try | 예외 처리 범위입니다: try |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NotifySampleReviewStateChanged() |
| 219 | await | 비동기 완료를 기다립니다: await Dispatcher.Yield(DispatcherPriority.Background) |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.Yield(DispatcherPriority.Background) |
| 220 | assignment | 값을 대상에 대입합니다: var (source, rows, loaded) = await ReadSampleResult(frame.FilePath, frame.RecipeId, frame.RunId, token) |
| 220 | await | 비동기 완료를 기다립니다: await ReadSampleResult(frame.FilePath, frame.RecipeId, frame.RunId, token) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSampleResult(frame.FilePath, frame.RecipeId, frame.RunId, token) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireDirectlyInspectedShots(loaded, points) |
| 222 | local-declaration | 지역 변수를 선언합니다: var store = SampleResultFile!; |
| 222 | variable-initializer | 변수의 초기값을 지정합니다: store = SampleResultFile! |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewManager.ReadReviewSimulationModes() |
| 223 | local-declaration | 지역 변수를 선언합니다: var modes = _reviewManager.ReadReviewSimulationModes(); |
| 223 | variable-initializer | 변수의 초기값을 지정합니다: modes = _reviewManager.ReadReviewSimulationModes() |
| 225 | await | 비동기 완료를 기다립니다: await _recipeManager.LoadRecipes(token) |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _recipeManager.LoadRecipes(token) |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (await _recipeManager.LoadRecipes(token)).FirstOrDefault(item => item.Id.Equals(frame.RecipeId, StringComparison.OrdinalIgnoreCase)) |
| 225 | local-declaration | 지역 변수를 선언합니다: var recipe = (await _recipeManager.LoadRecipes(token)).FirstOrDefault(item => item.Id.Equals(frame.RecipeId, StringComparison.OrdinalIgnoreCase)) ?? throw new InvalidOperationException("현재 Recipe를 찾을 수 없습니다."); |
| 225 | variable-initializer | 변수의 초기값을 지정합니다: recipe = (await _recipeManager.LoadRecipes(token)).FirstOrDefault(item => item.Id.Equals(frame.RecipeId, StringComparison.OrdinalIgnoreCase)) ?? throw new InvalidOperationException("현재 Recipe를 찾을 수 없습니다.") |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Id.Equals(frame.RecipeId, StringComparison.OrdinalIgnoreCase) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Recipe를 찾을 수 없습니다.") |
| 227 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Recipe를 찾을 수 없습니다.") |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetSampleResultMaxBeam(recipe) |
| 228 | local-declaration | 지역 변수를 선언합니다: var maxCurrentBeam = GetSampleResultMaxBeam(recipe); |
| 228 | variable-initializer | 변수의 초기값을 지정합니다: maxCurrentBeam = GetSampleResultMaxBeam(recipe) |
| 229 | if | 조건에 따라 분기합니다: if (selectedBeam < 0 &#124;&#124; selectedBeam > maxCurrentBeam &#124;&#124; (moveOnly && selectedBeam != 0)) |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Recipe에서 사용할 수 있는 Beam을 선택해 주세요.") |
| 230 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Recipe에서 사용할 수 있는 Beam을 선택해 주세요."); |
| 231 | await | 비동기 완료를 기다립니다: await Task.Run(() => { var plans = new Dictionary<int, ST_REVIEW_PLAN>(); return points.Distinct().Select(id => { token.ThrowIfCancellationRequested(); var sourceBeam = loaded.GetShotBeam(id); var beam = selectedBeam == 0 ? source |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => { var plans = new Dictionary<int, ST_REVIEW_PLAN>(); return points.Distinct().Select(id => { token.ThrowIfCancellationRequested(); var sourceBeam = loaded.GetShotBeam(id); var beam = selectedBeam == 0 ? so… |
| 231 | local-declaration | 지역 변수를 선언합니다: var targets = await Task.Run(() => { var plans = new Dictionary<int, ST_REVIEW_PLAN>(); return points.Distinct().Select(id => { token.ThrowIfCancellationRequested(); var sourceBeam = loaded.GetShotBeam(id); var beam = selectedBeam |
| 231 | variable-initializer | 변수의 초기값을 지정합니다: targets = await Task.Run(() => { var plans = new Dictionary<int, ST_REVIEW_PLAN>(); return points.Distinct().Select(id => { token.ThrowIfCancellationRequested(); var sourceBeam = loaded.GetShotBeam(id); var beam = selectedBeam ==  |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, ST_REVIEW_PLAN>() |
| 233 | local-declaration | 지역 변수를 선언합니다: var plans = new Dictionary<int, ST_REVIEW_PLAN>(); |
| 233 | variable-initializer | 변수의 초기값을 지정합니다: plans = new Dictionary<int, ST_REVIEW_PLAN>() |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Distinct() |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Distinct().Select(id => { token.ThrowIfCancellationRequested(); var sourceBeam = loaded.GetShotBeam(id); var beam = selectedBeam == 0 ? sourceBeam : selectedBeam; if (sourceBeam != frame.GetShotBeam(id) &#124;&#124; beam < … |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Distinct().Select(id => { token.ThrowIfCancellationRequested(); var sourceBeam = loaded.GetShotBeam(id); var beam = selectedBeam == 0 ? sourceBeam : selectedBeam; if (sourceBeam != frame.GetShotBeam(id) &#124;&#124; beam < … |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Distinct().Select(id => { token.ThrowIfCancellationRequested(); var sourceBeam = loaded.GetShotBeam(id); var beam = selectedBeam == 0 ? sourceBeam : selectedBeam; if (sourceBeam != frame.GetShotBeam(id) &#124;&#124; beam < … |
| 234 | return | 호출자에게 값 또는 제어를 반환합니다: return points.Distinct().Select(id => { token.ThrowIfCancellationRequested(); var sourceBeam = loaded.GetShotBeam(id); var beam = selectedBeam == 0 ? sourceBeam : selectedBeam; if (sourceBeam != frame.GetShotBeam(id) &#124;&#124; beam < 1 &#124; |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.GetShotBeam(id) |
| 237 | local-declaration | 지역 변수를 선언합니다: var sourceBeam = loaded.GetShotBeam(id); |
| 237 | variable-initializer | 변수의 초기값을 지정합니다: sourceBeam = loaded.GetShotBeam(id) |
| 238 | conditional-expression | 조건에 따라 결과식을 선택합니다: selectedBeam == 0 ? sourceBeam : selectedBeam |
| 238 | local-declaration | 지역 변수를 선언합니다: var beam = selectedBeam == 0 ? sourceBeam : selectedBeam; |
| 238 | variable-initializer | 변수의 초기값을 지정합니다: beam = selectedBeam == 0 ? sourceBeam : selectedBeam |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.GetShotBeam(id) |
| 239 | if | 조건에 따라 분기합니다: if (sourceBeam != frame.GetShotBeam(id) &#124;&#124; beam < 1 &#124;&#124; beam > maxCurrentBeam) |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("SHOT의 원본 또는 검사 Beam이 변경됐습니다. 결과를 다시 열어 주세요.") |
| 240 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("SHOT의 원본 또는 검사 Beam이 변경됐습니다. 결과를 다시 열어 주세요."); |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plans.TryGetValue(beam, out var plan) |
| 241 | if | 조건에 따라 분기합니다: if (!plans.TryGetValue(beam, out var plan)) |
| 242 | assignment | 값을 대상에 대입합니다: plans[beam] = plan = _reviewManager.CreateAllPlan(recipe, beam, source.ShiftOffsetX, source.ShiftOffsetY) |
| 242 | assignment | 값을 대상에 대입합니다: plan = _reviewManager.CreateAllPlan(recipe, beam, source.ShiftOffsetX, source.ShiftOffsetY) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewManager.CreateAllPlan(recipe, beam, source.ShiftOffsetX, source.ShiftOffsetY) |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.FindPoint(id.CellNo, id.ShotNo) |
| 243 | local-declaration | 지역 변수를 선언합니다: var point = plan.FindPoint(id.CellNo, id.ShotNo); |
| 243 | variable-initializer | 변수의 초기값을 지정합니다: point = plan.FindPoint(id.CellNo, id.ShotNo) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsSampleReviewTarget(point) |
| 244 | if | 조건에 따라 분기합니다: if (point is null &#124;&#124; point.BeamNo != beam &#124;&#124; !IsSampleReviewTarget(point) &#124;&#124; point.HeadNo != id.HeadNo &#124;&#124; !rows.TryGetValue(id, out var row) &#124;&#124; !MatchesResultGeometry(row, point)) |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.TryGetValue(id, out var row) |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MatchesResultGeometry(row, point) |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("SHOT의 Recipe 배치·마스킹 또는 Beam을 확인해 주세요.") |
| 246 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("SHOT의 Recipe 배치·마스킹 또는 Beam을 확인해 주세요."); |
| 247 | return | 호출자에게 값 또는 제어를 반환합니다: return (Plan: plan, Point: point, Row: row, SourceBeam: sourceBeam); |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.RecipeId.Equals(_selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase) |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selectedRecipeIdProvider() |
| 250 | if | 조건에 따라 분기합니다: if (!frame.RecipeId.Equals(_selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase)) |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Recipe가 변경되었습니다.") |
| 251 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Recipe가 변경되었습니다."); |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckOperationAlarm(findMark ? "FIND MARK SINGLE" : moveOnly ? "SAMPLE MOVE" : "SAMPLE REINSPECTION") |
| 252 | conditional-expression | 조건에 따라 결과식을 선택합니다: findMark ? "FIND MARK SINGLE" : moveOnly ? "SAMPLE MOVE" : "SAMPLE REINSPECTION" |
| 252 | conditional-expression | 조건에 따라 결과식을 선택합니다: moveOnly ? "SAMPLE MOVE" : "SAMPLE REINSPECTION" |
| 252 | if | 조건에 따라 분기합니다: if (!CheckOperationAlarm(findMark ? "FIND MARK SINGLE" : moveOnly ? "SAMPLE MOVE" : "SAMPLE REINSPECTION")) |
| 252 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_REVIEW_REINSPECTION_UPDATE>(targets.Length) |
| 254 | local-declaration | 지역 변수를 선언합니다: var updates = new List<ST_REVIEW_REINSPECTION_UPDATE>(targets.Length); |
| 254 | variable-initializer | 변수의 초기값을 지정합니다: updates = new List<ST_REVIEW_REINSPECTION_UPDATE>(targets.Length) |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<CSampleReviewPointId, CSampleReviewMeasurement?>(loaded.Shots) |
| 255 | local-declaration | 지역 변수를 선언합니다: var liveShots = new Dictionary<CSampleReviewPointId, CSampleReviewMeasurement?>(loaded.Shots); |
| 255 | variable-initializer | 변수의 초기값을 지정합니다: liveShots = new Dictionary<CSampleReviewPointId, CSampleReviewMeasurement?>(loaded.Shots) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleResultCoordinateParameters(recipe) |
| 256 | local-declaration | 지역 변수를 선언합니다: var displayParameters = SampleResultCoordinateParameters(recipe); |
| 256 | variable-initializer | 변수의 초기값을 지정합니다: displayParameters = SampleResultCoordinateParameters(recipe) |
| 257 | assignment | 값을 대상에 대입합니다: _sampleReviewPreviousPlan = _reviewManager.CurrentPlan |
| 259 | assignment | 값을 대상에 대입합니다: _sampleReviewSubmitted = !findMark |
| 260 | foreach | 컬렉션 요소를 순회합니다: foreach (var (plan, point, row, sourceBeam) in targets) { token.ThrowIfCancellationRequested(); if (!frame.RecipeId.Equals(_selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase) &#124;&#124; _reviewManager.ReadReviewSimulationMode |
| 262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.RecipeId.Equals(_selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase) |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selectedRecipeIdProvider() |
| 263 | if | 조건에 따라 분기합니다: if (!frame.RecipeId.Equals(_selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase) &#124;&#124; _reviewManager.ReadReviewSimulationModes() != modes) |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewManager.ReadReviewSimulationModes() |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("이동·검사 중 Recipe 또는 장치 모드가 변경되었습니다.") |
| 265 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("이동·검사 중 Recipe 또는 장치 모드가 변경되었습니다."); |
| 266 | local-declaration | 지역 변수를 선언합니다: var shotProgress = (SampleResultMotion ?? progress) with { Step = findMark ? "Vision 응답 대기 중" : "이동 중", ActiveShot = new(point.CellNo, point.ShotNo), BeamNo = point.BeamNo }; |
| 266 | variable-initializer | 변수의 초기값을 지정합니다: shotProgress = (SampleResultMotion ?? progress) with { Step = findMark ? "Vision 응답 대기 중" : "이동 중", ActiveShot = new(point.CellNo, point.ShotNo), BeamNo = point.BeamNo } |
| 268 | assignment | 값을 대상에 대입합니다: Step = findMark ? "Vision 응답 대기 중" : "이동 중" |
| 268 | conditional-expression | 조건에 따라 결과식을 선택합니다: findMark ? "Vision 응답 대기 중" : "이동 중" |
| 269 | assignment | 값을 대상에 대입합니다: ActiveShot = new(point.CellNo, point.ShotNo) |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.CellNo, point.ShotNo) |
| 270 | assignment | 값을 대상에 대입합니다: BeamNo = point.BeamNo |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Write(ref _sampleResultMotion, shotProgress) |
| 273 | assignment | 값을 대상에 대입합니다: Points = [point] |
| 273 | await | 비동기 완료를 기다립니다: await Task.Run(() => _reviewManager.ExecuteOneShot(plan with { Points = [point] }, point, action, EN_ONE_SHOT_METHOD.MarkFindSingle, step => Volatile.Write(ref _sampleResultMotion, shotProgress with { Step = step }), token, saveRe |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => _reviewManager.ExecuteOneShot(plan with { Points = [point] }, point, action, EN_ONE_SHOT_METHOD.MarkFindSingle, step => Volatile.Write(ref _sampleResultMotion, shotProgress with { Step = step }), token, sa… |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewManager.ExecuteOneShot(plan with { Points = [point] }, point, action, EN_ONE_SHOT_METHOD.MarkFindSingle, step => Volatile.Write(ref _sampleResultMotion, shotProgress with { Step = step }), token, saveResult: false… |
| 273 | local-declaration | 지역 변수를 선언합니다: var measured = await Task.Run(() => _reviewManager.ExecuteOneShot(plan with { Points = [point] }, point, action, EN_ONE_SHOT_METHOD.MarkFindSingle, step => Volatile.Write(ref _sampleResultMotion, shotProgress with { Step = step }) |
| 273 | variable-initializer | 변수의 초기값을 지정합니다: measured = await Task.Run(() => _reviewManager.ExecuteOneShot(plan with { Points = [point] }, point, action, EN_ONE_SHOT_METHOD.MarkFindSingle, step => Volatile.Write(ref _sampleResultMotion, shotProgress with { Step = step }), to |
| 276 | assignment | 값을 대상에 대입합니다: Step = step |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Write(ref _sampleResultMotion, shotProgress with { Step = step }) |
| 278 | if | 조건에 따라 분기합니다: if ((measured.IsStageSimulation, measured.IsVisionSimulation) != modes &#124;&#124; _reviewManager.ReadReviewSimulationModes() != modes) |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewManager.ReadReviewSimulationModes() |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("이동·검사 중 장치 모드가 변경되었습니다.") |
| 280 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("이동·검사 중 장치 모드가 변경되었습니다."); |
| 281 | if | 조건에 따라 분기합니다: if (moveOnly) |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReporter($"SAMPLE 이동 완료: CELL {row.CellNo:00} / {row.ShotName}") |
| 284 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 286 | local-declaration | 지역 변수를 선언합니다: var result = measured.Point; |
| 286 | variable-initializer | 변수의 초기값을 지정합니다: result = measured.Point |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewManager.VisionErrorToStageOffset(result.ErrorX, result.ErrorY, plan.VisionFlipType) |
| 287 | local-declaration | 지역 변수를 선언합니다: var converted = CReviewManager.VisionErrorToStageOffset(result.ErrorX, result.ErrorY, plan.VisionFlipType); |
| 287 | variable-initializer | 변수의 초기값을 지정합니다: converted = CReviewManager.VisionErrorToStageOffset(result.ErrorX, result.ErrorY, plan.VisionFlipType) |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: updates.Add(new(row.CellNo, row.ShotKey, row.ShotName, sourceBeam, point.BeamNo, result.ErrorX, result.ErrorY, converted.X, converted.Y, result.Judge) { NgReason = string.IsNullOrWhiteSpace(result.NgReason) ? null : resu… |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(row.CellNo, row.ShotKey, row.ShotName, sourceBeam, point.BeamNo, result.ErrorX, result.ErrorY, converted.X, converted.Y, result.Judge) { NgReason = string.IsNullOrWhiteSpace(result.NgReason) ? null : result.NgReason,… |
| 291 | assignment | 값을 대상에 대입합니다: NgReason = string.IsNullOrWhiteSpace(result.NgReason) ? null : result.NgReason |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(result.NgReason) |
| 291 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(result.NgReason) ? null : result.NgReason |
| 292 | assignment | 값을 대상에 대입합니다: IsStageSimulation = measured.IsStageSimulation |
| 293 | assignment | 값을 대상에 대입합니다: IsVisionSimulation = measured.IsVisionSimulation |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(result.Judge, "OK", StringComparison.OrdinalIgnoreCase) |
| 296 | if | 조건에 따라 분기합니다: if (findMark && !string.Equals(result.Judge, "OK", StringComparison.OrdinalIgnoreCase)) |
| 297 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 299 | local-declaration | 지역 변수를 선언합니다: double? x = null, y = null; |
| 299 | variable-initializer | 변수의 초기값을 지정합니다: x = null |
| 299 | variable-initializer | 변수의 초기값을 지정합니다: y = null |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasReviewLevelResult(result) |
| 300 | if | 조건에 따라 분기합니다: if (HasReviewLevelResult(result)) |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromStage( converted.X, converted.Y, displayParameters, point.HeadNo) |
| 302 | local-declaration | 지역 변수를 선언합니다: var offset = CManualInspectionCoordinateBridge.FromStage( converted.X, converted.Y, displayParameters, point.HeadNo); |
| 302 | variable-initializer | 변수의 초기값을 지정합니다: offset = CManualInspectionCoordinateBridge.FromStage( converted.X, converted.Y, displayParameters, point.HeadNo) |
| 304 | assignment | 값을 대상에 대입합니다: x = offset.XUm |
| 304 | assignment | 값을 대상에 대입합니다: y = offset.YUm |
| 304 | if | 조건에 따라 분기합니다: if (offset.IsFinite) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.CellNo, point.ShotNo, point.HeadNo) |
| 306 | assignment | 값을 대상에 대입합니다: liveShots[new(point.CellNo, point.ShotNo, point.HeadNo)] = new(result.Judge, x, y) { BeamNo = point.BeamNo, IsDirectlyInspected = true } |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(result.Judge, x, y) { BeamNo = point.BeamNo, IsDirectlyInspected = true } |
| 308 | assignment | 값을 대상에 대입합니다: BeamNo = point.BeamNo |
| 309 | assignment | 값을 대상에 대입합니다: IsDirectlyInspected = true |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Write(ref _sampleResultMotion, (SampleResultMotion ?? shotProgress) with { DisplayResult = loaded with { Shots = new Dictionary<CSampleReviewPointId, CSampleReviewMeasurement?>(liveShots) } }) |
| 313 | assignment | 값을 대상에 대입합니다: DisplayResult = loaded with { Shots = new Dictionary<CSampleReviewPointId, CSampleReviewMeasurement?>(liveShots) } |
| 313 | assignment | 값을 대상에 대입합니다: Shots = new Dictionary<CSampleReviewPointId, CSampleReviewMeasurement?>(liveShots) |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<CSampleReviewPointId, CSampleReviewMeasurement?>(liveShots) |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 316 | await | 비동기 완료를 기다립니다: await Dispatcher.Yield(DispatcherPriority.Background) |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.Yield(DispatcherPriority.Background) |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 319 | assignment | 값을 대상에 대입합니다: _sampleReviewFinishing = true |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: updates.Where(update => !string.Equals(update.Judge, "OK", StringComparison.OrdinalIgnoreCase)).ToArray() |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: updates.Where(update => !string.Equals(update.Judge, "OK", StringComparison.OrdinalIgnoreCase)) |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(update.Judge, "OK", StringComparison.OrdinalIgnoreCase) |
| 320 | local-declaration | 지역 변수를 선언합니다: var rejected = updates.Where(update => !string.Equals(update.Judge, "OK", StringComparison.OrdinalIgnoreCase)).ToArray(); |
| 320 | variable-initializer | 변수의 초기값을 지정합니다: rejected = updates.Where(update => !string.Equals(update.Judge, "OK", StringComparison.OrdinalIgnoreCase)).ToArray() |
| 321 | if | 조건에 따라 분기합니다: if (rejected.Length > 0) |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n", rejected.Select(update => $"CELL {update.CellNo:00} / {update.ShotName} / BEAM {update.BeamNo:00} · {update.Judge}")) |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rejected.Select(update => $"CELL {update.CellNo:00} / {update.ShotName} / BEAM {update.BeamNo:00} · {update.Judge}") |
| 323 | local-declaration | 지역 변수를 선언합니다: var shotList = string.Join("\n", rejected.Select(update => $"CELL {update.CellNo:00} / {update.ShotName} / BEAM {update.BeamNo:00} · {update.Judge}")); |
| 323 | variable-initializer | 변수의 초기값을 지정합니다: shotList = string.Join("\n", rejected.Select(update => $"CELL {update.CellNo:00} / {update.ShotName} / BEAM {update.BeamNo:00} · {update.Judge}")) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException( $"재검사 결과 중 NG 또는 비정상 판정이 {rejected.Length}개 있습니다.\n\n{shotList}\n\n이번 재검사 결과 전체를 반영하지 않습니다.\n정상 SHOT을 포함한 모든 검사 결과와 OFFSET은 재검사 전 상태로 유지됩니다.") |
| 325 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException( $"재검사 결과 중 NG 또는 비정상 판정이 {rejected.Length}개 있습니다.\n\n{shotList}\n\n이번 재검사 결과 전체를 반영하지 않습니다.\n정상 SHOT을 포함한 모든 검사 결과와 OFFSET은 재검사 전 상태로 유지됩니다."); |
| 328 | assignment | 값을 대상에 대입합니다: Step = "결과 저장 중" |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Write(ref _sampleResultMotion, (SampleResultMotion ?? progress) with { Step = "결과 저장 중" }) |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NotifySampleReviewStateChanged() |
| 330 | await | 비동기 완료를 기다립니다: await Task.Run(() => store.SaveReinspectionRevision(source, updates, DateTimeOffset.Now)) |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => store.SaveReinspectionRevision(source, updates, DateTimeOffset.Now)) |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.SaveReinspectionRevision(source, updates, DateTimeOffset.Now) |
| 330 | local-declaration | 지역 변수를 선언합니다: var path = await Task.Run(() => store.SaveReinspectionRevision(source, updates, DateTimeOffset.Now)); |
| 330 | variable-initializer | 변수의 초기값을 지정합니다: path = await Task.Run(() => store.SaveReinspectionRevision(source, updates, DateTimeOffset.Now)) |
| 331 | local-declaration | 지역 변수를 선언합니다: CSampleReviewResultFrame revised; |
| 332 | try | 예외 처리 범위입니다: try |
| 334 | assignment | 값을 대상에 대입합니다: revised = await OpenSampleResultAsync(path, frame.RecipeId, frame.RunId) |
| 334 | await | 비동기 완료를 기다립니다: await OpenSampleResultAsync(path, frame.RecipeId, frame.RunId) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenSampleResultAsync(path, frame.RecipeId, frame.RunId) |
| 336 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSampleReinspectionReloadException(path, error) |
| 338 | throw | 예외를 발생/전달합니다: throw new CSampleReinspectionReloadException(path, error); |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReporter($"SAMPLE {operation} 결과 저장: {path}") |
| 341 | return | 호출자에게 값 또는 제어를 반환합니다: return revised; |
| 343 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (token.IsCancellationRequested) |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReporter($"SAMPLE {operation} 작업을 중지했습니다.") |
| 346 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 348 | finally | 종료 정리 구간입니다: finally |
| 350 | assignment | 값을 대상에 대입합니다: _sampleReviewSubmitted = false |
| 351 | assignment | 값을 대상에 대입합니다: _sampleReviewFinishing = false |
| 352 | assignment | 값을 대상에 대입합니다: _sampleReviewPreviousPlan = null |
| 353 | assignment | 값을 대상에 대입합니다: _sampleReviewCancellation = null |
| 354 | local-declaration | 지역 변수를 선언합니다: var hadDisplayResult = SampleResultMotion?.DisplayResult is not null; |
| 354 | variable-initializer | 변수의 초기값을 지정합니다: hadDisplayResult = SampleResultMotion?.DisplayResult is not null |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Write(ref _sampleResultMotion, null) |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NotifySampleReviewStateChanged() |
| 357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 357 | if | 조건에 따라 분기합니다: if (hadDisplayResult) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunSampleResultInspectionAsync"]
 N0["L184 if"]
 M -->|포함| N0
 N1["L188 if"]
 M -->|포함| N1
 N2["L190 if"]
 M -->|포함| N2
 N3["L192 if"]
 M -->|포함| N3
 N4["L196 if"]
 M -->|포함| N4
 N5["L205 if"]
 N4 -->|포함| N5
 N6["L216 try"]
 M -->|포함| N6
 N7["L229 if"]
 N6 -->|포함| N7
 N8["L239 if"]
 N6 -->|포함| N8
 N9["L241 if"]
 N6 -->|포함| N9
 N10["L244 if"]
 N6 -->|포함| N10
 N11["L250 if"]
 N6 -->|포함| N11
 N12["L252 if"]
 N6 -->|포함| N12
 N13["L260 foreach"]
 N6 -->|포함| N13
 N14["L263 if"]
 N13 -->|포함| N14
 N15["L278 if"]
 N13 -->|포함| N15
 N16["L281 if"]
 N13 -->|포함| N16
 N17["L296 if"]
 N13 -->|포함| N17
 N18["L300 if"]
 N13 -->|포함| N18
 N19["L304 if"]
 N18 -->|포함| N19
 N20["L321 if"]
 N6 -->|포함| N20
 N21["L332 try"]
 N6 -->|포함| N21
 N22["L336 catch"]
 N21 -->|포함| N22
 N23["L343 catch"]
 N6 -->|포함| N23
 N24["L348 finally"]
 N6 -->|포함| N24
 N25["L357 if"]
 N24 -->|포함| N25
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RequireDirectlyInspectedShots` · L361–365

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:361–365](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L361-L365)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuReview.RequireDirectlyInspectedShots(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| points | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L94-L94) | RequireDirectlyInspectedShots | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L116-L116) | RequireDirectlyInspectedShots | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:139–139](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L139-L139) | RequireDirectlyInspectedShots | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:185–185](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L185-L185) | RequireDirectlyInspectedShots | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:221–221](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L221-L221) | RequireDirectlyInspectedShots | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 363 | points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Any<Drilling.UI.Views.CSampleReviewPointId>(System.Func<Drilling.UI.Views.CSampleReviewPointId, bool>) |
| 363 | frame.Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 364 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Any(point => frame.Shots.GetValueOrDefault(point) is not { IsDirectlyInspected: true }) |
| 363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Shots.GetValueOrDefault(point) |
| 363 | if | 조건에 따라 분기합니다: if (points.Any(point => frame.Shots.GetValueOrDefault(point) is not { IsDirectlyInspected: true })) |
| 364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("직접 검사한 SHOT만 결과 작업을 수행할 수 있습니다. 계산으로 산출된 SHOT은 작업할 수 없습니다.") |
| 364 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("직접 검사한 SHOT만 결과 작업을 수행할 수 있습니다. 계산으로 산출된 SHOT은 작업할 수 없습니다."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RequireDirectlyInspectedShots"]
 N0["L363 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetSampleResultMaxBeam` · L367–371

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:367–371](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L367-L371)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CMenuReview.GetSampleResultMaxBeam(Drilling.Common.Managers.ST_RECIPE_DEFINITION) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipe | Drilling.Common.Managers.ST_RECIPE_DEFINITION | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:194–194](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L194-L194) | GetSampleResultMaxBeam | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:228–228](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L228-L228) | GetSampleResultMaxBeam | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 369 | ReadRecipeInt | resolved | int Drilling.UI.Menu.Menus.CMenuReview.ReadRecipeInt(Drilling.Common.Managers.ST_RECIPE_DEFINITION, int, params string[]) · Drilling.UI/Menu/Menus/CMenuReview.cs:691 |
| 370 | CCellPatternCalculator.IsSupportedSplitBeamCount | resolved | bool Drilling.Common.Recipe.CCellPatternCalculator.IsSupportedSplitBeamCount(int) · Drilling.Common/Recipe/CCellPatternCalculator.cs:15 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadRecipeInt(recipe, 1, "SPLITED_BEAM_COUNT") |
| 369 | local-declaration | 지역 변수를 선언합니다: var split = ReadRecipeInt(recipe, 1, "SPLITED_BEAM_COUNT"); |
| 369 | variable-initializer | 변수의 초기값을 지정합니다: split = ReadRecipeInt(recipe, 1, "SPLITED_BEAM_COUNT") |
| 370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCellPatternCalculator.IsSupportedSplitBeamCount(split) |
| 370 | conditional-expression | 조건에 따라 결과식을 선택합니다: CCellPatternCalculator.IsSupportedSplitBeamCount(split) ? split * split : 1 |
| 370 | return | 호출자에게 값 또는 제어를 반환합니다: return CCellPatternCalculator.IsSupportedSplitBeamCount(split) ? split * split : 1; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadSampleResult` · L373–436

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:373–436](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L373-L436)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA Source, System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW> Rows, Drilling.UI.Views.CSampleReviewResultFrame Frame)> Drilling.UI.Menu.Menus.CMenuReview.ReadSampleResult(string, string, string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA Source, System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW> Rows, Drilling.UI.Views.CSampleReviewResultFrame Frame)> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| recipeId | string | None | False /  |
| runId | string | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L30-L30) | ReadSampleResult | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L93-L93) | ReadSampleResult | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L114-L114) | ReadSampleResult | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:138–138](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L138-L138) | ReadSampleResult | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:220–220](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L220-L220) | ReadSampleResult | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 379 | recipe.Id.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 380 | recipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 380 | _selectedRecipeIdProvider | resolved · 동적 구현 선택 가능 | string System.Func<string>.Invoke() |
| 381 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 382 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 383 | SampleResultCoordinateParameters | resolved | System.Collections.Generic.Dictionary<string, string> Drilling.UI.Menu.Menus.CMenuReview.SampleResultCoordinateParameters(Drilling.Common.Managers.ST_RECIPE_DEFINITION) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:492 |
| 384 | Task.Run | resolved | System.Threading.Tasks.Task<(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA source, System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW> rows, Drilling.UI.Views.CSampleReviewResultFrame)> System.Threading.Tasks.Task.Run<(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA source, System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW> rows, Drilling.UI.Views.CSampleReviewResultFrame)>(System.Func<System.Threading.Tasks.Task<(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA source, System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW> rows, Drilling.UI.Views.CSampleReviewResultFrame)>?>, System.Threading.CancellationToken) |
| 386 | store.Load | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> Drilling.Common.Review.CReviewResultFileBase.Load(string, System.Threading.CancellationToken) · Drilling.Common/Review/CReviewManager.cs:4343 |
| 387 | source.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 388 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 389 | plan.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<(int CellNo, string), Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ToDictionary<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int CellNo, string)>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int CellNo, string)>) |
| 389 | ToMatrixShotName | resolved | string Drilling.UI.Menu.Menus.CMenuReview.ToMatrixShotName(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.cs:2475 |
| 390 | new Dictionary<CSampleReviewPointId, ST_REVIEW_RESULT_FILE_ROW> | resolved | System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.Dictionary() |
| 391 | new Dictionary<CSampleReviewPointId, CSampleReviewMeasurement?> | resolved | System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.Dictionary() |
| 394 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 395 | layout.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<(int CellNo, string), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.TryGetValue((int CellNo, string), out Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| 395 | row.ShotName.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 395 | row.ShotName.Trim | resolved | string string.Trim() |
| 396 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 398 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 399 | MatchesResultGeometry | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.MatchesResultGeometry(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW, Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:483 |
| 400 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 403 | row.NgReason.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 404 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 404 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 406 | CManualInspectionCoordinateBridge.FromStage | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromStage(double, double, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:27 |
| 410 | new CSampleReviewPointId | resolved | Drilling.UI.Views.CSampleReviewPointId.CSampleReviewPointId(int, int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:30 |
| 411 | rows.TryAdd | resolved | bool System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.TryAdd(Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW) |
| 412 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 413 | values.Add | resolved | void System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.Add(Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?) |
| 413 | new | resolved | Drilling.UI.Views.CSampleReviewMeasurement.CSampleReviewMeasurement(string, double?, double?) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:31 |
| 420 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 421 | values.Values.OfType<CSampleReviewMeasurement>().Select(value => value.BeamNo).Distinct().Order().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 421 | values.Values.OfType<CSampleReviewMeasurement>().Select(value => value.BeamNo).Distinct().Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 421 | values.Values.OfType<CSampleReviewMeasurement>().Select(value => value.BeamNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 421 | values.Values.OfType<CSampleReviewMeasurement>().Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewMeasurement>.Select<Drilling.UI.Views.CSampleReviewMeasurement, int>(System.Func<Drilling.UI.Views.CSampleReviewMeasurement, int>) |
| 421 | values.Values.OfType<CSampleReviewMeasurement> | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewMeasurement> System.Collections.IEnumerable.OfType<Drilling.UI.Views.CSampleReviewMeasurement>() |
| 422 | new CSampleReviewResultFrame | resolved | Drilling.UI.Views.CSampleReviewResultFrame.CSampleReviewResultFrame(string, string, string, int, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:42 |
| 425 | DescribeSampleResultInspection | resolved | string Drilling.UI.Menu.Menus.CMenuReview.DescribeSampleResultInspection(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, System.Collections.Generic.IReadOnlyList<int>) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:456 |
| 426 | SampleResultType | resolved | string Drilling.UI.Menu.Menus.CMenuReview.SampleResultType(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:438 |
| 432 | CReviewResultCategory.Normalize | resolved | string Drilling.Common.Review.CReviewResultCategory.Normalize(string?) · Drilling.Common/Review/CReviewResultCategory.cs:18 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 377 | local-declaration | 지역 변수를 선언합니다: var recipe = _lastRecipe; |
| 377 | variable-initializer | 변수의 초기값을 지정합니다: recipe = _lastRecipe |
| 378 | local-declaration | 지역 변수를 선언합니다: var plan = _lastAllPlan; |
| 378 | variable-initializer | 변수의 초기값을 지정합니다: plan = _lastAllPlan |
| 379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipe.Id.Equals(recipeId, StringComparison.OrdinalIgnoreCase) |
| 379 | if | 조건에 따라 분기합니다: if (recipe is null &#124;&#124; plan is null &#124;&#124; !recipe.Id.Equals(recipeId, StringComparison.OrdinalIgnoreCase) &#124;&#124; !recipeId.Equals(_selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase)) |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipeId.Equals(_selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase) |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selectedRecipeIdProvider() |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Recipe 도면을 먼저 불러와 주세요.") |
| 381 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Recipe 도면을 먼저 불러와 주세요."); |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("검사 결과 저장소가 연결되지 않았습니다.") |
| 382 | local-declaration | 지역 변수를 선언합니다: var store = SampleResultFile ?? throw new InvalidOperationException("검사 결과 저장소가 연결되지 않았습니다."); |
| 382 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("검사 결과 저장소가 연결되지 않았습니다.") |
| 382 | variable-initializer | 변수의 초기값을 지정합니다: store = SampleResultFile ?? throw new InvalidOperationException("검사 결과 저장소가 연결되지 않았습니다.") |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleResultCoordinateParameters(recipe) |
| 383 | local-declaration | 지역 변수를 선언합니다: var parameters = SampleResultCoordinateParameters(recipe); |
| 383 | variable-initializer | 변수의 초기값을 지정합니다: parameters = SampleResultCoordinateParameters(recipe) |
| 384 | await | 비동기 완료를 기다립니다: await Task.Run(async () => { var source = await store.Load(path, token); if (!source.RecipeId.Equals(recipeId, StringComparison.OrdinalIgnoreCase)) throw new InvalidDataException("현재 Recipe와 다른 검사 결과입니다."); var layout = plan.Point |
| 384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(async () => { var source = await store.Load(path, token); if (!source.RecipeId.Equals(recipeId, StringComparison.OrdinalIgnoreCase)) throw new InvalidDataException("현재 Recipe와 다른 검사 결과입니다."); var layout = plan.P… |
| 384 | return | 호출자에게 값 또는 제어를 반환합니다: return await Task.Run(async () => { var source = await store.Load(path, token); if (!source.RecipeId.Equals(recipeId, StringComparison.OrdinalIgnoreCase)) throw new InvalidDataException("현재 Recipe와 다른 검사 결과입니다."); var layout = pla |
| 386 | await | 비동기 완료를 기다립니다: await store.Load(path, token) |
| 386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.Load(path, token) |
| 386 | local-declaration | 지역 변수를 선언합니다: var source = await store.Load(path, token); |
| 386 | variable-initializer | 변수의 초기값을 지정합니다: source = await store.Load(path, token) |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.RecipeId.Equals(recipeId, StringComparison.OrdinalIgnoreCase) |
| 387 | if | 조건에 따라 분기합니다: if (!source.RecipeId.Equals(recipeId, StringComparison.OrdinalIgnoreCase)) |
| 388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("현재 Recipe와 다른 검사 결과입니다.") |
| 388 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("현재 Recipe와 다른 검사 결과입니다."); |
| 389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.ToDictionary(point => (point.CellNo, ToMatrixShotName(point))) |
| 389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMatrixShotName(point) |
| 389 | local-declaration | 지역 변수를 선언합니다: var layout = plan.Points.ToDictionary(point => (point.CellNo, ToMatrixShotName(point))); |
| 389 | variable-initializer | 변수의 초기값을 지정합니다: layout = plan.Points.ToDictionary(point => (point.CellNo, ToMatrixShotName(point))) |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<CSampleReviewPointId, ST_REVIEW_RESULT_FILE_ROW>() |
| 390 | local-declaration | 지역 변수를 선언합니다: var rows = new Dictionary<CSampleReviewPointId, ST_REVIEW_RESULT_FILE_ROW>(); |
| 390 | variable-initializer | 변수의 초기값을 지정합니다: rows = new Dictionary<CSampleReviewPointId, ST_REVIEW_RESULT_FILE_ROW>() |
| 391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<CSampleReviewPointId, CSampleReviewMeasurement?>() |
| 391 | local-declaration | 지역 변수를 선언합니다: var values = new Dictionary<CSampleReviewPointId, CSampleReviewMeasurement?>(); |
| 391 | variable-initializer | 변수의 초기값을 지정합니다: values = new Dictionary<CSampleReviewPointId, CSampleReviewMeasurement?>() |
| 392 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in source.Rows) |
| 394 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.TryGetValue((row.CellNo, row.ShotName.Trim().ToUpperInvariant()), out var point) |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.ShotName.Trim().ToUpperInvariant() |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.ShotName.Trim() |
| 395 | if | 조건에 따라 분기합니다: if (!layout.TryGetValue((row.CellNo, row.ShotName.Trim().ToUpperInvariant()), out var point)) |
| 396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"CELL {row.CellNo} / {row.ShotName}을 현재 Recipe에서 찾을 수 없습니다.") |
| 396 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"CELL {row.CellNo} / {row.ShotName}을 현재 Recipe에서 찾을 수 없습니다."); |
| 397 | if | 조건에 따라 분기합니다: if (row.HeadNo != point.HeadNo) |
| 398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"CELL {row.CellNo} / {row.ShotName}의 Head가 다릅니다. (파일 H{row.HeadNo:00} / 현재 H{point.HeadNo:00})") |
| 398 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"CELL {row.CellNo} / {row.ShotName}의 Head가 다릅니다. (파일 H{row.HeadNo:00} / 현재 H{point.HeadNo:00})"); |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MatchesResultGeometry(row, point) |
| 399 | if | 조건에 따라 분기합니다: if (!MatchesResultGeometry(row, point)) |
| 400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"CELL {row.CellNo} / {row.ShotName} 위치가 현재 Recipe와 다릅니다.") |
| 400 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"CELL {row.CellNo} / {row.ShotName} 위치가 현재 Recipe와 다릅니다."); |
| 401 | continue | 다음 반복으로 진행합니다: continue; |
| 401 | if | 조건에 따라 분기합니다: if (row.Judge is not ("OK" or "NG")) |
| 402 | local-declaration | 지역 변수를 선언합니다: double? x = null, y = null; |
| 402 | variable-initializer | 변수의 초기값을 지정합니다: x = null |
| 402 | variable-initializer | 변수의 초기값을 지정합니다: y = null |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.NgReason.Equals(CReviewNgReasons.VisionFind, StringComparison.OrdinalIgnoreCase) |
| 403 | if | 조건에 따라 분기합니다: if (!row.NgReason.Equals(CReviewNgReasons.VisionFind, StringComparison.OrdinalIgnoreCase) && double.IsFinite(row.ErrorX) && double.IsFinite(row.ErrorY)) |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(row.ErrorX) |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(row.ErrorY) |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromStage(row.ErrorX, row.ErrorY, parameters, row.HeadNo) |
| 406 | local-declaration | 지역 변수를 선언합니다: var design = CManualInspectionCoordinateBridge.FromStage(row.ErrorX, row.ErrorY, parameters, row.HeadNo); |
| 406 | variable-initializer | 변수의 초기값을 지정합니다: design = CManualInspectionCoordinateBridge.FromStage(row.ErrorX, row.ErrorY, parameters, row.HeadNo) |
| 407 | assignment | 값을 대상에 대입합니다: x = design.XUm |
| 408 | assignment | 값을 대상에 대입합니다: y = design.YUm |
| 410 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSampleReviewPointId(point.CellNo, point.ShotNo, point.HeadNo) |
| 410 | local-declaration | 지역 변수를 선언합니다: var id = new CSampleReviewPointId(point.CellNo, point.ShotNo, point.HeadNo); |
| 410 | variable-initializer | 변수의 초기값을 지정합니다: id = new CSampleReviewPointId(point.CellNo, point.ShotNo, point.HeadNo) |
| 411 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.TryAdd(id, row) |
| 411 | if | 조건에 따라 분기합니다: if (!rows.TryAdd(id, row)) |
| 412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"CELL {row.CellNo} / {row.ShotName} 결과가 중복됩니다. 같은 SHOT의 여러 Beam 결과는 INSPECTION에서 확인해 주세요.") |
| 412 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"CELL {row.CellNo} / {row.ShotName} 결과가 중복됩니다. 같은 SHOT의 여러 Beam 결과는 INSPECTION에서 확인해 주세요."); |
| 413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Add(id, new(row.Judge, x, y) { BeamNo = row.BeamNo > 0 ? row.BeamNo : source.BeamNo, // Legacy result files have no source column; calculated/retained rows are not new inspections. IsDirectlyInspected = row.Result… |
| 413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(row.Judge, x, y) { BeamNo = row.BeamNo > 0 ? row.BeamNo : source.BeamNo, // Legacy result files have no source column; calculated/retained rows are not new inspections. IsDirectlyInspected = row.ResultSource is "" or… |
| 415 | assignment | 값을 대상에 대입합니다: BeamNo = row.BeamNo > 0 ? row.BeamNo : source.BeamNo |
| 415 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.BeamNo > 0 ? row.BeamNo : source.BeamNo |
| 417 | assignment | 값을 대상에 대입합니다: IsDirectlyInspected = row.ResultSource is "" or "MEASURED" or "EDITED" or "MANUAL" or "ERROR" |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("표시할 검사 결과가 없습니다.") |
| 420 | if | 조건에 따라 분기합니다: if (values.Count == 0) |
| 420 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("표시할 검사 결과가 없습니다."); |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Values.OfType<CSampleReviewMeasurement>().Select(value => value.BeamNo).Distinct().Order().ToArray() |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Values.OfType<CSampleReviewMeasurement>().Select(value => value.BeamNo).Distinct().Order() |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Values.OfType<CSampleReviewMeasurement>().Select(value => value.BeamNo).Distinct() |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Values.OfType<CSampleReviewMeasurement>().Select(value => value.BeamNo) |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Values.OfType<CSampleReviewMeasurement>() |
| 421 | local-declaration | 지역 변수를 선언합니다: var beams = values.Values.OfType<CSampleReviewMeasurement>().Select(value => value.BeamNo).Distinct().Order().ToArray(); |
| 421 | variable-initializer | 변수의 초기값을 지정합니다: beams = values.Values.OfType<CSampleReviewMeasurement>().Select(value => value.BeamNo).Distinct().Order().ToArray() |
| 422 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSampleReviewResultFrame(recipeId, runId, source.RunType, beams[0], values) { FilePath = source.FilePath, InspectionSummary = DescribeSampleResultInspection(source, beams), FileOffsetMethod = SampleResultType(source)… |
| 422 | return | 호출자에게 값 또는 제어를 반환합니다: return (source, rows, new CSampleReviewResultFrame(recipeId, runId, source.RunType, beams[0], values) { FilePath = source.FilePath, InspectionSummary = DescribeSampleResultInspection(source, beams), FileOffsetMethod = SampleResult |
| 424 | assignment | 값을 대상에 대입합니다: FilePath = source.FilePath |
| 425 | assignment | 값을 대상에 대입합니다: InspectionSummary = DescribeSampleResultInspection(source, beams) |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DescribeSampleResultInspection(source, beams) |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleResultType(source) |
| 426 | assignment | 값을 대상에 대입합니다: FileOffsetMethod = SampleResultType(source) switch { "ROUGH" => ENSampleOffsetMethod.Rough, "FINE" => ENSampleOffsetMethod.Fine, _ => ENSampleOffsetMethod.Direct } |
| 426 | switch-expression | 값별 결과식을 선택합니다: SampleResultType(source) switch { "ROUGH" => ENSampleOffsetMethod.Rough, "FINE" => ENSampleOffsetMethod.Fine, _ => ENSampleOffsetMethod.Direct } |
| 432 | assignment | 값을 대상에 대입합니다: RoughScope = CReviewResultCategory.Normalize(source.RuleScope) |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewResultCategory.Normalize(source.RuleScope) |
| 433 | assignment | 값을 대상에 대입합니다: ResultStatus = source.ResultStatus |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadSampleResult"]
 N0["L379 if"]
 M -->|포함| N0
 N1["L387 if"]
 M -->|포함| N1
 N2["L392 foreach"]
 M -->|포함| N2
 N3["L395 if"]
 N2 -->|포함| N3
 N4["L397 if"]
 N2 -->|포함| N4
 N5["L399 if"]
 N2 -->|포함| N5
 N6["L401 if"]
 N2 -->|포함| N6
 N7["L403 if"]
 N2 -->|포함| N7
 N8["L411 if"]
 N2 -->|포함| N8
 N9["L420 if"]
 M -->|포함| N9
 N10["L426 switch-expression"]
 M -->|포함| N10
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SampleResultType` · L438–454

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:438–454](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L438-L454)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CMenuReview.SampleResultType(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:426–426](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L426-L426) | SampleResultType | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:458–458](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L458-L458) | SampleResultType | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 440 | CReviewResultCategory.Normalize | resolved | string Drilling.Common.Review.CReviewResultCategory.Normalize(string?) · Drilling.Common/Review/CReviewResultCategory.cs:18 |
| 441 | CReviewResultCategory.Normalize | resolved | string Drilling.Common.Review.CReviewResultCategory.Normalize(string?) · Drilling.Common/Review/CReviewResultCategory.cs:18 |
| 442 | CReviewResultCategory.Normalize | resolved | string Drilling.Common.Review.CReviewResultCategory.Normalize(string?) · Drilling.Common/Review/CReviewResultCategory.cs:18 |
| 448 | source.Origin.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 452 | CReviewResultCategory.Manual | resolved | string? Drilling.Common.Review.CReviewResultCategory.Manual(string?) · Drilling.Common/Review/CReviewResultCategory.cs:8 |
| 452 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 452 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewResultCategory.Normalize(source.RunType) |
| 440 | local-declaration | 지역 변수를 선언합니다: var runType = CReviewResultCategory.Normalize(source.RunType); |
| 440 | variable-initializer | 변수의 초기값을 지정합니다: runType = CReviewResultCategory.Normalize(source.RunType) |
| 441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewResultCategory.Normalize(source.Rule) |
| 441 | local-declaration | 지역 변수를 선언합니다: var rule = CReviewResultCategory.Normalize(source.Rule); |
| 441 | variable-initializer | 변수의 초기값을 지정합니다: rule = CReviewResultCategory.Normalize(source.Rule) |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewResultCategory.Normalize(source.RuleScope) |
| 442 | local-declaration | 지역 변수를 선언합니다: var scope = CReviewResultCategory.Normalize(source.RuleScope); |
| 442 | variable-initializer | 변수의 초기값을 지정합니다: scope = CReviewResultCategory.Normalize(source.RuleScope) |
| 443 | conditional-expression | 조건에 따라 결과식을 선택합니다: source.FineLineCount > 0 ? source.FineLineCount : source.LineCount |
| 443 | local-declaration | 지역 변수를 선언합니다: var lines = source.FineLineCount > 0 ? source.FineLineCount : source.LineCount; |
| 443 | variable-initializer | 변수의 초기값을 지정합니다: lines = source.FineLineCount > 0 ? source.FineLineCount : source.LineCount |
| 444 | return | 호출자에게 값 또는 제어를 반환합니다: return runType switch { "ALL_SHOT" or "SELECT_SHOT" or "SELECT_LINE" or "SELECT" or "ROUGH" or "FINE" or "ONE_SHOT" or "ONE_LINE" or "BEAM_INSPECTION" => runType, _ when source.Origin.StartsWith("AUTO ZERO_LINE_FOLLOWUP", StringCo |
| 444 | switch-expression | 값별 결과식을 선택합니다: runType switch { "ALL_SHOT" or "SELECT_SHOT" or "SELECT_LINE" or "SELECT" or "ROUGH" or "FINE" or "ONE_SHOT" or "ONE_LINE" or "BEAM_INSPECTION" => runType, _ when source.Origin.StartsWith("AUTO ZERO_LINE_FOLLOWUP", StringCompariso |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Origin.StartsWith("AUTO ZERO_LINE_FOLLOWUP", StringComparison.OrdinalIgnoreCase) |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewResultCategory.Manual(Path.GetFileName(Path.GetDirectoryName(source.FilePath))) |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(Path.GetDirectoryName(source.FilePath)) |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(source.FilePath) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SampleResultType"]
 N0["L444 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DescribeSampleResultInspection` · L456–481

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:456–481](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L456-L481)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CMenuReview.DescribeSampleResultInspection(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, System.Collections.Generic.IReadOnlyList<int>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA | None | False /  |
| beams | System.Collections.Generic.IReadOnlyList<int> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:425–425](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L425-L425) | DescribeSampleResultInspection | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 458 | SampleResultType | resolved | string Drilling.UI.Menu.Menus.CMenuReview.SampleResultType(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:438 |
| 459 | CReviewResultCategory.Normalize | resolved | string Drilling.Common.Review.CReviewResultCategory.Normalize(string?) · Drilling.Common/Review/CReviewResultCategory.cs:18 |
| 461 | source.InspectionMethod.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 461 | source.InspectionMethod.Trim | resolved | string string.Trim() |
| 466 | source.InspectionMethod.Trim | resolved | string string.Trim() |
| 468 | mode.Replace | resolved | string string.Replace(char, char) |
| 471 | source.Origin.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 480 | string.Join | resolved | string string.Join<int>(string?, System.Collections.Generic.IEnumerable<int>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleResultType(source) |
| 458 | local-declaration | 지역 변수를 선언합니다: var mode = SampleResultType(source); |
| 458 | variable-initializer | 변수의 초기값을 지정합니다: mode = SampleResultType(source) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewResultCategory.Normalize(source.RuleScope) |
| 459 | local-declaration | 지역 변수를 선언합니다: var scope = CReviewResultCategory.Normalize(source.RuleScope); |
| 459 | variable-initializer | 변수의 초기값을 지정합니다: scope = CReviewResultCategory.Normalize(source.RuleScope) |
| 460 | conditional-expression | 조건에 따라 결과식을 선택합니다: source.FineLineCount > 0 ? source.FineLineCount : source.LineCount |
| 460 | local-declaration | 지역 변수를 선언합니다: var lines = source.FineLineCount > 0 ? source.FineLineCount : source.LineCount; |
| 460 | variable-initializer | 변수의 초기값을 지정합니다: lines = source.FineLineCount > 0 ? source.FineLineCount : source.LineCount |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.InspectionMethod.Trim().ToUpperInvariant() |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.InspectionMethod.Trim() |
| 461 | local-declaration | 지역 변수를 선언합니다: var method = source.InspectionMethod.Trim().ToUpperInvariant() switch { "IOF" or "FLYING" => "FLYING", "P2P" or "PTOP" => "PtoP", "" => "방식 미기록", _ => source.InspectionMethod.Trim() }; |
| 461 | switch-expression | 값별 결과식을 선택합니다: source.InspectionMethod.Trim().ToUpperInvariant() switch { "IOF" or "FLYING" => "FLYING", "P2P" or "PTOP" => "PtoP", "" => "방식 미기록", _ => source.InspectionMethod.Trim() } |
| 461 | variable-initializer | 변수의 초기값을 지정합니다: method = source.InspectionMethod.Trim().ToUpperInvariant() switch { "IOF" or "FLYING" => "FLYING", "P2P" or "PTOP" => "PtoP", "" => "방식 미기록", _ => source.InspectionMethod.Trim() } |
| 466 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.InspectionMethod.Trim() |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: mode.Replace('_', ' ') |
| 468 | local-declaration | 지역 변수를 선언합니다: var summary = mode.Replace('_', ' '); |
| 468 | variable-initializer | 변수의 초기값을 지정합니다: summary = mode.Replace('_', ' ') |
| 469 | if | 조건에 따라 분기합니다: if (mode == "FINE") |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Origin.Equals("AUTO", StringComparison.OrdinalIgnoreCase) |
| 471 | if | 조건에 따라 분기합니다: if (source.Origin.Equals("AUTO", StringComparison.OrdinalIgnoreCase)) |
| 472 | assignment | 값을 대상에 대입합니다: summary = $"AUTO {summary}" |
| 473 | if | 조건에 따라 분기합니다: if (lines > 0) |
| 474 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: summary += $" {lines} LINE" |
| 476 | else | 앞 조건이 거짓인 경로입니다: else |
| 476 | if | 조건에 따라 분기합니다: if (mode == "ROUGH") |
| 478 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: summary += scope switch { "HEAD" => " · HEAD", "HEAD_CELL" => " · HEAD + CELL", _ => "" } |
| 478 | switch-expression | 값별 결과식을 선택합니다: scope switch { "HEAD" => " · HEAD", "HEAD_CELL" => " · HEAD + CELL", _ => "" } |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", beams) |
| 480 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{summary} · {method} · BEAM {string.Join(", ", beams)}"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DescribeSampleResultInspection"]
 N0["L461 switch-expression"]
 M -->|포함| N0
 N1["L469 if"]
 M -->|포함| N1
 N2["L471 if"]
 N1 -->|포함| N2
 N3["L473 if"]
 N1 -->|포함| N3
 N4["L476 else"]
 N1 -->|포함| N4
 N5["L476 if"]
 N1 -->|포함| N5
 N6["L478 switch-expression"]
 N4 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MatchesResultGeometry` · L483–486

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:483–486](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L483-L486)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CMenuReview.MatchesResultGeometry(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW, Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW | None | False /  |
| point | Drilling.Common.Review.ST_REVIEW_PLAN_POINT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:245–245](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L245-L245) | MatchesResultGeometry | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:399–399](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L399-L399) | MatchesResultGeometry | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 485 | MatchesStoredDesignCoordinate | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.MatchesStoredDesignCoordinate(double?, double, bool) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:489 |
| 486 | MatchesStoredDesignCoordinate | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.MatchesStoredDesignCoordinate(double?, double, bool) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:489 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MatchesStoredDesignCoordinate(row.DesignX, point.DesignX, row.DesignXStoredAtMicrometerPrecision) |
| 486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MatchesStoredDesignCoordinate(row.DesignY, point.DesignY, row.DesignYStoredAtMicrometerPrecision) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MatchesStoredDesignCoordinate` · L489–490

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:489–490](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L489-L490)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CMenuReview.MatchesStoredDesignCoordinate(double?, double, bool) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| stored | double? | None | False /  |
| current | double | None | False /  |
| micrometerPrecision | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:485–485](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L485-L485) | MatchesStoredDesignCoordinate | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:486–486](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L486-L486) | MatchesStoredDesignCoordinate | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 490 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 490 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(value - current) |
| 490 | conditional-expression | 조건에 따라 결과식을 선택합니다: micrometerPrecision ? 0.000500001 : 0.0001 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SampleResultCoordinateParameters` · L492–500

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:492–500](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L492-L500)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, string> Drilling.UI.Menu.Menus.CMenuReview.SampleResultCoordinateParameters(Drilling.Common.Managers.ST_RECIPE_DEFINITION) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipe | Drilling.Common.Managers.ST_RECIPE_DEFINITION | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:167–167](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L167-L167) | SampleResultCoordinateParameters | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L31-L31) | SampleResultCoordinateParameters | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:95–95](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L95-L95) | SampleResultCoordinateParameters | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:256–256](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L256-L256) | SampleResultCoordinateParameters | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:383–383](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L383-L383) | SampleResultCoordinateParameters | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 494 | new Dictionary<string, string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 496 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 497 | LoadCoordinatePreviewSettings | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> Drilling.UI.Menu.Menus.CMenuReview.LoadCoordinatePreviewSettings() · Drilling.UI/Menu/Menus/CMenuReview.cs:602 |
| 498 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase) |
| 494 | local-declaration | 지역 변수를 선언합니다: var parameters = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase); |
| 494 | variable-initializer | 변수의 초기값을 지정합니다: parameters = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase) |
| 495 | foreach | 컬렉션 요소를 순회합니다: foreach (var entry in recipe.Parameters) |
| 496 | assignment | 값을 대상에 대입합니다: parameters[entry.Key] = entry.Value |
| 496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(entry.Key) |
| 496 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(entry.Key)) |
| 497 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadCoordinatePreviewSettings() |
| 497 | foreach | 컬렉션 요소를 순회합니다: foreach (var entry in LoadCoordinatePreviewSettings()) |
| 498 | assignment | 값을 대상에 대입합니다: parameters[entry.Key] = entry.Value |
| 498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(entry.Key) |
| 498 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(entry.Key)) |
| 499 | return | 호출자에게 값 또는 제어를 반환합니다: return parameters; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SampleResultCoordinateParameters"]
 N0["L495 foreach"]
 M -->|포함| N0
 N1["L496 if"]
 N0 -->|포함| N1
 N2["L497 foreach"]
 M -->|포함| N2
 N3["L498 if"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
