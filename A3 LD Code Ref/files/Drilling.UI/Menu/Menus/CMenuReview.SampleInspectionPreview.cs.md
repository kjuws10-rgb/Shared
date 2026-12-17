# Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c685e8bb1d4a6561222c2760cabffde8882a1e21 |
| 원본 SHA256 | 58b0e4d6e2bf823891107f1dbd5e7dc1a55b1cf60f374b0d9b2863c40ebc3ec4 |
| 파일 분류 | code |
| 원본 크기/행 | 20,931 bytes / 426 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/92af0acc8eba47739814.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CMenuReview | ClassDeclaration | 7–426 | CMenuReview |
| SampleTargets | ClassDeclaration | 177–196 | SampleTargets |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _sampleInspectionPreviewPreparationGate | FieldDeclaration | L9–9 | System.Threading.SemaphoreSlim Drilling.UI.Menu.Menus.CMenuReview._sampleInspectionPreviewPreparationGate |
| _sampleRecipeGeneration | FieldDeclaration | L10–10 | long Drilling.UI.Menu.Menus.CMenuReview._sampleRecipeGeneration |
| _sampleInspectionPreviewCache | FieldDeclaration | L11–12 | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CSampleInspectionPreview> Drilling.UI.Menu.Menus.CMenuReview._sampleInspectionPreviewCache |
| _sampleReviewViewerGlassCache | FieldDeclaration | L13–14 | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_PREVIEW> Drilling.UI.Menu.Menus.CMenuReview._sampleReviewViewerGlassCache |
| _sampleReviewViewerShotCommand | FieldDeclaration | L15–15 | Drilling.UI.Menu.CButtonCommand Drilling.UI.Menu.Menus.CMenuReview._sampleReviewViewerShotCommand |
| ReviewViewerCamera | PropertyDeclaration | L17–17 | object Drilling.UI.Menu.Menus.CMenuReview.ReviewViewerCamera |
| ResetSampleInspectionForRecipeChange | MethodDeclaration | L19–39 | void Drilling.UI.Menu.Menus.CMenuReview.ResetSampleInspectionForRecipeChange() |
| PrepareSampleInspectionPreviewAsync | MethodDeclaration | L41–82 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuReview.PrepareSampleInspectionPreviewAsync(System.Threading.CancellationToken) |
| BuildSampleInspectionPreview | MethodDeclaration | L84–98 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest) |
| BuildSampleInspectionPreview | MethodDeclaration | L100–107 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN) |
| BuildSampleReviewViewer | MethodDeclaration | L109–170 | Drilling.UI.Views.CSampleReviewViewerSnapshot Drilling.UI.Menu.Menus.CMenuReview.BuildSampleReviewViewer(Drilling.UI.Views.CSampleInspectionPreviewRequest, int) |
| RefreshSampleReviewViewerCamera | MethodDeclaration | L172–173 | void Drilling.UI.Menu.Menus.CMenuReview.RefreshSampleReviewViewerCamera(double, double) |
| Display | FieldDeclaration | L179–179 | System.Lazy<Drilling.UI.Views.CSampleInspectionTarget[]> Drilling.UI.Menu.Menus.CMenuReview.SampleTargets.Display |
| Ordered | FieldDeclaration | L180–195 | System.Lazy<int[]> Drilling.UI.Menu.Menus.CMenuReview.SampleTargets.Ordered |
| TargetCache | FieldDeclaration | L198–198 | System.Runtime.CompilerServices.ConditionalWeakTable<Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.UI.Menu.Menus.CMenuReview.SampleTargets> Drilling.UI.Menu.Menus.CMenuReview.TargetCache |
| BuildSampleSelectionInspectionPreview | MethodDeclaration | L200–245 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleSelectionInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN) |
| CreateSampleInspectionPreviewCacheKey | MethodDeclaration | L247–259 | string Drilling.UI.Menu.Menus.CMenuReview.CreateSampleInspectionPreviewCacheKey(Drilling.UI.Views.CSampleInspectionPreviewRequest) |
| GetOrBuildSampleReviewViewerGlass | MethodDeclaration | L261–320 | Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_PREVIEW Drilling.UI.Menu.Menus.CMenuReview.GetOrBuildSampleReviewViewerGlass(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.UI.Views.CSampleInspectionPreview) |
| BuildSampleReviewViewerShotRows | MethodDeclaration | L322–354 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW> Drilling.UI.Menu.Menus.CMenuReview.BuildSampleReviewViewerShotRows(Drilling.Common.Review.ST_REVIEW_PLAN, int, System.Collections.Generic.IReadOnlySet<string>, Drilling.UI.Views.CSampleInspectionShot?) |
| BuildSampleRoughInspectionPreview | MethodDeclaration | L356–388 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleRoughInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN) |
| Group | LocalFunctionStatement | L367–367 | (int, int) Group(Drilling.UI.Views.CSampleInspectionTarget) |
| BuildSampleFineInspectionPreview | MethodDeclaration | L390–415 | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleFineInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN) |
| IsSampleReviewTarget | MethodDeclaration | L417–418 | bool Drilling.UI.Menu.Menus.CMenuReview.IsSampleReviewTarget(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| ToSampleTarget | MethodDeclaration | L420–424 | Drilling.UI.Views.CSampleInspectionTarget Drilling.UI.Menu.Menus.CMenuReview.ToSampleTarget(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_sampleInspectionPreviewPreparationGate` · L9–9

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:9–9](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L9-L9)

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

### FieldDeclaration `_sampleRecipeGeneration` · L10–10

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Menu.Menus.CMenuReview._sampleRecipeGeneration |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleInspectionPreviewCache` · L11–12

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:11–12](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L11-L12)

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
| 12 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CSampleInspectionPreview>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: _sampleInspectionPreviewCache = new(StringComparer.Ordinal) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleReviewViewerGlassCache` · L13–14

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:13–14](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L13-L14)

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
| 14 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_PREVIEW>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: _sampleReviewViewerGlassCache = new(StringComparer.Ordinal) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleReviewViewerShotCommand` · L15–15

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L15-L15)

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
| 15 | new | resolved | Drilling.UI.Menu.CButtonCommand.CButtonCommand(System.Action<object?>, System.Predicate<object?>?) · Drilling.UI/Menu/CButtonCommand.cs:9 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_ => { }) |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: _sampleReviewViewerShotCommand = new(_ => { }) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReviewViewerCamera` · L17–17

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.UI.Menu.Menus.CMenuReview.ReviewViewerCamera |
| 접근/수식자 | Public / public |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResetSampleInspectionForRecipeChange` · L19–39

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:19–39](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L19-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuReview.ResetSampleInspectionForRecipeChange() |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:125:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs#L38-L38) | .ResetSampleInspectionForRecipeChange | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 22 | _sampleInspectionPreviewCache.Clear | resolved | void System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CSampleInspectionPreview>.Clear() |
| 23 | _sampleReviewViewerGlassCache.Clear | resolved | void System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_PREVIEW>.Clear() |
| 31 | _selectedLineShotKeys.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 35 | InvalidateMaterializedRunShotMap | resolved | void Drilling.UI.Menu.Menus.CMenuReview.InvalidateMaterializedRunShotMap() · Drilling.UI/Menu/Menus/CMenuReview.cs:5234 |
| 36 | InvalidateRunReviewResultLoad | resolved | void Drilling.UI.Menu.Menus.CMenuReview.InvalidateRunReviewResultLoad(bool) · Drilling.UI/Menu/Menus/CMenuReview.cs:2877 |
| 37 | InvalidateBeamInspectionResultLoad | resolved | void Drilling.UI.Menu.Menus.CMenuReview.InvalidateBeamInspectionResultLoad(bool) · Drilling.UI/Menu/Menus/CMenuReview.cs:3638 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sampleInspectionPreviewCache.Clear() |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sampleReviewViewerGlassCache.Clear() |
| 24 | assignment | 값을 대상에 대입합니다: SampleReviewResults = null |
| 25 | assignment | 값을 대상에 대입합니다: _lastRecipe = null |
| 26 | assignment | 값을 대상에 대입합니다: _lastAllPlan = null |
| 27 | assignment | 값을 대상에 대입합니다: _lastAllPlanBeamNo = 0 |
| 28 | assignment | 값을 대상에 대입합니다: _sampleSelectionRecipeId = "" |
| 29 | assignment | 값을 대상에 대입합니다: _pendingSimpleShot = "" |
| 30 | assignment | 값을 대상에 대입합니다: _selectedRunShotKey = "" |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selectedLineShotKeys.Clear() |
| 32 | assignment | 값을 대상에 대입합니다: _lastCorrectionRulePlan = null |
| 33 | assignment | 값을 대상에 대입합니다: _lastCorrectionRuleSource = null |
| 34 | assignment | 값을 대상에 대입합니다: _sampleScopeCountPlan = null |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateMaterializedRunShotMap() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateRunReviewResultLoad(clearLoaded: true) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateBeamInspectionResultLoad(clearLoaded: true) |
| 38 | assignment | 값을 대상에 대입합니다: _beamInspectionSnapshot = null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PrepareSampleInspectionPreviewAsync` · L41–82

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:41–82](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L41-L82)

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
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:629–629](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L629-L629) | Review.PrepareSampleInspectionPreviewAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 44 | _selectedRecipeIdProvider | resolved · 동적 구현 선택 가능 | string System.Func<string>.Invoke() |
| 46 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 47 | _lastRecipe.Id.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 52 | _sampleInspectionPreviewPreparationGate.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 56 | _selectedRecipeIdProvider | resolved · 동적 구현 선택 가능 | string System.Func<string>.Invoke() |
| 58 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 59 | _lastRecipe.Id.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 64 | LoadSelectedRecipe | resolved | System.Threading.Tasks.Task<Drilling.Common.Managers.ST_RECIPE_DEFINITION?> Drilling.UI.Menu.Menus.CMenuReview.LoadSelectedRecipe(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuReview.cs:581 |
| 64 | CreateFallbackRecipe | resolved | Drilling.Common.Managers.ST_RECIPE_DEFINITION Drilling.UI.Menu.Menus.CMenuReview.CreateFallbackRecipe() · Drilling.UI/Menu/Menus/CMenuReview.cs:576 |
| 65 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 67 | ApplySplitBeamContext | resolved | void Drilling.UI.Menu.Menus.CMenuReview.ApplySplitBeamContext(Drilling.Common.Managers.ST_RECIPE_DEFINITION) · Drilling.UI/Menu/Menus/CMenuReview.cs:686 |
| 69 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_PLAN> System.Threading.Tasks.Task.Run<Drilling.Common.Review.ST_REVIEW_PLAN>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN>, System.Threading.CancellationToken) |
| 69 | _reviewManager.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 72 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 72 | _selectedRecipeIdProvider | resolved · 동적 구현 선택 가능 | string System.Func<string>.Invoke() |
| 80 | _sampleInspectionPreviewPreparationGate.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 43 | local-declaration | 지역 변수를 선언합니다: var generation = _sampleRecipeGeneration; |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: generation = _sampleRecipeGeneration |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selectedRecipeIdProvider() |
| 44 | local-declaration | 지역 변수를 선언합니다: var selectedRecipeId = _selectedRecipeIdProvider(); |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: selectedRecipeId = _selectedRecipeIdProvider() |
| 45 | if | 조건에 따라 분기합니다: if (_lastRecipe is not null && _lastAllPlan is not null && (string.IsNullOrWhiteSpace(selectedRecipeId) &#124;&#124; _lastRecipe.Id.Equals(selectedRecipeId, StringComparison.OrdinalIgnoreCase))) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(selectedRecipeId) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lastRecipe.Id.Equals(selectedRecipeId, StringComparison.OrdinalIgnoreCase) |
| 49 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 52 | await | 비동기 완료를 기다립니다: await _sampleInspectionPreviewPreparationGate.WaitAsync(cancellationToken) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sampleInspectionPreviewPreparationGate.WaitAsync(cancellationToken) |
| 53 | try | 예외 처리 범위입니다: try |
| 55 | if | 조건에 따라 분기합니다: if (generation != _sampleRecipeGeneration) |
| 55 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 56 | assignment | 값을 대상에 대입합니다: selectedRecipeId = _selectedRecipeIdProvider() |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selectedRecipeIdProvider() |
| 57 | if | 조건에 따라 분기합니다: if (_lastRecipe is not null && _lastAllPlan is not null && (string.IsNullOrWhiteSpace(selectedRecipeId) &#124;&#124; _lastRecipe.Id.Equals(selectedRecipeId, StringComparison.OrdinalIgnoreCase))) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(selectedRecipeId) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lastRecipe.Id.Equals(selectedRecipeId, StringComparison.OrdinalIgnoreCase) |
| 61 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 64 | await | 비동기 완료를 기다립니다: await LoadSelectedRecipe(cancellationToken) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadSelectedRecipe(cancellationToken) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateFallbackRecipe() |
| 64 | local-declaration | 지역 변수를 선언합니다: var recipe = await LoadSelectedRecipe(cancellationToken) ?? CreateFallbackRecipe(); |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: recipe = await LoadSelectedRecipe(cancellationToken) ?? CreateFallbackRecipe() |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 66 | if | 조건에 따라 분기합니다: if (generation != _sampleRecipeGeneration) |
| 66 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplySplitBeamContext(recipe) |
| 68 | local-declaration | 지역 변수를 선언합니다: var beam = _selectedRunBeamNo; |
| 68 | variable-initializer | 변수의 초기값을 지정합니다: beam = _selectedRunBeamNo |
| 69 | await | 비동기 완료를 기다립니다: await Task.Run(() => _reviewManager.CreateAllPlan(recipe, beam), cancellationToken) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => _reviewManager.CreateAllPlan(recipe, beam), cancellationToken) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewManager.CreateAllPlan(recipe, beam) |
| 69 | local-declaration | 지역 변수를 선언합니다: var allPlan = await Task.Run(() => _reviewManager.CreateAllPlan(recipe, beam), cancellationToken); |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: allPlan = await Task.Run(() => _reviewManager.CreateAllPlan(recipe, beam), cancellationToken) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 71 | if | 조건에 따라 분기합니다: if (generation != _sampleRecipeGeneration &#124;&#124; beam != _selectedRunBeamNo &#124;&#124; !string.Equals(selectedRecipeId, _selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase)) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(selectedRecipeId, _selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selectedRecipeIdProvider() |
| 73 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 74 | assignment | 값을 대상에 대입합니다: _lastRecipe = recipe |
| 75 | assignment | 값을 대상에 대입합니다: _lastAllPlan = allPlan |
| 76 | assignment | 값을 대상에 대입합니다: _lastAllPlanBeamNo = _selectedRunBeamNo |
| 78 | finally | 종료 정리 구간입니다: finally |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sampleInspectionPreviewPreparationGate.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PrepareSampleInspectionPreviewAsync"]
 N0["L45 if"]
 M -->|포함| N0
 N1["L53 try"]
 M -->|포함| N1
 N2["L55 if"]
 N1 -->|포함| N2
 N3["L57 if"]
 N1 -->|포함| N3
 N4["L66 if"]
 N1 -->|포함| N4
 N5["L71 if"]
 N1 -->|포함| N5
 N6["L78 finally"]
 N1 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleInspectionPreview` · L84–98

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:84–98](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L84-L98)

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
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L31-L31) | BuildSampleInspectionPreview | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L120-L120) | BuildSampleInspectionPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 86 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 89 | CSampleInspectionPreview.Empty | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:95 |
| 92 | CreateSampleInspectionPreviewCacheKey | resolved | string Drilling.UI.Menu.Menus.CMenuReview.CreateSampleInspectionPreviewCacheKey(Drilling.UI.Views.CSampleInspectionPreviewRequest) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:247 |
| 93 | _sampleInspectionPreviewCache.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CSampleInspectionPreview>.TryGetValue(string, out Drilling.UI.Views.CSampleInspectionPreview) |
| 94 | BuildSampleInspectionPreview | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:100 |
| 95 | _sampleInspectionPreviewCache.Clear | resolved | void System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CSampleInspectionPreview>.Clear() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(request) |
| 87 | if | 조건에 따라 분기합니다: if (_lastRecipe is null &#124;&#124; _lastAllPlan is null) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CSampleInspectionPreview.Empty("INSPECTION 도면을 준비 중입니다.") |
| 89 | return | 호출자에게 값 또는 제어를 반환합니다: return CSampleInspectionPreview.Empty("INSPECTION 도면을 준비 중입니다."); |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateSampleInspectionPreviewCacheKey(request) |
| 92 | local-declaration | 지역 변수를 선언합니다: var key = CreateSampleInspectionPreviewCacheKey(request); |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: key = CreateSampleInspectionPreviewCacheKey(request) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sampleInspectionPreviewCache.TryGetValue(key, out var cached) |
| 93 | if | 조건에 따라 분기합니다: if (_sampleInspectionPreviewCache.TryGetValue(key, out var cached)) |
| 93 | return | 호출자에게 값 또는 제어를 반환합니다: return cached; |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildSampleInspectionPreview(request, _lastAllPlan) |
| 94 | local-declaration | 지역 변수를 선언합니다: var preview = BuildSampleInspectionPreview(request, _lastAllPlan); |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: preview = BuildSampleInspectionPreview(request, _lastAllPlan) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sampleInspectionPreviewCache.Clear() |
| 95 | if | 조건에 따라 분기합니다: if (_sampleInspectionPreviewCache.Count >= 32) |
| 96 | assignment | 값을 대상에 대입합니다: _sampleInspectionPreviewCache[key] = preview |
| 97 | return | 호출자에게 값 또는 제어를 반환합니다: return preview; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildSampleInspectionPreview"]
 N0["L87 if"]
 M -->|포함| N0
 N1["L93 if"]
 M -->|포함| N1
 N2["L95 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleInspectionPreview` · L100–107

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:100–107](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L100-L107)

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
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:237–237](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L237-L237) | BuildSampleInspectionPreview | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L94-L94) | BuildSampleInspectionPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 103 | BuildSampleRoughInspectionPreview | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleRoughInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:356 |
| 104 | BuildSampleFineInspectionPreview | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleFineInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:390 |
| 105 | BuildSampleSelectionInspectionPreview | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleSelectionInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:200 |
| 106 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?, string?) |
| 106 | nameof | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 101 | switch-expression | 값별 결과식을 선택합니다: request.Mode switch { "ROUGH" => BuildSampleRoughInspectionPreview(request, plan), "FINE" => BuildSampleFineInspectionPreview(request, plan), "ALL SHOT" or "SELECT SHOT" or "SELECT LINE" or "RESULT EDIT" => BuildSampleSelectionIns |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildSampleRoughInspectionPreview(request, plan) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildSampleFineInspectionPreview(request, plan) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildSampleSelectionInspectionPreview(request, plan) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("지원하지 않는 검사 모드입니다.", nameof(request)) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(request) |
| 106 | throw | 예외를 발생/전달합니다: throw new ArgumentException("지원하지 않는 검사 모드입니다.", nameof(request)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildSampleInspectionPreview"]
 N0["L101 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleReviewViewer` · L109–170

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:109–170](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L109-L170)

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
| 113 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 115 | CSampleReviewViewerSnapshot.Empty | resolved | Drilling.UI.Views.CSampleReviewViewerSnapshot Drilling.UI.Views.CSampleReviewViewerSnapshot.Empty(string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:110 |
| 120 | BuildSampleInspectionPreview | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:84 |
| 121 | inspectionPreview.Targets .Select(target => target.ShotKey) .ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 121 | inspectionPreview.Targets .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.Select<Drilling.UI.Views.CSampleInspectionTarget, string>(System.Func<Drilling.UI.Views.CSampleInspectionTarget, string>) |
| 124 | inspectionPreview.Targets .Select(target => target.CellNo) .Where(cellNo => cellNo > 0) .ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 124 | inspectionPreview.Targets .Select(target => target.CellNo) .Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 124 | inspectionPreview.Targets .Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.Select<Drilling.UI.Views.CSampleInspectionTarget, int>(System.Func<Drilling.UI.Views.CSampleInspectionTarget, int>) |
| 128 | plan.GetCellPoints | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> Drilling.Common.Review.ST_REVIEW_PLAN.GetCellPoints(int) · Drilling.Common/Review/CReviewManager.cs:4191 |
| 130 | inspectionPreview.Targets.FirstOrDefault | resolved | Drilling.UI.Views.CSampleInspectionTarget? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.FirstOrDefault<Drilling.UI.Views.CSampleInspectionTarget>() |
| 131 | plan.Points.FirstOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT? System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.FirstOrDefault<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 133 | GetOrBuildSampleReviewViewerGlass | resolved | Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_PREVIEW Drilling.UI.Menu.Menus.CMenuReview.GetOrBuildSampleReviewViewerGlass(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.UI.Views.CSampleInspectionPreview) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:261 |
| 134 | SetCameraPreviewGeometry | resolved | void Drilling.UI.Menu.Menus.CMenuReview.SetCameraPreviewGeometry(Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_PREVIEW) · Drilling.UI/Menu/Menus/CMenuReview.cs:5546 |
| 135 | glassPreview.CellLabels.Select(label => new CSampleCellPreviewLabel( label.CellNo, label.CanvasCenterX, label.CanvasCenterY, label.DesignWidth, label.DesignHeight) { IsSelected = label.CellNo == normalizedCellNo, HasSelectedShots = targetCellNos.Contains(label.CellNo) }).ToArray | resolved | Drilling.UI.Views.CSampleCellPreviewLabel[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleCellPreviewLabel>.ToArray<Drilling.UI.Views.CSampleCellPreviewLabel>() |
| 135 | glassPreview.CellLabels.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleCellPreviewLabel> System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_CELL_PREVIEW_LABEL>.Select<Drilling.UI.Menu.Menus.ST_CELL_PREVIEW_LABEL, Drilling.UI.Views.CSampleCellPreviewLabel>(System.Func<Drilling.UI.Menu.Menus.ST_CELL_PREVIEW_LABEL, Drilling.UI.Views.CSampleCellPreviewLabel>) |
| 135 | new CSampleCellPreviewLabel | resolved | Drilling.UI.Views.CSampleCellPreviewLabel.CSampleCellPreviewLabel(int, double, double, double, double) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:6 |
| 143 | targetCellNos.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 145 | BuildSampleReviewViewerShotRows | resolved | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW> Drilling.UI.Menu.Menus.CMenuReview.BuildSampleReviewViewerShotRows(Drilling.Common.Review.ST_REVIEW_PLAN, int, System.Collections.Generic.IReadOnlySet<string>, Drilling.UI.Views.CSampleInspectionShot?) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:322 |
| 146 | plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where(headNo => headNo > 0) .Distinct() .Order() .Select(headNo => $"H{headNo:00}") .ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 146 | plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where(headNo => headNo > 0) .Distinct() .Order() .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<int>.Select<int, string>(System.Func<int, string>) |
| 146 | plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where(headNo => headNo > 0) .Distinct() .Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 146 | plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where(headNo => headNo > 0) .Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 146 | plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 146 | plan.GetCellPoints(normalizedCellNo) .Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>) |
| 146 | plan.GetCellPoints | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> Drilling.Common.Review.ST_REVIEW_PLAN.GetCellPoints(int) · Drilling.Common/Review/CReviewManager.cs:4191 |
| 153 | string.Join | resolved | string string.Join(string?, params string?[]) |
| 158 | plan.FindPoint | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT? Drilling.Common.Review.ST_REVIEW_PLAN.FindPoint(int, int) · Drilling.Common/Review/CReviewManager.cs:4219 |
| 159 | ToMatrixShotName | resolved | string Drilling.UI.Menu.Menus.CMenuReview.ToMatrixShotName(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.cs:2469 |
| 161 | new | resolved | Drilling.UI.Views.CSampleReviewViewerSnapshot.CSampleReviewViewerSnapshot(ImageSource?, ImageSource?, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel>, string, int, string, object, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:98 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(request) |
| 114 | if | 조건에 따라 분기합니다: if (_lastRecipe is null &#124;&#124; _lastAllPlan is null) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CSampleReviewViewerSnapshot.Empty("INSPECTION 도면을 준비 중입니다.") |
| 115 | return | 호출자에게 값 또는 제어를 반환합니다: return CSampleReviewViewerSnapshot.Empty("INSPECTION 도면을 준비 중입니다."); |
| 117 | conditional-expression | 조건에 따라 결과식을 선택합니다: request.Mode == "RESULT EDIT" ? SampleResultMotion : null |
| 117 | local-declaration | 지역 변수를 선언합니다: var motion = request.Mode == "RESULT EDIT" ? SampleResultMotion : null; |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: motion = request.Mode == "RESULT EDIT" ? SampleResultMotion : null |
| 118 | assignment | 값을 대상에 대입합니다: request = request with { SelectedShots = motion.Targets } |
| 118 | assignment | 값을 대상에 대입합니다: SelectedShots = motion.Targets |
| 118 | if | 조건에 따라 분기합니다: if (motion is not null) |
| 119 | local-declaration | 지역 변수를 선언합니다: var plan = _lastAllPlan; |
| 119 | variable-initializer | 변수의 초기값을 지정합니다: plan = _lastAllPlan |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildSampleInspectionPreview(request) |
| 120 | local-declaration | 지역 변수를 선언합니다: var inspectionPreview = BuildSampleInspectionPreview(request); |
| 120 | variable-initializer | 변수의 초기값을 지정합니다: inspectionPreview = BuildSampleInspectionPreview(request) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPreview.Targets .Select(target => target.ShotKey) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPreview.Targets .Select(target => target.ShotKey) .ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 121 | local-declaration | 지역 변수를 선언합니다: var targetKeys = inspectionPreview.Targets .Select(target => target.ShotKey) .ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: targetKeys = inspectionPreview.Targets .Select(target => target.ShotKey) .ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPreview.Targets .Select(target => target.CellNo) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPreview.Targets .Select(target => target.CellNo) .Where(cellNo => cellNo > 0) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPreview.Targets .Select(target => target.CellNo) .Where(cellNo => cellNo > 0) .ToHashSet() |
| 124 | local-declaration | 지역 변수를 선언합니다: var targetCellNos = inspectionPreview.Targets .Select(target => target.CellNo) .Where(cellNo => cellNo > 0) .ToHashSet(); |
| 124 | variable-initializer | 변수의 초기값을 지정합니다: targetCellNos = inspectionPreview.Targets .Select(target => target.CellNo) .Where(cellNo => cellNo > 0) .ToHashSet() |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.GetCellPoints(selectedCellNo) |
| 128 | conditional-expression | 조건에 따라 결과식을 선택합니다: selectedCellNo > 0 && plan.GetCellPoints(selectedCellNo).Count > 0 ? selectedCellNo : inspectionPreview.Targets.FirstOrDefault()?.CellNo ?? plan.Points.FirstOrDefault(point => point.CellNo > 0)?.CellNo ?? 0 |
| 128 | local-declaration | 지역 변수를 선언합니다: var normalizedCellNo = selectedCellNo > 0 && plan.GetCellPoints(selectedCellNo).Count > 0 ? selectedCellNo : inspectionPreview.Targets.FirstOrDefault()?.CellNo ?? plan.Points.FirstOrDefault(point => point.CellNo > 0)?.CellNo ?? 0; |
| 128 | variable-initializer | 변수의 초기값을 지정합니다: normalizedCellNo = selectedCellNo > 0 && plan.GetCellPoints(selectedCellNo).Count > 0 ? selectedCellNo : inspectionPreview.Targets.FirstOrDefault()?.CellNo ?? plan.Points.FirstOrDefault(point => point.CellNo > 0)?.CellNo ?? 0 |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPreview.Targets.FirstOrDefault() |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.FirstOrDefault(point => point.CellNo > 0) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetOrBuildSampleReviewViewerGlass(request, inspectionPreview) |
| 133 | local-declaration | 지역 변수를 선언합니다: var glassPreview = GetOrBuildSampleReviewViewerGlass(request, inspectionPreview); |
| 133 | variable-initializer | 변수의 초기값을 지정합니다: glassPreview = GetOrBuildSampleReviewViewerGlass(request, inspectionPreview) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetCameraPreviewGeometry(glassPreview) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: glassPreview.CellLabels.Select(label => new CSampleCellPreviewLabel( label.CellNo, label.CanvasCenterX, label.CanvasCenterY, label.DesignWidth, label.DesignHeight) { IsSelected = label.CellNo == normalizedCellNo, HasSele… |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: glassPreview.CellLabels.Select(label => new CSampleCellPreviewLabel( label.CellNo, label.CanvasCenterX, label.CanvasCenterY, label.DesignWidth, label.DesignHeight) { IsSelected = label.CellNo == normalizedCellNo, HasSele… |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSampleCellPreviewLabel( label.CellNo, label.CanvasCenterX, label.CanvasCenterY, label.DesignWidth, label.DesignHeight) { IsSelected = label.CellNo == normalizedCellNo, HasSelectedShots = targetCellNos.Contains(label… |
| 135 | local-declaration | 지역 변수를 선언합니다: var labels = glassPreview.CellLabels.Select(label => new CSampleCellPreviewLabel( label.CellNo, label.CanvasCenterX, label.CanvasCenterY, label.DesignWidth, label.DesignHeight) { IsSelected = label.CellNo == normalizedCellNo, HasS |
| 135 | variable-initializer | 변수의 초기값을 지정합니다: labels = glassPreview.CellLabels.Select(label => new CSampleCellPreviewLabel( label.CellNo, label.CanvasCenterX, label.CanvasCenterY, label.DesignWidth, label.DesignHeight) { IsSelected = label.CellNo == normalizedCellNo, HasSelec |
| 142 | assignment | 값을 대상에 대입합니다: IsSelected = label.CellNo == normalizedCellNo |
| 143 | assignment | 값을 대상에 대입합니다: HasSelectedShots = targetCellNos.Contains(label.CellNo) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetCellNos.Contains(label.CellNo) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildSampleReviewViewerShotRows(plan, normalizedCellNo, targetKeys, motion?.ActiveShot) |
| 145 | local-declaration | 지역 변수를 선언합니다: var shotRows = BuildSampleReviewViewerShotRows(plan, normalizedCellNo, targetKeys, motion?.ActiveShot); |
| 145 | variable-initializer | 변수의 초기값을 지정합니다: shotRows = BuildSampleReviewViewerShotRows(plan, normalizedCellNo, targetKeys, motion?.ActiveShot) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.GetCellPoints(normalizedCellNo) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where(headNo => headNo > 0) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where(headNo => headNo > 0) .Distinct() |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where(headNo => headNo > 0) .Distinct() .Order() |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where(headNo => headNo > 0) .Distinct() .Order() .Select(headNo => $"H{headNo:00}") |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where(headNo => headNo > 0) .Distinct() .Order() .Select(headNo => $"H{headNo:00}") .ToArray() |
| 146 | local-declaration | 지역 변수를 선언합니다: var heads = plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where(headNo => headNo > 0) .Distinct() .Order() .Select(headNo => $"H{headNo:00}") .ToArray(); |
| 146 | variable-initializer | 변수의 초기값을 지정합니다: heads = plan.GetCellPoints(normalizedCellNo) .Select(point => point.HeadNo) .Where(headNo => headNo > 0) .Distinct() .Order() .Select(headNo => $"H{headNo:00}") .ToArray() |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(" / ", heads) |
| 153 | conditional-expression | 조건에 따라 결과식을 선택합니다: heads.Length == 0 ? "HEAD 미배정" : string.Join(" / ", heads) |
| 153 | local-declaration | 지역 변수를 선언합니다: var headText = heads.Length == 0 ? "HEAD 미배정" : string.Join(" / ", heads); |
| 153 | variable-initializer | 변수의 초기값을 지정합니다: headText = heads.Length == 0 ? "HEAD 미배정" : string.Join(" / ", heads) |
| 154 | local-declaration | 지역 변수를 선언합니다: var summary = inspectionPreview.Summary; |
| 154 | variable-initializer | 변수의 초기값을 지정합니다: summary = inspectionPreview.Summary |
| 155 | if | 조건에 따라 분기합니다: if (motion is not null) |
| 157 | assignment | 값을 대상에 대입합니다: summary = $"{motion.Operation} · {motion.Step}" |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.FindPoint(shot.CellNo, shot.ShotNo) |
| 158 | if | 조건에 따라 분기합니다: if (motion.ActiveShot is { } shot && plan.FindPoint(shot.CellNo, shot.ShotNo) is { } point) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMatrixShotName(point) |
| 159 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: summary += $" · CELL {point.CellNo:00} / {ToMatrixShotName(point)} · BEAM {motion.BeamNo}" |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new( glassPreview.Image, glassPreview.InspectionOverlayImage, labels, summary, normalizedCellNo, normalizedCellNo > 0 ? $"SHOT VIEW · CELL {normalizedCellNo:00} · {headText}" : "SHOT VIEW", shotRows, shotRows.Count) |
| 161 | return | 호출자에게 값 또는 제어를 반환합니다: return new( glassPreview.Image, glassPreview.InspectionOverlayImage, labels, summary, normalizedCellNo, normalizedCellNo > 0 ? $"SHOT VIEW · CELL {normalizedCellNo:00} · {headText}" : "SHOT VIEW", shotRows, shotRows.Count); |
| 167 | conditional-expression | 조건에 따라 결과식을 선택합니다: normalizedCellNo > 0 ? $"SHOT VIEW · CELL {normalizedCellNo:00} · {headText}" : "SHOT VIEW" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildSampleReviewViewer"]
 N0["L114 if"]
 M -->|포함| N0
 N1["L118 if"]
 M -->|포함| N1
 N2["L155 if"]
 M -->|포함| N2
 N3["L158 if"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshSampleReviewViewerCamera` · L172–173

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:172–173](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L172-L173)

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
| 173 | RefreshCameraFeedback | resolved | void Drilling.UI.Menu.Menus.CMenuReview.RefreshCameraFeedback(double, double) · Drilling.UI/Menu/Menus/CMenuReview.cs:5553 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshCameraFeedback(viewportWidth, viewportHeight) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Display` · L179–179

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:179–179](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L179-L179)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Lazy<Drilling.UI.Views.CSampleInspectionTarget[]> Drilling.UI.Menu.Menus.CMenuReview.SampleTargets.Display |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | System.Lazy<Drilling.UI.Views.CSampleInspectionTarget[]> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:8121:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 179 | new | resolved | System.Lazy<Drilling.UI.Views.CSampleInspectionTarget[]>.Lazy(System.Func<Drilling.UI.Views.CSampleInspectionTarget[]>) |
| 179 | points.Select(ToSampleTarget).ToArray | resolved | Drilling.UI.Views.CSampleInspectionTarget[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.ToArray<Drilling.UI.Views.CSampleInspectionTarget>() |
| 179 | points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Views.CSampleInspectionTarget>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Views.CSampleInspectionTarget>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(() => points.Select(ToSampleTarget).ToArray()) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(ToSampleTarget).ToArray() |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(ToSampleTarget) |
| 179 | variable-initializer | 변수의 초기값을 지정합니다: Display = new(() => points.Select(ToSampleTarget).ToArray()) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Ordered` · L180–195

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:180–195](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L180-L195)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Lazy<int[]> Drilling.UI.Menu.Menus.CMenuReview.SampleTargets.Ordered |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | System.Lazy<int[]> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:8121:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 180 | new | resolved | System.Lazy<int[]>.Lazy(System.Func<int[]>) |
| 182 | new List<int> | resolved | System.Collections.Generic.List<int>.List(int) |
| 188 | IsSampleReviewTarget | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.IsSampleReviewTarget(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:417 |
| 190 | result.Add | resolved | void System.Collections.Generic.List<int>.Add(int) |
| 193 | result.ToArray | resolved | int[] System.Collections.Generic.List<int>.ToArray() |
| 193 | result.OrderBy(i => points[i].PointNo) .ThenBy(i => points[i].CellNo).ThenBy(i => points[i].ShotNo).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 193 | result.OrderBy(i => points[i].PointNo) .ThenBy(i => points[i].CellNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<int> System.Linq.IOrderedEnumerable<int>.ThenBy<int, int>(System.Func<int, int>) |
| 193 | result.OrderBy(i => points[i].PointNo) .ThenBy | resolved | System.Linq.IOrderedEnumerable<int> System.Linq.IOrderedEnumerable<int>.ThenBy<int, int>(System.Func<int, int>) |
| 193 | result.OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(() => { var result = new List<int>(points.Count); bool sorted = true; int last = int.MinValue; for (int i = 0; i < points.Count; ++i) { var point = points[i]; if (!IsSampleReviewTarget(point)) continue; if (point.Poi… |
| 180 | variable-initializer | 변수의 초기값을 지정합니다: Ordered = new(() => { var result = new List<int>(points.Count); bool sorted = true; int last = int.MinValue; for (int i = 0; i < points.Count; ++i) { var point = points[i]; if (!IsSampleReviewTarget(point)) continue; if (point.Poi |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<int>(points.Count) |
| 182 | local-declaration | 지역 변수를 선언합니다: var result = new List<int>(points.Count); |
| 182 | variable-initializer | 변수의 초기값을 지정합니다: result = new List<int>(points.Count) |
| 183 | local-declaration | 지역 변수를 선언합니다: bool sorted = true; |
| 183 | variable-initializer | 변수의 초기값을 지정합니다: sorted = true |
| 184 | local-declaration | 지역 변수를 선언합니다: int last = int.MinValue; |
| 184 | variable-initializer | 변수의 초기값을 지정합니다: last = int.MinValue |
| 185 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 185 | for | 초기화·조건·증감이 있는 반복입니다: for (int i = 0; i < points.Count; ++i) |
| 187 | local-declaration | 지역 변수를 선언합니다: var point = points[i]; |
| 187 | variable-initializer | 변수의 초기값을 지정합니다: point = points[i] |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsSampleReviewTarget(point) |
| 188 | continue | 다음 반복으로 진행합니다: continue; |
| 188 | if | 조건에 따라 분기합니다: if (!IsSampleReviewTarget(point)) |
| 189 | assignment | 값을 대상에 대입합니다: sorted = false |
| 189 | if | 조건에 따라 분기합니다: if (point.PointNo <= last) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.Add(i) |
| 191 | assignment | 값을 대상에 대입합니다: last = point.PointNo |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.ToArray() |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.OrderBy(i => points[i].PointNo) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.OrderBy(i => points[i].PointNo) .ThenBy(i => points[i].CellNo).ThenBy(i => points[i].ShotNo).ToArray() |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.OrderBy(i => points[i].PointNo) .ThenBy(i => points[i].CellNo).ThenBy(i => points[i].ShotNo) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.OrderBy(i => points[i].PointNo) .ThenBy(i => points[i].CellNo) |
| 193 | conditional-expression | 조건에 따라 결과식을 선택합니다: sorted ? result.ToArray() : result.OrderBy(i => points[i].PointNo) .ThenBy(i => points[i].CellNo).ThenBy(i => points[i].ShotNo).ToArray() |
| 193 | return | 호출자에게 값 또는 제어를 반환합니다: return sorted ? result.ToArray() : result.OrderBy(i => points[i].PointNo) .ThenBy(i => points[i].CellNo).ThenBy(i => points[i].ShotNo).ToArray(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Ordered"]
 N0["L185 for"]
 M -->|포함| N0
 N1["L188 if"]
 N0 -->|포함| N1
 N2["L189 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `TargetCache` · L198–198

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:198–198](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L198-L198)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Runtime.CompilerServices.ConditionalWeakTable<Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.UI.Menu.Menus.CMenuReview.SampleTargets> Drilling.UI.Menu.Menus.CMenuReview.TargetCache |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Runtime.CompilerServices.ConditionalWeakTable<Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.UI.Menu.Menus.CMenuReview.SampleTargets> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 198 | new | resolved | System.Runtime.CompilerServices.ConditionalWeakTable<Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.UI.Menu.Menus.CMenuReview.SampleTargets>.ConditionalWeakTable() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 198 | variable-initializer | 변수의 초기값을 지정합니다: TargetCache = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleSelectionInspectionPreview` · L200–245

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:200–245](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L200-L245)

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
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L105-L105) | BuildSampleSelectionInspectionPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 206 | TargetCache.GetValue | resolved | Drilling.UI.Menu.Menus.CMenuReview.SampleTargets System.Runtime.CompilerServices.ConditionalWeakTable<Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.UI.Menu.Menus.CMenuReview.SampleTargets>.GetValue(Drilling.Common.Review.ST_REVIEW_PLAN, System.Runtime.CompilerServices.ConditionalWeakTable<Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.UI.Menu.Menus.CMenuReview.SampleTargets>.CreateValueCallback) |
| 206 | new | resolved | Drilling.UI.Menu.Menus.CMenuReview.SampleTargets.SampleTargets(System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:177 |
| 207 | new List<CSampleInspectionTarget> | resolved | System.Collections.Generic.List<Drilling.UI.Views.CSampleInspectionTarget>.List(int) |
| 209 | IsSampleReviewTarget | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.IsSampleReviewTarget(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:417 |
| 209 | active.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CSampleInspectionTarget>.Add(Drilling.UI.Views.CSampleInspectionTarget) |
| 210 | new | resolved | Drilling.UI.Views.CSampleInspectionPreview.CSampleInspectionPreview(ImageSource?, ImageSource?, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel>, string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:85 |
| 212 | active.AsReadOnly | resolved | System.Collections.ObjectModel.ReadOnlyCollection<Drilling.UI.Views.CSampleInspectionTarget> System.Collections.Generic.List<Drilling.UI.Views.CSampleInspectionTarget>.AsReadOnly() |
| 216 | request.SelectedShots .Where(shot => shot.CellNo > 0 && shot.ShotNo > 0) .Select(shot => CReviewManager.ToShotKey(shot.CellNo, shot.ShotNo)) .ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 216 | request.SelectedShots .Where(shot => shot.CellNo > 0 && shot.ShotNo > 0) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.Select<Drilling.UI.Views.CSampleInspectionShot, string>(System.Func<Drilling.UI.Views.CSampleInspectionShot, string>) |
| 216 | request.SelectedShots .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.Where<Drilling.UI.Views.CSampleInspectionShot>(System.Func<Drilling.UI.Views.CSampleInspectionShot, bool>) |
| 218 | CReviewManager.ToShotKey | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 224 | selectedKeys .Select(key => TryParseShotKey(key, out var cellNo, out var shotNo) ? plan.FindPoint(cellNo, shotNo) : null) .OfType<ST_REVIEW_PLAN_POINT>().Where(IsSampleReviewTarget).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ToArray<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 224 | selectedKeys .Select(key => TryParseShotKey(key, out var cellNo, out var shotNo) ? plan.FindPoint(cellNo, shotNo) : null) .OfType<ST_REVIEW_PLAN_POINT>().Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Where<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 224 | selectedKeys .Select(key => TryParseShotKey(key, out var cellNo, out var shotNo) ? plan.FindPoint(cellNo, shotNo) : null) .OfType<ST_REVIEW_PLAN_POINT> | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.IEnumerable.OfType<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 224 | selectedKeys .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT?> System.Collections.Generic.IEnumerable<string>.Select<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT?>(System.Func<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT?>) |
| 225 | TryParseShotKey | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.TryParseShotKey(string, out int, out int) · Drilling.UI/Menu/Menus/CMenuReview.cs:2045 |
| 225 | plan.FindPoint | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT? Drilling.Common.Review.ST_REVIEW_PLAN.FindPoint(int, int) · Drilling.Common/Review/CReviewManager.cs:4219 |
| 229 | inspectionPoints .Select(ToSampleTarget) .DistinctBy(target => target.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray | resolved | Drilling.UI.Views.CSampleInspectionTarget[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.ToArray<Drilling.UI.Views.CSampleInspectionTarget>() |
| 229 | inspectionPoints .Select(ToSampleTarget) .DistinctBy | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.DistinctBy<Drilling.UI.Views.CSampleInspectionTarget, string>(System.Func<Drilling.UI.Views.CSampleInspectionTarget, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 229 | inspectionPoints .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Views.CSampleInspectionTarget>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Views.CSampleInspectionTarget>) |
| 238 | plan.Points.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Count<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 240 | new | resolved | Drilling.UI.Views.CSampleInspectionPreview.CSampleInspectionPreview(ImageSource?, ImageSource?, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel>, string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:85 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 203 | local-declaration | 지역 변수를 선언합니다: var mode = request.Mode; |
| 203 | variable-initializer | 변수의 초기값을 지정합니다: mode = request.Mode |
| 204 | if | 조건에 따라 분기합니다: if (mode == "ALL SHOT") |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TargetCache.GetValue(plan, static p => new(p.Points)) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(p.Points) |
| 206 | local-declaration | 지역 변수를 선언합니다: var all = TargetCache.GetValue(plan, static p => new(p.Points)).Display.Value; |
| 206 | variable-initializer | 변수의 초기값을 지정합니다: all = TargetCache.GetValue(plan, static p => new(p.Points)).Display.Value |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<CSampleInspectionTarget>(all.Length) |
| 207 | local-declaration | 지역 변수를 선언합니다: var active = new List<CSampleInspectionTarget>(all.Length); |
| 207 | variable-initializer | 변수의 초기값을 지정합니다: active = new List<CSampleInspectionTarget>(all.Length) |
| 208 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 208 | for | 초기화·조건·증감이 있는 반복입니다: for (int i = 0; i < all.Length; ++i) |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsSampleReviewTarget(plan.Points[i]) |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: active.Add(all[i]) |
| 209 | if | 조건에 따라 분기합니다: if (IsSampleReviewTarget(plan.Points[i])) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(null, null, [], $"ALL SHOT · 검사 대상 {active.Count:N0}개") { Targets = active.AsReadOnly(), DisplayShots = all } |
| 210 | return | 호출자에게 값 또는 제어를 반환합니다: return new(null, null, [], $"ALL SHOT · 검사 대상 {active.Count:N0}개") { Targets = active.AsReadOnly(), DisplayShots = all }; |
| 212 | assignment | 값을 대상에 대입합니다: Targets = active.AsReadOnly() |
| 212 | assignment | 값을 대상에 대입합니다: DisplayShots = all |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: active.AsReadOnly() |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.SelectedShots .Where(shot => shot.CellNo > 0 && shot.ShotNo > 0) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.SelectedShots .Where(shot => shot.CellNo > 0 && shot.ShotNo > 0) .Select(shot => CReviewManager.ToShotKey(shot.CellNo, shot.ShotNo)) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.SelectedShots .Where(shot => shot.CellNo > 0 && shot.ShotNo > 0) .Select(shot => CReviewManager.ToShotKey(shot.CellNo, shot.ShotNo)) .ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 216 | local-declaration | 지역 변수를 선언합니다: var selectedKeys = request.SelectedShots .Where(shot => shot.CellNo > 0 && shot.ShotNo > 0) .Select(shot => CReviewManager.ToShotKey(shot.CellNo, shot.ShotNo)) .ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 216 | variable-initializer | 변수의 초기값을 지정합니다: selectedKeys = request.SelectedShots .Where(shot => shot.CellNo > 0 && shot.ShotNo > 0) .Select(shot => CReviewManager.ToShotKey(shot.CellNo, shot.ShotNo)) .ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewManager.ToShotKey(shot.CellNo, shot.ShotNo) |
| 221 | local-declaration | 지역 변수를 선언합니다: IReadOnlyList<ST_REVIEW_PLAN_POINT> inspectionPoints = []; |
| 221 | variable-initializer | 변수의 초기값을 지정합니다: inspectionPoints = [] |
| 222 | if | 조건에 따라 분기합니다: if (mode is "SELECT SHOT" or "SELECT LINE" or "RESULT EDIT") |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedKeys .Select(key => TryParseShotKey(key, out var cellNo, out var shotNo) ? plan.FindPoint(cellNo, shotNo) : null) |
| 224 | assignment | 값을 대상에 대입합니다: inspectionPoints = selectedKeys .Select(key => TryParseShotKey(key, out var cellNo, out var shotNo) ? plan.FindPoint(cellNo, shotNo) : null) .OfType<ST_REVIEW_PLAN_POINT>().Where(IsSampleReviewTarget).ToArray() |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedKeys .Select(key => TryParseShotKey(key, out var cellNo, out var shotNo) ? plan.FindPoint(cellNo, shotNo) : null) .OfType<ST_REVIEW_PLAN_POINT>().Where(IsSampleReviewTarget).ToArray() |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedKeys .Select(key => TryParseShotKey(key, out var cellNo, out var shotNo) ? plan.FindPoint(cellNo, shotNo) : null) .OfType<ST_REVIEW_PLAN_POINT>().Where(IsSampleReviewTarget) |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedKeys .Select(key => TryParseShotKey(key, out var cellNo, out var shotNo) ? plan.FindPoint(cellNo, shotNo) : null) .OfType<ST_REVIEW_PLAN_POINT>() |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryParseShotKey(key, out var cellNo, out var shotNo) |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.FindPoint(cellNo, shotNo) |
| 225 | conditional-expression | 조건에 따라 결과식을 선택합니다: TryParseShotKey(key, out var cellNo, out var shotNo) ? plan.FindPoint(cellNo, shotNo) : null |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPoints .Select(ToSampleTarget) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPoints .Select(ToSampleTarget) .DistinctBy(target => target.ShotKey, StringComparer.OrdinalIgnoreCase) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPoints .Select(ToSampleTarget) .DistinctBy(target => target.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 229 | local-declaration | 지역 변수를 선언합니다: var targets = inspectionPoints .Select(ToSampleTarget) .DistinctBy(target => target.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray(); |
| 229 | variable-initializer | 변수의 초기값을 지정합니다: targets = inspectionPoints .Select(ToSampleTarget) .DistinctBy(target => target.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 233 | local-declaration | 지역 변수를 선언합니다: var summary = mode switch { "SELECT SHOT" => $"SELECT SHOT · 검사 대상 {targets.Length:N0}개", "SELECT LINE" => $"SELECT LINE · 검사 대상 {targets.Length:N0}개", "RESULT EDIT" => $"RESULT EDIT · 대기 · 선택 SHOT {targets.Length:N0}개", _ => $"AL |
| 233 | switch-expression | 값별 결과식을 선택합니다: mode switch { "SELECT SHOT" => $"SELECT SHOT · 검사 대상 {targets.Length:N0}개", "SELECT LINE" => $"SELECT LINE · 검사 대상 {targets.Length:N0}개", "RESULT EDIT" => $"RESULT EDIT · 대기 · 선택 SHOT {targets.Length:N0}개", _ => $"ALL SHOT · 검사 대상 |
| 233 | variable-initializer | 변수의 초기값을 지정합니다: summary = mode switch { "SELECT SHOT" => $"SELECT SHOT · 검사 대상 {targets.Length:N0}개", "SELECT LINE" => $"SELECT LINE · 검사 대상 {targets.Length:N0}개", "RESULT EDIT" => $"RESULT EDIT · 대기 · 선택 SHOT {targets.Length:N0}개", _ => $"ALL SH |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Count(IsSampleReviewTarget) |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(null, null, [], summary) { Targets = targets, DisplayShots = targets } |
| 240 | return | 호출자에게 값 또는 제어를 반환합니다: return new(null, null, [], summary) { Targets = targets, DisplayShots = targets }; |
| 242 | assignment | 값을 대상에 대입합니다: Targets = targets |
| 243 | assignment | 값을 대상에 대입합니다: DisplayShots = targets |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildSampleSelectionInspectionPreview"]
 N0["L204 if"]
 M -->|포함| N0
 N1["L208 for"]
 N0 -->|포함| N1
 N2["L209 if"]
 N1 -->|포함| N2
 N3["L222 if"]
 M -->|포함| N3
 N4["L233 switch-expression"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateSampleInspectionPreviewCacheKey` · L247–259

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:247–259](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L247-L259)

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
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L92-L92) | CreateSampleInspectionPreviewCacheKey | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:265–265](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L265-L265) | CreateSampleInspectionPreviewCacheKey | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 248 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<object?>) |
| 250 | .CreatedAt.ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |
| 252 | string.Join | resolved | string string.Join<int>(string?, System.Collections.Generic.IEnumerable<int>) |
| 252 | request.HeadNos.Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 257 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 257 | request.RoughRepresentativeShotKeys.Order | resolved | System.Linq.IOrderedEnumerable<string> System.Collections.Generic.IEnumerable<string>.Order<string>(System.Collections.Generic.IComparer<string>?) |
| 258 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 258 | request.SelectedShots.OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.Select<Drilling.UI.Views.CSampleInspectionShot, string>(System.Func<Drilling.UI.Views.CSampleInspectionShot, string>) |
| 258 | request.SelectedShots.OrderBy(shot => shot.CellNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CSampleInspectionShot>.ThenBy<Drilling.UI.Views.CSampleInspectionShot, int>(System.Func<Drilling.UI.Views.CSampleInspectionShot, int>) |
| 258 | request.SelectedShots.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CSampleInspectionShot> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionShot>.OrderBy<Drilling.UI.Views.CSampleInspectionShot, int>(System.Func<Drilling.UI.Views.CSampleInspectionShot, int>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("&#124;", _lastRecipe?.Id ?? "", _lastAllPlan?.CreatedAt.ToString("O", CultureInfo.InvariantCulture) ?? "", request.Mode, string.Join(",", request.HeadNos.Order()), request.UseHeadCellScope, request.FineLineCount,… |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .CreatedAt.ToString("O", CultureInfo.InvariantCulture) |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", request.HeadNos.Order()) |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.HeadNos.Order() |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", request.RoughRepresentativeShotKeys.Order(StringComparer.OrdinalIgnoreCase)) |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.RoughRepresentativeShotKeys.Order(StringComparer.OrdinalIgnoreCase) |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.SelectedShots.OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.SelectedShots.OrderBy(shot => shot.CellNo) |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", request.SelectedShots.OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) .Select(shot => $"{shot.CellNo}:{shot.ShotNo}")) |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.SelectedShots.OrderBy(shot => shot.CellNo).ThenBy(shot => shot.ShotNo) .Select(shot => $"{shot.CellNo}:{shot.ShotNo}") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetOrBuildSampleReviewViewerGlass` · L261–320

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:261–320](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L261-L320)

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
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:133–133](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L133-L133) | GetOrBuildSampleReviewViewerGlass | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 265 | CreateSampleInspectionPreviewCacheKey | resolved | string Drilling.UI.Menu.Menus.CMenuReview.CreateSampleInspectionPreviewCacheKey(Drilling.UI.Views.CSampleInspectionPreviewRequest) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:247 |
| 266 | _sampleReviewViewerGlassCache.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_PREVIEW>.TryGetValue(string, out Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_PREVIEW) |
| 269 | request.Mode.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 269 | request.Mode.Trim | resolved | string string.Trim() |
| 273 | displayTargets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy(point => point.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ToArray<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 273 | displayTargets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.DistinctBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 273 | displayTargets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT> | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.IEnumerable.OfType<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 273 | displayTargets .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT?> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.Select<Drilling.UI.Views.CSampleInspectionTarget, Drilling.Common.Review.ST_REVIEW_PLAN_POINT?>(System.Func<Drilling.UI.Views.CSampleInspectionTarget, Drilling.Common.Review.ST_REVIEW_PLAN_POINT?>) |
| 274 | FindPointByShotKey | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT? Drilling.UI.Menu.Menus.CMenuReview.FindPointByShotKey(Drilling.Common.Review.ST_REVIEW_PLAN?, string) · Drilling.UI/Menu/Menus/CMenuReview.cs:1854 |
| 278 | inspectionPreview.Targets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy(point => point.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ToArray<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 278 | inspectionPreview.Targets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.DistinctBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 278 | inspectionPreview.Targets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT> | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.IEnumerable.OfType<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 278 | inspectionPreview.Targets .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT?> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.Select<Drilling.UI.Views.CSampleInspectionTarget, Drilling.Common.Review.ST_REVIEW_PLAN_POINT?>(System.Func<Drilling.UI.Views.CSampleInspectionTarget, Drilling.Common.Review.ST_REVIEW_PLAN_POINT?>) |
| 279 | FindPointByShotKey | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT? Drilling.UI.Menu.Menus.CMenuReview.FindPointByShotKey(Drilling.Common.Review.ST_REVIEW_PLAN?, string) · Drilling.UI/Menu/Menus/CMenuReview.cs:1854 |
| 296 | targetPoints .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .Select(group => new ST_REVIEW_SCOPE_TARGET(group.Key.HeadNo, group.Key.CellNo)) .ToArray | resolved | Drilling.UI.Menu.Menus.ST_REVIEW_SCOPE_TARGET[] System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_REVIEW_SCOPE_TARGET>.ToArray<Drilling.UI.Menu.Menus.ST_REVIEW_SCOPE_TARGET>() |
| 296 | targetPoints .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_REVIEW_SCOPE_TARGET> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>>.Select<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.UI.Menu.Menus.ST_REVIEW_SCOPE_TARGET>(System.Func<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.UI.Menu.Menus.ST_REVIEW_SCOPE_TARGET>) |
| 296 | targetPoints .GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int HeadNo, int CellNo), Drilling.Common.Review.ST_REVIEW_PLAN_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.GroupBy<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int HeadNo, int CellNo)>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int HeadNo, int CellNo)>) |
| 298 | new ST_REVIEW_SCOPE_TARGET | resolved | Drilling.UI.Menu.Menus.ST_REVIEW_SCOPE_TARGET.ST_REVIEW_SCOPE_TARGET(int, int) · Drilling.UI/Menu/Menus/CReviewGlassPreviewBuilder.cs:1865 |
| 302 | targetPoints.Select(point => point.CellNo).Where(cellNo => cellNo > 0).ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 302 | targetPoints.Select(point => point.CellNo).Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 302 | targetPoints.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, int>) |
| 304 | CReviewGlassPreviewBuilder.Build | resolved | Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_PREVIEW Drilling.UI.Menu.Menus.CReviewGlassPreviewBuilder.Build(Drilling.Common.Managers.ST_RECIPE_DEFINITION, int, int, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>?, bool, System.Collections.Generic.IReadOnlySet<int>?, Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_AXIS_INDICATOR?, System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_AXIS_INDICATOR>?, Drilling.Common.Review.EN_REVIEW_POINT_STATE, System.Collections.Generic.IReadOnlySet<string>?, bool, bool, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>?, Drilling.Common.Review.EN_REVIEW_CORRECTION_RULE?, System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_SCOPE_TARGET>?, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>?, int, int, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_HEAD_SCOPE>?, Drilling.Common.Review.ST_REVIEW_PLAN_POINT?, bool, bool, System.Collections.Generic.IReadOnlySet<int>?, System.Collections.Generic.IReadOnlySet<int>?, System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>?) · Drilling.UI/Menu/Menus/CReviewGlassPreviewBuilder.cs:31 |
| 312 | _reviewManager.GetHeadScopes | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 313 | targetPoints.FirstOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT? System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.FirstOrDefault<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 316 | LoadCoordinatePreviewSettings | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> Drilling.UI.Menu.Menus.CMenuReview.LoadCoordinatePreviewSettings() · Drilling.UI/Menu/Menus/CMenuReview.cs:595 |
| 317 | _sampleReviewViewerGlassCache.Clear | resolved | void System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.ST_REVIEW_GLASS_PREVIEW>.Clear() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateSampleInspectionPreviewCacheKey(request) |
| 265 | local-declaration | 지역 변수를 선언합니다: var key = "REVIEW_VIEWER&#124;" + CreateSampleInspectionPreviewCacheKey(request); |
| 265 | variable-initializer | 변수의 초기값을 지정합니다: key = "REVIEW_VIEWER&#124;" + CreateSampleInspectionPreviewCacheKey(request) |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sampleReviewViewerGlassCache.TryGetValue(key, out var cached) |
| 266 | if | 조건에 따라 분기합니다: if (_sampleReviewViewerGlassCache.TryGetValue(key, out var cached)) |
| 266 | return | 호출자에게 값 또는 제어를 반환합니다: return cached; |
| 268 | local-declaration | 지역 변수를 선언합니다: var plan = _lastAllPlan!; |
| 268 | variable-initializer | 변수의 초기값을 지정합니다: plan = _lastAllPlan! |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Mode.Trim().ToUpperInvariant() |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Mode.Trim() |
| 269 | local-declaration | 지역 변수를 선언합니다: var mode = request.Mode.Trim().ToUpperInvariant(); |
| 269 | variable-initializer | 변수의 초기값을 지정합니다: mode = request.Mode.Trim().ToUpperInvariant() |
| 270 | conditional-expression | 조건에 따라 결과식을 선택합니다: inspectionPreview.DisplayShots.Count > 0 ? inspectionPreview.DisplayShots : inspectionPreview.Targets |
| 270 | local-declaration | 지역 변수를 선언합니다: var displayTargets = inspectionPreview.DisplayShots.Count > 0 ? inspectionPreview.DisplayShots : inspectionPreview.Targets; |
| 270 | variable-initializer | 변수의 초기값을 지정합니다: displayTargets = inspectionPreview.DisplayShots.Count > 0 ? inspectionPreview.DisplayShots : inspectionPreview.Targets |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayTargets .Select(target => FindPointByShotKey(plan, target.ShotKey)) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayTargets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayTargets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy(point => point.ShotKey, StringComparer.OrdinalIgnoreCase) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayTargets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy(point => point.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 273 | local-declaration | 지역 변수를 선언합니다: var displayPoints = displayTargets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy(point => point.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray(); |
| 273 | variable-initializer | 변수의 초기값을 지정합니다: displayPoints = displayTargets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy(point => point.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindPointByShotKey(plan, target.ShotKey) |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPreview.Targets .Select(target => FindPointByShotKey(plan, target.ShotKey)) |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPreview.Targets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPreview.Targets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy(point => point.ShotKey, StringComparer.OrdinalIgnoreCase) |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: inspectionPreview.Targets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy(point => point.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 278 | local-declaration | 지역 변수를 선언합니다: var targetPoints = inspectionPreview.Targets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy(point => point.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray(); |
| 278 | variable-initializer | 변수의 초기값을 지정합니다: targetPoints = inspectionPreview.Targets .Select(target => FindPointByShotKey(plan, target.ShotKey)) .OfType<ST_REVIEW_PLAN_POINT>() .DistinctBy(point => point.ShotKey, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindPointByShotKey(plan, target.ShotKey) |
| 283 | local-declaration | 지역 변수를 선언합니다: var inspectionPoints = mode switch { "ALL SHOT" => [], "FINE" => displayPoints, _ => targetPoints }; |
| 283 | switch-expression | 값별 결과식을 선택합니다: mode switch { "ALL SHOT" => [], "FINE" => displayPoints, _ => targetPoints } |
| 283 | variable-initializer | 변수의 초기값을 지정합니다: inspectionPoints = mode switch { "ALL SHOT" => [], "FINE" => displayPoints, _ => targetPoints } |
| 289 | local-declaration | 지역 변수를 선언합니다: var inspectionRule = mode switch { "ROUGH" => EN_REVIEW_CORRECTION_RULE.Rough, "FINE" => EN_REVIEW_CORRECTION_RULE.Fine, _ => (EN_REVIEW_CORRECTION_RULE?)null }; |
| 289 | switch-expression | 값별 결과식을 선택합니다: mode switch { "ROUGH" => EN_REVIEW_CORRECTION_RULE.Rough, "FINE" => EN_REVIEW_CORRECTION_RULE.Fine, _ => (EN_REVIEW_CORRECTION_RULE?)null } |
| 289 | variable-initializer | 변수의 초기값을 지정합니다: inspectionRule = mode switch { "ROUGH" => EN_REVIEW_CORRECTION_RULE.Rough, "FINE" => EN_REVIEW_CORRECTION_RULE.Fine, _ => (EN_REVIEW_CORRECTION_RULE?)null } |
| 295 | conditional-expression | 조건에 따라 결과식을 선택합니다: mode == "ROUGH" ? targetPoints .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .Select(group => new ST_REVIEW_SCOPE_TARGET(group.Key.HeadNo, group.Key.CellNo)) .ToArray() : null |
| 295 | local-declaration | 지역 변수를 선언합니다: IReadOnlyList<ST_REVIEW_SCOPE_TARGET>? scopeTargets = mode == "ROUGH" ? targetPoints .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .Select(group => new ST_REVIEW_SCOPE_TARGET(group.Key.Head |
| 295 | variable-initializer | 변수의 초기값을 지정합니다: scopeTargets = mode == "ROUGH" ? targetPoints .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .Select(group => new ST_REVIEW_SCOPE_TARGET(group.Key.HeadNo, group.Key.CellNo)) .ToArray() : nul |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetPoints .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetPoints .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .Select(group => new ST_REVIEW_SCOPE_TARGET(group.Key.HeadNo, group.Key.CellNo)) |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetPoints .GroupBy(point => (point.HeadNo, CellNo: request.UseHeadCellScope ? point.CellNo : 0)) .Select(group => new ST_REVIEW_SCOPE_TARGET(group.Key.HeadNo, group.Key.CellNo)) .ToArray() |
| 297 | conditional-expression | 조건에 따라 결과식을 선택합니다: request.UseHeadCellScope ? point.CellNo : 0 |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_SCOPE_TARGET(group.Key.HeadNo, group.Key.CellNo) |
| 301 | conditional-expression | 조건에 따라 결과식을 선택합니다: mode is "ALL SHOT" or "SELECT SHOT" or "SELECT LINE" or "RESULT EDIT" ? targetPoints.Select(point => point.CellNo).Where(cellNo => cellNo > 0).ToHashSet() : null |
| 301 | local-declaration | 지역 변수를 선언합니다: IReadOnlySet<int>? filledCellNos = mode is "ALL SHOT" or "SELECT SHOT" or "SELECT LINE" or "RESULT EDIT" ? targetPoints.Select(point => point.CellNo).Where(cellNo => cellNo > 0).ToHashSet() : null; |
| 301 | variable-initializer | 변수의 초기값을 지정합니다: filledCellNos = mode is "ALL SHOT" or "SELECT SHOT" or "SELECT LINE" or "RESULT EDIT" ? targetPoints.Select(point => point.CellNo).Where(cellNo => cellNo > 0).ToHashSet() : null |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetPoints.Select(point => point.CellNo).Where(cellNo => cellNo > 0).ToHashSet() |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetPoints.Select(point => point.CellNo).Where(cellNo => cellNo > 0) |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetPoints.Select(point => point.CellNo) |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewGlassPreviewBuilder.Build( _lastRecipe!, plan.CellCount, showShotPoints: false, inspectionPoints: inspectionPoints, inspectionRule: inspectionRule, scopeTargets: scopeTargets, scopePoints: mode == "ROUGH" ? plan.P… |
| 304 | local-declaration | 지역 변수를 선언합니다: var glassPreview = CReviewGlassPreviewBuilder.Build( _lastRecipe!, plan.CellCount, showShotPoints: false, inspectionPoints: inspectionPoints, inspectionRule: inspectionRule, scopeTargets: scopeTargets, scopePoints: mode == "ROUGH" |
| 304 | variable-initializer | 변수의 초기값을 지정합니다: glassPreview = CReviewGlassPreviewBuilder.Build( _lastRecipe!, plan.CellCount, showShotPoints: false, inspectionPoints: inspectionPoints, inspectionRule: inspectionRule, scopeTargets: scopeTargets, scopePoints: mode == "ROUGH" ? p |
| 311 | conditional-expression | 조건에 따라 결과식을 선택합니다: mode == "ROUGH" ? plan.Points : null |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewManager.GetHeadScopes(_lastRecipe!) |
| 312 | conditional-expression | 조건에 따라 결과식을 선택합니다: mode == "ROUGH" ? _reviewManager.GetHeadScopes(_lastRecipe!) : null |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetPoints.FirstOrDefault() |
| 313 | conditional-expression | 조건에 따라 결과식을 선택합니다: mode == "ROUGH" ? targetPoints.FirstOrDefault() : null |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadCoordinatePreviewSettings() |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sampleReviewViewerGlassCache.Clear() |
| 317 | if | 조건에 따라 분기합니다: if (_sampleReviewViewerGlassCache.Count >= 16) |
| 318 | assignment | 값을 대상에 대입합니다: _sampleReviewViewerGlassCache[key] = glassPreview |
| 319 | return | 호출자에게 값 또는 제어를 반환합니다: return glassPreview; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetOrBuildSampleReviewViewerGlass"]
 N0["L266 if"]
 M -->|포함| N0
 N1["L283 switch-expression"]
 M -->|포함| N1
 N2["L289 switch-expression"]
 M -->|포함| N2
 N3["L317 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleReviewViewerShotRows` · L322–354

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:322–354](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L322-L354)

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
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:145–145](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L145-L145) | BuildSampleReviewViewerShotRows | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 328 | plan.GetCellPoints | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> Drilling.Common.Review.ST_REVIEW_PLAN.GetCellPoints(int) · Drilling.Common/Review/CReviewManager.cs:4191 |
| 330 | Math.Max | resolved | int System.Math.Max(int, int) |
| 332 | Enumerable.Range(0, rowCount).Select(rowIndex => { var start = rowIndex * columnCount; var count = Math.Min(columnCount, points.Count - start); var shots = points.Skip(start).Take(count).Select(point => { var active = activeShot is { } shot && shot.CellNo == point.CellNo && shot.ShotNo == point.ShotNo; return new ST_REVIEW_RUN_SHOT_ROW( point.ShotK… | resolved | Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW[] System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW>.ToArray<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW>() |
| 332 | Enumerable.Range(0, rowCount).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW>(System.Func<int, Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW>) |
| 332 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 335 | Math.Min | resolved | int System.Math.Min(int, int) |
| 336 | points.Skip(start).Take(count).Select(point => { var active = activeShot is { } shot && shot.CellNo == point.CellNo && shot.ShotNo == point.ShotNo; return new ST_REVIEW_RUN_SHOT_ROW( point.ShotKey, ToMatrixShotName(point), active ? "CURRENT" : ToRunShotDetail(point), active ? ToStateText(EN_REVIEW_POINT_STATE.Current) : ToRunShotState(point), activ… | resolved | Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_ROW[] System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_ROW>.ToArray<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_ROW>() |
| 336 | points.Skip(start).Take(count).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_ROW>) |
| 336 | points.Skip(start).Take | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Take<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(int) |
| 336 | points.Skip | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Skip<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(int) |
| 339 | new ST_REVIEW_RUN_SHOT_ROW | resolved | Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_ROW.ST_REVIEW_RUN_SHOT_ROW(string, string, string, string, bool, bool, bool, bool, Brush, string, Drilling.UI.Menu.CButtonCommand) · Drilling.UI/Menu/Menus/CMenuReview.cs:5708 |
| 341 | ToMatrixShotName | resolved | string Drilling.UI.Menu.Menus.CMenuReview.ToMatrixShotName(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.cs:2469 |
| 342 | ToRunShotDetail | resolved | string Drilling.UI.Menu.Menus.CMenuReview.ToRunShotDetail(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.cs:5470 |
| 343 | ToStateText | resolved | string Drilling.UI.Menu.Menus.CMenuReview.ToStateText(Drilling.Common.Review.EN_REVIEW_POINT_STATE) · Drilling.UI/Menu/Menus/CMenuReview.cs:2457 |
| 343 | ToRunShotState | resolved | string Drilling.UI.Menu.Menus.CMenuReview.ToRunShotState(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.cs:5486 |
| 345 | targetKeys.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<string>.Contains(string) |
| 347 | HasReviewLevelResult | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.HasReviewLevelResult(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.cs:5018 |
| 348 | GetReviewLevelBrush | resolved | Brush Drilling.UI.Menu.Menus.CMenuReview.GetReviewLevelBrush(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.cs:5026 |
| 352 | new ST_REVIEW_RUN_SHOT_MATRIX_ROW | resolved | Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW.ST_REVIEW_RUN_SHOT_MATRIX_ROW(int, System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_ROW>) · Drilling.UI/Menu/Menus/CMenuReview.cs:5817 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.GetCellPoints(cellNo) |
| 328 | local-declaration | 지역 변수를 선언합니다: var points = plan.GetCellPoints(cellNo); |
| 328 | variable-initializer | 변수의 초기값을 지정합니다: points = plan.GetCellPoints(cellNo) |
| 329 | if | 조건에 따라 분기합니다: if (points.Count == 0) |
| 329 | return | 호출자에게 값 또는 제어를 반환합니다: return []; |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, points[0].PixelCountX) |
| 330 | local-declaration | 지역 변수를 선언합니다: var columnCount = Math.Max(1, points[0].PixelCountX); |
| 330 | variable-initializer | 변수의 초기값을 지정합니다: columnCount = Math.Max(1, points[0].PixelCountX) |
| 331 | local-declaration | 지역 변수를 선언합니다: var rowCount = (points.Count + columnCount - 1) / columnCount; |
| 331 | variable-initializer | 변수의 초기값을 지정합니다: rowCount = (points.Count + columnCount - 1) / columnCount |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, rowCount) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, rowCount).Select(rowIndex => { var start = rowIndex * columnCount; var count = Math.Min(columnCount, points.Count - start); var shots = points.Skip(start).Take(count).Select(point => { var active = ac… |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, rowCount).Select(rowIndex => { var start = rowIndex * columnCount; var count = Math.Min(columnCount, points.Count - start); var shots = points.Skip(start).Take(count).Select(point => { var active = ac… |
| 332 | return | 호출자에게 값 또는 제어를 반환합니다: return Enumerable.Range(0, rowCount).Select(rowIndex => { var start = rowIndex * columnCount; var count = Math.Min(columnCount, points.Count - start); var shots = points.Skip(start).Take(count).Select(point => { var active = activ |
| 334 | local-declaration | 지역 변수를 선언합니다: var start = rowIndex * columnCount; |
| 334 | variable-initializer | 변수의 초기값을 지정합니다: start = rowIndex * columnCount |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(columnCount, points.Count - start) |
| 335 | local-declaration | 지역 변수를 선언합니다: var count = Math.Min(columnCount, points.Count - start); |
| 335 | variable-initializer | 변수의 초기값을 지정합니다: count = Math.Min(columnCount, points.Count - start) |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Skip(start).Take(count) |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Skip(start) |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Skip(start).Take(count).Select(point => { var active = activeShot is { } shot && shot.CellNo == point.CellNo && shot.ShotNo == point.ShotNo; return new ST_REVIEW_RUN_SHOT_ROW( point.ShotKey, ToMatrixShotName(point… |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Skip(start).Take(count).Select(point => { var active = activeShot is { } shot && shot.CellNo == point.CellNo && shot.ShotNo == point.ShotNo; return new ST_REVIEW_RUN_SHOT_ROW( point.ShotKey, ToMatrixShotName(point… |
| 336 | local-declaration | 지역 변수를 선언합니다: var shots = points.Skip(start).Take(count).Select(point => { var active = activeShot is { } shot && shot.CellNo == point.CellNo && shot.ShotNo == point.ShotNo; return new ST_REVIEW_RUN_SHOT_ROW( point.ShotKey, ToMatrixShotName(poi |
| 336 | variable-initializer | 변수의 초기값을 지정합니다: shots = points.Skip(start).Take(count).Select(point => { var active = activeShot is { } shot && shot.CellNo == point.CellNo && shot.ShotNo == point.ShotNo; return new ST_REVIEW_RUN_SHOT_ROW( point.ShotKey, ToMatrixShotName(point), |
| 338 | local-declaration | 지역 변수를 선언합니다: var active = activeShot is { } shot && shot.CellNo == point.CellNo && shot.ShotNo == point.ShotNo; |
| 338 | variable-initializer | 변수의 초기값을 지정합니다: active = activeShot is { } shot && shot.CellNo == point.CellNo && shot.ShotNo == point.ShotNo |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_RUN_SHOT_ROW( point.ShotKey, ToMatrixShotName(point), active ? "CURRENT" : ToRunShotDetail(point), active ? ToStateText(EN_REVIEW_POINT_STATE.Current) : ToRunShotState(point), active &#124;&#124; point.State == EN_RE… |
| 339 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_REVIEW_RUN_SHOT_ROW( point.ShotKey, ToMatrixShotName(point), active ? "CURRENT" : ToRunShotDetail(point), active ? ToStateText(EN_REVIEW_POINT_STATE.Current) : ToRunShotState(point), active &#124;&#124; point.State == EN_REVIE |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMatrixShotName(point) |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToRunShotDetail(point) |
| 342 | conditional-expression | 조건에 따라 결과식을 선택합니다: active ? "CURRENT" : ToRunShotDetail(point) |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToStateText(EN_REVIEW_POINT_STATE.Current) |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToRunShotState(point) |
| 343 | conditional-expression | 조건에 따라 결과식을 선택합니다: active ? ToStateText(EN_REVIEW_POINT_STATE.Current) : ToRunShotState(point) |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targetKeys.Contains(point.ShotKey) |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasReviewLevelResult(point) |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetReviewLevelBrush(point) |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_RUN_SHOT_MATRIX_ROW(rowIndex + 1, shots) |
| 352 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_REVIEW_RUN_SHOT_MATRIX_ROW(rowIndex + 1, shots); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildSampleReviewViewerShotRows"]
 N0["L329 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleRoughInspectionPreview` · L356–388

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:356–388](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L356-L388)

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
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L103-L103) | BuildSampleRoughInspectionPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 359 | request.HeadNos.Where(head => head is >= 1 and <= 8).Distinct().Order().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 359 | request.HeadNos.Where(head => head is >= 1 and <= 8).Distinct().Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 359 | request.HeadNos.Where(head => head is >= 1 and <= 8).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 359 | request.HeadNos.Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 360 | selectedHeads.ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 361 | TargetCache.GetValue | resolved | Drilling.UI.Menu.Menus.CMenuReview.SampleTargets System.Runtime.CompilerServices.ConditionalWeakTable<Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.UI.Menu.Menus.CMenuReview.SampleTargets>.GetValue(Drilling.Common.Review.ST_REVIEW_PLAN, System.Runtime.CompilerServices.ConditionalWeakTable<Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.UI.Menu.Menus.CMenuReview.SampleTargets>.CreateValueCallback) |
| 361 | new | resolved | Drilling.UI.Menu.Menus.CMenuReview.SampleTargets.SampleTargets(System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:177 |
| 363 | new List<CSampleInspectionTarget> | resolved | System.Collections.Generic.List<Drilling.UI.Views.CSampleInspectionTarget>.List() |
| 364 | new Dictionary<(int HeadNo, int CellNo), CSampleInspectionTarget> | resolved | System.Collections.Generic.Dictionary<(int HeadNo, int CellNo), Drilling.UI.Views.CSampleInspectionTarget>.Dictionary() |
| 365 | request.RoughRepresentativeShotKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 366 | new Dictionary<string, CSampleInspectionTarget> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CSampleInspectionTarget>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 371 | headSet.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 372 | candidates.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CSampleInspectionTarget>.Add(Drilling.UI.Views.CSampleInspectionTarget) |
| 373 | representatives.TryAdd | resolved | bool System.Collections.Generic.Dictionary<(int HeadNo, int CellNo), Drilling.UI.Views.CSampleInspectionTarget>.TryAdd((int HeadNo, int CellNo), Drilling.UI.Views.CSampleInspectionTarget) |
| 373 | Group | resolved | (int, int) Group(Drilling.UI.Views.CSampleInspectionTarget) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:367 |
| 374 | requested.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 374 | overrides.TryAdd | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CSampleInspectionTarget>.TryAdd(string, Drilling.UI.Views.CSampleInspectionTarget) |
| 377 | overrides.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CSampleInspectionTarget>.TryGetValue(string, out Drilling.UI.Views.CSampleInspectionTarget) |
| 377 | Group | resolved | (int, int) Group(Drilling.UI.Views.CSampleInspectionTarget) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:367 |
| 378 | representatives.OrderBy(pair => pair.Key.HeadNo).ThenBy(pair => pair.Key.CellNo) .Select(pair => pair.Value).ToArray | resolved | Drilling.UI.Views.CSampleInspectionTarget[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.ToArray<Drilling.UI.Views.CSampleInspectionTarget>() |
| 378 | representatives.OrderBy(pair => pair.Key.HeadNo).ThenBy(pair => pair.Key.CellNo) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<(int HeadNo, int CellNo), Drilling.UI.Views.CSampleInspectionTarget>>.Select<System.Collections.Generic.KeyValuePair<(int HeadNo, int CellNo), Drilling.UI.Views.CSampleInspectionTarget>, Drilling.UI.Views.CSampleInspectionTarget>(System.Func<System.Collections.Generic.KeyValuePair<(int HeadNo, int CellNo), Drilling.UI.Views.CSampleInspectionTarget>, Drilling.UI.Views.CSampleInspectionTarget>) |
| 378 | representatives.OrderBy(pair => pair.Key.HeadNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<System.Collections.Generic.KeyValuePair<(int HeadNo, int CellNo), Drilling.UI.Views.CSampleInspectionTarget>> System.Linq.IOrderedEnumerable<System.Collections.Generic.KeyValuePair<(int HeadNo, int CellNo), Drilling.UI.Views.CSampleInspectionTarget>>.ThenBy<System.Collections.Generic.KeyValuePair<(int HeadNo, int CellNo), Drilling.UI.Views.CSampleInspectionTarget>, int>(System.Func<System.Collections.Generic.KeyValuePair<(int HeadNo, int CellNo), Drilling.UI.Views.CSampleInspectionTarget>, int>) |
| 378 | representatives.OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Collections.Generic.KeyValuePair<(int HeadNo, int CellNo), Drilling.UI.Views.CSampleInspectionTarget>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<(int HeadNo, int CellNo), Drilling.UI.Views.CSampleInspectionTarget>>.OrderBy<System.Collections.Generic.KeyValuePair<(int HeadNo, int CellNo), Drilling.UI.Views.CSampleInspectionTarget>, int>(System.Func<System.Collections.Generic.KeyValuePair<(int HeadNo, int CellNo), Drilling.UI.Views.CSampleInspectionTarget>, int>) |
| 380 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 380 | selectedHeads.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<int>.Select<int, string>(System.Func<int, string>) |
| 381 | new | resolved | Drilling.UI.Views.CSampleInspectionPreview.CSampleInspectionPreview(ImageSource?, ImageSource?, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel>, string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:85 |
| 386 | candidates.ToArray | resolved | Drilling.UI.Views.CSampleInspectionTarget[] System.Collections.Generic.List<Drilling.UI.Views.CSampleInspectionTarget>.ToArray() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.HeadNos.Where(head => head is >= 1 and <= 8).Distinct().Order().ToArray() |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.HeadNos.Where(head => head is >= 1 and <= 8).Distinct().Order() |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.HeadNos.Where(head => head is >= 1 and <= 8).Distinct() |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.HeadNos.Where(head => head is >= 1 and <= 8) |
| 359 | local-declaration | 지역 변수를 선언합니다: var selectedHeads = request.HeadNos.Where(head => head is >= 1 and <= 8).Distinct().Order().ToArray(); |
| 359 | variable-initializer | 변수의 초기값을 지정합니다: selectedHeads = request.HeadNos.Where(head => head is >= 1 and <= 8).Distinct().Order().ToArray() |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedHeads.ToHashSet() |
| 360 | local-declaration | 지역 변수를 선언합니다: var headSet = selectedHeads.ToHashSet(); |
| 360 | variable-initializer | 변수의 초기값을 지정합니다: headSet = selectedHeads.ToHashSet() |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TargetCache.GetValue(plan, static p => new(p.Points)) |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(p.Points) |
| 361 | local-declaration | 지역 변수를 선언합니다: var index = TargetCache.GetValue(plan, static p => new(p.Points)); |
| 361 | variable-initializer | 변수의 초기값을 지정합니다: index = TargetCache.GetValue(plan, static p => new(p.Points)) |
| 362 | local-declaration | 지역 변수를 선언합니다: var labels = index.Display.Value; |
| 362 | variable-initializer | 변수의 초기값을 지정합니다: labels = index.Display.Value |
| 363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<CSampleInspectionTarget>() |
| 363 | local-declaration | 지역 변수를 선언합니다: var candidates = new List<CSampleInspectionTarget>(); |
| 363 | variable-initializer | 변수의 초기값을 지정합니다: candidates = new List<CSampleInspectionTarget>() |
| 364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<(int HeadNo, int CellNo), CSampleInspectionTarget>() |
| 364 | local-declaration | 지역 변수를 선언합니다: var representatives = new Dictionary<(int HeadNo, int CellNo), CSampleInspectionTarget>(); |
| 364 | variable-initializer | 변수의 초기값을 지정합니다: representatives = new Dictionary<(int HeadNo, int CellNo), CSampleInspectionTarget>() |
| 365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.RoughRepresentativeShotKeys.ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 365 | local-declaration | 지역 변수를 선언합니다: var requested = request.RoughRepresentativeShotKeys.ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 365 | variable-initializer | 변수의 초기값을 지정합니다: requested = request.RoughRepresentativeShotKeys.ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, CSampleInspectionTarget>(StringComparer.OrdinalIgnoreCase) |
| 366 | local-declaration | 지역 변수를 선언합니다: var overrides = new Dictionary<string, CSampleInspectionTarget>(StringComparer.OrdinalIgnoreCase); |
| 366 | variable-initializer | 변수의 초기값을 지정합니다: overrides = new Dictionary<string, CSampleInspectionTarget>(StringComparer.OrdinalIgnoreCase) |
| 368 | foreach | 컬렉션 요소를 순회합니다: foreach (var i in index.Ordered.Value) |
| 370 | local-declaration | 지역 변수를 선언합니다: var target = labels[i]; |
| 370 | variable-initializer | 변수의 초기값을 지정합니다: target = labels[i] |
| 371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headSet.Contains(target.HeadNo) |
| 371 | continue | 다음 반복으로 진행합니다: continue; |
| 371 | if | 조건에 따라 분기합니다: if (!headSet.Contains(target.HeadNo)) |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Add(target) |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: representatives.TryAdd(Group(target), target) |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Group(target) |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requested.Contains(target.ShotKey) |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: overrides.TryAdd(target.ShotKey, target) |
| 374 | if | 조건에 따라 분기합니다: if (requested.Contains(target.ShotKey)) |
| 376 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in request.RoughRepresentativeShotKeys) |
| 377 | assignment | 값을 대상에 대입합니다: representatives[Group(target)] = target |
| 377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: overrides.TryGetValue(key, out var target) |
| 377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Group(target) |
| 377 | if | 조건에 따라 분기합니다: if (overrides.TryGetValue(key, out var target)) |
| 378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: representatives.OrderBy(pair => pair.Key.HeadNo).ThenBy(pair => pair.Key.CellNo) |
| 378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: representatives.OrderBy(pair => pair.Key.HeadNo) |
| 378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: representatives.OrderBy(pair => pair.Key.HeadNo).ThenBy(pair => pair.Key.CellNo) .Select(pair => pair.Value).ToArray() |
| 378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: representatives.OrderBy(pair => pair.Key.HeadNo).ThenBy(pair => pair.Key.CellNo) .Select(pair => pair.Value) |
| 378 | local-declaration | 지역 변수를 선언합니다: var targets = representatives.OrderBy(pair => pair.Key.HeadNo).ThenBy(pair => pair.Key.CellNo) .Select(pair => pair.Value).ToArray(); |
| 378 | variable-initializer | 변수의 초기값을 지정합니다: targets = representatives.OrderBy(pair => pair.Key.HeadNo).ThenBy(pair => pair.Key.CellNo) .Select(pair => pair.Value).ToArray() |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", selectedHeads.Select(head => $"H{head:00}")) |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedHeads.Select(head => $"H{head:00}") |
| 380 | local-declaration | 지역 변수를 선언합니다: var heads = string.Join(", ", selectedHeads.Select(head => $"H{head:00}")); |
| 380 | variable-initializer | 변수의 초기값을 지정합니다: heads = string.Join(", ", selectedHeads.Select(head => $"H{head:00}")) |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(null, null, [], $"ROUGH · {(heads.Length == 0 ? "HEAD 선택 없음" : heads)} · {(request.UseHeadCellScope ? "HEAD + CELL" : "HEAD")} · 검사 대상 {targets.Length:N0}개") { Targets = targets, DisplayShots = targets, SelectableSho… |
| 381 | return | 호출자에게 값 또는 제어를 반환합니다: return new(null, null, [], $"ROUGH · {(heads.Length == 0 ? "HEAD 선택 없음" : heads)} · {(request.UseHeadCellScope ? "HEAD + CELL" : "HEAD")} · 검사 대상 {targets.Length:N0}개") { Targets = targets, DisplayShots = targets, SelectableShots  |
| 382 | conditional-expression | 조건에 따라 결과식을 선택합니다: heads.Length == 0 ? "HEAD 선택 없음" : heads |
| 382 | conditional-expression | 조건에 따라 결과식을 선택합니다: request.UseHeadCellScope ? "HEAD + CELL" : "HEAD" |
| 384 | assignment | 값을 대상에 대입합니다: Targets = targets |
| 385 | assignment | 값을 대상에 대입합니다: DisplayShots = targets |
| 386 | assignment | 값을 대상에 대입합니다: SelectableShots = candidates.ToArray() |
| 386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.ToArray() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildSampleRoughInspectionPreview"]
 N0["L368 foreach"]
 M -->|포함| N0
 N1["L371 if"]
 N0 -->|포함| N1
 N2["L374 if"]
 N0 -->|포함| N2
 N3["L376 foreach"]
 M -->|포함| N3
 N4["L377 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Group` · L367–367

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:367–367](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L367-L367)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (int, int) Group(Drilling.UI.Views.CSampleInspectionTarget) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | (int, int) |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:125:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.UI.Views.CSampleInspectionTarget | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:373–373](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L373-L373) | Group | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:377–377](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L377-L377) | Group | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 367 | conditional-expression | 조건에 따라 결과식을 선택합니다: request.UseHeadCellScope ? target.CellNo : 0 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleFineInspectionPreview` · L390–415

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:390–415](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L390-L415)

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
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L104-L104) | BuildSampleFineInspectionPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 394 | CReviewRulePlanBuilder.Build | resolved | Drilling.Common.Review.ST_REVIEW_RULE_PLAN Drilling.Common.Review.CReviewRulePlanBuilder.Build(Drilling.Common.Review.ST_REVIEW_PLAN, Drilling.Common.Review.ST_REVIEW_RULE_CONFIGURATION) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:5 |
| 394 | new | resolved | Drilling.Common.Review.ST_REVIEW_RULE_CONFIGURATION.ST_REVIEW_RULE_CONFIGURATION(Drilling.Common.Review.EN_REVIEW_CORRECTION_RULE, Drilling.Common.Review.EN_REVIEW_CORRECTION_SCOPE, int, string, Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE, int) · Drilling.Common/Review/CReviewRulePlanBuilder.cs:546 |
| 402 | CSampleInspectionPreview.Empty | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Views.CSampleInspectionPreview.Empty(string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:95 |
| 403 | selection.ShotKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 404 | plan.Points.Where(point => selectedKeys.Contains(point.ShotKey)).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ToArray<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 404 | plan.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Where<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 404 | selectedKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 405 | displayPoints.Select(ToSampleTarget).ToArray | resolved | Drilling.UI.Views.CSampleInspectionTarget[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.ToArray<Drilling.UI.Views.CSampleInspectionTarget>() |
| 405 | displayPoints.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Views.CSampleInspectionTarget>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Views.CSampleInspectionTarget>) |
| 406 | displayShots.Where((_, i) => IsSampleReviewTarget(displayPoints[i])).ToArray | resolved | Drilling.UI.Views.CSampleInspectionTarget[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.ToArray<Drilling.UI.Views.CSampleInspectionTarget>() |
| 406 | displayShots.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.Where<Drilling.UI.Views.CSampleInspectionTarget>(System.Func<Drilling.UI.Views.CSampleInspectionTarget, int, bool>) |
| 406 | IsSampleReviewTarget | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.IsSampleReviewTarget(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:417 |
| 407 | request.InspectionMethod.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 408 | displayPoints.Select(point => (point.CellNo, Y: Math.Round(point.DesignY, 6))).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<(int CellNo, double Y)>.Count<(int CellNo, double Y)>() |
| 408 | displayPoints.Select(point => (point.CellNo, Y: Math.Round(point.DesignY, 6))).Distinct | resolved | System.Collections.Generic.IEnumerable<(int CellNo, double Y)> System.Collections.Generic.IEnumerable<(int CellNo, double Y)>.Distinct<(int CellNo, double Y)>() |
| 408 | displayPoints.Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, double Y)> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int CellNo, double Y)>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int CellNo, double Y)>) |
| 408 | Math.Round | resolved | double System.Math.Round(double, int) |
| 409 | new | resolved | Drilling.UI.Views.CSampleInspectionPreview.CSampleInspectionPreview(ImageSource?, ImageSource?, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel>, string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:85 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 393 | conditional-expression | 조건에 따라 결과식을 선택합니다: request.FineLineCount is 1 or 3 or 5 or 7 ? request.FineLineCount : 1 |
| 393 | local-declaration | 지역 변수를 선언합니다: var lineCount = request.FineLineCount is 1 or 3 or 5 or 7 ? request.FineLineCount : 1; |
| 393 | variable-initializer | 변수의 초기값을 지정합니다: lineCount = request.FineLineCount is 1 or 3 or 5 or 7 ? request.FineLineCount : 1 |
| 394 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewRulePlanBuilder.Build(plan, new( EN_REVIEW_CORRECTION_RULE.Fine, EN_REVIEW_CORRECTION_SCOPE.HeadCell, request.BeamNo, "", EN_REVIEW_REFERENCE_LINE.First, lineCount)) |
| 394 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new( EN_REVIEW_CORRECTION_RULE.Fine, EN_REVIEW_CORRECTION_SCOPE.HeadCell, request.BeamNo, "", EN_REVIEW_REFERENCE_LINE.First, lineCount) |
| 394 | local-declaration | 지역 변수를 선언합니다: var selection = CReviewRulePlanBuilder.Build(plan, new( EN_REVIEW_CORRECTION_RULE.Fine, EN_REVIEW_CORRECTION_SCOPE.HeadCell, request.BeamNo, "", EN_REVIEW_REFERENCE_LINE.First, lineCount)); |
| 394 | variable-initializer | 변수의 초기값을 지정합니다: selection = CReviewRulePlanBuilder.Build(plan, new( EN_REVIEW_CORRECTION_RULE.Fine, EN_REVIEW_CORRECTION_SCOPE.HeadCell, request.BeamNo, "", EN_REVIEW_REFERENCE_LINE.First, lineCount)) |
| 401 | if | 조건에 따라 분기합니다: if (selection.ValidationMessage.Length > 0) |
| 402 | assignment | 값을 대상에 대입합니다: ValidationMessage = selection.ValidationMessage |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CSampleInspectionPreview.Empty(selection.ValidationMessage) |
| 402 | return | 호출자에게 값 또는 제어를 반환합니다: return CSampleInspectionPreview.Empty(selection.ValidationMessage) with { ValidationMessage = selection.ValidationMessage }; |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selection.ShotKeys.ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 403 | local-declaration | 지역 변수를 선언합니다: var selectedKeys = selection.ShotKeys.ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 403 | variable-initializer | 변수의 초기값을 지정합니다: selectedKeys = selection.ShotKeys.ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(point => selectedKeys.Contains(point.ShotKey)).ToArray() |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(point => selectedKeys.Contains(point.ShotKey)) |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedKeys.Contains(point.ShotKey) |
| 404 | local-declaration | 지역 변수를 선언합니다: var displayPoints = plan.Points.Where(point => selectedKeys.Contains(point.ShotKey)).ToArray(); |
| 404 | variable-initializer | 변수의 초기값을 지정합니다: displayPoints = plan.Points.Where(point => selectedKeys.Contains(point.ShotKey)).ToArray() |
| 405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayPoints.Select(ToSampleTarget).ToArray() |
| 405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayPoints.Select(ToSampleTarget) |
| 405 | local-declaration | 지역 변수를 선언합니다: var displayShots = displayPoints.Select(ToSampleTarget).ToArray(); |
| 405 | variable-initializer | 변수의 초기값을 지정합니다: displayShots = displayPoints.Select(ToSampleTarget).ToArray() |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayShots.Where((_, i) => IsSampleReviewTarget(displayPoints[i])).ToArray() |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayShots.Where((_, i) => IsSampleReviewTarget(displayPoints[i])) |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsSampleReviewTarget(displayPoints[i]) |
| 406 | local-declaration | 지역 변수를 선언합니다: var targets = displayShots.Where((_, i) => IsSampleReviewTarget(displayPoints[i])).ToArray(); |
| 406 | variable-initializer | 변수의 초기값을 지정합니다: targets = displayShots.Where((_, i) => IsSampleReviewTarget(displayPoints[i])).ToArray() |
| 407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.InspectionMethod.Equals("FLYING", StringComparison.OrdinalIgnoreCase) |
| 407 | conditional-expression | 조건에 따라 결과식을 선택합니다: request.InspectionMethod.Equals("FLYING", StringComparison.OrdinalIgnoreCase) ? "FLYING" : "P2P" |
| 407 | local-declaration | 지역 변수를 선언합니다: var method = request.InspectionMethod.Equals("FLYING", StringComparison.OrdinalIgnoreCase) ? "FLYING" : "P2P"; |
| 407 | variable-initializer | 변수의 초기값을 지정합니다: method = request.InspectionMethod.Equals("FLYING", StringComparison.OrdinalIgnoreCase) ? "FLYING" : "P2P" |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayPoints.Select(point => (point.CellNo, Y: Math.Round(point.DesignY, 6))).Distinct().Count() |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayPoints.Select(point => (point.CellNo, Y: Math.Round(point.DesignY, 6))).Distinct() |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayPoints.Select(point => (point.CellNo, Y: Math.Round(point.DesignY, 6))) |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Round(point.DesignY, 6) |
| 408 | local-declaration | 지역 변수를 선언합니다: var inspectionLines = displayPoints.Select(point => (point.CellNo, Y: Math.Round(point.DesignY, 6))).Distinct().Count(); |
| 408 | variable-initializer | 변수의 초기값을 지정합니다: inspectionLines = displayPoints.Select(point => (point.CellNo, Y: Math.Round(point.DesignY, 6))).Distinct().Count() |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(null, null, [], $"FINE · {lineCount} LINE · {method} · Beam {request.BeamNo} · 검사 Line {inspectionLines:N0}개") { Targets = targets, DisplayShots = displayShots } |
| 409 | return | 호출자에게 값 또는 제어를 반환합니다: return new(null, null, [], $"FINE · {lineCount} LINE · {method} · Beam {request.BeamNo} · 검사 Line {inspectionLines:N0}개") { Targets = targets, DisplayShots = displayShots }; |
| 412 | assignment | 값을 대상에 대입합니다: Targets = targets |
| 413 | assignment | 값을 대상에 대입합니다: DisplayShots = displayShots |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildSampleFineInspectionPreview"]
 N0["L401 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsSampleReviewTarget` · L417–418

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:417–418](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L417-L418)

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
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:188–188](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L188-L188) | IsSampleReviewTarget | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:209–209](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L209-L209) | IsSampleReviewTarget | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:406–406](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L406-L406) | IsSampleReviewTarget | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L45-L45) | IsSampleReviewTarget | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:244–244](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L244-L244) | IsSampleReviewTarget | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 418 | IsReviewPointExcluded | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.IsReviewPointExcluded(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.cs:5487 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 418 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsReviewPointExcluded(point) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToSampleTarget` · L420–424

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:420–424](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs#L420-L424)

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
| 420 | new | resolved | Drilling.UI.Views.CSampleInspectionTarget.CSampleInspectionTarget(string, int, int, string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:67 |
| 424 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new( point.ShotKey, point.HeadNo, point.CellNo, CReviewShotNameFormatter.ToMatrixName(point.ShotNo, point.PixelCountX)) |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(point.ShotNo, point.PixelCountX) |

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
