# Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | a1ec3bd1ad5ec3a0cfe25e54c0e5b7f81497450d50594487ed06b22988cb99c6 |
| 파일 분류 | code |
| 원본 크기/행 | 6,500 bytes / 93 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/7954257e3a5c71ae417f.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CMenuReview | ClassDeclaration | 8–93 | CMenuReview |
| SampleOffsetWritePlan | RecordDeclaration | 15–18 | SampleOffsetWritePlan: CSampleOffsetApplyPreview(ApplyMode, Basis.FileName, Display, UpdatedCount) |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| SampleOffsetFile | PropertyDeclaration | L10–10 | Drilling.Common.Review.CReviewOffsetFileBase? Drilling.UI.Menu.Menus.CMenuReview.SampleOffsetFile |
| get_SampleOffsetFile | GetAccessorDeclaration | L10–10 | Drilling.Common.Review.CReviewOffsetFileBase? Drilling.UI.Menu.Menus.CMenuReview.SampleOffsetFile.get |
| set_SampleOffsetFile | SetAccessorDeclaration | L10–10 | void Drilling.UI.Menu.Menus.CMenuReview.SampleOffsetFile.set |
| SaveSampleOffsetFromResultAsync | PropertyDeclaration | L11–12 | System.Func<string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?>>? Drilling.UI.Menu.Menus.CMenuReview.SaveSampleOffsetFromResultAsync |
| get_SaveSampleOffsetFromResultAsync | GetAccessorDeclaration | L12–12 | System.Func<string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?>>? Drilling.UI.Menu.Menus.CMenuReview.SaveSampleOffsetFromResultAsync.get |
| set_SaveSampleOffsetFromResultAsync | SetAccessorDeclaration | L12–12 | void Drilling.UI.Menu.Menus.CMenuReview.SaveSampleOffsetFromResultAsync.set |
| ChangeSampleOffsetHistoryAsync | PropertyDeclaration | L13–13 | System.Func<bool, System.Threading.Tasks.Task<bool>>? Drilling.UI.Menu.Menus.CMenuReview.ChangeSampleOffsetHistoryAsync |
| get_ChangeSampleOffsetHistoryAsync | GetAccessorDeclaration | L13–13 | System.Func<bool, System.Threading.Tasks.Task<bool>>? Drilling.UI.Menu.Menus.CMenuReview.ChangeSampleOffsetHistoryAsync.get |
| set_ChangeSampleOffsetHistoryAsync | SetAccessorDeclaration | L13–13 | void Drilling.UI.Menu.Menus.CMenuReview.ChangeSampleOffsetHistoryAsync.set |
| BuildSampleOffsetApplyPreviewAsync | MethodDeclaration | L20–68 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleOffsetApplyPreview> Drilling.UI.Menu.Menus.CMenuReview.BuildSampleOffsetApplyPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>, Drilling.UI.Views.ENSampleOffsetApplyMode) |
| SaveSampleOffsetApplyPreviewAsync | MethodDeclaration | L70–84 | System.Threading.Tasks.Task<string?> Drilling.UI.Menu.Menus.CMenuReview.SaveSampleOffsetApplyPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleOffsetApplyPreview) |
| RunSampleOffsetHistoryActionAsync | MethodDeclaration | L86–92 | System.Threading.Tasks.Task<bool> Drilling.UI.Menu.Menus.CMenuReview.RunSampleOffsetHistoryActionAsync(bool) |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `SampleOffsetFile` · L10–10

[Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.CReviewOffsetFileBase? Drilling.UI.Menu.Menus.CMenuReview.SampleOffsetFile |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | Drilling.Common.Review.CReviewOffsetFileBase? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:145:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SampleOffsetFile` · L10–10

[Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.CReviewOffsetFileBase? Drilling.UI.Menu.Menus.CMenuReview.SampleOffsetFile.get |
| 접근/수식자 | Internal / get |
| 반환/값 타입 | Drilling.Common.Review.CReviewOffsetFileBase? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:145:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_SampleOffsetFile` · L10–10

[Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuReview.SampleOffsetFile.set |
| 접근/수식자 | Internal / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:145:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.Common.Review.CReviewOffsetFileBase? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SaveSampleOffsetFromResultAsync` · L11–12

[Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:11–12](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L11-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?>>? Drilling.UI.Menu.Menus.CMenuReview.SaveSampleOffsetFromResultAsync |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | System.Func<string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?>>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:145:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SaveSampleOffsetFromResultAsync` · L12–12

[Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?>>? Drilling.UI.Menu.Menus.CMenuReview.SaveSampleOffsetFromResultAsync.get |
| 접근/수식자 | Internal / get |
| 반환/값 타입 | System.Func<string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?>>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:145:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_SaveSampleOffsetFromResultAsync` · L12–12

[Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuReview.SaveSampleOffsetFromResultAsync.set |
| 접근/수식자 | Internal / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:145:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Func<string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?>>? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ChangeSampleOffsetHistoryAsync` · L13–13

[Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<bool, System.Threading.Tasks.Task<bool>>? Drilling.UI.Menu.Menus.CMenuReview.ChangeSampleOffsetHistoryAsync |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | System.Func<bool, System.Threading.Tasks.Task<bool>>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:145:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ChangeSampleOffsetHistoryAsync` · L13–13

[Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<bool, System.Threading.Tasks.Task<bool>>? Drilling.UI.Menu.Menus.CMenuReview.ChangeSampleOffsetHistoryAsync.get |
| 접근/수식자 | Internal / get |
| 반환/값 타입 | System.Func<bool, System.Threading.Tasks.Task<bool>>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:145:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ChangeSampleOffsetHistoryAsync` · L13–13

[Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuReview.ChangeSampleOffsetHistoryAsync.set |
| 접근/수식자 | Internal / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:145:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Func<bool, System.Threading.Tasks.Task<bool>>? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleOffsetApplyPreviewAsync` · L20–68

[Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:20–68](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L20-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleOffsetApplyPreview> Drilling.UI.Menu.Menus.CMenuReview.BuildSampleOffsetApplyPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>, Drilling.UI.Views.ENSampleOffsetApplyMode) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleOffsetApplyPreview> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:145:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| calculated | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset> | None | False /  |
| mode | Drilling.UI.Views.ENSampleOffsetApplyMode | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 23 | Enum.IsDefined | resolved | bool System.Enum.IsDefined<Drilling.UI.Views.ENSampleOffsetApplyMode>(Drilling.UI.Views.ENSampleOffsetApplyMode) |
| 24 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 26 | frame.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 27 | frame.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 28 | frame.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 28 | _selectedRecipeIdProvider | resolved · 동적 구현 선택 가능 | string System.Func<string>.Invoke() |
| 29 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 30 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 31 | SampleResultCoordinateParameters | resolved | System.Collections.Generic.Dictionary<string, string> Drilling.UI.Menu.Menus.CMenuReview.SampleResultCoordinateParameters(Drilling.Common.Managers.ST_RECIPE_DEFINITION) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:492 |
| 32 | Task.Run<CSampleOffsetApplyPreview> | candidate | OverloadResolutionFailure |
| 34 | store.LoadLatest(frame.RecipeId).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA>.ConfigureAwait(bool) |
| 34 | store.LoadLatest | candidate | OverloadResolutionFailure |
| 35 | basis.RecipeId.Equals | unresolved | None |
| 36 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 37 | basis.Rows.ToDictionary | unresolved | None |
| 38 | new Dictionary<CSampleReviewPointId, CSampleOffsetDisplayValue> | resolved | System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleOffsetDisplayValue>.Dictionary() |
| 42 | new CSampleReviewPointId | resolved | Drilling.UI.Views.CSampleReviewPointId.CSampleReviewPointId(int, int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:30 |
| 43 | ToMatrixShotName | resolved | string Drilling.UI.Menu.Menus.CMenuReview.ToMatrixShotName(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.cs:2475 |
| 44 | rows.GetValueOrDefault | unresolved | None |
| 45 | calculated.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>.TryGetValue(Drilling.UI.Views.CSampleReviewPointId, out Drilling.UI.Views.CManualInspectionUiOffset) |
| 45 | IsSampleReviewTarget | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.IsSampleReviewTarget(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:353 |
| 48 | CManualInspectionCoordinateBridge.FromFile | candidate | OverloadResolutionFailure |
| 51 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 51 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 51 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 53 | new | unresolved | None |
| 53 | Math.Round | resolved | double System.Math.Round(double, int) |
| 53 | Math.Round | resolved | double System.Math.Round(double, int) |
| 60 | CManualInspectionCoordinateBridge.FromFile | candidate | OverloadResolutionFailure |
| 60 | Math.Max | resolved | int System.Math.Max(int, int) |
| 61 | new | candidate | OverloadResolutionFailure |
| 65 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 66 | new SampleOffsetWritePlan | candidate | OverloadResolutionFailure |
| 66 | rows.Values.ToArray | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enum.IsDefined(mode) |
| 23 | if | 조건에 따라 분기합니다: if (calculated.Count == 0 &#124;&#124; !Enum.IsDefined(mode)) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Offset 계산 결과가 없습니다. 다시 계산해 주세요.") |
| 24 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Offset 계산 결과가 없습니다. 다시 계산해 주세요."); |
| 25 | if | 조건에 따라 분기합니다: if (_lastRecipe is not { } recipe &#124;&#124; _lastAllPlan is not { } plan &#124;&#124; !frame.RecipeId.Equals(plan.RecipeId, StringComparison.OrdinalIgnoreCase) &#124;&#124; !frame.RecipeId.Equals(recipe.Id, StringComparison.OrdinalIgnoreCase) &#124;&#124; !fram…) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.RecipeId.Equals(plan.RecipeId, StringComparison.OrdinalIgnoreCase) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.RecipeId.Equals(recipe.Id, StringComparison.OrdinalIgnoreCase) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.RecipeId.Equals(_selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selectedRecipeIdProvider() |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Recipe의 검사 결과를 다시 열어 주세요.") |
| 29 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Recipe의 검사 결과를 다시 열어 주세요."); |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Review Offset 저장소가 연결되지 않았습니다.") |
| 30 | local-declaration | 지역 변수를 선언합니다: var store = SampleOffsetFile ?? throw new InvalidOperationException("Review Offset 저장소가 연결되지 않았습니다."); |
| 30 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Review Offset 저장소가 연결되지 않았습니다.") |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: store = SampleOffsetFile ?? throw new InvalidOperationException("Review Offset 저장소가 연결되지 않았습니다.") |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleResultCoordinateParameters(recipe) |
| 31 | local-declaration | 지역 변수를 선언합니다: var parameters = SampleResultCoordinateParameters(recipe); |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: parameters = SampleResultCoordinateParameters(recipe) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run<CSampleOffsetApplyPreview>(async () => { var basis = await store.LoadLatest(frame.RecipeId).ConfigureAwait(false); if (!basis.RecipeId.Equals(frame.RecipeId, StringComparison.OrdinalIgnoreCase)) throw new Invali… |
| 32 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.Run<CSampleOffsetApplyPreview>(async () => { var basis = await store.LoadLatest(frame.RecipeId).ConfigureAwait(false); if (!basis.RecipeId.Equals(frame.RecipeId, StringComparison.OrdinalIgnoreCase)) throw new InvalidDa |
| 34 | await | 비동기 완료를 기다립니다: await store.LoadLatest(frame.RecipeId).ConfigureAwait(false) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.LoadLatest(frame.RecipeId).ConfigureAwait(false) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.LoadLatest(frame.RecipeId) |
| 34 | local-declaration | 지역 변수를 선언합니다: var basis = await store.LoadLatest(frame.RecipeId).ConfigureAwait(false); |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: basis = await store.LoadLatest(frame.RecipeId).ConfigureAwait(false) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basis.RecipeId.Equals(frame.RecipeId, StringComparison.OrdinalIgnoreCase) |
| 35 | if | 조건에 따라 분기합니다: if (!basis.RecipeId.Equals(frame.RecipeId, StringComparison.OrdinalIgnoreCase)) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("현재 Review Offset의 Recipe가 다릅니다.") |
| 36 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("현재 Review Offset의 Recipe가 다릅니다."); |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basis.Rows.ToDictionary(row => (row.CellId, row.ShotId)) |
| 37 | local-declaration | 지역 변수를 선언합니다: var rows = basis.Rows.ToDictionary(row => (row.CellId, row.ShotId)); |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: rows = basis.Rows.ToDictionary(row => (row.CellId, row.ShotId)) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<CSampleReviewPointId, CSampleOffsetDisplayValue>() |
| 38 | local-declaration | 지역 변수를 선언합니다: var display = new Dictionary<CSampleReviewPointId, CSampleOffsetDisplayValue>(); |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: display = new Dictionary<CSampleReviewPointId, CSampleOffsetDisplayValue>() |
| 39 | local-declaration | 지역 변수를 선언합니다: var updated = 0; |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: updated = 0 |
| 40 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in plan.Points) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSampleReviewPointId(point.CellNo, point.ShotNo, point.HeadNo) |
| 42 | local-declaration | 지역 변수를 선언합니다: var id = new CSampleReviewPointId(point.CellNo, point.ShotNo, point.HeadNo); |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: id = new CSampleReviewPointId(point.CellNo, point.ShotNo, point.HeadNo) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMatrixShotName(point) |
| 43 | local-declaration | 지역 변수를 선언합니다: var rowKey = (point.CellNo, ToMatrixShotName(point)); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: rowKey = (point.CellNo, ToMatrixShotName(point)) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.GetValueOrDefault(rowKey) |
| 44 | local-declaration | 지역 변수를 선언합니다: var row = rows.GetValueOrDefault(rowKey); |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: row = rows.GetValueOrDefault(rowKey) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: calculated.TryGetValue(id, out var delta) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsSampleReviewTarget(point) |
| 45 | if | 조건에 따라 분기합니다: if (calculated.TryGetValue(id, out var delta) && IsSampleReviewTarget(point)) |
| 47 | conditional-expression | 조건에 따라 결과식을 선택합니다: mode == ENSampleOffsetApplyMode.Accumulate && row is { IsMeasurementOffsetInitialized: false } ? CManualInspectionCoordinateBridge.FromFile(row, parameters, point.HeadNo) : default |
| 47 | local-declaration | 지역 변수를 선언합니다: var previous = mode == ENSampleOffsetApplyMode.Accumulate && row is { IsMeasurementOffsetInitialized: false } ? CManualInspectionCoordinateBridge.FromFile(row, parameters, point.HeadNo) : default; |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: previous = mode == ENSampleOffsetApplyMode.Accumulate && row is { IsMeasurementOffsetInitialized: false } ? CManualInspectionCoordinateBridge.FromFile(row, parameters, point.HeadNo) : default |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromFile(row, parameters, point.HeadNo) |
| 49 | local-declaration | 지역 변수를 선언합니다: var x = (previous.XUm + delta.XUm) / 1000; |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: x = (previous.XUm + delta.XUm) / 1000 |
| 50 | local-declaration | 지역 변수를 선언합니다: var y = (previous.YUm + delta.YUm) / 1000; |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: y = (previous.YUm + delta.YUm) / 1000 |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(x) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(y) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("Offset X/Y 값이 유효하지 않습니다.") |
| 51 | if | 조건에 따라 분기합니다: if (!double.IsFinite(x) &#124;&#124; !double.IsFinite(y)) |
| 51 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("Offset X/Y 값이 유효하지 않습니다."); |
| 53 | assignment | 값을 대상에 대입합니다: row = new(point.CellNo, rowKey.Item2, Math.Round(x, 6), Math.Round(y, 6)) { IsDesignCoordinate = true } |
| 53 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate = true |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.CellNo, rowKey.Item2, Math.Round(x, 6), Math.Round(y, 6)) { IsDesignCoordinate = true } |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Round(x, 6) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Round(y, 6) |
| 54 | assignment | 값을 대상에 대입합니다: rows[rowKey] = row |
| 57 | if | 조건에 따라 분기합니다: if (row is not null) |
| 59 | continue | 다음 반복으로 진행합니다: continue; |
| 59 | if | 조건에 따라 분기합니다: if (!row.IsDesignCoordinate && !row.IsMeasurementOffsetInitialized && point.HeadNo is < 1 or > 8) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromFile(row, parameters, Math.Max(1, point.HeadNo)) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, point.HeadNo) |
| 60 | local-declaration | 지역 변수를 선언합니다: var value = CManualInspectionCoordinateBridge.FromFile(row, parameters, Math.Max(1, point.HeadNo)); |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: value = CManualInspectionCoordinateBridge.FromFile(row, parameters, Math.Max(1, point.HeadNo)) |
| 61 | assignment | 값을 대상에 대입합니다: display[id] = new(value.XUm, value.YUm, row.IsMeasurementOffsetInitialized) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(value.XUm, value.YUm, row.IsMeasurementOffsetInitialized) |
| 64 | if | 조건에 따라 분기합니다: if (updated != calculated.Count) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("계산 대상 SHOT과 현재 Recipe 배치가 일치하지 않습니다. 다시 계산해 주세요.") |
| 65 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("계산 대상 SHOT과 현재 Recipe 배치가 일치하지 않습니다. 다시 계산해 주세요."); |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new SampleOffsetWritePlan(frame, mode, basis, rows.Values.ToArray(), display, updated) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Values.ToArray() |
| 66 | return | 호출자에게 값 또는 제어를 반환합니다: return new SampleOffsetWritePlan(frame, mode, basis, rows.Values.ToArray(), display, updated); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildSampleOffsetApplyPreviewAsync"]
 N0["L23 if"]
 M -->|포함| N0
 N1["L25 if"]
 M -->|포함| N1
 N2["L35 if"]
 M -->|포함| N2
 N3["L40 foreach"]
 M -->|포함| N3
 N4["L45 if"]
 N3 -->|포함| N4
 N5["L51 if"]
 N4 -->|포함| N5
 N6["L57 if"]
 N3 -->|포함| N6
 N7["L59 if"]
 N6 -->|포함| N7
 N8["L64 if"]
 M -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveSampleOffsetApplyPreviewAsync` · L70–84

[Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:70–84](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L70-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string?> Drilling.UI.Menu.Menus.CMenuReview.SaveSampleOffsetApplyPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleOffsetApplyPreview) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string?> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:145:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| preview | Drilling.UI.Views.CSampleOffsetApplyPreview | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 72 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 73 | frame.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 74 | frame.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 74 | _selectedRecipeIdProvider | resolved · 동적 구현 선택 가능 | string System.Func<string>.Invoke() |
| 75 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 76 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 77 | SampleReviewBlockReason | resolved · 동적 구현 선택 가능 | string? System.Func<string?>.Invoke() |
| 77 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 78 | frame.ResultStatus.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 79 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 80 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 81 | save | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?> System.Func<string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?>>.Invoke(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) |
| 82 | _statusReporter | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, plan.Frame) |
| 72 | if | 조건에 따라 분기합니다: if (preview is not SampleOffsetWritePlan plan &#124;&#124; !ReferenceEquals(frame, plan.Frame) &#124;&#124; !frame.RecipeId.Equals(_lastRecipe?.Id, StringComparison.OrdinalIgnoreCase) &#124;&#124; !frame.RecipeId.Equals(_selectedRecipeIdProvider(), Strin…) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.RecipeId.Equals(_lastRecipe?.Id, StringComparison.OrdinalIgnoreCase) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.RecipeId.Equals(_selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selectedRecipeIdProvider() |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Recipe에서 Offset 미리보기를 다시 열어 주세요.") |
| 75 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Recipe에서 Offset 미리보기를 다시 열어 주세요."); |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("다른 검사 또는 정지 처리가 진행 중입니다.") |
| 76 | if | 조건에 따라 분기합니다: if (IsInspectionNavigationLocked) |
| 76 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("다른 검사 또는 정지 처리가 진행 중입니다."); |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleReviewBlockReason() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException(reason) |
| 77 | if | 조건에 따라 분기합니다: if (SampleReviewBlockReason() is { } reason) |
| 77 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException(reason); |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.ResultStatus.Equals("COMPLETED", StringComparison.OrdinalIgnoreCase) |
| 78 | if | 조건에 따라 분기합니다: if (!frame.ResultStatus.Equals("COMPLETED", StringComparison.OrdinalIgnoreCase)) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("완료된 검사 결과만 Review Offset에 적용할 수 있습니다.") |
| 79 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("완료된 검사 결과만 Review Offset에 적용할 수 있습니다."); |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Review Offset 저장 기능이 연결되지 않았습니다.") |
| 80 | local-declaration | 지역 변수를 선언합니다: var save = SaveSampleOffsetFromResultAsync ?? throw new InvalidOperationException("Review Offset 저장 기능이 연결되지 않았습니다."); |
| 80 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Review Offset 저장 기능이 연결되지 않았습니다.") |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: save = SaveSampleOffsetFromResultAsync ?? throw new InvalidOperationException("Review Offset 저장 기능이 연결되지 않았습니다.") |
| 81 | await | 비동기 완료를 기다립니다: await save(frame.RecipeId, plan.Rows, frame.FilePath, plan.Basis) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: save(frame.RecipeId, plan.Rows, frame.FilePath, plan.Basis) |
| 81 | local-declaration | 지역 변수를 선언합니다: var saved = await save(frame.RecipeId, plan.Rows, frame.FilePath, plan.Basis); |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: saved = await save(frame.RecipeId, plan.Rows, frame.FilePath, plan.Basis) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReporter($"SAMPLE Review Offset 저장: {saved.FileName}") |
| 82 | if | 조건에 따라 분기합니다: if (saved is not null) |
| 83 | return | 호출자에게 값 또는 제어를 반환합니다: return saved?.FileName; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SaveSampleOffsetApplyPreviewAsync"]
 N0["L72 if"]
 M -->|포함| N0
 N1["L76 if"]
 M -->|포함| N1
 N2["L77 if"]
 M -->|포함| N2
 N3["L78 if"]
 M -->|포함| N3
 N4["L82 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunSampleOffsetHistoryActionAsync` · L86–92

[Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:86–92](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L86-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<bool> Drilling.UI.Menu.Menus.CMenuReview.RunSampleOffsetHistoryActionAsync(bool) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<bool> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:145:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| initialize | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 88 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 89 | SampleReviewBlockReason | resolved · 동적 구현 선택 가능 | string? System.Func<string?>.Invoke() |
| 89 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 90 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 91 | change | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<bool> System.Func<bool, System.Threading.Tasks.Task<bool>>.Invoke(bool) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("다른 검사 또는 정지 처리가 진행 중입니다.") |
| 88 | if | 조건에 따라 분기합니다: if (IsInspectionNavigationLocked) |
| 88 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("다른 검사 또는 정지 처리가 진행 중입니다."); |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleReviewBlockReason() |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException(reason) |
| 89 | if | 조건에 따라 분기합니다: if (SampleReviewBlockReason() is { } reason) |
| 89 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException(reason); |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Review Offset 작업이 연결되지 않았습니다.") |
| 90 | local-declaration | 지역 변수를 선언합니다: var change = ChangeSampleOffsetHistoryAsync ?? throw new InvalidOperationException("Review Offset 작업이 연결되지 않았습니다."); |
| 90 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Review Offset 작업이 연결되지 않았습니다.") |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: change = ChangeSampleOffsetHistoryAsync ?? throw new InvalidOperationException("Review Offset 작업이 연결되지 않았습니다.") |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: change(initialize) |
| 91 | return | 호출자에게 값 또는 제어를 반환합니다: return change(initialize); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunSampleOffsetHistoryActionAsync"]
 N0["L88 if"]
 M -->|포함| N0
 N1["L89 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
