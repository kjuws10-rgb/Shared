# Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | 40ff0fb85e2fb81d27a98b4980bf7ff243100c1a3430dc7e3f675d3aaa688623 |
| 파일 분류 | code |
| 원본 크기/행 | 27,231 bytes / 425 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/002b7439d3a1a75bd5cc.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CMenuReview | ClassDeclaration | 11–425 | CMenuReview |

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
| EditSampleResultAsync | MethodDeclaration | L86–106 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Menu.Menus.CMenuReview.EditSampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, double, double) |
| SetSampleResultJudgeAsync | MethodDeclaration | L108–129 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Menu.Menus.CMenuReview.SetSampleResultJudgeAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, string) |
| CopySampleResultAsync | MethodDeclaration | L131–159 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Menu.Menus.CMenuReview.CopySampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleReviewPointId, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, Drilling.UI.Views.ENSampleResultCopyAxes) |
| MoveSampleResultShotAsync | MethodDeclaration | L161–162 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuReview.MoveSampleResultShotAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleReviewPointId) |
| ReinspectSampleResultAsync | MethodDeclaration | L164–166 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Menu.Menus.CMenuReview.ReinspectSampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>) |
| RunSampleResultMotionAsync | MethodDeclaration | L168–294 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Menu.Menus.CMenuReview.RunSampleResultMotionAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, bool, System.Func<bool, string, int, int?>?) |
| GetSampleResultMaxBeam | MethodDeclaration | L296–300 | int Drilling.UI.Menu.Menus.CMenuReview.GetSampleResultMaxBeam(Drilling.Common.Managers.ST_RECIPE_DEFINITION) |
| ReadSampleResult | MethodDeclaration | L302–360 | System.Threading.Tasks.Task<(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA Source, System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW> Rows, Drilling.UI.Views.CSampleReviewResultFrame Frame)> Drilling.UI.Menu.Menus.CMenuReview.ReadSampleResult(string, string, string, System.Threading.CancellationToken) |
| SampleResultType | MethodDeclaration | L362–378 | string Drilling.UI.Menu.Menus.CMenuReview.SampleResultType(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA) |
| DescribeSampleResultInspection | MethodDeclaration | L380–405 | string Drilling.UI.Menu.Menus.CMenuReview.DescribeSampleResultInspection(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, System.Collections.Generic.IReadOnlyList<int>) |
| MatchesResultGeometry | MethodDeclaration | L407–410 | bool Drilling.UI.Menu.Menus.CMenuReview.MatchesResultGeometry(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW, Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| MatchesStoredDesignCoordinate | MethodDeclaration | L413–414 | bool Drilling.UI.Menu.Menus.CMenuReview.MatchesStoredDesignCoordinate(double?, double, bool) |
| SampleResultCoordinateParameters | MethodDeclaration | L416–424 | System.Collections.Generic.Dictionary<string, string> Drilling.UI.Menu.Menus.CMenuReview.SampleResultCoordinateParameters(Drilling.Common.Managers.ST_RECIPE_DEFINITION) |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `SampleResultFile` · L13–13

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.CReviewResultFileBase? Drilling.UI.Menu.Menus.CMenuReview.SampleResultFile |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | Drilling.Common.Review.CReviewResultFileBase? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SampleResultFile` · L13–13

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.CReviewResultFileBase? Drilling.UI.Menu.Menus.CMenuReview.SampleResultFile.get |
| 접근/수식자 | Internal / get |
| 반환/값 타입 | Drilling.Common.Review.CReviewResultFileBase? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_SampleResultFile` · L13–13

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L13-L13)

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

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CMenuReview.SampleResultDirectory |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleResultMotion` · L15–15

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleResultMotionProgress? Drilling.UI.Menu.Menus.CMenuReview._sampleResultMotion |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleResultMotionProgress? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:237:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SampleResultMotion` · L16–16

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L16-L16)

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

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:18–32](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L18-L32)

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
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L105-L105) | OpenSampleResultAsync | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:128–128](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L128-L128) | OpenSampleResultAsync | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:158–158](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L158-L158) | OpenSampleResultAsync | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:278–278](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L278-L278) | OpenSampleResultAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 20 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 21 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 23 | store.ListCorrectionResults | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>> Drilling.Common.Review.CReviewResultFileBase.ListCorrectionResults(System.Threading.CancellationToken) · Drilling.Common/Review/CReviewManager.cs:4340 |
| 24 | catalog.FirstOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM? System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>.FirstOrDefault<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>(System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM, bool>) |
| 25 | item.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 28 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 30 | ReadSampleResult | resolved | System.Threading.Tasks.Task<(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA Source, System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW> Rows, Drilling.UI.Views.CSampleReviewResultFrame Frame)> Drilling.UI.Menu.Menus.CMenuReview.ReadSampleResult(string, string, string, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:302 |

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

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:34–84](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L34-L84)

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
| 50 | new | resolved | Drilling.UI.Views.CSampleReviewPointId.CSampleReviewPointId(int, int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:21 |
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
| 81 | new CSampleReviewPointId | resolved | Drilling.UI.Views.CSampleReviewPointId.CSampleReviewPointId(int, int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:21 |
| 82 | new CManualInspectionUiOffset | resolved | Drilling.UI.Views.CManualInspectionUiOffset.CManualInspectionUiOffset(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:28 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 37 | if | 조건에 따라 분기합니다: if (method != ENSampleOffsetMethod.Direct && method != frame.NativeOffsetMethod) |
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
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("FINE 보간은 유효한 OK 결과만 있을 때 가능합니다. 결과를 수정하거나 1:1을 선택해 주세요.") |
| 57 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("FINE 보간은 유효한 OK 결과만 있을 때 가능합니다. 결과를 수정하거나 1:1을 선택해 주세요."); |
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
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("ROUGH 적용 범위에 기준 SHOT이 여러 개 있습니다. 1:1을 선택해 주세요.") |
| 73 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("ROUGH 적용 범위에 기준 SHOT이 여러 개 있습니다. 1:1을 선택해 주세요."); |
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

### MethodDeclaration `EditSampleResultAsync` · L86–106

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:86–106](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L86-L106)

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
| 93 | ReadSampleResult | resolved | System.Threading.Tasks.Task<(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA Source, System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW> Rows, Drilling.UI.Views.CSampleReviewResultFrame Frame)> Drilling.UI.Menu.Menus.CMenuReview.ReadSampleResult(string, string, string, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:302 |
| 94 | SampleResultCoordinateParameters | resolved | System.Collections.Generic.Dictionary<string, string> Drilling.UI.Menu.Menus.CMenuReview.SampleResultCoordinateParameters(Drilling.Common.Managers.ST_RECIPE_DEFINITION) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:416 |
| 95 | CScannerAxisTransform.ReadStageDirection | resolved | double Drilling.Common.Recipe.CScannerAxisTransform.ReadStageDirection(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1279 |
| 96 | points.Distinct().Select(point => { if (!rows.TryGetValue(point, out var row)) throw new InvalidOperationException("결과 파일에서 선택한 SHOT을 찾을 수 없습니다."); return new ST_REVIEW_RESULT_EDIT_UPDATE(row.CellNo, row.ShotKey, row.ShotName, loaded.GetShotBeam(point), xMm, stageY, row.Judge); }).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE>.ToArray<Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE>() |
| 96 | points.Distinct().Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Select<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE>(System.Func<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE>) |
| 96 | points.Distinct | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Distinct<Drilling.UI.Views.CSampleReviewPointId>() |
| 98 | rows.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.TryGetValue(Drilling.UI.Views.CSampleReviewPointId, out Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW) |
| 99 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 100 | new ST_REVIEW_RESULT_EDIT_UPDATE | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE.ST_REVIEW_RESULT_EDIT_UPDATE(int, string, string, int, double, double, string) · Drilling.Common/Review/CReviewManager.cs:4289 |
| 101 | loaded.GetShotBeam | resolved | int Drilling.UI.Views.CSampleReviewResultFrame.GetShotBeam(Drilling.UI.Views.CSampleReviewPointId) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:47 |
| 104 | Task.Run | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task.Run<string>(System.Func<System.Threading.Tasks.Task<string>?>) |
| 104 | store.SaveEditedRevision | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string> Drilling.Common.Review.CReviewResultFileBase.SaveEditedRevision(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE>, System.DateTimeOffset, System.Threading.CancellationToken) · Drilling.Common/Review/CReviewManager.cs:4335 |
| 105 | OpenSampleResultAsync | resolved | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Menu.Menus.CMenuReview.OpenSampleResultAsync(string?, string, string) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:18 |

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
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleResultCoordinateParameters(_lastRecipe!) |
| 94 | local-declaration | 지역 변수를 선언합니다: var parameters = SampleResultCoordinateParameters(_lastRecipe!); |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: parameters = SampleResultCoordinateParameters(_lastRecipe!) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisTransform.ReadStageDirection(parameters) |
| 95 | local-declaration | 지역 변수를 선언합니다: var stageY = yMm * CScannerAxisTransform.ReadStageDirection(parameters); |
| 95 | variable-initializer | 변수의 초기값을 지정합니다: stageY = yMm * CScannerAxisTransform.ReadStageDirection(parameters) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Distinct() |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Distinct().Select(point => { if (!rows.TryGetValue(point, out var row)) throw new InvalidOperationException("결과 파일에서 선택한 SHOT을 찾을 수 없습니다."); return new ST_REVIEW_RESULT_EDIT_UPDATE(row.CellNo, row.ShotKey, row.Sho… |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Distinct().Select(point => { if (!rows.TryGetValue(point, out var row)) throw new InvalidOperationException("결과 파일에서 선택한 SHOT을 찾을 수 없습니다."); return new ST_REVIEW_RESULT_EDIT_UPDATE(row.CellNo, row.ShotKey, row.Sho… |
| 96 | local-declaration | 지역 변수를 선언합니다: var updates = points.Distinct().Select(point => { if (!rows.TryGetValue(point, out var row)) throw new InvalidOperationException("결과 파일에서 선택한 SHOT을 찾을 수 없습니다."); return new ST_REVIEW_RESULT_EDIT_UPDATE(row.CellNo, row.ShotKey, row |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: updates = points.Distinct().Select(point => { if (!rows.TryGetValue(point, out var row)) throw new InvalidOperationException("결과 파일에서 선택한 SHOT을 찾을 수 없습니다."); return new ST_REVIEW_RESULT_EDIT_UPDATE(row.CellNo, row.ShotKey, row.Sho |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.TryGetValue(point, out var row) |
| 98 | if | 조건에 따라 분기합니다: if (!rows.TryGetValue(point, out var row)) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("결과 파일에서 선택한 SHOT을 찾을 수 없습니다.") |
| 99 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("결과 파일에서 선택한 SHOT을 찾을 수 없습니다."); |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_RESULT_EDIT_UPDATE(row.CellNo, row.ShotKey, row.ShotName, loaded.GetShotBeam(point), xMm, stageY, row.Judge) |
| 100 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_REVIEW_RESULT_EDIT_UPDATE(row.CellNo, row.ShotKey, row.ShotName, loaded.GetShotBeam(point), xMm, stageY, row.Judge); |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.GetShotBeam(point) |
| 103 | local-declaration | 지역 변수를 선언합니다: var store = SampleResultFile!; |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: store = SampleResultFile! |
| 104 | await | 비동기 완료를 기다립니다: await Task.Run(() => store.SaveEditedRevision(source, updates, DateTimeOffset.Now)) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => store.SaveEditedRevision(source, updates, DateTimeOffset.Now)) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.SaveEditedRevision(source, updates, DateTimeOffset.Now) |
| 104 | local-declaration | 지역 변수를 선언합니다: var path = await Task.Run(() => store.SaveEditedRevision(source, updates, DateTimeOffset.Now)); |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: path = await Task.Run(() => store.SaveEditedRevision(source, updates, DateTimeOffset.Now)) |
| 105 | await | 비동기 완료를 기다립니다: await OpenSampleResultAsync(path, frame.RecipeId, frame.RunId) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenSampleResultAsync(path, frame.RecipeId, frame.RunId) |
| 105 | return | 호출자에게 값 또는 제어를 반환합니다: return await OpenSampleResultAsync(path, frame.RecipeId, frame.RunId); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EditSampleResultAsync"]
 N0["L89 if"]
 M -->|포함| N0
 N1["L91 if"]
 M -->|포함| N1
 N2["L98 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetSampleResultJudgeAsync` · L108–129

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:108–129](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L108-L129)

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
| 112 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?, string?) |
| 112 | nameof | unresolved | None |
| 113 | ReadSampleResult | resolved | System.Threading.Tasks.Task<(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA Source, System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW> Rows, Drilling.UI.Views.CSampleReviewResultFrame Frame)> Drilling.UI.Menu.Menus.CMenuReview.ReadSampleResult(string, string, string, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:302 |
| 114 | new List<ST_REVIEW_RESULT_JUDGE_UPDATE> | resolved | System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_JUDGE_UPDATE>.List() |
| 115 | points.Distinct | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Distinct<Drilling.UI.Views.CSampleReviewPointId>() |
| 117 | rows.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.TryGetValue(Drilling.UI.Views.CSampleReviewPointId, out Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW) |
| 118 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 120 | loaded.Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 121 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 121 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 122 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 123 | updates.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_JUDGE_UPDATE>.Add(Drilling.Common.Review.ST_REVIEW_RESULT_JUDGE_UPDATE) |
| 123 | new | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_JUDGE_UPDATE.ST_REVIEW_RESULT_JUDGE_UPDATE(int, string, string, int, string) · Drilling.Common/Review/CReviewManager.cs:4298 |
| 123 | loaded.GetShotBeam | resolved | int Drilling.UI.Views.CSampleReviewResultFrame.GetShotBeam(Drilling.UI.Views.CSampleReviewPointId) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:47 |
| 127 | Task.Run | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task.Run<string>(System.Func<System.Threading.Tasks.Task<string>?>) |
| 127 | store.SaveJudgeRevision | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string> Drilling.Common.Review.CReviewResultFileBase.SaveJudgeRevision(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_JUDGE_UPDATE>, System.DateTimeOffset, System.Threading.CancellationToken) · Drilling.Common/Review/CReviewManager.cs:4336 |
| 128 | OpenSampleResultAsync | resolved | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Menu.Menus.CMenuReview.OpenSampleResultAsync(string?, string, string) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:18 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 111 | if | 조건에 따라 분기합니다: if (judge is not ("OK" or "NG")) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("OK 또는 NG를 선택해 주세요.", nameof(judge)) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(judge) |
| 112 | throw | 예외를 발생/전달합니다: throw new ArgumentException("OK 또는 NG를 선택해 주세요.", nameof(judge)); |
| 113 | assignment | 값을 대상에 대입합니다: var (source, rows, loaded) = await ReadSampleResult(frame.FilePath, frame.RecipeId, frame.RunId) |
| 113 | await | 비동기 완료를 기다립니다: await ReadSampleResult(frame.FilePath, frame.RecipeId, frame.RunId) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSampleResult(frame.FilePath, frame.RecipeId, frame.RunId) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_REVIEW_RESULT_JUDGE_UPDATE>() |
| 114 | local-declaration | 지역 변수를 선언합니다: var updates = new List<ST_REVIEW_RESULT_JUDGE_UPDATE>(); |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: updates = new List<ST_REVIEW_RESULT_JUDGE_UPDATE>() |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Distinct() |
| 115 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in points.Distinct()) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.TryGetValue(point, out var row) |
| 117 | if | 조건에 따라 분기합니다: if (!rows.TryGetValue(point, out var row)) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("판정을 변경할 SHOT을 결과 파일에서 찾을 수 없습니다.") |
| 118 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("판정을 변경할 SHOT을 결과 파일에서 찾을 수 없습니다."); |
| 119 | continue | 다음 반복으로 진행합니다: continue; |
| 119 | if | 조건에 따라 분기합니다: if (row.Judge == judge) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.Shots.GetValueOrDefault(point) |
| 120 | local-declaration | 지역 변수를 선언합니다: var measurement = loaded.Shots.GetValueOrDefault(point); |
| 120 | variable-initializer | 변수의 초기값을 지정합니다: measurement = loaded.Shots.GetValueOrDefault(point) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(measurement?.XUm) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(measurement?.YUm) |
| 121 | if | 조건에 따라 분기합니다: if (judge == "OK" && (!CManualInspectionUiPoint.Finite(measurement?.XUm) &#124;&#124; !CManualInspectionUiPoint.Finite(measurement?.YUm))) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("X/Y 값이 없는 SHOT은 결과값을 먼저 입력해 주세요.") |
| 122 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("X/Y 값이 없는 SHOT은 결과값을 먼저 입력해 주세요."); |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: updates.Add(new(row.CellNo, row.ShotKey, row.ShotName, loaded.GetShotBeam(point), judge)) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(row.CellNo, row.ShotKey, row.ShotName, loaded.GetShotBeam(point), judge) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.GetShotBeam(point) |
| 125 | if | 조건에 따라 분기합니다: if (updates.Count == 0) |
| 125 | return | 호출자에게 값 또는 제어를 반환합니다: return loaded; |
| 126 | local-declaration | 지역 변수를 선언합니다: var store = SampleResultFile!; |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: store = SampleResultFile! |
| 127 | await | 비동기 완료를 기다립니다: await Task.Run(() => store.SaveJudgeRevision(source, updates, DateTimeOffset.Now)) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => store.SaveJudgeRevision(source, updates, DateTimeOffset.Now)) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.SaveJudgeRevision(source, updates, DateTimeOffset.Now) |
| 127 | local-declaration | 지역 변수를 선언합니다: var path = await Task.Run(() => store.SaveJudgeRevision(source, updates, DateTimeOffset.Now)); |
| 127 | variable-initializer | 변수의 초기값을 지정합니다: path = await Task.Run(() => store.SaveJudgeRevision(source, updates, DateTimeOffset.Now)) |
| 128 | await | 비동기 완료를 기다립니다: await OpenSampleResultAsync(path, frame.RecipeId, frame.RunId) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenSampleResultAsync(path, frame.RecipeId, frame.RunId) |
| 128 | return | 호출자에게 값 또는 제어를 반환합니다: return await OpenSampleResultAsync(path, frame.RecipeId, frame.RunId); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetSampleResultJudgeAsync"]
 N0["L111 if"]
 M -->|포함| N0
 N1["L115 foreach"]
 M -->|포함| N1
 N2["L117 if"]
 N1 -->|포함| N2
 N3["L119 if"]
 N1 -->|포함| N3
 N4["L121 if"]
 N1 -->|포함| N4
 N5["L125 if"]
 M -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CopySampleResultAsync` · L131–159

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:131–159](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L131-L159)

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
| 134 | Enum.IsDefined | resolved | bool System.Enum.IsDefined<Drilling.UI.Views.ENSampleResultCopyAxes>(Drilling.UI.Views.ENSampleResultCopyAxes) |
| 135 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?) |
| 135 | nameof | unresolved | None |
| 136 | ReadSampleResult | resolved | System.Threading.Tasks.Task<(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA Source, System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW> Rows, Drilling.UI.Views.CSampleReviewResultFrame Frame)> Drilling.UI.Menu.Menus.CMenuReview.ReadSampleResult(string, string, string, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:302 |
| 137 | rows.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.TryGetValue(Drilling.UI.Views.CSampleReviewPointId, out Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW) |
| 138 | loaded.Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 139 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 139 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 140 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 141 | targets.Where(target => target != reference).Distinct().Select(target => { if (!rows.TryGetValue(target, out var row)) throw new InvalidOperationException("복사할 SHOT을 결과 파일에서 찾을 수 없습니다."); var measurement = loaded.Shots.GetValueOrDefault(target); if (axes == ENSampleResultCopyAxes.X && !CManualInspectionUiPoint.Finite(measurement?.YUm) &#124;&#124; axes == EN… | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE>.ToArray<Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE>() |
| 141 | targets.Where(target => target != reference).Distinct().Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Select<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE>(System.Func<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE>) |
| 141 | targets.Where(target => target != reference).Distinct | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Distinct<Drilling.UI.Views.CSampleReviewPointId>() |
| 141 | targets.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Where<Drilling.UI.Views.CSampleReviewPointId>(System.Func<Drilling.UI.Views.CSampleReviewPointId, bool>) |
| 143 | rows.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.TryGetValue(Drilling.UI.Views.CSampleReviewPointId, out Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW) |
| 144 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 145 | loaded.Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 146 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 147 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 148 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 149 | new ST_REVIEW_RESULT_EDIT_UPDATE | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE.ST_REVIEW_RESULT_EDIT_UPDATE(int, string, string, int, double, double, string) · Drilling.Common/Review/CReviewManager.cs:4289 |
| 149 | loaded.GetShotBeam | resolved | int Drilling.UI.Views.CSampleReviewResultFrame.GetShotBeam(Drilling.UI.Views.CSampleReviewPointId) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:47 |
| 155 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 157 | Task.Run | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task.Run<string>(System.Func<System.Threading.Tasks.Task<string>?>) |
| 157 | store.SaveEditedRevision | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string> Drilling.Common.Review.CReviewResultFileBase.SaveEditedRevision(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE>, System.DateTimeOffset, System.Threading.CancellationToken) · Drilling.Common/Review/CReviewManager.cs:4335 |
| 158 | OpenSampleResultAsync | resolved | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Menu.Menus.CMenuReview.OpenSampleResultAsync(string?, string, string) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:18 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enum.IsDefined(axes) |
| 134 | if | 조건에 따라 분기합니다: if (!Enum.IsDefined(axes)) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(axes)) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(axes) |
| 135 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(axes)); |
| 136 | assignment | 값을 대상에 대입합니다: var (source, rows, loaded) = await ReadSampleResult(frame.FilePath, frame.RecipeId, frame.RunId) |
| 136 | await | 비동기 완료를 기다립니다: await ReadSampleResult(frame.FilePath, frame.RecipeId, frame.RunId) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSampleResult(frame.FilePath, frame.RecipeId, frame.RunId) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.TryGetValue(reference, out var referenceRow) |
| 137 | if | 조건에 따라 분기합니다: if (!rows.TryGetValue(reference, out var referenceRow) &#124;&#124; loaded.Shots.GetValueOrDefault(reference) is not { XUm: double x, YUm: double y } &#124;&#124; !double.IsFinite(x) &#124;&#124; !double.IsFinite(y)) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.Shots.GetValueOrDefault(reference) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(x) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(y) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("복사 기준 SHOT에 유효한 X/Y 값이 없습니다.") |
| 140 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("복사 기준 SHOT에 유효한 X/Y 값이 없습니다."); |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Where(target => target != reference).Distinct() |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Where(target => target != reference) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Where(target => target != reference).Distinct().Select(target => { if (!rows.TryGetValue(target, out var row)) throw new InvalidOperationException("복사할 SHOT을 결과 파일에서 찾을 수 없습니다."); var measurement = loaded.Shots.G… |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Where(target => target != reference).Distinct().Select(target => { if (!rows.TryGetValue(target, out var row)) throw new InvalidOperationException("복사할 SHOT을 결과 파일에서 찾을 수 없습니다."); var measurement = loaded.Shots.G… |
| 141 | local-declaration | 지역 변수를 선언합니다: var updates = targets.Where(target => target != reference).Distinct().Select(target => { if (!rows.TryGetValue(target, out var row)) throw new InvalidOperationException("복사할 SHOT을 결과 파일에서 찾을 수 없습니다."); var measurement = loaded.Sho |
| 141 | variable-initializer | 변수의 초기값을 지정합니다: updates = targets.Where(target => target != reference).Distinct().Select(target => { if (!rows.TryGetValue(target, out var row)) throw new InvalidOperationException("복사할 SHOT을 결과 파일에서 찾을 수 없습니다."); var measurement = loaded.Shots.G |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.TryGetValue(target, out var row) |
| 143 | if | 조건에 따라 분기합니다: if (!rows.TryGetValue(target, out var row)) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("복사할 SHOT을 결과 파일에서 찾을 수 없습니다.") |
| 144 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("복사할 SHOT을 결과 파일에서 찾을 수 없습니다."); |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.Shots.GetValueOrDefault(target) |
| 145 | local-declaration | 지역 변수를 선언합니다: var measurement = loaded.Shots.GetValueOrDefault(target); |
| 145 | variable-initializer | 변수의 초기값을 지정합니다: measurement = loaded.Shots.GetValueOrDefault(target) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(measurement?.YUm) |
| 146 | if | 조건에 따라 분기합니다: if (axes == ENSampleResultCopyAxes.X && !CManualInspectionUiPoint.Finite(measurement?.YUm) &#124;&#124; axes == ENSampleResultCopyAxes.Y && !CManualInspectionUiPoint.Finite(measurement?.XUm)) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(measurement?.XUm) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("유지할 축의 값이 없는 SHOT에는 X/Y값 복사를 사용해 주세요.") |
| 148 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("유지할 축의 값이 없는 SHOT에는 X/Y값 복사를 사용해 주세요."); |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.GetShotBeam(target) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_RESULT_EDIT_UPDATE(row.CellNo, row.ShotKey, row.ShotName, loaded.GetShotBeam(target), axes == ENSampleResultCopyAxes.Y ? row.ErrorX : referenceRow.ErrorX, axes == ENSampleResultCopyAxes.X ? row.ErrorY : ref… |
| 149 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_REVIEW_RESULT_EDIT_UPDATE(row.CellNo, row.ShotKey, row.ShotName, loaded.GetShotBeam(target), axes == ENSampleResultCopyAxes.Y ? row.ErrorX : referenceRow.ErrorX, axes == ENSampleResultCopyAxes.X ? row.ErrorY : refere |
| 150 | conditional-expression | 조건에 따라 결과식을 선택합니다: axes == ENSampleResultCopyAxes.Y ? row.ErrorX : referenceRow.ErrorX |
| 151 | conditional-expression | 조건에 따라 결과식을 선택합니다: axes == ENSampleResultCopyAxes.X ? row.ErrorY : referenceRow.ErrorY |
| 154 | if | 조건에 따라 분기합니다: if (updates.Length == 0) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("기준 SHOT 외에 복사할 SHOT을 선택해 주세요.") |
| 155 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("기준 SHOT 외에 복사할 SHOT을 선택해 주세요."); |
| 156 | local-declaration | 지역 변수를 선언합니다: var store = SampleResultFile!; |
| 156 | variable-initializer | 변수의 초기값을 지정합니다: store = SampleResultFile! |
| 157 | await | 비동기 완료를 기다립니다: await Task.Run(() => store.SaveEditedRevision(source, updates, DateTimeOffset.Now)) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => store.SaveEditedRevision(source, updates, DateTimeOffset.Now)) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.SaveEditedRevision(source, updates, DateTimeOffset.Now) |
| 157 | local-declaration | 지역 변수를 선언합니다: var path = await Task.Run(() => store.SaveEditedRevision(source, updates, DateTimeOffset.Now)); |
| 157 | variable-initializer | 변수의 초기값을 지정합니다: path = await Task.Run(() => store.SaveEditedRevision(source, updates, DateTimeOffset.Now)) |
| 158 | await | 비동기 완료를 기다립니다: await OpenSampleResultAsync(path, frame.RecipeId, frame.RunId) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenSampleResultAsync(path, frame.RecipeId, frame.RunId) |
| 158 | return | 호출자에게 값 또는 제어를 반환합니다: return await OpenSampleResultAsync(path, frame.RecipeId, frame.RunId); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CopySampleResultAsync"]
 N0["L134 if"]
 M -->|포함| N0
 N1["L137 if"]
 M -->|포함| N1
 N2["L143 if"]
 M -->|포함| N2
 N3["L146 if"]
 M -->|포함| N3
 N4["L154 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MoveSampleResultShotAsync` · L161–162

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:161–162](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L161-L162)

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
| 162 | RunSampleResultMotionAsync | resolved | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Menu.Menus.CMenuReview.RunSampleResultMotionAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, bool, System.Func<bool, string, int, int?>?) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:168 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 162 | await | 비동기 완료를 기다립니다: await RunSampleResultMotionAsync(frame, [point], moveOnly: true) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSampleResultMotionAsync(frame, [point], moveOnly: true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReinspectSampleResultAsync` · L164–166

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:164–166](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L164-L166)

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
| 166 | RunSampleResultMotionAsync | resolved | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Menu.Menus.CMenuReview.RunSampleResultMotionAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, bool, System.Func<bool, string, int, int?>?) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:168 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSampleResultMotionAsync(frame, points, moveOnly: false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunSampleResultMotionAsync` · L168–294

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:168–294](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L168-L294)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Menu.Menus.CMenuReview.RunSampleResultMotionAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, bool, System.Func<bool, string, int, int?>?) |
| 접근/수식자 | Private / private, async |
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
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:162–162](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L162-L162) | RunSampleResultMotionAsync | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:166–166](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L166-L166) | RunSampleResultMotionAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 174 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 175 | CanStartSampleReview | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.CanStartSampleReview() · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:147 |
| 177 | frame.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 178 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 179 | GetSampleResultMaxBeam | resolved | int Drilling.UI.Menu.Menus.CMenuReview.GetSampleResultMaxBeam(Drilling.Common.Managers.ST_RECIPE_DEFINITION) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:296 |
| 180 | string.Join | resolved | string string.Join<int>(string?, System.Collections.Generic.IEnumerable<int>) |
| 180 | points.Select(frame.GetShotBeam).Distinct().Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 180 | points.Select(frame.GetShotBeam).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 180 | points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Select<Drilling.UI.Views.CSampleReviewPointId, int>(System.Func<Drilling.UI.Views.CSampleReviewPointId, int>) |
| 185 | CRecipeConfirmDialog.ShowConfirmation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 186 | CRecipeConfirmDialog.ShowReinspectionBeamChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 187 | showBeamChoice | resolved · 동적 구현 선택 가능 | int? System.Func<bool, string, int, int?>.Invoke(bool, string, int) |
| 188 | CanStartSampleReview | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.CanStartSampleReview() · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:147 |
| 190 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 193 | new CSampleResultMotionProgress | resolved | Drilling.UI.Views.CSampleResultMotionProgress.CSampleResultMotionProgress(string, string, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionShot>, Drilling.UI.Views.CSampleInspectionShot?, int?) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:18 |
| 194 | points.Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)).Distinct().ToArray | resolved | Drilling.UI.Views.CSampleInspectionShot[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.ToArray<Drilling.UI.Views.CSampleInspectionShot>() |
| 194 | points.Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)).Distinct | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.Distinct<Drilling.UI.Views.CSampleInspectionShot>() |
| 194 | points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Select<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleInspectionShot>(System.Func<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleInspectionShot>) |
| 194 | new CSampleInspectionShot | resolved | Drilling.UI.Views.CSampleInspectionShot.CSampleInspectionShot(int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:17 |
| 195 | Volatile.Write | resolved | void System.Threading.Volatile.Write<Drilling.UI.Views.CSampleResultMotionProgress?>(ref Drilling.UI.Views.CSampleResultMotionProgress?, Drilling.UI.Views.CSampleResultMotionProgress?) |
| 198 | NotifySampleReviewStateChanged | resolved | void Drilling.UI.Menu.Menus.CMenuReview.NotifySampleReviewStateChanged() · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:156 |
| 199 | Dispatcher.Yield | unresolved | None |
| 200 | ReadSampleResult | resolved | System.Threading.Tasks.Task<(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA Source, System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW> Rows, Drilling.UI.Views.CSampleReviewResultFrame Frame)> Drilling.UI.Menu.Menus.CMenuReview.ReadSampleResult(string, string, string, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:302 |
| 202 | _reviewManager.ReadReviewSimulationModes | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 204 | (await _recipeManager.LoadRecipes(token)).FirstOrDefault | resolved | Drilling.Common.Managers.ST_RECIPE_DEFINITION? System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_DEFINITION>.FirstOrDefault<Drilling.Common.Managers.ST_RECIPE_DEFINITION>(System.Func<Drilling.Common.Managers.ST_RECIPE_DEFINITION, bool>) |
| 204 | _recipeManager.LoadRecipes | resolved | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>> Drilling.Common.Managers.CRecipeManager.LoadRecipes(System.Threading.CancellationToken) · Drilling.Common/Managers/CRecipeManager.cs:40 |
| 205 | item.Id.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 206 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 207 | GetSampleResultMaxBeam | resolved | int Drilling.UI.Menu.Menus.CMenuReview.GetSampleResultMaxBeam(Drilling.Common.Managers.ST_RECIPE_DEFINITION) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:296 |
| 209 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 210 | Task.Run | resolved | System.Threading.Tasks.Task<(Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam)[]> System.Threading.Tasks.Task.Run<(Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam)[]>(System.Func<(Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam)[]>, System.Threading.CancellationToken) |
| 212 | new Dictionary<int, ST_REVIEW_PLAN> | resolved | System.Collections.Generic.Dictionary<int, Drilling.Common.Review.ST_REVIEW_PLAN>.Dictionary() |
| 213 | points.Distinct().Select(id => { token.ThrowIfCancellationRequested(); var sourceBeam = loaded.GetShotBeam(id); var beam = selectedBeam == 0 ? sourceBeam : selectedBeam; if (sourceBeam != frame.GetShotBeam(id) &#124;&#124; beam < 1 &#124;&#124; beam > maxCurrentBeam) throw new InvalidOperationException("SHOT의 원본 또는 검사 Beam이 변경됐습니다. 결과를 다시 열어 주세요."); if (!plans.TryGetV… | resolved | (Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam)[] System.Collections.Generic.IEnumerable<(Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam)>.ToArray<(Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam)>() |
| 213 | points.Distinct().Select(id => { token.ThrowIfCancellationRequested(); var sourceBeam = loaded.GetShotBeam(id); var beam = selectedBeam == 0 ? sourceBeam : selectedBeam; if (sourceBeam != frame.GetShotBeam(id) &#124;&#124; beam < 1 &#124;&#124; beam > maxCurrentBeam) throw new InvalidOperationException("SHOT의 원본 또는 검사 Beam이 변경됐습니다. 결과를 다시 열어 주세요."); if (!plans.TryGetV… | resolved | System.Linq.IOrderedEnumerable<(Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam)> System.Collections.Generic.IEnumerable<(Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam)>.OrderBy<(Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam), int>(System.Func<(Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam), int>) |
| 213 | points.Distinct().Select | resolved | System.Collections.Generic.IEnumerable<(Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Select<Drilling.UI.Views.CSampleReviewPointId, (Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam)>(System.Func<Drilling.UI.Views.CSampleReviewPointId, (Drilling.Common.Review.ST_REVIEW_PLAN Plan, Drilling.Common.Review.ST_REVIEW_PLAN_POINT Point, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, int SourceBeam)>) |
| 213 | points.Distinct | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Distinct<Drilling.UI.Views.CSampleReviewPointId>() |
| 215 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 216 | loaded.GetShotBeam | resolved | int Drilling.UI.Views.CSampleReviewResultFrame.GetShotBeam(Drilling.UI.Views.CSampleReviewPointId) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:47 |
| 218 | frame.GetShotBeam | resolved | int Drilling.UI.Views.CSampleReviewResultFrame.GetShotBeam(Drilling.UI.Views.CSampleReviewPointId) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:47 |
| 219 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 220 | plans.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<int, Drilling.Common.Review.ST_REVIEW_PLAN>.TryGetValue(int, out Drilling.Common.Review.ST_REVIEW_PLAN) |
| 221 | _reviewManager.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 222 | plan.FindPoint | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT? Drilling.Common.Review.ST_REVIEW_PLAN.FindPoint(int, int) · Drilling.Common/Review/CReviewManager.cs:4177 |
| 223 | IsSampleReviewTarget | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.IsSampleReviewTarget(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:353 |
| 224 | rows.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.TryGetValue(Drilling.UI.Views.CSampleReviewPointId, out Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW) |
| 224 | MatchesResultGeometry | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.MatchesResultGeometry(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW, Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:407 |
| 225 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 229 | frame.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 229 | _selectedRecipeIdProvider | resolved · 동적 구현 선택 가능 | string System.Func<string>.Invoke() |
| 230 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 231 | CheckOperationAlarm | resolved | bool Drilling.UI.Menu.Menus.CMenuBase.CheckOperationAlarm(string) · Drilling.UI/Menu/Menus/CMenuBase.cs:15 |
| 233 | new List<ST_REVIEW_REINSPECTION_UPDATE> | resolved | System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_REINSPECTION_UPDATE>.List(int) |
| 238 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 239 | frame.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 239 | _selectedRecipeIdProvider | resolved · 동적 구현 선택 가능 | string System.Func<string>.Invoke() |
| 240 | _reviewManager.ReadReviewSimulationModes | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 241 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 245 | new | resolved | Drilling.UI.Views.CSampleInspectionShot.CSampleInspectionShot(int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:17 |
| 248 | Volatile.Write | resolved | void System.Threading.Volatile.Write<Drilling.UI.Views.CSampleResultMotionProgress>(ref Drilling.UI.Views.CSampleResultMotionProgress, Drilling.UI.Views.CSampleResultMotionProgress) |
| 249 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_ONE_SHOT_RESULT> System.Threading.Tasks.Task.Run<Drilling.Common.Review.ST_ONE_SHOT_RESULT>(System.Func<System.Threading.Tasks.Task<Drilling.Common.Review.ST_ONE_SHOT_RESULT>?>, System.Threading.CancellationToken) |
| 249 | _reviewManager.ExecuteOneShot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 252 | Volatile.Write | resolved | void System.Threading.Volatile.Write<Drilling.UI.Views.CSampleResultMotionProgress>(ref Drilling.UI.Views.CSampleResultMotionProgress, Drilling.UI.Views.CSampleResultMotionProgress) |
| 255 | _reviewManager.ReadReviewSimulationModes | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 256 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 259 | _statusReporter | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 263 | CReviewManager.VisionErrorToStageOffset | candidate | OverloadResolutionFailure |
| 264 | updates.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_REINSPECTION_UPDATE>.Add(Drilling.Common.Review.ST_REVIEW_REINSPECTION_UPDATE) |
| 264 | new | resolved | Drilling.Common.Review.ST_REVIEW_REINSPECTION_UPDATE.ST_REVIEW_REINSPECTION_UPDATE(int, string, string, int, int, double, double, double, double, string) · Drilling.Common/Review/CReviewManager.cs:4272 |
| 267 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 272 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 274 | Volatile.Write | resolved | void System.Threading.Volatile.Write<Drilling.UI.Views.CSampleResultMotionProgress>(ref Drilling.UI.Views.CSampleResultMotionProgress, Drilling.UI.Views.CSampleResultMotionProgress) |
| 275 | NotifySampleReviewStateChanged | resolved | void Drilling.UI.Menu.Menus.CMenuReview.NotifySampleReviewStateChanged() · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:156 |
| 276 | Task.Run | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task.Run<string>(System.Func<System.Threading.Tasks.Task<string>?>) |
| 276 | store.SaveReinspectionRevision | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string> Drilling.Common.Review.CReviewResultFileBase.SaveReinspectionRevision(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_REINSPECTION_UPDATE>, System.DateTimeOffset, System.Threading.CancellationToken) · Drilling.Common/Review/CReviewManager.cs:4334 |
| 277 | _statusReporter | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 278 | OpenSampleResultAsync | resolved | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Menu.Menus.CMenuReview.OpenSampleResultAsync(string?, string, string) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:18 |
| 282 | _statusReporter | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 291 | Volatile.Write | resolved | void System.Threading.Volatile.Write<Drilling.UI.Views.CSampleResultMotionProgress?>(ref Drilling.UI.Views.CSampleResultMotionProgress?, Drilling.UI.Views.CSampleResultMotionProgress?) |
| 292 | NotifySampleReviewStateChanged | resolved | void Drilling.UI.Menu.Menus.CMenuReview.NotifySampleReviewStateChanged() · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:156 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 172 | if | 조건에 따라 분기합니다: if (points.Count == 0) |
| 172 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 173 | if | 조건에 따라 분기합니다: if (moveOnly && points.Count != 1) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("이동만 하려면 SHOT 하나를 선택해 주세요.") |
| 174 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("이동만 하려면 SHOT 하나를 선택해 주세요."); |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CanStartSampleReview() |
| 175 | if | 조건에 따라 분기합니다: if (!CanStartSampleReview()) |
| 175 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 176 | local-declaration | 지역 변수를 선언합니다: var currentRecipe = _lastRecipe; |
| 176 | variable-initializer | 변수의 초기값을 지정합니다: currentRecipe = _lastRecipe |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.RecipeId.Equals(currentRecipe.Id, StringComparison.OrdinalIgnoreCase) |
| 177 | if | 조건에 따라 분기합니다: if (currentRecipe is null &#124;&#124; !frame.RecipeId.Equals(currentRecipe.Id, StringComparison.OrdinalIgnoreCase)) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Recipe를 먼저 불러와 주세요.") |
| 178 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Recipe를 먼저 불러와 주세요."); |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetSampleResultMaxBeam(currentRecipe) |
| 179 | local-declaration | 지역 변수를 선언합니다: var maxBeamNo = GetSampleResultMaxBeam(currentRecipe); |
| 179 | variable-initializer | 변수의 초기값을 지정합니다: maxBeamNo = GetSampleResultMaxBeam(currentRecipe) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", points.Select(frame.GetShotBeam).Distinct().Order()) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(frame.GetShotBeam).Distinct().Order() |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(frame.GetShotBeam).Distinct() |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(frame.GetShotBeam) |
| 180 | local-declaration | 지역 변수를 선언합니다: var originalBeams = string.Join(", ", points.Select(frame.GetShotBeam).Distinct().Order()); |
| 180 | variable-initializer | 변수의 초기값을 지정합니다: originalBeams = string.Join(", ", points.Select(frame.GetShotBeam).Distinct().Order()) |
| 181 | conditional-expression | 조건에 따라 결과식을 선택합니다: moveOnly ? $"선택한 SHOT으로 이동합니다. Beam {originalBeams} 기준이며 검사 결과는 바뀌지 않습니다." : $"선택한 {points.Count:N0}개 SHOT을 PtoP로 재검사합니다. 기존 Beam: {originalBeams}\n원본은 보존하고 재검사한 SHOT만 새 결과에 반영합니다." |
| 181 | local-declaration | 지역 변수를 선언합니다: var message = moveOnly ? $"선택한 SHOT으로 이동합니다. Beam {originalBeams} 기준이며 검사 결과는 바뀌지 않습니다." : $"선택한 {points.Count:N0}개 SHOT을 PtoP로 재검사합니다. 기존 Beam: {originalBeams}\n원본은 보존하고 재검사한 SHOT만 새 결과에 반영합니다."; |
| 181 | variable-initializer | 변수의 초기값을 지정합니다: message = moveOnly ? $"선택한 SHOT으로 이동합니다. Beam {originalBeams} 기준이며 검사 결과는 바뀌지 않습니다." : $"선택한 {points.Count:N0}개 SHOT을 PtoP로 재검사합니다. 기존 Beam: {originalBeams}\n원본은 보존하고 재검사한 SHOT만 새 결과에 반영합니다." |
| 184 | assignment | 값을 대상에 대입합니다: showBeamChoice ??= (move, text, maximum) => move ? CRecipeConfirmDialog.ShowConfirmation("이동만", text, "이동") ? 0 : null : CRecipeConfirmDialog.ShowReinspectionBeamChoice(text, maximum) |
| 184 | conditional-expression | 조건에 따라 결과식을 선택합니다: move ? CRecipeConfirmDialog.ShowConfirmation("이동만", text, "이동") ? 0 : null : CRecipeConfirmDialog.ShowReinspectionBeamChoice(text, maximum) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowConfirmation("이동만", text, "이동") |
| 185 | conditional-expression | 조건에 따라 결과식을 선택합니다: CRecipeConfirmDialog.ShowConfirmation("이동만", text, "이동") ? 0 : null |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowReinspectionBeamChoice(text, maximum) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: showBeamChoice(moveOnly, message, maxBeamNo) |
| 187 | if | 조건에 따라 분기합니다: if (showBeamChoice(moveOnly, message, maxBeamNo) is not int selectedBeam) |
| 187 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CanStartSampleReview() |
| 188 | if | 조건에 따라 분기합니다: if (!CanStartSampleReview()) |
| 188 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 190 | using-declaration | 정리할 자원을 선언합니다: using var cancellation = new CancellationTokenSource(); |
| 190 | variable-initializer | 변수의 초기값을 지정합니다: cancellation = new CancellationTokenSource() |
| 191 | assignment | 값을 대상에 대입합니다: _sampleReviewCancellation = cancellation |
| 192 | local-declaration | 지역 변수를 선언합니다: var token = cancellation.Token; |
| 192 | variable-initializer | 변수의 초기값을 지정합니다: token = cancellation.Token |
| 193 | conditional-expression | 조건에 따라 결과식을 선택합니다: moveOnly ? "이동만" : "이동 후 검사" |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSampleResultMotionProgress(moveOnly ? "이동만" : "이동 후 검사", "준비 중", points.Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)).Distinct().ToArray()) |
| 193 | local-declaration | 지역 변수를 선언합니다: var progress = new CSampleResultMotionProgress(moveOnly ? "이동만" : "이동 후 검사", "준비 중", points.Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)).Distinct().ToArray()); |
| 193 | variable-initializer | 변수의 초기값을 지정합니다: progress = new CSampleResultMotionProgress(moveOnly ? "이동만" : "이동 후 검사", "준비 중", points.Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)).Distinct().ToArray()) |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)).Distinct().ToArray() |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)).Distinct() |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => new CSampleInspectionShot(point.CellNo, point.ShotNo)) |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSampleInspectionShot(point.CellNo, point.ShotNo) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Write(ref _sampleResultMotion, progress) |
| 196 | try | 예외 처리 범위입니다: try |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NotifySampleReviewStateChanged() |
| 199 | await | 비동기 완료를 기다립니다: await Dispatcher.Yield(DispatcherPriority.Background) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.Yield(DispatcherPriority.Background) |
| 200 | assignment | 값을 대상에 대입합니다: var (source, rows, loaded) = await ReadSampleResult(frame.FilePath, frame.RecipeId, frame.RunId, token) |
| 200 | await | 비동기 완료를 기다립니다: await ReadSampleResult(frame.FilePath, frame.RecipeId, frame.RunId, token) |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSampleResult(frame.FilePath, frame.RecipeId, frame.RunId, token) |
| 201 | local-declaration | 지역 변수를 선언합니다: var store = SampleResultFile!; |
| 201 | variable-initializer | 변수의 초기값을 지정합니다: store = SampleResultFile! |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewManager.ReadReviewSimulationModes() |
| 202 | local-declaration | 지역 변수를 선언합니다: var modes = _reviewManager.ReadReviewSimulationModes(); |
| 202 | variable-initializer | 변수의 초기값을 지정합니다: modes = _reviewManager.ReadReviewSimulationModes() |
| 204 | await | 비동기 완료를 기다립니다: await _recipeManager.LoadRecipes(token) |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _recipeManager.LoadRecipes(token) |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (await _recipeManager.LoadRecipes(token)).FirstOrDefault(item => item.Id.Equals(frame.RecipeId, StringComparison.OrdinalIgnoreCase)) |
| 204 | local-declaration | 지역 변수를 선언합니다: var recipe = (await _recipeManager.LoadRecipes(token)).FirstOrDefault(item => item.Id.Equals(frame.RecipeId, StringComparison.OrdinalIgnoreCase)) ?? throw new InvalidOperationException("현재 Recipe를 찾을 수 없습니다."); |
| 204 | variable-initializer | 변수의 초기값을 지정합니다: recipe = (await _recipeManager.LoadRecipes(token)).FirstOrDefault(item => item.Id.Equals(frame.RecipeId, StringComparison.OrdinalIgnoreCase)) ?? throw new InvalidOperationException("현재 Recipe를 찾을 수 없습니다.") |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Id.Equals(frame.RecipeId, StringComparison.OrdinalIgnoreCase) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Recipe를 찾을 수 없습니다.") |
| 206 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Recipe를 찾을 수 없습니다.") |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetSampleResultMaxBeam(recipe) |
| 207 | local-declaration | 지역 변수를 선언합니다: var maxCurrentBeam = GetSampleResultMaxBeam(recipe); |
| 207 | variable-initializer | 변수의 초기값을 지정합니다: maxCurrentBeam = GetSampleResultMaxBeam(recipe) |
| 208 | if | 조건에 따라 분기합니다: if (selectedBeam < 0 &#124;&#124; selectedBeam > maxCurrentBeam &#124;&#124; (moveOnly && selectedBeam != 0)) |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Recipe에서 사용할 수 있는 Beam을 선택해 주세요.") |
| 209 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Recipe에서 사용할 수 있는 Beam을 선택해 주세요."); |
| 210 | await | 비동기 완료를 기다립니다: await Task.Run(() => { var plans = new Dictionary<int, ST_REVIEW_PLAN>(); return points.Distinct().Select(id => { token.ThrowIfCancellationRequested(); var sourceBeam = loaded.GetShotBeam(id); var beam = selectedBeam == 0 ? source |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => { var plans = new Dictionary<int, ST_REVIEW_PLAN>(); return points.Distinct().Select(id => { token.ThrowIfCancellationRequested(); var sourceBeam = loaded.GetShotBeam(id); var beam = selectedBeam == 0 ? so… |
| 210 | local-declaration | 지역 변수를 선언합니다: var targets = await Task.Run(() => { var plans = new Dictionary<int, ST_REVIEW_PLAN>(); return points.Distinct().Select(id => { token.ThrowIfCancellationRequested(); var sourceBeam = loaded.GetShotBeam(id); var beam = selectedBeam |
| 210 | variable-initializer | 변수의 초기값을 지정합니다: targets = await Task.Run(() => { var plans = new Dictionary<int, ST_REVIEW_PLAN>(); return points.Distinct().Select(id => { token.ThrowIfCancellationRequested(); var sourceBeam = loaded.GetShotBeam(id); var beam = selectedBeam ==  |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, ST_REVIEW_PLAN>() |
| 212 | local-declaration | 지역 변수를 선언합니다: var plans = new Dictionary<int, ST_REVIEW_PLAN>(); |
| 212 | variable-initializer | 변수의 초기값을 지정합니다: plans = new Dictionary<int, ST_REVIEW_PLAN>() |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Distinct() |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Distinct().Select(id => { token.ThrowIfCancellationRequested(); var sourceBeam = loaded.GetShotBeam(id); var beam = selectedBeam == 0 ? sourceBeam : selectedBeam; if (sourceBeam != frame.GetShotBeam(id) &#124;&#124; beam < … |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Distinct().Select(id => { token.ThrowIfCancellationRequested(); var sourceBeam = loaded.GetShotBeam(id); var beam = selectedBeam == 0 ? sourceBeam : selectedBeam; if (sourceBeam != frame.GetShotBeam(id) &#124;&#124; beam < … |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Distinct().Select(id => { token.ThrowIfCancellationRequested(); var sourceBeam = loaded.GetShotBeam(id); var beam = selectedBeam == 0 ? sourceBeam : selectedBeam; if (sourceBeam != frame.GetShotBeam(id) &#124;&#124; beam < … |
| 213 | return | 호출자에게 값 또는 제어를 반환합니다: return points.Distinct().Select(id => { token.ThrowIfCancellationRequested(); var sourceBeam = loaded.GetShotBeam(id); var beam = selectedBeam == 0 ? sourceBeam : selectedBeam; if (sourceBeam != frame.GetShotBeam(id) &#124;&#124; beam < 1 &#124; |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.GetShotBeam(id) |
| 216 | local-declaration | 지역 변수를 선언합니다: var sourceBeam = loaded.GetShotBeam(id); |
| 216 | variable-initializer | 변수의 초기값을 지정합니다: sourceBeam = loaded.GetShotBeam(id) |
| 217 | conditional-expression | 조건에 따라 결과식을 선택합니다: selectedBeam == 0 ? sourceBeam : selectedBeam |
| 217 | local-declaration | 지역 변수를 선언합니다: var beam = selectedBeam == 0 ? sourceBeam : selectedBeam; |
| 217 | variable-initializer | 변수의 초기값을 지정합니다: beam = selectedBeam == 0 ? sourceBeam : selectedBeam |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.GetShotBeam(id) |
| 218 | if | 조건에 따라 분기합니다: if (sourceBeam != frame.GetShotBeam(id) &#124;&#124; beam < 1 &#124;&#124; beam > maxCurrentBeam) |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("SHOT의 원본 또는 검사 Beam이 변경됐습니다. 결과를 다시 열어 주세요.") |
| 219 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("SHOT의 원본 또는 검사 Beam이 변경됐습니다. 결과를 다시 열어 주세요."); |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plans.TryGetValue(beam, out var plan) |
| 220 | if | 조건에 따라 분기합니다: if (!plans.TryGetValue(beam, out var plan)) |
| 221 | assignment | 값을 대상에 대입합니다: plans[beam] = plan = _reviewManager.CreateAllPlan(recipe, beam, source.ShiftOffsetX, source.ShiftOffsetY) |
| 221 | assignment | 값을 대상에 대입합니다: plan = _reviewManager.CreateAllPlan(recipe, beam, source.ShiftOffsetX, source.ShiftOffsetY) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewManager.CreateAllPlan(recipe, beam, source.ShiftOffsetX, source.ShiftOffsetY) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.FindPoint(id.CellNo, id.ShotNo) |
| 222 | local-declaration | 지역 변수를 선언합니다: var point = plan.FindPoint(id.CellNo, id.ShotNo); |
| 222 | variable-initializer | 변수의 초기값을 지정합니다: point = plan.FindPoint(id.CellNo, id.ShotNo) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsSampleReviewTarget(point) |
| 223 | if | 조건에 따라 분기합니다: if (point is null &#124;&#124; point.BeamNo != beam &#124;&#124; !IsSampleReviewTarget(point) &#124;&#124; point.HeadNo != id.HeadNo &#124;&#124; !rows.TryGetValue(id, out var row) &#124;&#124; !MatchesResultGeometry(row, point)) |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.TryGetValue(id, out var row) |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MatchesResultGeometry(row, point) |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("SHOT의 Recipe 배치·마스킹 또는 Beam을 확인해 주세요.") |
| 225 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("SHOT의 Recipe 배치·마스킹 또는 Beam을 확인해 주세요."); |
| 226 | return | 호출자에게 값 또는 제어를 반환합니다: return (Plan: plan, Point: point, Row: row, SourceBeam: sourceBeam); |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.RecipeId.Equals(_selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selectedRecipeIdProvider() |
| 229 | if | 조건에 따라 분기합니다: if (!frame.RecipeId.Equals(_selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase)) |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Recipe가 변경되었습니다.") |
| 230 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Recipe가 변경되었습니다."); |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckOperationAlarm(moveOnly ? "SAMPLE MOVE" : "SAMPLE REINSPECTION") |
| 231 | conditional-expression | 조건에 따라 결과식을 선택합니다: moveOnly ? "SAMPLE MOVE" : "SAMPLE REINSPECTION" |
| 231 | if | 조건에 따라 분기합니다: if (!CheckOperationAlarm(moveOnly ? "SAMPLE MOVE" : "SAMPLE REINSPECTION")) |
| 231 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_REVIEW_REINSPECTION_UPDATE>(targets.Length) |
| 233 | local-declaration | 지역 변수를 선언합니다: var updates = new List<ST_REVIEW_REINSPECTION_UPDATE>(targets.Length); |
| 233 | variable-initializer | 변수의 초기값을 지정합니다: updates = new List<ST_REVIEW_REINSPECTION_UPDATE>(targets.Length) |
| 234 | assignment | 값을 대상에 대입합니다: _sampleReviewPreviousPlan = _reviewManager.CurrentPlan |
| 235 | assignment | 값을 대상에 대입합니다: _sampleReviewSubmitted = true |
| 236 | foreach | 컬렉션 요소를 순회합니다: foreach (var (plan, point, row, sourceBeam) in targets) { token.ThrowIfCancellationRequested(); if (!frame.RecipeId.Equals(_selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase) &#124;&#124; _reviewManager.ReadReviewSimulationMode |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.RecipeId.Equals(_selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase) |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selectedRecipeIdProvider() |
| 239 | if | 조건에 따라 분기합니다: if (!frame.RecipeId.Equals(_selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase) &#124;&#124; _reviewManager.ReadReviewSimulationModes() != modes) |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewManager.ReadReviewSimulationModes() |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("이동·검사 중 Recipe 또는 장치 모드가 변경되었습니다.") |
| 241 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("이동·검사 중 Recipe 또는 장치 모드가 변경되었습니다."); |
| 242 | local-declaration | 지역 변수를 선언합니다: var shotProgress = progress with { Step = "이동 중", ActiveShot = new(point.CellNo, point.ShotNo), BeamNo = point.BeamNo }; |
| 242 | variable-initializer | 변수의 초기값을 지정합니다: shotProgress = progress with { Step = "이동 중", ActiveShot = new(point.CellNo, point.ShotNo), BeamNo = point.BeamNo } |
| 244 | assignment | 값을 대상에 대입합니다: Step = "이동 중" |
| 245 | assignment | 값을 대상에 대입합니다: ActiveShot = new(point.CellNo, point.ShotNo) |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.CellNo, point.ShotNo) |
| 246 | assignment | 값을 대상에 대입합니다: BeamNo = point.BeamNo |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Write(ref _sampleResultMotion, shotProgress) |
| 249 | assignment | 값을 대상에 대입합니다: Points = [point] |
| 249 | await | 비동기 완료를 기다립니다: await Task.Run(() => _reviewManager.ExecuteOneShot(plan with { Points = [point] }, point, moveOnly ? EN_ONE_SHOT_ACTION.Move : EN_ONE_SHOT_ACTION.MoveAndInspection, EN_ONE_SHOT_METHOD.MarkFindSingle, step => Volatile.Write(ref _sa |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => _reviewManager.ExecuteOneShot(plan with { Points = [point] }, point, moveOnly ? EN_ONE_SHOT_ACTION.Move : EN_ONE_SHOT_ACTION.MoveAndInspection, EN_ONE_SHOT_METHOD.MarkFindSingle, step => Volatile.Write(ref… |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewManager.ExecuteOneShot(plan with { Points = [point] }, point, moveOnly ? EN_ONE_SHOT_ACTION.Move : EN_ONE_SHOT_ACTION.MoveAndInspection, EN_ONE_SHOT_METHOD.MarkFindSingle, step => Volatile.Write(ref _sampleResultM… |
| 249 | local-declaration | 지역 변수를 선언합니다: var measured = await Task.Run(() => _reviewManager.ExecuteOneShot(plan with { Points = [point] }, point, moveOnly ? EN_ONE_SHOT_ACTION.Move : EN_ONE_SHOT_ACTION.MoveAndInspection, EN_ONE_SHOT_METHOD.MarkFindSingle, step => Volatil |
| 249 | variable-initializer | 변수의 초기값을 지정합니다: measured = await Task.Run(() => _reviewManager.ExecuteOneShot(plan with { Points = [point] }, point, moveOnly ? EN_ONE_SHOT_ACTION.Move : EN_ONE_SHOT_ACTION.MoveAndInspection, EN_ONE_SHOT_METHOD.MarkFindSingle, step => Volatile.Wr |
| 250 | conditional-expression | 조건에 따라 결과식을 선택합니다: moveOnly ? EN_ONE_SHOT_ACTION.Move : EN_ONE_SHOT_ACTION.MoveAndInspection |
| 252 | assignment | 값을 대상에 대입합니다: Step = step |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Write(ref _sampleResultMotion, shotProgress with { Step = step }) |
| 254 | if | 조건에 따라 분기합니다: if ((measured.IsStageSimulation, measured.IsVisionSimulation) != modes &#124;&#124; _reviewManager.ReadReviewSimulationModes() != modes) |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewManager.ReadReviewSimulationModes() |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("이동·검사 중 장치 모드가 변경되었습니다.") |
| 256 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("이동·검사 중 장치 모드가 변경되었습니다."); |
| 257 | if | 조건에 따라 분기합니다: if (moveOnly) |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReporter($"SAMPLE 이동 완료: CELL {row.CellNo:00} / {row.ShotName}") |
| 260 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 262 | local-declaration | 지역 변수를 선언합니다: var result = measured.Point; |
| 262 | variable-initializer | 변수의 초기값을 지정합니다: result = measured.Point |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewManager.VisionErrorToStageOffset(result.ErrorX, result.ErrorY, plan.VisionFlipType) |
| 263 | local-declaration | 지역 변수를 선언합니다: var converted = CReviewManager.VisionErrorToStageOffset(result.ErrorX, result.ErrorY, plan.VisionFlipType); |
| 263 | variable-initializer | 변수의 초기값을 지정합니다: converted = CReviewManager.VisionErrorToStageOffset(result.ErrorX, result.ErrorY, plan.VisionFlipType) |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: updates.Add(new(row.CellNo, row.ShotKey, row.ShotName, sourceBeam, point.BeamNo, result.ErrorX, result.ErrorY, converted.X, converted.Y, result.Judge) { NgReason = string.IsNullOrWhiteSpace(result.NgReason) ? null : resu… |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(row.CellNo, row.ShotKey, row.ShotName, sourceBeam, point.BeamNo, result.ErrorX, result.ErrorY, converted.X, converted.Y, result.Judge) { NgReason = string.IsNullOrWhiteSpace(result.NgReason) ? null : result.NgReason,… |
| 267 | assignment | 값을 대상에 대입합니다: NgReason = string.IsNullOrWhiteSpace(result.NgReason) ? null : result.NgReason |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(result.NgReason) |
| 267 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(result.NgReason) ? null : result.NgReason |
| 268 | assignment | 값을 대상에 대입합니다: IsStageSimulation = measured.IsStageSimulation |
| 269 | assignment | 값을 대상에 대입합니다: IsVisionSimulation = measured.IsVisionSimulation |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 273 | assignment | 값을 대상에 대입합니다: _sampleReviewFinishing = true |
| 274 | assignment | 값을 대상에 대입합니다: Step = "결과 저장 중" |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Write(ref _sampleResultMotion, (SampleResultMotion ?? progress) with { Step = "결과 저장 중" }) |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NotifySampleReviewStateChanged() |
| 276 | await | 비동기 완료를 기다립니다: await Task.Run(() => store.SaveReinspectionRevision(source, updates, DateTimeOffset.Now)) |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => store.SaveReinspectionRevision(source, updates, DateTimeOffset.Now)) |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.SaveReinspectionRevision(source, updates, DateTimeOffset.Now) |
| 276 | local-declaration | 지역 변수를 선언합니다: var path = await Task.Run(() => store.SaveReinspectionRevision(source, updates, DateTimeOffset.Now)); |
| 276 | variable-initializer | 변수의 초기값을 지정합니다: path = await Task.Run(() => store.SaveReinspectionRevision(source, updates, DateTimeOffset.Now)) |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReporter($"SAMPLE 재검사 결과 저장: {path}") |
| 278 | await | 비동기 완료를 기다립니다: await OpenSampleResultAsync(path, frame.RecipeId, frame.RunId) |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenSampleResultAsync(path, frame.RecipeId, frame.RunId) |
| 278 | return | 호출자에게 값 또는 제어를 반환합니다: return await OpenSampleResultAsync(path, frame.RecipeId, frame.RunId); |
| 280 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (token.IsCancellationRequested) |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReporter(moveOnly ? "SAMPLE 이동을 중지했습니다." : "SAMPLE 재검사를 중지했습니다.") |
| 282 | conditional-expression | 조건에 따라 결과식을 선택합니다: moveOnly ? "SAMPLE 이동을 중지했습니다." : "SAMPLE 재검사를 중지했습니다." |
| 283 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 285 | finally | 종료 정리 구간입니다: finally |
| 287 | assignment | 값을 대상에 대입합니다: _sampleReviewSubmitted = false |
| 288 | assignment | 값을 대상에 대입합니다: _sampleReviewFinishing = false |
| 289 | assignment | 값을 대상에 대입합니다: _sampleReviewPreviousPlan = null |
| 290 | assignment | 값을 대상에 대입합니다: _sampleReviewCancellation = null |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Write(ref _sampleResultMotion, null) |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NotifySampleReviewStateChanged() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunSampleResultMotionAsync"]
 N0["L172 if"]
 M -->|포함| N0
 N1["L173 if"]
 M -->|포함| N1
 N2["L175 if"]
 M -->|포함| N2
 N3["L177 if"]
 M -->|포함| N3
 N4["L187 if"]
 M -->|포함| N4
 N5["L188 if"]
 M -->|포함| N5
 N6["L196 try"]
 M -->|포함| N6
 N7["L208 if"]
 N6 -->|포함| N7
 N8["L218 if"]
 N6 -->|포함| N8
 N9["L220 if"]
 N6 -->|포함| N9
 N10["L223 if"]
 N6 -->|포함| N10
 N11["L229 if"]
 N6 -->|포함| N11
 N12["L231 if"]
 N6 -->|포함| N12
 N13["L236 foreach"]
 N6 -->|포함| N13
 N14["L239 if"]
 N13 -->|포함| N14
 N15["L254 if"]
 N13 -->|포함| N15
 N16["L257 if"]
 N13 -->|포함| N16
 N17["L280 catch"]
 N6 -->|포함| N17
 N18["L285 finally"]
 N6 -->|포함| N18
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetSampleResultMaxBeam` · L296–300

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:296–300](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L296-L300)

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
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:179–179](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L179-L179) | GetSampleResultMaxBeam | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:207–207](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L207-L207) | GetSampleResultMaxBeam | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 298 | ReadRecipeInt | resolved | int Drilling.UI.Menu.Menus.CMenuReview.ReadRecipeInt(Drilling.Common.Managers.ST_RECIPE_DEFINITION, int, params string[]) · Drilling.UI/Menu/Menus/CMenuReview.cs:691 |
| 299 | CCellPatternCalculator.IsSupportedSplitBeamCount | resolved | bool Drilling.Common.Recipe.CCellPatternCalculator.IsSupportedSplitBeamCount(int) · Drilling.Common/Recipe/CCellPatternCalculator.cs:15 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadRecipeInt(recipe, 1, "SPLITED_BEAM_COUNT") |
| 298 | local-declaration | 지역 변수를 선언합니다: var split = ReadRecipeInt(recipe, 1, "SPLITED_BEAM_COUNT"); |
| 298 | variable-initializer | 변수의 초기값을 지정합니다: split = ReadRecipeInt(recipe, 1, "SPLITED_BEAM_COUNT") |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCellPatternCalculator.IsSupportedSplitBeamCount(split) |
| 299 | conditional-expression | 조건에 따라 결과식을 선택합니다: CCellPatternCalculator.IsSupportedSplitBeamCount(split) ? split * split : 1 |
| 299 | return | 호출자에게 값 또는 제어를 반환합니다: return CCellPatternCalculator.IsSupportedSplitBeamCount(split) ? split * split : 1; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadSampleResult` · L302–360

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:302–360](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L302-L360)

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
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L30-L30) | ReadSampleResult | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L93-L93) | ReadSampleResult | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L113-L113) | ReadSampleResult | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:136–136](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L136-L136) | ReadSampleResult | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:200–200](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L200-L200) | ReadSampleResult | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 308 | recipe.Id.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 309 | recipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 309 | _selectedRecipeIdProvider | resolved · 동적 구현 선택 가능 | string System.Func<string>.Invoke() |
| 310 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 311 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 312 | SampleResultCoordinateParameters | resolved | System.Collections.Generic.Dictionary<string, string> Drilling.UI.Menu.Menus.CMenuReview.SampleResultCoordinateParameters(Drilling.Common.Managers.ST_RECIPE_DEFINITION) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:416 |
| 313 | Task.Run | resolved | System.Threading.Tasks.Task<(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA source, System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW> rows, Drilling.UI.Views.CSampleReviewResultFrame)> System.Threading.Tasks.Task.Run<(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA source, System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW> rows, Drilling.UI.Views.CSampleReviewResultFrame)>(System.Func<System.Threading.Tasks.Task<(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA source, System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW> rows, Drilling.UI.Views.CSampleReviewResultFrame)>?>, System.Threading.CancellationToken) |
| 315 | store.Load | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> Drilling.Common.Review.CReviewResultFileBase.Load(string, System.Threading.CancellationToken) · Drilling.Common/Review/CReviewManager.cs:4343 |
| 316 | source.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 317 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 318 | plan.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<(int CellNo, string), Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ToDictionary<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int CellNo, string)>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int CellNo, string)>) |
| 318 | ToMatrixShotName | resolved | string Drilling.UI.Menu.Menus.CMenuReview.ToMatrixShotName(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.cs:2475 |
| 319 | new Dictionary<CSampleReviewPointId, ST_REVIEW_RESULT_FILE_ROW> | resolved | System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.Dictionary() |
| 320 | new Dictionary<CSampleReviewPointId, CSampleReviewMeasurement?> | resolved | System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.Dictionary() |
| 323 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 324 | layout.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<(int CellNo, string), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.TryGetValue((int CellNo, string), out Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| 324 | row.ShotName.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 324 | row.ShotName.Trim | resolved | string string.Trim() |
| 325 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 327 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 328 | MatchesResultGeometry | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.MatchesResultGeometry(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW, Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:407 |
| 329 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 332 | row.NgReason.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 333 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 333 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 335 | CManualInspectionCoordinateBridge.FromStage | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromStage(double, double, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:27 |
| 339 | new CSampleReviewPointId | resolved | Drilling.UI.Views.CSampleReviewPointId.CSampleReviewPointId(int, int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:21 |
| 340 | rows.TryAdd | resolved | bool System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.TryAdd(Drilling.UI.Views.CSampleReviewPointId, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW) |
| 341 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 342 | values.Add | resolved | void System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.Add(Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?) |
| 342 | new | resolved | Drilling.UI.Views.CSampleReviewMeasurement.CSampleReviewMeasurement(string, double?, double?) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:22 |
| 344 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 345 | values.Values.OfType<CSampleReviewMeasurement>().Select(value => value.BeamNo).Distinct().Order().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 345 | values.Values.OfType<CSampleReviewMeasurement>().Select(value => value.BeamNo).Distinct().Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 345 | values.Values.OfType<CSampleReviewMeasurement>().Select(value => value.BeamNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 345 | values.Values.OfType<CSampleReviewMeasurement>().Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewMeasurement>.Select<Drilling.UI.Views.CSampleReviewMeasurement, int>(System.Func<Drilling.UI.Views.CSampleReviewMeasurement, int>) |
| 345 | values.Values.OfType<CSampleReviewMeasurement> | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewMeasurement> System.Collections.IEnumerable.OfType<Drilling.UI.Views.CSampleReviewMeasurement>() |
| 346 | new CSampleReviewResultFrame | resolved | Drilling.UI.Views.CSampleReviewResultFrame.CSampleReviewResultFrame(string, string, string, int, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:32 |
| 349 | DescribeSampleResultInspection | resolved | string Drilling.UI.Menu.Menus.CMenuReview.DescribeSampleResultInspection(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, System.Collections.Generic.IReadOnlyList<int>) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:380 |
| 350 | SampleResultType | resolved | string Drilling.UI.Menu.Menus.CMenuReview.SampleResultType(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:362 |
| 356 | CReviewResultCategory.Normalize | resolved | string Drilling.Common.Review.CReviewResultCategory.Normalize(string?) · Drilling.Common/Review/CReviewResultCategory.cs:18 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 306 | local-declaration | 지역 변수를 선언합니다: var recipe = _lastRecipe; |
| 306 | variable-initializer | 변수의 초기값을 지정합니다: recipe = _lastRecipe |
| 307 | local-declaration | 지역 변수를 선언합니다: var plan = _lastAllPlan; |
| 307 | variable-initializer | 변수의 초기값을 지정합니다: plan = _lastAllPlan |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipe.Id.Equals(recipeId, StringComparison.OrdinalIgnoreCase) |
| 308 | if | 조건에 따라 분기합니다: if (recipe is null &#124;&#124; plan is null &#124;&#124; !recipe.Id.Equals(recipeId, StringComparison.OrdinalIgnoreCase) &#124;&#124; !recipeId.Equals(_selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase)) |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipeId.Equals(_selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase) |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selectedRecipeIdProvider() |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Recipe 도면을 먼저 불러와 주세요.") |
| 310 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Recipe 도면을 먼저 불러와 주세요."); |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("검사 결과 저장소가 연결되지 않았습니다.") |
| 311 | local-declaration | 지역 변수를 선언합니다: var store = SampleResultFile ?? throw new InvalidOperationException("검사 결과 저장소가 연결되지 않았습니다."); |
| 311 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("검사 결과 저장소가 연결되지 않았습니다.") |
| 311 | variable-initializer | 변수의 초기값을 지정합니다: store = SampleResultFile ?? throw new InvalidOperationException("검사 결과 저장소가 연결되지 않았습니다.") |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleResultCoordinateParameters(recipe) |
| 312 | local-declaration | 지역 변수를 선언합니다: var parameters = SampleResultCoordinateParameters(recipe); |
| 312 | variable-initializer | 변수의 초기값을 지정합니다: parameters = SampleResultCoordinateParameters(recipe) |
| 313 | await | 비동기 완료를 기다립니다: await Task.Run(async () => { var source = await store.Load(path, token); if (!source.RecipeId.Equals(recipeId, StringComparison.OrdinalIgnoreCase)) throw new InvalidDataException("현재 Recipe와 다른 검사 결과입니다."); var layout = plan.Point |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(async () => { var source = await store.Load(path, token); if (!source.RecipeId.Equals(recipeId, StringComparison.OrdinalIgnoreCase)) throw new InvalidDataException("현재 Recipe와 다른 검사 결과입니다."); var layout = plan.P… |
| 313 | return | 호출자에게 값 또는 제어를 반환합니다: return await Task.Run(async () => { var source = await store.Load(path, token); if (!source.RecipeId.Equals(recipeId, StringComparison.OrdinalIgnoreCase)) throw new InvalidDataException("현재 Recipe와 다른 검사 결과입니다."); var layout = pla |
| 315 | await | 비동기 완료를 기다립니다: await store.Load(path, token) |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.Load(path, token) |
| 315 | local-declaration | 지역 변수를 선언합니다: var source = await store.Load(path, token); |
| 315 | variable-initializer | 변수의 초기값을 지정합니다: source = await store.Load(path, token) |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.RecipeId.Equals(recipeId, StringComparison.OrdinalIgnoreCase) |
| 316 | if | 조건에 따라 분기합니다: if (!source.RecipeId.Equals(recipeId, StringComparison.OrdinalIgnoreCase)) |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("현재 Recipe와 다른 검사 결과입니다.") |
| 317 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("현재 Recipe와 다른 검사 결과입니다."); |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.ToDictionary(point => (point.CellNo, ToMatrixShotName(point))) |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMatrixShotName(point) |
| 318 | local-declaration | 지역 변수를 선언합니다: var layout = plan.Points.ToDictionary(point => (point.CellNo, ToMatrixShotName(point))); |
| 318 | variable-initializer | 변수의 초기값을 지정합니다: layout = plan.Points.ToDictionary(point => (point.CellNo, ToMatrixShotName(point))) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<CSampleReviewPointId, ST_REVIEW_RESULT_FILE_ROW>() |
| 319 | local-declaration | 지역 변수를 선언합니다: var rows = new Dictionary<CSampleReviewPointId, ST_REVIEW_RESULT_FILE_ROW>(); |
| 319 | variable-initializer | 변수의 초기값을 지정합니다: rows = new Dictionary<CSampleReviewPointId, ST_REVIEW_RESULT_FILE_ROW>() |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<CSampleReviewPointId, CSampleReviewMeasurement?>() |
| 320 | local-declaration | 지역 변수를 선언합니다: var values = new Dictionary<CSampleReviewPointId, CSampleReviewMeasurement?>(); |
| 320 | variable-initializer | 변수의 초기값을 지정합니다: values = new Dictionary<CSampleReviewPointId, CSampleReviewMeasurement?>() |
| 321 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in source.Rows) |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: layout.TryGetValue((row.CellNo, row.ShotName.Trim().ToUpperInvariant()), out var point) |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.ShotName.Trim().ToUpperInvariant() |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.ShotName.Trim() |
| 324 | if | 조건에 따라 분기합니다: if (!layout.TryGetValue((row.CellNo, row.ShotName.Trim().ToUpperInvariant()), out var point)) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"CELL {row.CellNo} / {row.ShotName}을 현재 Recipe에서 찾을 수 없습니다.") |
| 325 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"CELL {row.CellNo} / {row.ShotName}을 현재 Recipe에서 찾을 수 없습니다."); |
| 326 | if | 조건에 따라 분기합니다: if (row.HeadNo != point.HeadNo) |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"CELL {row.CellNo} / {row.ShotName}의 Head가 다릅니다. (파일 H{row.HeadNo:00} / 현재 H{point.HeadNo:00})") |
| 327 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"CELL {row.CellNo} / {row.ShotName}의 Head가 다릅니다. (파일 H{row.HeadNo:00} / 현재 H{point.HeadNo:00})"); |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MatchesResultGeometry(row, point) |
| 328 | if | 조건에 따라 분기합니다: if (!MatchesResultGeometry(row, point)) |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"CELL {row.CellNo} / {row.ShotName} 위치가 현재 Recipe와 다릅니다.") |
| 329 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"CELL {row.CellNo} / {row.ShotName} 위치가 현재 Recipe와 다릅니다."); |
| 330 | continue | 다음 반복으로 진행합니다: continue; |
| 330 | if | 조건에 따라 분기합니다: if (row.Judge is not ("OK" or "NG")) |
| 331 | local-declaration | 지역 변수를 선언합니다: double? x = null, y = null; |
| 331 | variable-initializer | 변수의 초기값을 지정합니다: x = null |
| 331 | variable-initializer | 변수의 초기값을 지정합니다: y = null |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.NgReason.Equals(CReviewNgReasons.VisionFind, StringComparison.OrdinalIgnoreCase) |
| 332 | if | 조건에 따라 분기합니다: if (!row.NgReason.Equals(CReviewNgReasons.VisionFind, StringComparison.OrdinalIgnoreCase) && double.IsFinite(row.ErrorX) && double.IsFinite(row.ErrorY)) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(row.ErrorX) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(row.ErrorY) |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromStage(row.ErrorX, row.ErrorY, parameters, row.HeadNo) |
| 335 | local-declaration | 지역 변수를 선언합니다: var design = CManualInspectionCoordinateBridge.FromStage(row.ErrorX, row.ErrorY, parameters, row.HeadNo); |
| 335 | variable-initializer | 변수의 초기값을 지정합니다: design = CManualInspectionCoordinateBridge.FromStage(row.ErrorX, row.ErrorY, parameters, row.HeadNo) |
| 336 | assignment | 값을 대상에 대입합니다: x = design.XUm |
| 337 | assignment | 값을 대상에 대입합니다: y = design.YUm |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSampleReviewPointId(point.CellNo, point.ShotNo, point.HeadNo) |
| 339 | local-declaration | 지역 변수를 선언합니다: var id = new CSampleReviewPointId(point.CellNo, point.ShotNo, point.HeadNo); |
| 339 | variable-initializer | 변수의 초기값을 지정합니다: id = new CSampleReviewPointId(point.CellNo, point.ShotNo, point.HeadNo) |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.TryAdd(id, row) |
| 340 | if | 조건에 따라 분기합니다: if (!rows.TryAdd(id, row)) |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"CELL {row.CellNo} / {row.ShotName} 결과가 중복됩니다. 같은 SHOT의 여러 Beam 결과는 INSPECTION에서 확인해 주세요.") |
| 341 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"CELL {row.CellNo} / {row.ShotName} 결과가 중복됩니다. 같은 SHOT의 여러 Beam 결과는 INSPECTION에서 확인해 주세요."); |
| 342 | assignment | 값을 대상에 대입합니다: BeamNo = row.BeamNo > 0 ? row.BeamNo : source.BeamNo |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Add(id, new(row.Judge, x, y) { BeamNo = row.BeamNo > 0 ? row.BeamNo : source.BeamNo }) |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(row.Judge, x, y) { BeamNo = row.BeamNo > 0 ? row.BeamNo : source.BeamNo } |
| 342 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.BeamNo > 0 ? row.BeamNo : source.BeamNo |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("표시할 검사 결과가 없습니다.") |
| 344 | if | 조건에 따라 분기합니다: if (values.Count == 0) |
| 344 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("표시할 검사 결과가 없습니다."); |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Values.OfType<CSampleReviewMeasurement>().Select(value => value.BeamNo).Distinct().Order().ToArray() |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Values.OfType<CSampleReviewMeasurement>().Select(value => value.BeamNo).Distinct().Order() |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Values.OfType<CSampleReviewMeasurement>().Select(value => value.BeamNo).Distinct() |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Values.OfType<CSampleReviewMeasurement>().Select(value => value.BeamNo) |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Values.OfType<CSampleReviewMeasurement>() |
| 345 | local-declaration | 지역 변수를 선언합니다: var beams = values.Values.OfType<CSampleReviewMeasurement>().Select(value => value.BeamNo).Distinct().Order().ToArray(); |
| 345 | variable-initializer | 변수의 초기값을 지정합니다: beams = values.Values.OfType<CSampleReviewMeasurement>().Select(value => value.BeamNo).Distinct().Order().ToArray() |
| 346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSampleReviewResultFrame(recipeId, runId, source.RunType, beams[0], values) { FilePath = source.FilePath, InspectionSummary = DescribeSampleResultInspection(source, beams), FileOffsetMethod = SampleResultType(source)… |
| 346 | return | 호출자에게 값 또는 제어를 반환합니다: return (source, rows, new CSampleReviewResultFrame(recipeId, runId, source.RunType, beams[0], values) { FilePath = source.FilePath, InspectionSummary = DescribeSampleResultInspection(source, beams), FileOffsetMethod = SampleResult |
| 348 | assignment | 값을 대상에 대입합니다: FilePath = source.FilePath |
| 349 | assignment | 값을 대상에 대입합니다: InspectionSummary = DescribeSampleResultInspection(source, beams) |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DescribeSampleResultInspection(source, beams) |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleResultType(source) |
| 350 | assignment | 값을 대상에 대입합니다: FileOffsetMethod = SampleResultType(source) switch { "ROUGH" => ENSampleOffsetMethod.Rough, "FINE" => ENSampleOffsetMethod.Fine, _ => ENSampleOffsetMethod.Direct } |
| 350 | switch-expression | 값별 결과식을 선택합니다: SampleResultType(source) switch { "ROUGH" => ENSampleOffsetMethod.Rough, "FINE" => ENSampleOffsetMethod.Fine, _ => ENSampleOffsetMethod.Direct } |
| 356 | assignment | 값을 대상에 대입합니다: RoughScope = CReviewResultCategory.Normalize(source.RuleScope) |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewResultCategory.Normalize(source.RuleScope) |
| 357 | assignment | 값을 대상에 대입합니다: ResultStatus = source.ResultStatus |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadSampleResult"]
 N0["L308 if"]
 M -->|포함| N0
 N1["L316 if"]
 M -->|포함| N1
 N2["L321 foreach"]
 M -->|포함| N2
 N3["L324 if"]
 N2 -->|포함| N3
 N4["L326 if"]
 N2 -->|포함| N4
 N5["L328 if"]
 N2 -->|포함| N5
 N6["L330 if"]
 N2 -->|포함| N6
 N7["L332 if"]
 N2 -->|포함| N7
 N8["L340 if"]
 N2 -->|포함| N8
 N9["L344 if"]
 M -->|포함| N9
 N10["L350 switch-expression"]
 M -->|포함| N10
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SampleResultType` · L362–378

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:362–378](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L362-L378)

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
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:350–350](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L350-L350) | SampleResultType | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:382–382](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L382-L382) | SampleResultType | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 364 | CReviewResultCategory.Normalize | resolved | string Drilling.Common.Review.CReviewResultCategory.Normalize(string?) · Drilling.Common/Review/CReviewResultCategory.cs:18 |
| 365 | CReviewResultCategory.Normalize | resolved | string Drilling.Common.Review.CReviewResultCategory.Normalize(string?) · Drilling.Common/Review/CReviewResultCategory.cs:18 |
| 366 | CReviewResultCategory.Normalize | resolved | string Drilling.Common.Review.CReviewResultCategory.Normalize(string?) · Drilling.Common/Review/CReviewResultCategory.cs:18 |
| 372 | source.Origin.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 376 | CReviewResultCategory.Manual | resolved | string? Drilling.Common.Review.CReviewResultCategory.Manual(string?) · Drilling.Common/Review/CReviewResultCategory.cs:8 |
| 376 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 376 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewResultCategory.Normalize(source.RunType) |
| 364 | local-declaration | 지역 변수를 선언합니다: var runType = CReviewResultCategory.Normalize(source.RunType); |
| 364 | variable-initializer | 변수의 초기값을 지정합니다: runType = CReviewResultCategory.Normalize(source.RunType) |
| 365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewResultCategory.Normalize(source.Rule) |
| 365 | local-declaration | 지역 변수를 선언합니다: var rule = CReviewResultCategory.Normalize(source.Rule); |
| 365 | variable-initializer | 변수의 초기값을 지정합니다: rule = CReviewResultCategory.Normalize(source.Rule) |
| 366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewResultCategory.Normalize(source.RuleScope) |
| 366 | local-declaration | 지역 변수를 선언합니다: var scope = CReviewResultCategory.Normalize(source.RuleScope); |
| 366 | variable-initializer | 변수의 초기값을 지정합니다: scope = CReviewResultCategory.Normalize(source.RuleScope) |
| 367 | conditional-expression | 조건에 따라 결과식을 선택합니다: source.FineLineCount > 0 ? source.FineLineCount : source.LineCount |
| 367 | local-declaration | 지역 변수를 선언합니다: var lines = source.FineLineCount > 0 ? source.FineLineCount : source.LineCount; |
| 367 | variable-initializer | 변수의 초기값을 지정합니다: lines = source.FineLineCount > 0 ? source.FineLineCount : source.LineCount |
| 368 | return | 호출자에게 값 또는 제어를 반환합니다: return runType switch { "ALL_SHOT" or "SELECT_SHOT" or "SELECT_LINE" or "SELECT" or "ROUGH" or "FINE" or "ONE_SHOT" or "ONE_LINE" or "BEAM_INSPECTION" => runType, _ when source.Origin.StartsWith("AUTO ZERO_LINE_FOLLOWUP", StringCo |
| 368 | switch-expression | 값별 결과식을 선택합니다: runType switch { "ALL_SHOT" or "SELECT_SHOT" or "SELECT_LINE" or "SELECT" or "ROUGH" or "FINE" or "ONE_SHOT" or "ONE_LINE" or "BEAM_INSPECTION" => runType, _ when source.Origin.StartsWith("AUTO ZERO_LINE_FOLLOWUP", StringCompariso |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Origin.StartsWith("AUTO ZERO_LINE_FOLLOWUP", StringComparison.OrdinalIgnoreCase) |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewResultCategory.Manual(Path.GetFileName(Path.GetDirectoryName(source.FilePath))) |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(Path.GetDirectoryName(source.FilePath)) |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(source.FilePath) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SampleResultType"]
 N0["L368 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DescribeSampleResultInspection` · L380–405

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:380–405](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L380-L405)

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
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:349–349](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L349-L349) | DescribeSampleResultInspection | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 382 | SampleResultType | resolved | string Drilling.UI.Menu.Menus.CMenuReview.SampleResultType(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:362 |
| 383 | CReviewResultCategory.Normalize | resolved | string Drilling.Common.Review.CReviewResultCategory.Normalize(string?) · Drilling.Common/Review/CReviewResultCategory.cs:18 |
| 385 | source.InspectionMethod.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 385 | source.InspectionMethod.Trim | resolved | string string.Trim() |
| 390 | source.InspectionMethod.Trim | resolved | string string.Trim() |
| 392 | mode.Replace | resolved | string string.Replace(char, char) |
| 395 | source.Origin.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 404 | string.Join | resolved | string string.Join<int>(string?, System.Collections.Generic.IEnumerable<int>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleResultType(source) |
| 382 | local-declaration | 지역 변수를 선언합니다: var mode = SampleResultType(source); |
| 382 | variable-initializer | 변수의 초기값을 지정합니다: mode = SampleResultType(source) |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewResultCategory.Normalize(source.RuleScope) |
| 383 | local-declaration | 지역 변수를 선언합니다: var scope = CReviewResultCategory.Normalize(source.RuleScope); |
| 383 | variable-initializer | 변수의 초기값을 지정합니다: scope = CReviewResultCategory.Normalize(source.RuleScope) |
| 384 | conditional-expression | 조건에 따라 결과식을 선택합니다: source.FineLineCount > 0 ? source.FineLineCount : source.LineCount |
| 384 | local-declaration | 지역 변수를 선언합니다: var lines = source.FineLineCount > 0 ? source.FineLineCount : source.LineCount; |
| 384 | variable-initializer | 변수의 초기값을 지정합니다: lines = source.FineLineCount > 0 ? source.FineLineCount : source.LineCount |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.InspectionMethod.Trim().ToUpperInvariant() |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.InspectionMethod.Trim() |
| 385 | local-declaration | 지역 변수를 선언합니다: var method = source.InspectionMethod.Trim().ToUpperInvariant() switch { "IOF" or "FLYING" => "FLYING", "P2P" or "PTOP" => "PtoP", "" => "방식 미기록", _ => source.InspectionMethod.Trim() }; |
| 385 | switch-expression | 값별 결과식을 선택합니다: source.InspectionMethod.Trim().ToUpperInvariant() switch { "IOF" or "FLYING" => "FLYING", "P2P" or "PTOP" => "PtoP", "" => "방식 미기록", _ => source.InspectionMethod.Trim() } |
| 385 | variable-initializer | 변수의 초기값을 지정합니다: method = source.InspectionMethod.Trim().ToUpperInvariant() switch { "IOF" or "FLYING" => "FLYING", "P2P" or "PTOP" => "PtoP", "" => "방식 미기록", _ => source.InspectionMethod.Trim() } |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.InspectionMethod.Trim() |
| 392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: mode.Replace('_', ' ') |
| 392 | local-declaration | 지역 변수를 선언합니다: var summary = mode.Replace('_', ' '); |
| 392 | variable-initializer | 변수의 초기값을 지정합니다: summary = mode.Replace('_', ' ') |
| 393 | if | 조건에 따라 분기합니다: if (mode == "FINE") |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Origin.Equals("AUTO", StringComparison.OrdinalIgnoreCase) |
| 395 | if | 조건에 따라 분기합니다: if (source.Origin.Equals("AUTO", StringComparison.OrdinalIgnoreCase)) |
| 396 | assignment | 값을 대상에 대입합니다: summary = $"AUTO {summary}" |
| 397 | if | 조건에 따라 분기합니다: if (lines > 0) |
| 398 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: summary += $" {lines} LINE" |
| 400 | else | 앞 조건이 거짓인 경로입니다: else |
| 400 | if | 조건에 따라 분기합니다: if (mode == "ROUGH") |
| 402 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: summary += scope switch { "HEAD" => " · HEAD", "HEAD_CELL" => " · HEAD + CELL", _ => "" } |
| 402 | switch-expression | 값별 결과식을 선택합니다: scope switch { "HEAD" => " · HEAD", "HEAD_CELL" => " · HEAD + CELL", _ => "" } |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", beams) |
| 404 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{summary} · {method} · BEAM {string.Join(", ", beams)}"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DescribeSampleResultInspection"]
 N0["L385 switch-expression"]
 M -->|포함| N0
 N1["L393 if"]
 M -->|포함| N1
 N2["L395 if"]
 N1 -->|포함| N2
 N3["L397 if"]
 N1 -->|포함| N3
 N4["L400 else"]
 N1 -->|포함| N4
 N5["L400 if"]
 N1 -->|포함| N5
 N6["L402 switch-expression"]
 N4 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MatchesResultGeometry` · L407–410

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:407–410](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L407-L410)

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
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:224–224](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L224-L224) | MatchesResultGeometry | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:328–328](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L328-L328) | MatchesResultGeometry | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 409 | MatchesStoredDesignCoordinate | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.MatchesStoredDesignCoordinate(double?, double, bool) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:413 |
| 410 | MatchesStoredDesignCoordinate | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.MatchesStoredDesignCoordinate(double?, double, bool) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:413 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MatchesStoredDesignCoordinate(row.DesignX, point.DesignX, row.DesignXStoredAtMicrometerPrecision) |
| 410 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MatchesStoredDesignCoordinate(row.DesignY, point.DesignY, row.DesignYStoredAtMicrometerPrecision) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MatchesStoredDesignCoordinate` · L413–414

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:413–414](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L413-L414)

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
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:409–409](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L409-L409) | MatchesStoredDesignCoordinate | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:410–410](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L410-L410) | MatchesStoredDesignCoordinate | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 414 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(value - current) |
| 414 | conditional-expression | 조건에 따라 결과식을 선택합니다: micrometerPrecision ? 0.000500001 : 0.0001 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SampleResultCoordinateParameters` · L416–424

[Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:416–424](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L416-L424)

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
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:167–167](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L167-L167) | SampleResultCoordinateParameters | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L31-L31) | SampleResultCoordinateParameters | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L94-L94) | SampleResultCoordinateParameters | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:312–312](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L312-L312) | SampleResultCoordinateParameters | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 418 | new Dictionary<string, string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 420 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 421 | LoadCoordinatePreviewSettings | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> Drilling.UI.Menu.Menus.CMenuReview.LoadCoordinatePreviewSettings() · Drilling.UI/Menu/Menus/CMenuReview.cs:602 |
| 422 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 418 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase) |
| 418 | local-declaration | 지역 변수를 선언합니다: var parameters = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase); |
| 418 | variable-initializer | 변수의 초기값을 지정합니다: parameters = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase) |
| 419 | foreach | 컬렉션 요소를 순회합니다: foreach (var entry in recipe.Parameters) |
| 420 | assignment | 값을 대상에 대입합니다: parameters[entry.Key] = entry.Value |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(entry.Key) |
| 420 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(entry.Key)) |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadCoordinatePreviewSettings() |
| 421 | foreach | 컬렉션 요소를 순회합니다: foreach (var entry in LoadCoordinatePreviewSettings()) |
| 422 | assignment | 값을 대상에 대입합니다: parameters[entry.Key] = entry.Value |
| 422 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(entry.Key) |
| 422 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(entry.Key)) |
| 423 | return | 호출자에게 값 또는 제어를 반환합니다: return parameters; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SampleResultCoordinateParameters"]
 N0["L419 foreach"]
 M -->|포함| N0
 N1["L420 if"]
 N0 -->|포함| N1
 N2["L421 foreach"]
 M -->|포함| N2
 N3["L422 if"]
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
