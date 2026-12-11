# Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 6ec563944cc364acacfb482f10f008c0e4464fa4a72568582166367070f35c06 |
| 파일 분류 | code |
| 원본 크기/행 | 17,812 bytes / 362 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/92af0acc8eba47739814.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CMenuReview | ClassDeclaration | 7–362 | CMenuReview |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _sampleInspectionPreviewPreparationGate | FieldDeclaration | L9–9 | System.Threading.SemaphoreSlim Drilling.UI.Menu.Menus.CMenuReview._sampleInspectionPreviewPreparationGate |
| _sampleInspectionPreviewCache | FieldDeclaration | L10–11 | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CSampleInspectionPreview> Drilling.UI.Menu.Menus.CMenuReview._sampleInspectionPreviewCache |
| _sampleReviewViewerGlassCache | FieldDeclaration | L12–13 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_PREVIEW> Drilling.UI.Menu.Menus.CMenuReview._sampleReviewViewerGlassCache |
| _sampleReviewViewerShotCommand | FieldDeclaration | L14–14 | Drilling.UI.Menu.CButtonCommand Drilling.UI.Menu.Menus.CMenuReview._sampleReviewViewerShotCommand |
| ReviewViewerCamera | PropertyDeclaration | L16–16 | object Drilling.UI.Menu.Menus.CMenuReview.ReviewViewerCamera |
| PrepareSampleInspectionPreviewAsync | MethodDeclaration | L18–51 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuReview.PrepareSampleInspectionPreviewAsync(System.Threading.CancellationToken) |
| BuildSampleInspectionPreview | MethodDeclaration | L53–67 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest) |
| BuildSampleInspectionPreview | MethodDeclaration | L69–76 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN) |
| BuildSampleReviewViewer | MethodDeclaration | L78–139 | Drilling.UI.Views.CSampleReviewViewerSnapshot Drilling.UI.Menu.Menus.CMenuReview.BuildSampleReviewViewer(Drilling.UI.Views.CSampleInspectionPreviewRequest, int) |
| RefreshSampleReviewViewerCamera | MethodDeclaration | L141–142 | void Drilling.UI.Menu.Menus.CMenuReview.RefreshSampleReviewViewerCamera(double, double) |
| BuildSampleSelectionInspectionPreview | MethodDeclaration | L144–182 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleSelectionInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN) |
| CreateSampleInspectionPreviewCacheKey | MethodDeclaration | L184–196 | string Drilling.UI.Menu.Menus.CMenuReview.CreateSampleInspectionPreviewCacheKey(Drilling.UI.Views.CSampleInspectionPreviewRequest) |
| GetOrBuildSampleReviewViewerGlass | MethodDeclaration | L198–257 | Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_PREVIEW Drilling.UI.Menu.Menus.CMenuReview.GetOrBuildSampleReviewViewerGlass(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.UI.Views.CSampleInspectionPreview) |
| BuildSampleReviewViewerShotRows | MethodDeclaration | L259–291 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW> Drilling.UI.Menu.Menus.CMenuReview.BuildSampleReviewViewerShotRows(Drilling.Common.Review.ST_REVIEW_PLAN, int, System.Collections.Generic.IReadOnlySet<string>, Drilling.UI.Views.CSampleInspectionShot?) |
| BuildSampleRoughInspectionPreview | MethodDeclaration | L293–324 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleRoughInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN) |
| BuildSampleFineInspectionPreview | MethodDeclaration | L326–351 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleFineInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN) |
| IsSampleReviewTarget | MethodDeclaration | L353–354 | bool Drilling.UI.Menu.Menus.CMenuReview.IsSampleReviewTarget(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| ToSampleTarget | MethodDeclaration | L356–360 | Drilling.UI.Views.CSampleInspectionTarget Drilling.UI.Menu.Menus.CMenuReview.ToSampleTarget(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_sampleInspectionPreviewPreparationGate` · L9–9

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:9–9](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L9-L9)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.SemaphoreSlim Drilling.UI.Menu.Menus.CMenuReview._sampleInspectionPreviewPreparationGate |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.SemaphoreSlim |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 9 | new | resolved | System.Threading.SemaphoreSlim.SemaphoreSlim(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, 1) |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: _sampleInspectionPreviewPreparationGate = new(1, 1) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleInspectionPreviewCache` · L10–11

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:10–11](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L10-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CSampleInspectionPreview> Drilling.UI.Menu.Menus.CMenuReview._sampleInspectionPreviewCache |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CSampleInspectionPreview> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 11 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CSampleInspectionPreview>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | variable-initializer | 변수의 초기값을 지정합니다: _sampleInspectionPreviewCache = new(StringComparer.Ordinal) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleReviewViewerGlassCache` · L12–13

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:12–13](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L12-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_PREVIEW> Drilling.UI.Menu.Menus.CMenuReview._sampleReviewViewerGlassCache |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_PREVIEW> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_PREVIEW>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: _sampleReviewViewerGlassCache = new(StringComparer.Ordinal) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleReviewViewerShotCommand` · L14–14

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.CButtonCommand Drilling.UI.Menu.Menus.CMenuReview._sampleReviewViewerShotCommand |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | Drilling.UI.Menu.CButtonCommand |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | new | resolved | Drilling.UI.Menu.CButtonCommand.CButtonCommand(System.Action<object?>, System.Predicate<object?>?) · Drilling.UI/Menu/CButtonCommand.cs:9 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_ => { }) |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: _sampleReviewViewerShotCommand = new(_ => { }) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReviewViewerCamera` · L16–16

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.UI.Menu.Menus.CMenuReview.ReviewViewerCamera |
| 접근/수식자 | Public / public |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PrepareSampleInspectionPreviewAsync` · L18–51

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:18–51](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L18-L51)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuReview.PrepareSampleInspectionPreviewAsync(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:125:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:626–626](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L626-L626) | Review.PrepareSampleInspectionPreviewAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 20 | _selectedRecipeIdProvider | resolved · 동적 구현 선택 가능 | string System.Func<string>.Invoke() |
| 22 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 23 | _lastRecipe.Id.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 28 | _sampleInspectionPreviewPreparationGate.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 31 | _selectedRecipeIdProvider | resolved · 동적 구현 선택 가능 | string System.Func<string>.Invoke() |
| 33 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 34 | _lastRecipe.Id.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 39 | LoadSelectedRecipe | resolved | System.Threading.Tasks.Task<Drilling.Common.Managers.ST_RECIPE_DEFINITION?> Drilling.UI.Menu.Menus.CMenuReview.LoadSelectedRecipe(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuReview.cs:581 |
| 39 | CreateFallbackRecipe | resolved | Drilling.Common.Managers.ST_RECIPE_DEFINITION Drilling.UI.Menu.Menus.CMenuReview.CreateFallbackRecipe() · Drilling.UI/Menu/Menus/CMenuReview.cs:576 |
| 40 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 41 | ApplySplitBeamContext | resolved | void Drilling.UI.Menu.Menus.CMenuReview.ApplySplitBeamContext(Drilling.Common.Managers.ST_RECIPE_DEFINITION) · Drilling.UI/Menu/Menus/CMenuReview.cs:692 |
| 42 | _reviewManager.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | _sampleInspectionPreviewPreparationGate.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selectedRecipeIdProvider() |
| 20 | local-declaration | 지역 변수를 선언합니다: var selectedRecipeId = _selectedRecipeIdProvider(); |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: selectedRecipeId = _selectedRecipeIdProvider() |
| 21 | if | 조건에 따라 분기합니다: if (_lastRecipe is not null && _lastAllPlan is not null && (string.IsNullOrWhiteSpace(selectedRecipeId) &#124;&#124; _lastRecipe.Id.Equals(selectedRecipeId, StringComparison.OrdinalIgnoreCase))) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(selectedRecipeId) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lastRecipe.Id.Equals(selectedRecipeId, StringComparison.OrdinalIgnoreCase) |
| 25 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 28 | await | 비동기 완료를 기다립니다: await _sampleInspectionPreviewPreparationGate.WaitAsync(cancellationToken) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sampleInspectionPreviewPreparationGate.WaitAsync(cancellationToken) |
| 29 | try | 예외 처리 범위입니다: try |
| 31 | assignment | 값을 대상에 대입합니다: selectedRecipeId = _selectedRecipeIdProvider() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selectedRecipeIdProvider() |
| 32 | if | 조건에 따라 분기합니다: if (_lastRecipe is not null && _lastAllPlan is not null && (string.IsNullOrWhiteSpace(selectedRecipeId) &#124;&#124; _lastRecipe.Id.Equals(selectedRecipeId, StringComparison.OrdinalIgnoreCase))) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(selectedRecipeId) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lastRecipe.Id.Equals(selectedRecipeId, StringComparison.OrdinalIgnoreCase) |
| 36 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 39 | await | 비동기 완료를 기다립니다: await LoadSelectedRecipe(cancellationToken) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadSelectedRecipe(cancellationToken) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateFallbackRecipe() |
| 39 | local-declaration | 지역 변수를 선언합니다: var recipe = await LoadSelectedRecipe(cancellationToken) ?? CreateFallbackRecipe(); |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: recipe = await LoadSelectedRecipe(cancellationToken) ?? CreateFallbackRecipe() |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplySplitBeamContext(recipe) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewManager.CreateAllPlan(recipe, _selectedRunBeamNo) |
| 42 | local-declaration | 지역 변수를 선언합니다: var allPlan = _reviewManager.CreateAllPlan(recipe, _selectedRunBeamNo); |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: allPlan = _reviewManager.CreateAllPlan(recipe, _selectedRunBeamNo) |
| 43 | assignment | 값을 대상에 대입합니다: _lastRecipe = recipe |
| 44 | assignment | 값을 대상에 대입합니다: _lastAllPlan = allPlan |
| 45 | assignment | 값을 대상에 대입합니다: _lastAllPlanBeamNo = _selectedRunBeamNo |
| 47 | finally | 종료 정리 구간입니다: finally |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sampleInspectionPreviewPreparationGate.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PrepareSampleInspectionPreviewAsync"]
 N0["L21 if"]
 M -->|포함| N0
 N1["L29 try"]
 M -->|포함| N1
 N2["L32 if"]
 N1 -->|포함| N2
 N3["L47 finally"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleInspectionPreview` · L53–67

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:53–67](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L53-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionPreview |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:125:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CSampleInspectionPreviewRequest | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L31-L31) | BuildSampleInspectionPreview | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L89-L89) | BuildSampleInspectionPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 55 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 58 | CSampleInspectionPreview.Empty | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:95 |
| 61 | CreateSampleInspectionPreviewCacheKey | resolved | string Drilling.UI.Menu.Menus.CMenuReview.CreateSampleInspectionPreviewCacheKey(Drilling.UI.Views.CSampleInspectionPreviewRequest) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:184 |
| 62 | _sampleInspectionPreviewCache.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CSampleInspectionPreview>.TryGetValue(string, out Drilling.UI.Views.CSampleInspectionPreview) |
| 63 | BuildSampleInspectionPreview | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:69 |
| 64 | _sampleInspectionPreviewCache.Clear | resolved | void System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CSampleInspectionPreview>.Clear() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(request) |
| 56 | if | 조건에 따라 분기합니다: if (_lastRecipe is null &#124;&#124; _lastAllPlan is null) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CSampleInspectionPreview.Empty("INSPECTION 도면을 준비 중입니다.") |
| 58 | return | 호출자에게 값 또는 제어를 반환합니다: return CSampleInspectionPreview.Empty("INSPECTION 도면을 준비 중입니다."); |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateSampleInspectionPreviewCacheKey(request) |
| 61 | local-declaration | 지역 변수를 선언합니다: var key = CreateSampleInspectionPreviewCacheKey(request); |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: key = CreateSampleInspectionPreviewCacheKey(request) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sampleInspectionPreviewCache.TryGetValue(key, out var cached) |
| 62 | if | 조건에 따라 분기합니다: if (_sampleInspectionPreviewCache.TryGetValue(key, out var cached)) |
| 62 | return | 호출자에게 값 또는 제어를 반환합니다: return cached; |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildSampleInspectionPreview(request, _lastAllPlan) |
| 63 | local-declaration | 지역 변수를 선언합니다: var preview = BuildSampleInspectionPreview(request, _lastAllPlan); |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: preview = BuildSampleInspectionPreview(request, _lastAllPlan) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sampleInspectionPreviewCache.Clear() |
| 64 | if | 조건에 따라 분기합니다: if (_sampleInspectionPreviewCache.Count >= 32) |
| 65 | assignment | 값을 대상에 대입합니다: _sampleInspectionPreviewCache[key] = preview |
| 66 | return | 호출자에게 값 또는 제어를 반환합니다: return preview; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildSampleInspectionPreview"]
 N0["L56 if"]
 M -->|포함| N0
 N1["L62 if"]
 M -->|포함| N1
 N2["L64 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleInspectionPreview` · L69–76

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:69–76](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L69-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionPreview |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:125:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CSampleInspectionPreviewRequest | None | False /  |
| plan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:237–237](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L237-L237) | BuildSampleInspectionPreview | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L63-L63) | BuildSampleInspectionPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 72 | BuildSampleRoughInspectionPreview | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleRoughInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:293 |
| 73 | BuildSampleFineInspectionPreview | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleFineInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:326 |
| 74 | BuildSampleSelectionInspectionPreview | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleSelectionInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:144 |
| 75 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?, string?) |
| 75 | nameof | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 70 | switch-expression | 값별 결과식을 선택합니다: request.Mode switch { "ROUGH" => BuildSampleRoughInspectionPreview(request, plan), "FINE" => BuildSampleFineInspectionPreview(request, plan), "ALL SHOT" or "SELECT SHOT" or "SELECT LINE" or "RESULT EDIT" => BuildSampleSelectionIns |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildSampleRoughInspectionPreview(request, plan) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildSampleFineInspectionPreview(request, plan) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildSampleSelectionInspectionPreview(request, plan) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("지원하지 않는 검사 모드입니다.", nameof(request)) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(request) |
| 75 | throw | 예외를 발생/전달합니다: throw new ArgumentException("지원하지 않는 검사 모드입니다.", nameof(request)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildSampleInspectionPreview"]
 N0["L70 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleReviewViewer` · L78–139

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:78–139](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L78-L139)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewViewerSnapshot Drilling.UI.Menu.Menus.CMenuReview.BuildSampleReviewViewer(Drilling.UI.Views.CSampleInspectionPreviewRequest, int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewViewerSnapshot |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:125:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CSampleInspectionPreviewRequest | None | False /  |
| selectedCellNo | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 82 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 84 | CSampleReviewViewerSnapshot.Empty | resolved | Drilling.UI.Views.CSampleReviewViewerSnapshot Drilling.UI.Views.CSampleReviewViewerSnapshot.Empty(string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:110 |
| 89 | BuildSampleInspectionPreview | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:53 |
| 90 | inspectionPreview.Targets .Select(target => target.ShotKey) .ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 90 | inspectionPreview.Targets .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.Select<Drilling.UI.Views.CSampleInspectionTarget, string>(System.Func<Drilling.UI.Views.CSampleInspectionTarget, string>) |
| 93 | inspectionPreview.Targets .Select(target => target.CellNo) .Where(cellNo => cellNo > 0) .ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 93 | inspectionPreview.Targets .Select(target => target.CellNo) .Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 93 | inspectionPreview.Targets .Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.Select<Drilling.UI.Views.CSampleInspectionTarget, int>(System.Func<Drilling.UI.Views.CSampleInspectionTarget, int>) |
| 97 | plan.GetCellPoints | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> Drilling.Common.Review.ST_REVIEW_PLAN.GetCellPoints(int) · Drilling.Common/Review/CReviewManager.cs:4149 |
| 99 | inspectionPreview.Targets.FirstOrDefault | resolved | Drilling.UI.Views.CSampleInspectionTarget? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.FirstOrDefault<Drilling.UI.Views.CSampleInspectionTarget>() |
| 100 | plan.Points.FirstOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT? System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.FirstOrDefault<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 102 | GetOrBuildSampleReviewViewerGlass | resolved | Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_PREVIEW Drilling.UI.Menu.Menus.CMenuReview.GetOrBuildSampleReviewViewerGlass(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.UI.Views.CSampleInspectionPreview) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:198 |
| 103 | SetCameraPreviewGeometry | resolved | void Drilling.UI.Menu.Menus.CMenuReview.SetCameraPreviewGeometry(Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_PREVIEW) · Drilling.UI/Menu/Menus/CMenuReview.cs:5552 |
| 104 | glassPreview.CellLabels.Select(label => new CSampleCellPreviewLabel( label.CellNo, label.CanvasCenterX, label.CanvasCenterY, label.DesignWidth, label.DesignHeight) { IsSelected = label.CellNo == normalizedCellNo, HasSelectedShots = targetCellNos.Contains(label.CellNo) }).ToArray | resolved | Drilling.UI.Views.CSampleCellPreviewLabel[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleCellPreviewLabel>.ToArray<Drilling.UI.Views.CSampleCellPreviewLabel>() |
| 104 | glassPreview.CellLabels.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleCellPreviewLabel> System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_CELL_PREVIEW_LABEL>.Select<Drilling.UI.Menu.Menus.ST_CELL_PREVIEW_LABEL, Drilling.UI.Views.CSampleCellPreviewLabel>(System.Func<Drilling.UI.Menu.Menus.ST_CELL_PREVIEW_LABEL, Drilling.UI.Views.CSampleCellPreviewLabel>) |
| 104 | new CSampleCellPreviewLabel | resolved | Drilling.UI.Views.CSampleCellPreviewLabel.CSampleCellPreviewLabel(int, double, double, double, double) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:6 |
| 112 | targetCellNos.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 114 | BuildSampleReviewViewerShotRows | resolved | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW> Drilling.UI.Menu.Menus.CMenuReview.BuildSampleReviewViewerShotRows(Drilling.Common.Review.ST_REVIEW_PLAN, int, System.Collections.Generic.IReadOnlySet<string>, Drilling.UI.Views.CSampleInspectionShot?) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:259 |
| 115 | plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where(headNo => headNo > 0) .Distinct() .Order() .Select(headNo => $"H{headNo:00}") .ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 115 | plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where(headNo => headNo > 0) .Distinct() .Order() .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<int>.Select<int, string>(System.Func<int, string>) |
| 115 | plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where(headNo => headNo > 0) .Distinct() .Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 115 | plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where(headNo => headNo > 0) .Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 115 | plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 115 | plan.GetCellPoints(normalizedCellNo) .Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>) |
| 115 | plan.GetCellPoints | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> Drilling.Common.Review.ST_REVIEW_PLAN.GetCellPoints(int) · Drilling.Common/Review/CReviewManager.cs:4149 |
| 122 | string.Join | resolved | string string.Join(string?, params string?[]) |
| 127 | plan.FindPoint | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT? Drilling.Common.Review.ST_REVIEW_PLAN.FindPoint(int, int) · Drilling.Common/Review/CReviewManager.cs:4177 |
| 128 | ToMatrixShotName | resolved | string Drilling.UI.Menu.Menus.CMenuReview.ToMatrixShotName(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.cs:2475 |
| 130 | new | resolved | Drilling.UI.Views.CSampleReviewViewerSnapshot.CSampleReviewViewerSnapshot(ImageSource?, ImageSource?, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel>, string, int, string, object, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:98 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(request) |
| 83 | if | 조건에 따라 분기합니다: if (_lastRecipe is null &#124;&#124; _lastAllPlan is null) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CSampleReviewViewerSnapshot.Empty("INSPECTION 도면을 준비 중입니다.") |
| 84 | return | 호출자에게 값 또는 제어를 반환합니다: return CSampleReviewViewerSnapshot.Empty("INSPECTION 도면을 준비 중입니다."); |
| 86 | conditional-expression | 조건에 따라 결과식을 선택합니다: request.Mode == "RESULT EDIT" ? SampleResultMotion : null |
| 86 | local-declaration | 지역 변수를 선언합니다: var motion = request.Mode == "RESULT EDIT" ? SampleResultMotion : null; |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: motion = request.Mode == "RESULT EDIT" ? SampleResultMotion : null |
| 87 | assignment | 값을 대상에 대입합니다: request = request with { SelectedShots = motion.Targets } |
| 87 | assignment | 값을 대상에 대입합니다: SelectedShots = motion.Targets |
| 87 | if | 조건에 따라 분기합니다: if (motion is not null) |
| 88 | local-declaration | 지역 변수를 선언합니다: var plan = _lastAllPlan; |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: plan = _lastAllPlan |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildSampleInspectionPreview(request) |
| 89 | local-declaration | 지역 변수를 선언합니다: var inspectionPreview = BuildSampleInspectionPreview(request); |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: inspectionPreview = BuildSampleInspectionPreview(request) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPreview.Targets .Select(target => target.ShotKey) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPreview.Targets .Select(target => target.ShotKey) .ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 90 | local-declaration | 지역 변수를 선언합니다: var targetKeys = inspectionPreview.Targets .Select(target => target.ShotKey) .ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: targetKeys = inspectionPreview.Targets .Select(target => target.ShotKey) .ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPreview.Targets .Select(target => target.CellNo) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPreview.Targets .Select(target => target.CellNo) .Where(cellNo => cellNo > 0) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPreview.Targets .Select(target => target.CellNo) .Where(cellNo => cellNo > 0) .ToHashSet() |
| 93 | local-declaration | 지역 변수를 선언합니다: var targetCellNos = inspectionPreview.Targets .Select(target => target.CellNo) .Where(cellNo => cellNo > 0) .ToHashSet(); |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: targetCellNos = inspectionPreview.Targets .Select(target => target.CellNo) .Where(cellNo => cellNo > 0) .ToHashSet() |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.GetCellPoints(selectedCellNo) |
| 97 | conditional-expression | 조건에 따라 결과식을 선택합니다: selectedCellNo > 0 && plan.GetCellPoints(selectedCellNo).Count > 0 ? selectedCellNo : inspectionPreview.Targets.FirstOrDefault()?.CellNo ?? plan.Points.FirstOrDefault(point => point.CellNo > 0)?.CellNo ?? 0 |
| 97 | local-declaration | 지역 변수를 선언합니다: var normalizedCellNo = selectedCellNo > 0 && plan.GetCellPoints(selectedCellNo).Count > 0 ? selectedCellNo : inspectionPreview.Targets.FirstOrDefault()?.CellNo ?? plan.Points.FirstOrDefault(point => point.CellNo > 0)?.CellNo ?? 0; |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: normalizedCellNo = selectedCellNo > 0 && plan.GetCellPoints(selectedCellNo).Count > 0 ? selectedCellNo : inspectionPreview.Targets.FirstOrDefault()?.CellNo ?? plan.Points.FirstOrDefault(point => point.CellNo > 0)?.CellNo ?? 0 |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPreview.Targets.FirstOrDefault() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.FirstOrDefault(point => point.CellNo > 0) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetOrBuildSampleReviewViewerGlass(request, inspectionPreview) |
| 102 | local-declaration | 지역 변수를 선언합니다: var glassPreview = GetOrBuildSampleReviewViewerGlass(request, inspectionPreview); |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: glassPreview = GetOrBuildSampleReviewViewerGlass(request, inspectionPreview) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetCameraPreviewGeometry(glassPreview) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: glassPreview.CellLabels.Select(label => new CSampleCellPreviewLabel( label.CellNo, label.CanvasCenterX, label.CanvasCenterY, label.DesignWidth, label.DesignHeight) { IsSelected = label.CellNo == normalizedCellNo, HasSele… |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: glassPreview.CellLabels.Select(label => new CSampleCellPreviewLabel( label.CellNo, label.CanvasCenterX, label.CanvasCenterY, label.DesignWidth, label.DesignHeight) { IsSelected = label.CellNo == normalizedCellNo, HasSele… |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSampleCellPreviewLabel( label.CellNo, label.CanvasCenterX, label.CanvasCenterY, label.DesignWidth, label.DesignHeight) { IsSelected = label.CellNo == normalizedCellNo, HasSelectedShots = targetCellNos.Contains(label… |
| 104 | local-declaration | 지역 변수를 선언합니다: var labels = glassPreview.CellLabels.Select(label => new CSampleCellPreviewLabel( label.CellNo, label.CanvasCenterX, label.CanvasCenterY, label.DesignWidth, label.DesignHeight) { IsSelected = label.CellNo == normalizedCellNo, HasS |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: labels = glassPreview.CellLabels.Select(label => new CSampleCellPreviewLabel( label.CellNo, label.CanvasCenterX, label.CanvasCenterY, label.DesignWidth, label.DesignHeight) { IsSelected = label.CellNo == normalizedCellNo, HasSelec |
| 111 | assignment | 값을 대상에 대입합니다: IsSelected = label.CellNo == normalizedCellNo |
| 112 | assignment | 값을 대상에 대입합니다: HasSelectedShots = targetCellNos.Contains(label.CellNo) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetCellNos.Contains(label.CellNo) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildSampleReviewViewerShotRows(plan, normalizedCellNo, targetKeys, motion?.ActiveShot) |
| 114 | local-declaration | 지역 변수를 선언합니다: var shotRows = BuildSampleReviewViewerShotRows(plan, normalizedCellNo, targetKeys, motion?.ActiveShot); |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: shotRows = BuildSampleReviewViewerShotRows(plan, normalizedCellNo, targetKeys, motion?.ActiveShot) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.GetCellPoints(normalizedCellNo) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where(headNo => headNo > 0) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where(headNo => headNo > 0) .Distinct() |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where(headNo => headNo > 0) .Distinct() .Order() |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where(headNo => headNo > 0) .Distinct() .Order() .Select(headNo => $"H{headNo:00}") |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where(headNo => headNo > 0) .Distinct() .Order() .Select(headNo => $"H{headNo:00}") .ToArray() |
| 115 | local-declaration | 지역 변수를 선언합니다: var heads = plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where(headNo => headNo > 0) .Distinct() .Order() .Select(headNo => $"H{headNo:00}") .ToArray(); |
| 115 | variable-initializer | 변수의 초기값을 지정합니다: heads = plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where(headNo => headNo > 0) .Distinct() .Order() .Select(headNo => $"H{headNo:00}") .ToArray() |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(" / ", heads) |
| 122 | conditional-expression | 조건에 따라 결과식을 선택합니다: heads.Length == 0 ? "HEAD 미배정" : string.Join(" / ", heads) |
| 122 | local-declaration | 지역 변수를 선언합니다: var headText = heads.Length == 0 ? "HEAD 미배정" : string.Join(" / ", heads); |
| 122 | variable-initializer | 변수의 초기값을 지정합니다: headText = heads.Length == 0 ? "HEAD 미배정" : string.Join(" / ", heads) |
| 123 | local-declaration | 지역 변수를 선언합니다: var summary = inspectionPreview.Summary; |
| 123 | variable-initializer | 변수의 초기값을 지정합니다: summary = inspectionPreview.Summary |
| 124 | if | 조건에 따라 분기합니다: if (motion is not null) |
| 126 | assignment | 값을 대상에 대입합니다: summary = $"{motion.Operation} · {motion.Step}" |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.FindPoint(shot.CellNo, shot.ShotNo) |
| 127 | if | 조건에 따라 분기합니다: if (motion.ActiveShot is { } shot && plan.FindPoint(shot.CellNo, shot.ShotNo) is { } point) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMatrixShotName(point) |
| 128 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: summary += $" · CELL {point.CellNo:00} / {ToMatrixShotName(point)} · BEAM {motion.BeamNo}" |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new( glassPreview.Image, glassPreview.InspectionOverlayImage, labels, summary, normalizedCellNo, normalizedCellNo > 0 ? $"SHOT VIEW · CELL {normalizedCellNo:00} · {headText}" : "SHOT VIEW", shotRows, shotRows.Count) |
| 130 | return | 호출자에게 값 또는 제어를 반환합니다: return new( glassPreview.Image, glassPreview.InspectionOverlayImage, labels, summary, normalizedCellNo, normalizedCellNo > 0 ? $"SHOT VIEW · CELL {normalizedCellNo:00} · {headText}" : "SHOT VIEW", shotRows, shotRows.Count); |
| 136 | conditional-expression | 조건에 따라 결과식을 선택합니다: normalizedCellNo > 0 ? $"SHOT VIEW · CELL {normalizedCellNo:00} · {headText}" : "SHOT VIEW" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildSampleReviewViewer"]
 N0["L83 if"]
 M -->|포함| N0
 N1["L87 if"]
 M -->|포함| N1
 N2["L124 if"]
 M -->|포함| N2
 N3["L127 if"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshSampleReviewViewerCamera` · L141–142

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:141–142](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L141-L142)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuReview.RefreshSampleReviewViewerCamera(double, double) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:125:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| viewportWidth | double | None | False /  |
| viewportHeight | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 142 | RefreshCameraFeedback | resolved | void Drilling.UI.Menu.Menus.CMenuReview.RefreshCameraFeedback(double, double) · Drilling.UI/Menu/Menus/CMenuReview.cs:5559 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshCameraFeedback(viewportWidth, viewportHeight) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleSelectionInspectionPreview` · L144–182

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:144–182](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L144-L182)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleSelectionInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionPreview |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:125:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CSampleInspectionPreviewRequest | None | False /  |
| plan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L74-L74) | BuildSampleSelectionInspectionPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 149 | request.SelectedShots .Where(shot => shot.CellNo > 0 && shot.ShotNo > 0) .Select(shot => CReviewManager.ToShotKey(shot.CellNo, shot.ShotNo)) .ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 149 | request.SelectedShots .Where(shot => shot.CellNo > 0 && shot.ShotNo > 0) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.Select<Drilling.UI.Views.CSampleInspectionShot, string>(System.Func<Drilling.UI.Views.CSampleInspectionShot, string>) |
| 149 | request.SelectedShots .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.Where<Drilling.UI.Views.CSampleInspectionShot>(System.Func<Drilling.UI.Views.CSampleInspectionShot, bool>) |
| 151 | CReviewManager.ToShotKey | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 157 | selectedKeys .Select(key => TryParseShotKey(key, out var cellNo, out var shotNo) ? plan.FindPoint(cellNo, shotNo) : null) .OfType<ST_REVIEW_PLAN_POINT>().Where(IsSampleReviewTarget).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ToArray<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 157 | selectedKeys .Select(key => TryParseShotKey(key, out var cellNo, out var shotNo) ? plan.FindPoint(cellNo, shotNo) : null) .OfType<ST_REVIEW_PLAN_POINT>().Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Where<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 157 | selectedKeys .Select(key => TryParseShotKey(key, out var cellNo, out var shotNo) ? plan.FindPoint(cellNo, shotNo) : null) .OfType<ST_REVIEW_PLAN_POINT> | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.IEnumerable.OfType<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 157 | selectedKeys .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT?> System.Collections.Generic.IEnumerable<string>.Select<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT?>(System.Func<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT?>) |
| 158 | TryParseShotKey | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.TryParseShotKey(string, out int, out int) · Drilling.UI/Menu/Menus/CMenuReview.cs:2051 |
| 158 | plan.FindPoint | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT? Drilling.Common.Review.ST_REVIEW_PLAN.FindPoint(int, int) · Drilling.Common/Review/CReviewManager.cs:4177 |
| 162 | inspectionPoints .Select(ToSampleTarget) .DistinctBy(target => target.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray | resolved | Drilling.UI.Views.CSampleInspectionTarget[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.ToArray<Drilling.UI.Views.CSampleInspectionTarget>() |
| 162 | inspectionPoints .Select(ToSampleTarget) .DistinctBy | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.DistinctBy<Drilling.UI.Views.CSampleInspectionTarget, string>(System.Func<Drilling.UI.Views.CSampleInspectionTarget, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 162 | inspectionPoints .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Views.CSampleInspectionTarget>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Views.CSampleInspectionTarget>) |
| 171 | plan.Points.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Count<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 173 | new | resolved | Drilling.UI.Views.CSampleInspectionPreview.CSampleInspectionPreview(ImageSource?, ImageSource?, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel>, string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:85 |
| 176 | plan.Points.Where(IsSampleReviewTarget).Select(ToSampleTarget).ToArray | resolved | Drilling.UI.Views.CSampleInspectionTarget[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.ToArray<Drilling.UI.Views.CSampleInspectionTarget>() |
| 176 | plan.Points.Where(IsSampleReviewTarget).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Views.CSampleInspectionTarget>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Views.CSampleInspectionTarget>) |
| 176 | plan.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Where<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 179 | plan.Points.Select(ToSampleTarget).ToArray | resolved | Drilling.UI.Views.CSampleInspectionTarget[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.ToArray<Drilling.UI.Views.CSampleInspectionTarget>() |
| 179 | plan.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Views.CSampleInspectionTarget>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Views.CSampleInspectionTarget>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 147 | local-declaration | 지역 변수를 선언합니다: var mode = request.Mode; |
| 147 | variable-initializer | 변수의 초기값을 지정합니다: mode = request.Mode |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.SelectedShots .Where(shot => shot.CellNo > 0 && shot.ShotNo > 0) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.SelectedShots .Where(shot => shot.CellNo > 0 && shot.ShotNo > 0) .Select(shot => CReviewManager.ToShotKey(shot.CellNo, shot.ShotNo)) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.SelectedShots .Where(shot => shot.CellNo > 0 && shot.ShotNo > 0) .Select(shot => CReviewManager.ToShotKey(shot.CellNo, shot.ShotNo)) .ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 149 | local-declaration | 지역 변수를 선언합니다: var selectedKeys = request.SelectedShots .Where(shot => shot.CellNo > 0 && shot.ShotNo > 0) .Select(shot => CReviewManager.ToShotKey(shot.CellNo, shot.ShotNo)) .ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 149 | variable-initializer | 변수의 초기값을 지정합니다: selectedKeys = request.SelectedShots .Where(shot => shot.CellNo > 0 && shot.ShotNo > 0) .Select(shot => CReviewManager.ToShotKey(shot.CellNo, shot.ShotNo)) .ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewManager.ToShotKey(shot.CellNo, shot.ShotNo) |
| 154 | local-declaration | 지역 변수를 선언합니다: IReadOnlyList<ST_REVIEW_PLAN_POINT> inspectionPoints = []; |
| 154 | variable-initializer | 변수의 초기값을 지정합니다: inspectionPoints = [] |
| 155 | if | 조건에 따라 분기합니다: if (mode is "SELECT SHOT" or "SELECT LINE" or "RESULT EDIT") |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedKeys .Select(key => TryParseShotKey(key, out var cellNo, out var shotNo) ? plan.FindPoint(cellNo, shotNo) : null) |
| 157 | assignment | 값을 대상에 대입합니다: inspectionPoints = selectedKeys .Select(key => TryParseShotKey(key, out var cellNo, out var shotNo) ? plan.FindPoint(cellNo, shotNo) : null) .OfType<ST_REVIEW_PLAN_POINT>().Where(IsSampleReviewTarget).ToArray() |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedKeys .Select(key => TryParseShotKey(key, out var cellNo, out var shotNo) ? plan.FindPoint(cellNo, shotNo) : null) .OfType<ST_REVIEW_PLAN_POINT>().Where(IsSampleReviewTarget).ToArray() |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedKeys .Select(key => TryParseShotKey(key, out var cellNo, out var shotNo) ? plan.FindPoint(cellNo, shotNo) : null) .OfType<ST_REVIEW_PLAN_POINT>().Where(IsSampleReviewTarget) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedKeys .Select(key => TryParseShotKey(key, out var cellNo, out var shotNo) ? plan.FindPoint(cellNo, shotNo) : null) .OfType<ST_REVIEW_PLAN_POINT>() |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryParseShotKey(key, out var cellNo, out var shotNo) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.FindPoint(cellNo, shotNo) |
| 158 | conditional-expression | 조건에 따라 결과식을 선택합니다: TryParseShotKey(key, out var cellNo, out var shotNo) ? plan.FindPoint(cellNo, shotNo) : null |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPoints .Select(ToSampleTarget) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPoints .Select(ToSampleTarget) .DistinctBy(target => target.ShotKey, StringComparer.OrdinalIgnoreCase) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPoints .Select(ToSampleTarget) .DistinctBy(target => target.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 162 | local-declaration | 지역 변수를 선언합니다: var targets = inspectionPoints .Select(ToSampleTarget) .DistinctBy(target => target.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray(); |
| 162 | variable-initializer | 변수의 초기값을 지정합니다: targets = inspectionPoints .Select(ToSampleTarget) .DistinctBy(target => target.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 166 | local-declaration | 지역 변수를 선언합니다: var summary = mode switch { "SELECT SHOT" => $"SELECT SHOT · 검사 대상 {targets.Length:N0}개", "SELECT LINE" => $"SELECT LINE · 검사 대상 {targets.Length:N0}개", "RESULT EDIT" => $"RESULT EDIT · 대기 · 선택 SHOT {targets.Length:N0}개", _ => $"AL |
| 166 | switch-expression | 값별 결과식을 선택합니다: mode switch { "SELECT SHOT" => $"SELECT SHOT · 검사 대상 {targets.Length:N0}개", "SELECT LINE" => $"SELECT LINE · 검사 대상 {targets.Length:N0}개", "RESULT EDIT" => $"RESULT EDIT · 대기 · 선택 SHOT {targets.Length:N0}개", _ => $"ALL SHOT · 검사 대상 |
| 166 | variable-initializer | 변수의 초기값을 지정합니다: summary = mode switch { "SELECT SHOT" => $"SELECT SHOT · 검사 대상 {targets.Length:N0}개", "SELECT LINE" => $"SELECT LINE · 검사 대상 {targets.Length:N0}개", "RESULT EDIT" => $"RESULT EDIT · 대기 · 선택 SHOT {targets.Length:N0}개", _ => $"ALL SH |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Count(IsSampleReviewTarget) |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(null, null, [], summary) { Targets = mode == "ALL SHOT" ? plan.Points.Where(IsSampleReviewTarget).Select(ToSampleTarget).ToArray() : targets, DisplayShots = mode == "ALL SHOT" ? plan.Points.Select(ToSampleTarget).ToA… |
| 173 | return | 호출자에게 값 또는 제어를 반환합니다: return new(null, null, [], summary) { Targets = mode == "ALL SHOT" ? plan.Points.Where(IsSampleReviewTarget).Select(ToSampleTarget).ToArray() : targets, DisplayShots = mode == "ALL SHOT" ? plan.Points.Select(ToSampleTarget).ToArra |
| 175 | assignment | 값을 대상에 대입합니다: Targets = mode == "ALL SHOT" ? plan.Points.Where(IsSampleReviewTarget).Select(ToSampleTarget).ToArray() : targets |
| 175 | conditional-expression | 조건에 따라 결과식을 선택합니다: mode == "ALL SHOT" ? plan.Points.Where(IsSampleReviewTarget).Select(ToSampleTarget).ToArray() : targets |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(IsSampleReviewTarget).Select(ToSampleTarget).ToArray() |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(IsSampleReviewTarget).Select(ToSampleTarget) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(IsSampleReviewTarget) |
| 178 | assignment | 값을 대상에 대입합니다: DisplayShots = mode == "ALL SHOT" ? plan.Points.Select(ToSampleTarget).ToArray() : targets |
| 178 | conditional-expression | 조건에 따라 결과식을 선택합니다: mode == "ALL SHOT" ? plan.Points.Select(ToSampleTarget).ToArray() : targets |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Select(ToSampleTarget).ToArray() |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Select(ToSampleTarget) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildSampleSelectionInspectionPreview"]
 N0["L155 if"]
 M -->|포함| N0
 N1["L166 switch-expression"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateSampleInspectionPreviewCacheKey` · L184–196

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:184–196](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L184-L196)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CMenuReview.CreateSampleInspectionPreviewCacheKey(Drilling.UI.Views.CSampleInspectionPreviewRequest) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:125:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CSampleInspectionPreviewRequest | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L61-L61) | CreateSampleInspectionPreviewCacheKey | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:202–202](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L202-L202) | CreateSampleInspectionPreviewCacheKey | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 185 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<object?>) |
| 187 | .CreatedAt.ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |
| 189 | string.Join | resolved | string string.Join<int>(string?, System.Collections.Generic.IEnumerable<int>) |
| 189 | request.HeadNos.Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 194 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 194 | request.RoughRepresentativeShotKeys.Order | resolved | System.Linq.IOrderedEnumerable<string> System.Collections.Generic.IEnumerable<string>.Order<string>(System.Collections.Generic.IComparer<string>?) |
| 195 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 195 | request.SelectedShots.OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.Select<Drilling.UI.Views.CSampleInspectionShot, string>(System.Func<Drilling.UI.Views.CSampleInspectionShot, string>) |
| 195 | request.SelectedShots.OrderBy(shot => shot.CellNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CSampleInspectionShot>.ThenBy<Drilling.UI.Views.CSampleInspectionShot, int>(System.Func<Drilling.UI.Views.CSampleInspectionShot, int>) |
| 195 | request.SelectedShots.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.OrderBy<Drilling.UI.Views.CSampleInspectionShot, int>(System.Func<Drilling.UI.Views.CSampleInspectionShot, int>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("&#124;", _lastRecipe?.Id ?? "", _lastAllPlan?.CreatedAt.ToString("O", CultureInfo.InvariantCulture) ?? "", request.Mode, string.Join(",", request.HeadNos.Order()), request.UseHeadCellScope, request.FineLineCount,… |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .CreatedAt.ToString("O", CultureInfo.InvariantCulture) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", request.HeadNos.Order()) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.HeadNos.Order() |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", request.RoughRepresentativeShotKeys.Order(StringComparer.OrdinalIgnoreCase)) |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.RoughRepresentativeShotKeys.Order(StringComparer.OrdinalIgnoreCase) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.SelectedShots.OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.SelectedShots.OrderBy(shot => shot.CellNo) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", request.SelectedShots.OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) .Select(shot => $"{shot.CellNo}:{shot.ShotNo}")) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.SelectedShots.OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) .Select(shot => $"{shot.CellNo}:{shot.ShotNo}") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetOrBuildSampleReviewViewerGlass` · L198–257

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:198–257](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L198-L257)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_PREVIEW Drilling.UI.Menu.Menus.CMenuReview.GetOrBuildSampleReviewViewerGlass(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.UI.Views.CSampleInspectionPreview) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_PREVIEW |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:125:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CSampleInspectionPreviewRequest | None | False /  |
| inspectionPreview | Drilling.UI.Views.CSampleInspectionPreview | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L102-L102) | GetOrBuildSampleReviewViewerGlass | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 202 | CreateSampleInspectionPreviewCacheKey | resolved | string Drilling.UI.Menu.Menus.CMenuReview.CreateSampleInspectionPreviewCacheKey(Drilling.UI.Views.CSampleInspectionPreviewRequest) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:184 |
| 203 | _sampleReviewViewerGlassCache.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_PREVIEW>.TryGetValue(string, out Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_PREVIEW) |
| 206 | request.Mode.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 206 | request.Mode.Trim | resolved | string string.Trim() |
| 210 | displayTargets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy(point => point.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ToArray<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 210 | displayTargets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.DistinctBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 210 | displayTargets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT> | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.IEnumerable.OfType<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 210 | displayTargets .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT?> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.Select<Drilling.UI.Views.CSampleInspectionTarget, Drilling.Common.Review.ST_REVIEW_PLAN_POINT?>(System.Func<Drilling.UI.Views.CSampleInspectionTarget, Drilling.Common.Review.ST_REVIEW_PLAN_POINT?>) |
| 211 | FindPointByShotKey | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT? Drilling.UI.Menu.Menus.CMenuReview.FindPointByShotKey(Drilling.Common.Review.ST_REVIEW_PLAN?, string) · Drilling.UI/Menu/Menus/CMenuReview.cs:1860 |
| 215 | inspectionPreview.Targets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy(point => point.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ToArray<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 215 | inspectionPreview.Targets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.DistinctBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 215 | inspectionPreview.Targets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT> | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.IEnumerable.OfType<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 215 | inspectionPreview.Targets .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT?> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.Select<Drilling.UI.Views.CSampleInspectionTarget, Drilling.Common.Review.ST_REVIEW_PLAN_POINT?>(System.Func<Drilling.UI.Views.CSampleInspectionTarget, Drilling.Common.Review.ST_REVIEW_PLAN_POINT?>) |
| 216 | FindPointByShotKey | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT? Drilling.UI.Menu.Menus.CMenuReview.FindPointByShotKey(Drilling.Common.Review.ST_REVIEW_PLAN?, string) · Drilling.UI/Menu/Menus/CMenuReview.cs:1860 |
| 233 | targetPoints .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .Select(group => new ST_REVIEW_SCOPE_TARGET(group.Key.HeadNo, group.Key.CellNo)) .ToArray | resolved | Drilling.UI.Menu.Menus.ST_REVIEW_SCOPE_TARGET[] System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_REVIEW_SCOPE_TARGET>.ToArray<Drilling.UI.Menu.Menus.ST_REVIEW_SCOPE_TARGET>() |
| 233 | targetPoints .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_REVIEW_SCOPE_TARGET> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.Select<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.UI.Menu.Menus.ST_REVIEW_SCOPE_TARGET>(System.Func<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.UI.Menu.Menus.ST_REVIEW_SCOPE_TARGET>) |
| 233 | targetPoints .GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.GroupBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int HeadNo, int CellNo)>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int HeadNo, int CellNo)>) |
| 235 | new ST_REVIEW_SCOPE_TARGET | resolved | Drilling.UI.Menu.Menus.ST_REVIEW_SCOPE_TARGET.ST_REVIEW_SCOPE_TARGET(int, int) · Drilling.UI/Menu/Menus/CReviewGlassPreviewBuilder.cs:1865 |
| 239 | targetPoints.Select(point => point.CellNo).Where(cellNo => cellNo > 0).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 239 | targetPoints.Select(point => point.CellNo).Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 239 | targetPoints.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>) |
| 241 | CReviewGlassPreviewBuilder.Build | resolved | Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_PREVIEW Drilling.UI.Menu.Menus.CReviewGlassPreviewBuilder.Build(Drilling.Common.Managers.ST_RECIPE_DEFINITION, int, int, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>?, bool, System.Collections.Generic.IReadOnlySet<int>?, Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_AXIS_INDICATOR?, System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_AXIS_INDICATOR>?, Drilling.Common.Review.EN_REVIEW_POINT_STATE, System.Collections.Generic.IReadOnlySet<string>?, bool, bool, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>?, Drilling.Common.Review.EN_REVIEW_CORRECTION_RULE?, System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_SCOPE_TARGET>?, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>?, int, int, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_HEAD_SCOPE>?, Drilling.Common.Review.ST_REVIEW_PLAN_POINT?, bool, bool, System.Collections.Generic.IReadOnlySet<int>?, System.Collections.Generic.IReadOnlySet<int>?, System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>?) · Drilling.UI/Menu/Menus/CReviewGlassPreviewBuilder.cs:31 |
| 249 | _reviewManager.GetHeadScopes | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 250 | targetPoints.FirstOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT? System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.FirstOrDefault<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 253 | LoadCoordinatePreviewSettings | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> Drilling.UI.Menu.Menus.CMenuReview.LoadCoordinatePreviewSettings() · Drilling.UI/Menu/Menus/CMenuReview.cs:602 |
| 254 | _sampleReviewViewerGlassCache.Clear | resolved | void System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_PREVIEW>.Clear() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateSampleInspectionPreviewCacheKey(request) |
| 202 | local-declaration | 지역 변수를 선언합니다: var key = "REVIEW_VIEWER&#124;" + CreateSampleInspectionPreviewCacheKey(request); |
| 202 | variable-initializer | 변수의 초기값을 지정합니다: key = "REVIEW_VIEWER&#124;" + CreateSampleInspectionPreviewCacheKey(request) |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sampleReviewViewerGlassCache.TryGetValue(key, out var cached) |
| 203 | if | 조건에 따라 분기합니다: if (_sampleReviewViewerGlassCache.TryGetValue(key, out var cached)) |
| 203 | return | 호출자에게 값 또는 제어를 반환합니다: return cached; |
| 205 | local-declaration | 지역 변수를 선언합니다: var plan = _lastAllPlan!; |
| 205 | variable-initializer | 변수의 초기값을 지정합니다: plan = _lastAllPlan! |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Mode.Trim().ToUpperInvariant() |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Mode.Trim() |
| 206 | local-declaration | 지역 변수를 선언합니다: var mode = request.Mode.Trim().ToUpperInvariant(); |
| 206 | variable-initializer | 변수의 초기값을 지정합니다: mode = request.Mode.Trim().ToUpperInvariant() |
| 207 | conditional-expression | 조건에 따라 결과식을 선택합니다: inspectionPreview.DisplayShots.Count > 0 ? inspectionPreview.DisplayShots : inspectionPreview.Targets |
| 207 | local-declaration | 지역 변수를 선언합니다: var displayTargets = inspectionPreview.DisplayShots.Count > 0 ? inspectionPreview.DisplayShots : inspectionPreview.Targets; |
| 207 | variable-initializer | 변수의 초기값을 지정합니다: displayTargets = inspectionPreview.DisplayShots.Count > 0 ? inspectionPreview.DisplayShots : inspectionPreview.Targets |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayTargets .Select(target => FindPointByShotKey(plan, target.ShotKey)) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayTargets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayTargets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy(point => point.ShotKey, StringComparer.OrdinalIgnoreCase) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayTargets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy(point => point.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 210 | local-declaration | 지역 변수를 선언합니다: var displayPoints = displayTargets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy(point => point.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray(); |
| 210 | variable-initializer | 변수의 초기값을 지정합니다: displayPoints = displayTargets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy(point => point.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindPointByShotKey(plan, target.ShotKey) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPreview.Targets .Select(target => FindPointByShotKey(plan, target.ShotKey)) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPreview.Targets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPreview.Targets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy(point => point.ShotKey, StringComparer.OrdinalIgnoreCase) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPreview.Targets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy(point => point.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 215 | local-declaration | 지역 변수를 선언합니다: var targetPoints = inspectionPreview.Targets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy(point => point.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray(); |
| 215 | variable-initializer | 변수의 초기값을 지정합니다: targetPoints = inspectionPreview.Targets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy(point => point.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindPointByShotKey(plan, target.ShotKey) |
| 220 | local-declaration | 지역 변수를 선언합니다: var inspectionPoints = mode switch { "ALL SHOT" => [], "FINE" => displayPoints, _ => targetPoints }; |
| 220 | switch-expression | 값별 결과식을 선택합니다: mode switch { "ALL SHOT" => [], "FINE" => displayPoints, _ => targetPoints } |
| 220 | variable-initializer | 변수의 초기값을 지정합니다: inspectionPoints = mode switch { "ALL SHOT" => [], "FINE" => displayPoints, _ => targetPoints } |
| 226 | local-declaration | 지역 변수를 선언합니다: var inspectionRule = mode switch { "ROUGH" => EN_REVIEW_CORRECTION_RULE.Rough, "FINE" => EN_REVIEW_CORRECTION_RULE.Fine, _ => (EN_REVIEW_CORRECTION_RULE?)null }; |
| 226 | switch-expression | 값별 결과식을 선택합니다: mode switch { "ROUGH" => EN_REVIEW_CORRECTION_RULE.Rough, "FINE" => EN_REVIEW_CORRECTION_RULE.Fine, _ => (EN_REVIEW_CORRECTION_RULE?)null } |
| 226 | variable-initializer | 변수의 초기값을 지정합니다: inspectionRule = mode switch { "ROUGH" => EN_REVIEW_CORRECTION_RULE.Rough, "FINE" => EN_REVIEW_CORRECTION_RULE.Fine, _ => (EN_REVIEW_CORRECTION_RULE?)null } |
| 232 | conditional-expression | 조건에 따라 결과식을 선택합니다: mode == "ROUGH" ? targetPoints .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .Select(group => new ST_REVIEW_SCOPE_TARGET(group.Key.HeadNo, group.Key.CellNo)) .ToArray() : null |
| 232 | local-declaration | 지역 변수를 선언합니다: IReadOnlyList<ST_REVIEW_SCOPE_TARGET>? scopeTargets = mode == "ROUGH" ? targetPoints .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .Select(group => new ST_REVIEW_SCOPE_TARGET(group.Key.Head |
| 232 | variable-initializer | 변수의 초기값을 지정합니다: scopeTargets = mode == "ROUGH" ? targetPoints .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .Select(group => new ST_REVIEW_SCOPE_TARGET(group.Key.HeadNo, group.Key.CellNo)) .ToArray() : nul |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetPoints .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetPoints .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .Select(group => new ST_REVIEW_SCOPE_TARGET(group.Key.HeadNo, group.Key.CellNo)) |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetPoints .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .Select(group => new ST_REVIEW_SCOPE_TARGET(group.Key.HeadNo, group.Key.CellNo)) .ToArray() |
| 234 | conditional-expression | 조건에 따라 결과식을 선택합니다: request.UseHeadCellScope ? point.CellNo : 0 |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_SCOPE_TARGET(group.Key.HeadNo, group.Key.CellNo) |
| 238 | conditional-expression | 조건에 따라 결과식을 선택합니다: mode is "ALL SHOT" or "SELECT SHOT" or "SELECT LINE" or "RESULT EDIT" ? targetPoints.Select(point => point.CellNo).Where(cellNo => cellNo > 0).ToHashSet() : null |
| 238 | local-declaration | 지역 변수를 선언합니다: IReadOnlySet<int>? filledCellNos = mode is "ALL SHOT" or "SELECT SHOT" or "SELECT LINE" or "RESULT EDIT" ? targetPoints.Select(point => point.CellNo).Where(cellNo => cellNo > 0).ToHashSet() : null; |
| 238 | variable-initializer | 변수의 초기값을 지정합니다: filledCellNos = mode is "ALL SHOT" or "SELECT SHOT" or "SELECT LINE" or "RESULT EDIT" ? targetPoints.Select(point => point.CellNo).Where(cellNo => cellNo > 0).ToHashSet() : null |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetPoints.Select(point => point.CellNo).Where(cellNo => cellNo > 0).ToHashSet() |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetPoints.Select(point => point.CellNo).Where(cellNo => cellNo > 0) |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetPoints.Select(point => point.CellNo) |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewGlassPreviewBuilder.Build( _lastRecipe!, plan.CellCount, showShotPoints: false, inspectionPoints: inspectionPoints, inspectionRule: inspectionRule, scopeTargets: scopeTargets, scopePoints: mode == "ROUGH" ? plan.P… |
| 241 | local-declaration | 지역 변수를 선언합니다: var glassPreview = CReviewGlassPreviewBuilder.Build( _lastRecipe!, plan.CellCount, showShotPoints: false, inspectionPoints: inspectionPoints, inspectionRule: inspectionRule, scopeTargets: scopeTargets, scopePoints: mode == "ROUGH" |
| 241 | variable-initializer | 변수의 초기값을 지정합니다: glassPreview = CReviewGlassPreviewBuilder.Build( _lastRecipe!, plan.CellCount, showShotPoints: false, inspectionPoints: inspectionPoints, inspectionRule: inspectionRule, scopeTargets: scopeTargets, scopePoints: mode == "ROUGH" ? p |
| 248 | conditional-expression | 조건에 따라 결과식을 선택합니다: mode == "ROUGH" ? plan.Points : null |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewManager.GetHeadScopes(_lastRecipe!) |
| 249 | conditional-expression | 조건에 따라 결과식을 선택합니다: mode == "ROUGH" ? _reviewManager.GetHeadScopes(_lastRecipe!) : null |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetPoints.FirstOrDefault() |
| 250 | conditional-expression | 조건에 따라 결과식을 선택합니다: mode == "ROUGH" ? targetPoints.FirstOrDefault() : null |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadCoordinatePreviewSettings() |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sampleReviewViewerGlassCache.Clear() |
| 254 | if | 조건에 따라 분기합니다: if (_sampleReviewViewerGlassCache.Count >= 16) |
| 255 | assignment | 값을 대상에 대입합니다: _sampleReviewViewerGlassCache[key] = glassPreview |
| 256 | return | 호출자에게 값 또는 제어를 반환합니다: return glassPreview; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetOrBuildSampleReviewViewerGlass"]
 N0["L203 if"]
 M -->|포함| N0
 N1["L220 switch-expression"]
 M -->|포함| N1
 N2["L226 switch-expression"]
 M -->|포함| N2
 N3["L254 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleReviewViewerShotRows` · L259–291

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:259–291](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L259-L291)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW> Drilling.UI.Menu.Menus.CMenuReview.BuildSampleReviewViewerShotRows(Drilling.Common.Review.ST_REVIEW_PLAN, int, System.Collections.Generic.IReadOnlySet<string>, Drilling.UI.Views.CSampleInspectionShot?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:125:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| plan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |
| cellNo | int | None | False /  |
| targetKeys | System.Collections.Generic.IReadOnlySet<string> | None | False /  |
| activeShot | Drilling.UI.Views.CSampleInspectionShot? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L114-L114) | BuildSampleReviewViewerShotRows | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 265 | plan.GetCellPoints | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> Drilling.Common.Review.ST_REVIEW_PLAN.GetCellPoints(int) · Drilling.Common/Review/CReviewManager.cs:4149 |
| 267 | Math.Max | resolved | int System.Math.Max(int, int) |
| 269 | Enumerable.Range(0, rowCount).Select(rowIndex => { var start = rowIndex * columnCount; var count = Math.Min(columnCount, points.Count - start); var shots = points.Skip(start).Take(count).Select(point => { var active = activeShot is { } shot && shot.CellNo == point.CellNo && shot.ShotNo == point.ShotNo; return new ST_REVIEW_RUN_SHOT_ROW( point.ShotK… | resolved | Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW[] System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW>.ToArray<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW>() |
| 269 | Enumerable.Range(0, rowCount).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW>(System.Func<int, Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW>) |
| 269 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 272 | Math.Min | resolved | int System.Math.Min(int, int) |
| 273 | points.Skip(start).Take(count).Select(point => { var active = activeShot is { } shot && shot.CellNo == point.CellNo && shot.ShotNo == point.ShotNo; return new ST_REVIEW_RUN_SHOT_ROW( point.ShotKey, ToMatrixShotName(point), active ? "CURRENT" : ToRunShotDetail(point), active ? ToStateText(EN_REVIEW_POINT_STATE.Current) : ToRunShotState(point), activ… | resolved | Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_ROW[] System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_ROW>.ToArray<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_ROW>() |
| 273 | points.Skip(start).Take(count).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_ROW>) |
| 273 | points.Skip(start).Take | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Take<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(int) |
| 273 | points.Skip | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Skip<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(int) |
| 276 | new ST_REVIEW_RUN_SHOT_ROW | resolved | Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_ROW.ST_REVIEW_RUN_SHOT_ROW(string, string, string, string, bool, bool, bool, bool, Brush, string, Drilling.UI.Menu.CButtonCommand) · Drilling.UI/Menu/Menus/CMenuReview.cs:5712 |
| 278 | ToMatrixShotName | resolved | string Drilling.UI.Menu.Menus.CMenuReview.ToMatrixShotName(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.cs:2475 |
| 279 | ToRunShotDetail | resolved | string Drilling.UI.Menu.Menus.CMenuReview.ToRunShotDetail(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.cs:5476 |
| 280 | ToStateText | resolved | string Drilling.UI.Menu.Menus.CMenuReview.ToStateText(Drilling.Common.Review.EN_REVIEW_POINT_STATE) · Drilling.UI/Menu/Menus/CMenuReview.cs:2463 |
| 280 | ToRunShotState | resolved | string Drilling.UI.Menu.Menus.CMenuReview.ToRunShotState(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.cs:5492 |
| 282 | targetKeys.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<string>.Contains(string) |
| 284 | HasReviewLevelResult | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.HasReviewLevelResult(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.cs:5024 |
| 285 | GetReviewLevelBrush | resolved | Brush Drilling.UI.Menu.Menus.CMenuReview.GetReviewLevelBrush(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.cs:5032 |
| 289 | new ST_REVIEW_RUN_SHOT_MATRIX_ROW | resolved | Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW.ST_REVIEW_RUN_SHOT_MATRIX_ROW(int, System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_ROW>) · Drilling.UI/Menu/Menus/CMenuReview.cs:5821 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.GetCellPoints(cellNo) |
| 265 | local-declaration | 지역 변수를 선언합니다: var points = plan.GetCellPoints(cellNo); |
| 265 | variable-initializer | 변수의 초기값을 지정합니다: points = plan.GetCellPoints(cellNo) |
| 266 | if | 조건에 따라 분기합니다: if (points.Count == 0) |
| 266 | return | 호출자에게 값 또는 제어를 반환합니다: return []; |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, points[0].PixelCountX) |
| 267 | local-declaration | 지역 변수를 선언합니다: var columnCount = Math.Max(1, points[0].PixelCountX); |
| 267 | variable-initializer | 변수의 초기값을 지정합니다: columnCount = Math.Max(1, points[0].PixelCountX) |
| 268 | local-declaration | 지역 변수를 선언합니다: var rowCount = (points.Count + columnCount - 1) / columnCount; |
| 268 | variable-initializer | 변수의 초기값을 지정합니다: rowCount = (points.Count + columnCount - 1) / columnCount |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, rowCount) |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, rowCount).Select(rowIndex => { var start = rowIndex * columnCount; var count = Math.Min(columnCount, points.Count - start); var shots = points.Skip(start).Take(count).Select(point => { var active = ac… |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, rowCount).Select(rowIndex => { var start = rowIndex * columnCount; var count = Math.Min(columnCount, points.Count - start); var shots = points.Skip(start).Take(count).Select(point => { var active = ac… |
| 269 | return | 호출자에게 값 또는 제어를 반환합니다: return Enumerable.Range(0, rowCount).Select(rowIndex => { var start = rowIndex * columnCount; var count = Math.Min(columnCount, points.Count - start); var shots = points.Skip(start).Take(count).Select(point => { var active = activ |
| 271 | local-declaration | 지역 변수를 선언합니다: var start = rowIndex * columnCount; |
| 271 | variable-initializer | 변수의 초기값을 지정합니다: start = rowIndex * columnCount |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(columnCount, points.Count - start) |
| 272 | local-declaration | 지역 변수를 선언합니다: var count = Math.Min(columnCount, points.Count - start); |
| 272 | variable-initializer | 변수의 초기값을 지정합니다: count = Math.Min(columnCount, points.Count - start) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Skip(start).Take(count) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Skip(start) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Skip(start).Take(count).Select(point => { var active = activeShot is { } shot && shot.CellNo == point.CellNo && shot.ShotNo == point.ShotNo; return new ST_REVIEW_RUN_SHOT_ROW( point.ShotKey, ToMatrixShotName(point… |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Skip(start).Take(count).Select(point => { var active = activeShot is { } shot && shot.CellNo == point.CellNo && shot.ShotNo == point.ShotNo; return new ST_REVIEW_RUN_SHOT_ROW( point.ShotKey, ToMatrixShotName(point… |
| 273 | local-declaration | 지역 변수를 선언합니다: var shots = points.Skip(start).Take(count).Select(point => { var active = activeShot is { } shot && shot.CellNo == point.CellNo && shot.ShotNo == point.ShotNo; return new ST_REVIEW_RUN_SHOT_ROW( point.ShotKey, ToMatrixShotName(poi |
| 273 | variable-initializer | 변수의 초기값을 지정합니다: shots = points.Skip(start).Take(count).Select(point => { var active = activeShot is { } shot && shot.CellNo == point.CellNo && shot.ShotNo == point.ShotNo; return new ST_REVIEW_RUN_SHOT_ROW( point.ShotKey, ToMatrixShotName(point), |
| 275 | local-declaration | 지역 변수를 선언합니다: var active = activeShot is { } shot && shot.CellNo == point.CellNo && shot.ShotNo == point.ShotNo; |
| 275 | variable-initializer | 변수의 초기값을 지정합니다: active = activeShot is { } shot && shot.CellNo == point.CellNo && shot.ShotNo == point.ShotNo |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_RUN_SHOT_ROW( point.ShotKey, ToMatrixShotName(point), active ? "CURRENT" : ToRunShotDetail(point), active ? ToStateText(EN_REVIEW_POINT_STATE.Current) : ToRunShotState(point), active &#124;&#124; point.State == EN_RE… |
| 276 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_REVIEW_RUN_SHOT_ROW( point.ShotKey, ToMatrixShotName(point), active ? "CURRENT" : ToRunShotDetail(point), active ? ToStateText(EN_REVIEW_POINT_STATE.Current) : ToRunShotState(point), active &#124;&#124; point.State == EN_REVIE |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMatrixShotName(point) |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToRunShotDetail(point) |
| 279 | conditional-expression | 조건에 따라 결과식을 선택합니다: active ? "CURRENT" : ToRunShotDetail(point) |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToStateText(EN_REVIEW_POINT_STATE.Current) |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToRunShotState(point) |
| 280 | conditional-expression | 조건에 따라 결과식을 선택합니다: active ? ToStateText(EN_REVIEW_POINT_STATE.Current) : ToRunShotState(point) |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetKeys.Contains(point.ShotKey) |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasReviewLevelResult(point) |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetReviewLevelBrush(point) |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_RUN_SHOT_MATRIX_ROW(rowIndex + 1, shots) |
| 289 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_REVIEW_RUN_SHOT_MATRIX_ROW(rowIndex + 1, shots); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildSampleReviewViewerShotRows"]
 N0["L266 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleRoughInspectionPreview` · L293–324

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:293–324](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L293-L324)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleRoughInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionPreview |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:125:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CSampleInspectionPreviewRequest | None | False /  |
| plan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L72-L72) | BuildSampleRoughInspectionPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 296 | request.HeadNos.Where(head => head is >= 1 and <= 8).Distinct().Order().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 296 | request.HeadNos.Where(head => head is >= 1 and <= 8).Distinct().Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 296 | request.HeadNos.Where(head => head is >= 1 and <= 8).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 296 | request.HeadNos.Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 297 | selectedHeads.ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 298 | plan.Points .Where(point => IsSampleReviewTarget(point) && headSet.Contains(point.HeadNo)) .OrderBy(point => point.PointNo) .ThenBy(point => point.CellNo) .ThenBy(point => point.ShotNo) .ToArray | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ToArray<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 298 | plan.Points .Where(point => IsSampleReviewTarget(point) && headSet.Contains(point.HeadNo)) .OrderBy(point => point.PointNo) .ThenBy(point => point.CellNo) .ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ThenBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>) |
| 298 | plan.Points .Where(point => IsSampleReviewTarget(point) && headSet.Contains(point.HeadNo)) .OrderBy(point => point.PointNo) .ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ThenBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>) |
| 298 | plan.Points .Where(point => IsSampleReviewTarget(point) && headSet.Contains(point.HeadNo)) .OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.OrderBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>) |
| 298 | plan.Points .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Where<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 299 | IsSampleReviewTarget | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.IsSampleReviewTarget(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:353 |
| 299 | headSet.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 304 | request.RoughRepresentativeShotKeys .Select(key => candidates.FirstOrDefault(point => point.ShotKey.Equals(key, StringComparison.OrdinalIgnoreCase))) .OfType<ST_REVIEW_PLAN_POINT>() .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .ToDictionary | resolved | System.Collections.Generic.Dictionary<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.ToDictionary<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, (int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, (int HeadNo, int CellNo)>, System.Func<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>) |
| 304 | request.RoughRepresentativeShotKeys .Select(key => candidates.FirstOrDefault(point => point.ShotKey.Equals(key, StringComparison.OrdinalIgnoreCase))) .OfType<ST_REVIEW_PLAN_POINT>() .GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.GroupBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int HeadNo, int CellNo)>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int HeadNo, int CellNo)>) |
| 304 | request.RoughRepresentativeShotKeys .Select(key => candidates.FirstOrDefault(point => point.ShotKey.Equals(key, StringComparison.OrdinalIgnoreCase))) .OfType<ST_REVIEW_PLAN_POINT> | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.IEnumerable.OfType<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 304 | request.RoughRepresentativeShotKeys .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT?> System.Collections.Generic.IEnumerable<string>.Select<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT?>(System.Func<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT?>) |
| 305 | candidates.FirstOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT? System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.FirstOrDefault<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 305 | point.ShotKey.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 308 | group.Last | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Last<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 309 | candidates .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .OrderBy(group => group.Key.HeadNo) .ThenBy(group => group.Key.CellNo) .Select(group => overrides.GetValueOrDefault(group.Key) ?? group.First()) .ToArray | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ToArray<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 309 | candidates .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .OrderBy(group => group.Key.HeadNo) .ThenBy(group => group.Key.CellNo) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.Select<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>) |
| 309 | candidates .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .OrderBy(group => group.Key.HeadNo) .ThenBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.ThenBy<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, int>(System.Func<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, int>) |
| 309 | candidates .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.OrderBy<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, int>(System.Func<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, int>) |
| 309 | candidates .GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.GroupBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int HeadNo, int CellNo)>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int HeadNo, int CellNo)>) |
| 313 | overrides.GetValueOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT? System.Collections.Generic.IReadOnlyDictionary<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.GetValueOrDefault<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>((int HeadNo, int CellNo)) |
| 313 | group.First | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.First<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 315 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 315 | selectedHeads.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<int>.Select<int, string>(System.Func<int, string>) |
| 316 | references.Select(ToSampleTarget).ToArray | resolved | Drilling.UI.Views.CSampleInspectionTarget[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.ToArray<Drilling.UI.Views.CSampleInspectionTarget>() |
| 316 | references.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Views.CSampleInspectionTarget>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Views.CSampleInspectionTarget>) |
| 317 | new | resolved | Drilling.UI.Views.CSampleInspectionPreview.CSampleInspectionPreview(ImageSource?, ImageSource?, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel>, string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:85 |
| 322 | candidates.Select(ToSampleTarget).ToArray | resolved | Drilling.UI.Views.CSampleInspectionTarget[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.ToArray<Drilling.UI.Views.CSampleInspectionTarget>() |
| 322 | candidates.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Views.CSampleInspectionTarget>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Views.CSampleInspectionTarget>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.HeadNos.Where(head => head is >= 1 and <= 8).Distinct().Order().ToArray() |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.HeadNos.Where(head => head is >= 1 and <= 8).Distinct().Order() |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.HeadNos.Where(head => head is >= 1 and <= 8).Distinct() |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.HeadNos.Where(head => head is >= 1 and <= 8) |
| 296 | local-declaration | 지역 변수를 선언합니다: var selectedHeads = request.HeadNos.Where(head => head is >= 1 and <= 8).Distinct().Order().ToArray(); |
| 296 | variable-initializer | 변수의 초기값을 지정합니다: selectedHeads = request.HeadNos.Where(head => head is >= 1 and <= 8).Distinct().Order().ToArray() |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedHeads.ToHashSet() |
| 297 | local-declaration | 지역 변수를 선언합니다: var headSet = selectedHeads.ToHashSet(); |
| 297 | variable-initializer | 변수의 초기값을 지정합니다: headSet = selectedHeads.ToHashSet() |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points .Where(point => IsSampleReviewTarget(point) && headSet.Contains(point.HeadNo)) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points .Where(point => IsSampleReviewTarget(point) && headSet.Contains(point.HeadNo)) .OrderBy(point => point.PointNo) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points .Where(point => IsSampleReviewTarget(point) && headSet.Contains(point.HeadNo)) .OrderBy(point => point.PointNo) .ThenBy(point => point.CellNo) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points .Where(point => IsSampleReviewTarget(point) && headSet.Contains(point.HeadNo)) .OrderBy(point => point.PointNo) .ThenBy(point => point.CellNo) .ThenBy(point => point.ShotNo) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points .Where(point => IsSampleReviewTarget(point) && headSet.Contains(point.HeadNo)) .OrderBy(point => point.PointNo) .ThenBy(point => point.CellNo) .ThenBy(point => point.ShotNo) .ToArray() |
| 298 | local-declaration | 지역 변수를 선언합니다: var candidates = plan.Points .Where(point => IsSampleReviewTarget(point) && headSet.Contains(point.HeadNo)) .OrderBy(point => point.PointNo) .ThenBy(point => point.CellNo) .ThenBy(point => point.ShotNo) .ToArray(); |
| 298 | variable-initializer | 변수의 초기값을 지정합니다: candidates = plan.Points .Where(point => IsSampleReviewTarget(point) && headSet.Contains(point.HeadNo)) .OrderBy(point => point.PointNo) .ThenBy(point => point.CellNo) .ThenBy(point => point.ShotNo) .ToArray() |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsSampleReviewTarget(point) |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headSet.Contains(point.HeadNo) |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.RoughRepresentativeShotKeys .Select(key => candidates.FirstOrDefault(point => point.ShotKey.Equals(key, StringComparison.OrdinalIgnoreCase))) |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.RoughRepresentativeShotKeys .Select(key => candidates.FirstOrDefault(point => point.ShotKey.Equals(key, StringComparison.OrdinalIgnoreCase))) .OfType<ST_REVIEW_PLAN_POINT>() |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.RoughRepresentativeShotKeys .Select(key => candidates.FirstOrDefault(point => point.ShotKey.Equals(key, StringComparison.OrdinalIgnoreCase))) .OfType<ST_REVIEW_PLAN_POINT>() .GroupBy(point => (point.HeadNo, CellN… |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.RoughRepresentativeShotKeys .Select(key => candidates.FirstOrDefault(point => point.ShotKey.Equals(key, StringComparison.OrdinalIgnoreCase))) .OfType<ST_REVIEW_PLAN_POINT>() .GroupBy(point => (point.HeadNo, CellN… |
| 304 | local-declaration | 지역 변수를 선언합니다: var overrides = request.RoughRepresentativeShotKeys .Select(key => candidates.FirstOrDefault(point => point.ShotKey.Equals(key, StringComparison.OrdinalIgnoreCase))) .OfType<ST_REVIEW_PLAN_POINT>() .GroupBy(point => (point.HeadNo, |
| 304 | variable-initializer | 변수의 초기값을 지정합니다: overrides = request.RoughRepresentativeShotKeys .Select(key => candidates.FirstOrDefault(point => point.ShotKey.Equals(key, StringComparison.OrdinalIgnoreCase))) .OfType<ST_REVIEW_PLAN_POINT>() .GroupBy(point => (point.HeadNo, Cel |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.FirstOrDefault(point => point.ShotKey.Equals(key, StringComparison.OrdinalIgnoreCase)) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: point.ShotKey.Equals(key, StringComparison.OrdinalIgnoreCase) |
| 307 | conditional-expression | 조건에 따라 결과식을 선택합니다: request.UseHeadCellScope ? point.CellNo : 0 |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Last() |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .OrderBy(group => group.Key.HeadNo) |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .OrderBy(group => group.Key.HeadNo) .ThenBy(group => group.Key.CellNo) |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .OrderBy(group => group.Key.HeadNo) .ThenBy(group => group.Key.CellNo) .Select(group => overrides.GetValueOrDefault(group.… |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .OrderBy(group => group.Key.HeadNo) .ThenBy(group => group.Key.CellNo) .Select(group => overrides.GetValueOrDefault(group.… |
| 309 | local-declaration | 지역 변수를 선언합니다: var references = candidates .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .OrderBy(group => group.Key.HeadNo) .ThenBy(group => group.Key.CellNo) .Select(group => overrides.GetValueOrDefault |
| 309 | variable-initializer | 변수의 초기값을 지정합니다: references = candidates .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .OrderBy(group => group.Key.HeadNo) .ThenBy(group => group.Key.CellNo) .Select(group => overrides.GetValueOrDefault(gro |
| 310 | conditional-expression | 조건에 따라 결과식을 선택합니다: request.UseHeadCellScope ? point.CellNo : 0 |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: overrides.GetValueOrDefault(group.Key) |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.First() |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", selectedHeads.Select(head => $"H{head:00}")) |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedHeads.Select(head => $"H{head:00}") |
| 315 | local-declaration | 지역 변수를 선언합니다: var heads = string.Join(", ", selectedHeads.Select(head => $"H{head:00}")); |
| 315 | variable-initializer | 변수의 초기값을 지정합니다: heads = string.Join(", ", selectedHeads.Select(head => $"H{head:00}")) |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: references.Select(ToSampleTarget).ToArray() |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: references.Select(ToSampleTarget) |
| 316 | local-declaration | 지역 변수를 선언합니다: var targets = references.Select(ToSampleTarget).ToArray(); |
| 316 | variable-initializer | 변수의 초기값을 지정합니다: targets = references.Select(ToSampleTarget).ToArray() |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(null, null, [], $"ROUGH · {(heads.Length == 0 ? "HEAD 선택 없음" : heads)} · {(request.UseHeadCellScope ? "HEAD + CELL" : "HEAD")} · 검사 대상 {targets.Length:N0}개") { Targets = targets, DisplayShots = targets, SelectableSho… |
| 317 | return | 호출자에게 값 또는 제어를 반환합니다: return new(null, null, [], $"ROUGH · {(heads.Length == 0 ? "HEAD 선택 없음" : heads)} · {(request.UseHeadCellScope ? "HEAD + CELL" : "HEAD")} · 검사 대상 {targets.Length:N0}개") { Targets = targets, DisplayShots = targets, SelectableShots  |
| 318 | conditional-expression | 조건에 따라 결과식을 선택합니다: heads.Length == 0 ? "HEAD 선택 없음" : heads |
| 318 | conditional-expression | 조건에 따라 결과식을 선택합니다: request.UseHeadCellScope ? "HEAD + CELL" : "HEAD" |
| 320 | assignment | 값을 대상에 대입합니다: Targets = targets |
| 321 | assignment | 값을 대상에 대입합니다: DisplayShots = targets |
| 322 | assignment | 값을 대상에 대입합니다: SelectableShots = candidates.Select(ToSampleTarget).ToArray() |
| 322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Select(ToSampleTarget).ToArray() |
| 322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Select(ToSampleTarget) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleFineInspectionPreview` · L326–351

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:326–351](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L326-L351)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleFineInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionPreview |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:125:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CSampleInspectionPreviewRequest | None | False /  |
| plan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L73-L73) | BuildSampleFineInspectionPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 330 | CReviewRulePlanBuilder.Build | resolved | Drilling.Common.Review.ST_REVIEW_RULE_PLAN Drilling.Common.Review.CReviewRulePlanBuilder.Build(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.ST_REVIEW_RULE_CONFIGURATION) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:5 |
| 330 | new | resolved | Drilling.Common.Review.ST_REVIEW_RULE_CONFIGURATION.ST_REVIEW_RULE_CONFIGURATION(Drilling.Common.Review.EN_REVIEW_CORRECTION_RULE, Drilling.Common.Review.EN_REVIEW_CORRECTION_SCOPE, int, string, Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE, int) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:546 |
| 338 | CSampleInspectionPreview.Empty | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:95 |
| 339 | selection.ShotKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 340 | plan.Points.Where(point => selectedKeys.Contains(point.ShotKey)).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ToArray<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 340 | plan.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Where<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 340 | selectedKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 341 | displayPoints.Where(IsSampleReviewTarget).Select(ToSampleTarget).ToArray | resolved | Drilling.UI.Views.CSampleInspectionTarget[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.ToArray<Drilling.UI.Views.CSampleInspectionTarget>() |
| 341 | displayPoints.Where(IsSampleReviewTarget).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Views.CSampleInspectionTarget>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Views.CSampleInspectionTarget>) |
| 341 | displayPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Where<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 342 | displayPoints.Select(ToSampleTarget).ToArray | resolved | Drilling.UI.Views.CSampleInspectionTarget[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.ToArray<Drilling.UI.Views.CSampleInspectionTarget>() |
| 342 | displayPoints.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Views.CSampleInspectionTarget>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Views.CSampleInspectionTarget>) |
| 343 | request.InspectionMethod.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 344 | displayPoints.Select(point => (point.CellNo, Y: Math.Round(point.DesignY, 6))).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<(int CellNo, double Y)>.Count<(int CellNo, double Y)>() |
| 344 | displayPoints.Select(point => (point.CellNo, Y: Math.Round(point.DesignY, 6))).Distinct | resolved | System.Collections.Generic.IEnumerable<(int CellNo, double Y)> System.Collections.Generic.IEnumerable<(int CellNo, double Y)>.Distinct<(int CellNo, double Y)>() |
| 344 | displayPoints.Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, double Y)> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int CellNo, double Y)>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int CellNo, double Y)>) |
| 344 | Math.Round | resolved | double System.Math.Round(double, int) |
| 345 | new | resolved | Drilling.UI.Views.CSampleInspectionPreview.CSampleInspectionPreview(ImageSource?, ImageSource?, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel>, string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:85 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 329 | conditional-expression | 조건에 따라 결과식을 선택합니다: request.FineLineCount is 1 or 3 or 5 or 7 ? request.FineLineCount : 1 |
| 329 | local-declaration | 지역 변수를 선언합니다: var lineCount = request.FineLineCount is 1 or 3 or 5 or 7 ? request.FineLineCount : 1; |
| 329 | variable-initializer | 변수의 초기값을 지정합니다: lineCount = request.FineLineCount is 1 or 3 or 5 or 7 ? request.FineLineCount : 1 |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewRulePlanBuilder.Build(plan, new( EN_REVIEW_CORRECTION_RULE.Fine, EN_REVIEW_CORRECTION_SCOPE.HeadCell, request.BeamNo, "", EN_REVIEW_REFERENCE_LINE.First, lineCount)) |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new( EN_REVIEW_CORRECTION_RULE.Fine, EN_REVIEW_CORRECTION_SCOPE.HeadCell, request.BeamNo, "", EN_REVIEW_REFERENCE_LINE.First, lineCount) |
| 330 | local-declaration | 지역 변수를 선언합니다: var selection = CReviewRulePlanBuilder.Build(plan, new( EN_REVIEW_CORRECTION_RULE.Fine, EN_REVIEW_CORRECTION_SCOPE.HeadCell, request.BeamNo, "", EN_REVIEW_REFERENCE_LINE.First, lineCount)); |
| 330 | variable-initializer | 변수의 초기값을 지정합니다: selection = CReviewRulePlanBuilder.Build(plan, new( EN_REVIEW_CORRECTION_RULE.Fine, EN_REVIEW_CORRECTION_SCOPE.HeadCell, request.BeamNo, "", EN_REVIEW_REFERENCE_LINE.First, lineCount)) |
| 337 | if | 조건에 따라 분기합니다: if (selection.ValidationMessage.Length > 0) |
| 338 | assignment | 값을 대상에 대입합니다: ValidationMessage = selection.ValidationMessage |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CSampleInspectionPreview.Empty(selection.ValidationMessage) |
| 338 | return | 호출자에게 값 또는 제어를 반환합니다: return CSampleInspectionPreview.Empty(selection.ValidationMessage) with { ValidationMessage = selection.ValidationMessage }; |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selection.ShotKeys.ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 339 | local-declaration | 지역 변수를 선언합니다: var selectedKeys = selection.ShotKeys.ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 339 | variable-initializer | 변수의 초기값을 지정합니다: selectedKeys = selection.ShotKeys.ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(point => selectedKeys.Contains(point.ShotKey)).ToArray() |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(point => selectedKeys.Contains(point.ShotKey)) |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedKeys.Contains(point.ShotKey) |
| 340 | local-declaration | 지역 변수를 선언합니다: var displayPoints = plan.Points.Where(point => selectedKeys.Contains(point.ShotKey)).ToArray(); |
| 340 | variable-initializer | 변수의 초기값을 지정합니다: displayPoints = plan.Points.Where(point => selectedKeys.Contains(point.ShotKey)).ToArray() |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayPoints.Where(IsSampleReviewTarget).Select(ToSampleTarget).ToArray() |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayPoints.Where(IsSampleReviewTarget).Select(ToSampleTarget) |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayPoints.Where(IsSampleReviewTarget) |
| 341 | local-declaration | 지역 변수를 선언합니다: var targets = displayPoints.Where(IsSampleReviewTarget).Select(ToSampleTarget).ToArray(); |
| 341 | variable-initializer | 변수의 초기값을 지정합니다: targets = displayPoints.Where(IsSampleReviewTarget).Select(ToSampleTarget).ToArray() |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayPoints.Select(ToSampleTarget).ToArray() |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayPoints.Select(ToSampleTarget) |
| 342 | local-declaration | 지역 변수를 선언합니다: var displayShots = displayPoints.Select(ToSampleTarget).ToArray(); |
| 342 | variable-initializer | 변수의 초기값을 지정합니다: displayShots = displayPoints.Select(ToSampleTarget).ToArray() |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.InspectionMethod.Equals("FLYING", StringComparison.OrdinalIgnoreCase) |
| 343 | conditional-expression | 조건에 따라 결과식을 선택합니다: request.InspectionMethod.Equals("FLYING", StringComparison.OrdinalIgnoreCase) ? "FLYING" : "P2P" |
| 343 | local-declaration | 지역 변수를 선언합니다: var method = request.InspectionMethod.Equals("FLYING", StringComparison.OrdinalIgnoreCase) ? "FLYING" : "P2P"; |
| 343 | variable-initializer | 변수의 초기값을 지정합니다: method = request.InspectionMethod.Equals("FLYING", StringComparison.OrdinalIgnoreCase) ? "FLYING" : "P2P" |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayPoints.Select(point => (point.CellNo, Y: Math.Round(point.DesignY, 6))).Distinct().Count() |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayPoints.Select(point => (point.CellNo, Y: Math.Round(point.DesignY, 6))).Distinct() |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayPoints.Select(point => (point.CellNo, Y: Math.Round(point.DesignY, 6))) |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Round(point.DesignY, 6) |
| 344 | local-declaration | 지역 변수를 선언합니다: var inspectionLines = displayPoints.Select(point => (point.CellNo, Y: Math.Round(point.DesignY, 6))).Distinct().Count(); |
| 344 | variable-initializer | 변수의 초기값을 지정합니다: inspectionLines = displayPoints.Select(point => (point.CellNo, Y: Math.Round(point.DesignY, 6))).Distinct().Count() |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(null, null, [], $"FINE · {lineCount} LINE · {method} · Beam {request.BeamNo} · 검사 Line {inspectionLines:N0}개") { Targets = targets, DisplayShots = displayShots } |
| 345 | return | 호출자에게 값 또는 제어를 반환합니다: return new(null, null, [], $"FINE · {lineCount} LINE · {method} · Beam {request.BeamNo} · 검사 Line {inspectionLines:N0}개") { Targets = targets, DisplayShots = displayShots }; |
| 348 | assignment | 값을 대상에 대입합니다: Targets = targets |
| 349 | assignment | 값을 대상에 대입합니다: DisplayShots = displayShots |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildSampleFineInspectionPreview"]
 N0["L337 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsSampleReviewTarget` · L353–354

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:353–354](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L353-L354)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CMenuReview.IsSampleReviewTarget(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:125:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Review.ST_REVIEW_PLAN_POINT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:299–299](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L299-L299) | IsSampleReviewTarget | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L45-L45) | IsSampleReviewTarget | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:244–244](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L244-L244) | IsSampleReviewTarget | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 354 | IsReviewPointExcluded | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.IsReviewPointExcluded(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.cs:5493 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsReviewPointExcluded(point) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToSampleTarget` · L356–360

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:356–360](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L356-L360)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionTarget Drilling.UI.Menu.Menus.CMenuReview.ToSampleTarget(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionTarget |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:125:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Review.ST_REVIEW_PLAN_POINT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 356 | new | resolved | Drilling.UI.Views.CSampleInspectionTarget.CSampleInspectionTarget(string, int, int, string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:67 |
| 360 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new( point.ShotKey, point.HeadNo, point.CellNo, CReviewShotNameFormatter.ToMatrixName(point.ShotNo, point.PixelCountX)) |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(point.ShotNo, point.PixelCountX) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
