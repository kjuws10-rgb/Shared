# Drilling.UI/Menu/Menus/CMenuCorrection.SampleOffsetHistory.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 1ae1e0ec14397888be6f3d084c575f7c210c34af |
| 원본 SHA256 | a782dc8bf8302a9b44f3b7bfeda2878dc3e9f3972945864ca3e774f4790e7861 |
| 파일 분류 | code |
| 원본 크기/행 | 2,782 bytes / 52 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMenuCorrection.SampleOffsetHistory.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/1bd2020a56264eae175d.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CMenuCorrection | ClassDeclaration | 6–52 | CMenuCorrection |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| ExecuteSampleOffsetInit | MethodDeclaration | L8–51 | System.Threading.Tasks.Task<bool> Drilling.UI.Menu.Menus.CMenuCorrection.ExecuteSampleOffsetInit(System.Func<string, string, bool>?) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `ExecuteSampleOffsetInit` · L8–51

[Drilling.UI/Menu/Menus/CMenuCorrection.SampleOffsetHistory.cs:8–51](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMenuCorrection.SampleOffsetHistory.cs#L8-L51)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<bool> Drilling.UI.Menu.Menus.CMenuCorrection.ExecuteSampleOffsetInit(System.Func<string, string, bool>?) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<bool> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuCorrection.SampleOffsetHistory.cs:96:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| confirm | System.Func<string, string, bool>? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:435–435](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L435-L435) | ExecuteSampleOffsetInit | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 11 | SetReviewOperationRunning | resolved | void Drilling.UI.Menu.Menus.CMenuCorrection.SetReviewOperationRunning(bool) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:544 |
| 12 | ExecuteCommand.NotifyCanExecuteChanged | resolved | void Drilling.UI.Menu.CButtonCommand.NotifyCanExecuteChanged() · Drilling.UI/Menu/CButtonCommand.cs:24 |
| 15 | LoadSelectedOutputViewerRecipe | resolved | System.Threading.Tasks.Task<Drilling.Common.Managers.ST_RECIPE_DEFINITION?> Drilling.UI.Menu.Menus.CMenuCorrection.LoadSelectedOutputViewerRecipe(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:915 |
| 16 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 17 | _reviewOffsetFile.LoadLatest | candidate | OverloadResolutionFailure |
| 18 | Task.Run | candidate | OverloadResolutionFailure |
| 20 | _reviewManager.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 22 | basis.Rows.Select(row => (Cell: row.CellId, Shot: NormalizeReviewOffsetShotId(row.ShotId))) .Concat(plan.Points.Select(point => (Cell: point.CellNo, Shot: FormatReviewShotName(point)))) .Distinct().OrderBy(key => key.Cell).ThenBy(key => key.Shot, StringComparer.Ordinal) .Select(key => new ST_REVIEW_OFFSET_ROW(key.Cell, key.Shot, 0, 0) { IsDesignCoo… | unresolved | None |
| 22 | basis.Rows.Select(row => (Cell: row.CellId, Shot: NormalizeReviewOffsetShotId(row.ShotId))) .Concat(plan.Points.Select(point => (Cell: point.CellNo, Shot: FormatReviewShotName(point)))) .Distinct().OrderBy(key => key.Cell).ThenBy(key => key.Shot, StringComparer.Ordinal) .Select | unresolved | None |
| 22 | basis.Rows.Select(row => (Cell: row.CellId, Shot: NormalizeReviewOffsetShotId(row.ShotId))) .Concat(plan.Points.Select(point => (Cell: point.CellNo, Shot: FormatReviewShotName(point)))) .Distinct().OrderBy(key => key.Cell).ThenBy | unresolved | None |
| 22 | basis.Rows.Select(row => (Cell: row.CellId, Shot: NormalizeReviewOffsetShotId(row.ShotId))) .Concat(plan.Points.Select(point => (Cell: point.CellNo, Shot: FormatReviewShotName(point)))) .Distinct().OrderBy | unresolved | None |
| 22 | basis.Rows.Select(row => (Cell: row.CellId, Shot: NormalizeReviewOffsetShotId(row.ShotId))) .Concat(plan.Points.Select(point => (Cell: point.CellNo, Shot: FormatReviewShotName(point)))) .Distinct | unresolved | None |
| 22 | basis.Rows.Select(row => (Cell: row.CellId, Shot: NormalizeReviewOffsetShotId(row.ShotId))) .Concat | unresolved | None |
| 22 | basis.Rows.Select | unresolved | None |
| 22 | NormalizeReviewOffsetShotId | candidate | OverloadResolutionFailure |
| 23 | plan.Points.Select | resolved | System.Collections.Generic.IEnumerable<(int Cell, string Shot)> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Select<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int Cell, string Shot)>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, (int Cell, string Shot)>) |
| 23 | FormatReviewShotName | resolved | string Drilling.UI.Menu.Menus.CMenuCorrection.FormatReviewShotName(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:2635 |
| 25 | new ST_REVIEW_OFFSET_ROW | candidate | OverloadResolutionFailure |
| 32 | CRecipeConfirmDialog.ShowConfirmation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | confirm | resolved · 동적 구현 선택 가능 | bool System.Func<string, string, bool>.Invoke(string, string) |
| 36 | LoadSelectedOutputViewerRecipe | resolved | System.Threading.Tasks.Task<Drilling.Common.Managers.ST_RECIPE_DEFINITION?> Drilling.UI.Menu.Menus.CMenuCorrection.LoadSelectedOutputViewerRecipe(System.Threading.CancellationToken, bool) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:915 |
| 37 | recipe.Id.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 38 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 40 | _reviewOffsetFile.SaveNewIfLatestUnchanged | candidate | OverloadResolutionFailure |
| 41 | .Station().InvalidatePreparedReviewOffset | resolved | void Drilling.Common.Station.CStationManager.InvalidatePreparedReviewOffset() · Drilling.Common/Station/CStationManager.cs:117 |
| 41 | .Station | resolved | Drilling.Common.Station.CStationManager Drilling.Common.Managers.CManager.Station() · Drilling.Common/Managers/CManager.cs:330 |
| 42 | ObserveSharedReviewInitialization | candidate | OverloadResolutionFailure |
| 43 | _statusReporter | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 48 | SetReviewOperationRunning | resolved | void Drilling.UI.Menu.Menus.CMenuCorrection.SetReviewOperationRunning(bool) · Drilling.UI/Menu/Menus/CMenuCorrection.cs:544 |
| 49 | ExecuteCommand.NotifyCanExecuteChanged | resolved | void Drilling.UI.Menu.CButtonCommand.NotifyCanExecuteChanged() · Drilling.UI/Menu/CButtonCommand.cs:24 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | if | 조건에 따라 분기합니다: if (_isReviewOperationRunning) |
| 10 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetReviewOperationRunning(true) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteCommand.NotifyCanExecuteChanged() |
| 13 | try | 예외 처리 범위입니다: try |
| 15 | await | 비동기 완료를 기다립니다: await LoadSelectedOutputViewerRecipe(CancellationToken.None, fallbackToFirst: false) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadSelectedOutputViewerRecipe(CancellationToken.None, fallbackToFirst: false) |
| 15 | local-declaration | 지역 변수를 선언합니다: var recipe = await LoadSelectedOutputViewerRecipe(CancellationToken.None, fallbackToFirst: false) ?? throw new InvalidOperationException("현재 선택된 레시피가 없습니다."); |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: recipe = await LoadSelectedOutputViewerRecipe(CancellationToken.None, fallbackToFirst: false) ?? throw new InvalidOperationException("현재 선택된 레시피가 없습니다.") |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 선택된 레시피가 없습니다.") |
| 16 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 선택된 레시피가 없습니다.") |
| 17 | await | 비동기 완료를 기다립니다: await _reviewOffsetFile.LoadLatest(recipe.Id) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewOffsetFile.LoadLatest(recipe.Id) |
| 17 | local-declaration | 지역 변수를 선언합니다: var basis = await _reviewOffsetFile.LoadLatest(recipe.Id); |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: basis = await _reviewOffsetFile.LoadLatest(recipe.Id) |
| 18 | await | 비동기 완료를 기다립니다: await Task.Run(() => { var plan = _reviewManager.CreateAllPlan(recipe, 1); if (plan.Points.Count == 0) throw new InvalidOperationException("초기화할 SHOT이 없습니다."); return basis.Rows.Select(row => (Cell: row.CellId, Shot: NormalizeRevi |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => { var plan = _reviewManager.CreateAllPlan(recipe, 1); if (plan.Points.Count == 0) throw new InvalidOperationException("초기화할 SHOT이 없습니다."); return basis.Rows.Select(row => (Cell: row.CellId, Shot: Normalize… |
| 18 | local-declaration | 지역 변수를 선언합니다: var rows = await Task.Run(() => { var plan = _reviewManager.CreateAllPlan(recipe, 1); if (plan.Points.Count == 0) throw new InvalidOperationException("초기화할 SHOT이 없습니다."); return basis.Rows.Select(row => (Cell: row.CellId, Shot: No |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: rows = await Task.Run(() => { var plan = _reviewManager.CreateAllPlan(recipe, 1); if (plan.Points.Count == 0) throw new InvalidOperationException("초기화할 SHOT이 없습니다."); return basis.Rows.Select(row => (Cell: row.CellId, Shot: Normal |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewManager.CreateAllPlan(recipe, 1) |
| 20 | local-declaration | 지역 변수를 선언합니다: var plan = _reviewManager.CreateAllPlan(recipe, 1); |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: plan = _reviewManager.CreateAllPlan(recipe, 1) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("초기화할 SHOT이 없습니다.") |
| 21 | if | 조건에 따라 분기합니다: if (plan.Points.Count == 0) |
| 21 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("초기화할 SHOT이 없습니다."); |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basis.Rows.Select(row => (Cell: row.CellId, Shot: NormalizeReviewOffsetShotId(row.ShotId))) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeReviewOffsetShotId(row.ShotId) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basis.Rows.Select(row => (Cell: row.CellId, Shot: NormalizeReviewOffsetShotId(row.ShotId))) .Concat(plan.Points.Select(point => (Cell: point.CellNo, Shot: FormatReviewShotName(point)))) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basis.Rows.Select(row => (Cell: row.CellId, Shot: NormalizeReviewOffsetShotId(row.ShotId))) .Concat(plan.Points.Select(point => (Cell: point.CellNo, Shot: FormatReviewShotName(point)))) .Distinct().OrderBy(key => key.Cel… |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basis.Rows.Select(row => (Cell: row.CellId, Shot: NormalizeReviewOffsetShotId(row.ShotId))) .Concat(plan.Points.Select(point => (Cell: point.CellNo, Shot: FormatReviewShotName(point)))) .Distinct().OrderBy(key => key.Cel… |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basis.Rows.Select(row => (Cell: row.CellId, Shot: NormalizeReviewOffsetShotId(row.ShotId))) .Concat(plan.Points.Select(point => (Cell: point.CellNo, Shot: FormatReviewShotName(point)))) .Distinct() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basis.Rows.Select(row => (Cell: row.CellId, Shot: NormalizeReviewOffsetShotId(row.ShotId))) .Concat(plan.Points.Select(point => (Cell: point.CellNo, Shot: FormatReviewShotName(point)))) .Distinct().OrderBy(key => key.Cel… |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basis.Rows.Select(row => (Cell: row.CellId, Shot: NormalizeReviewOffsetShotId(row.ShotId))) .Concat(plan.Points.Select(point => (Cell: point.CellNo, Shot: FormatReviewShotName(point)))) .Distinct().OrderBy(key => key.Cel… |
| 22 | return | 호출자에게 값 또는 제어를 반환합니다: return basis.Rows.Select(row => (Cell: row.CellId, Shot: NormalizeReviewOffsetShotId(row.ShotId))) .Concat(plan.Points.Select(point => (Cell: point.CellNo, Shot: FormatReviewShotName(point)))) .Distinct().OrderBy(key => key.Cell). |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Select(point => (Cell: point.CellNo, Shot: FormatReviewShotName(point))) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatReviewShotName(point) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_OFFSET_ROW(key.Cell, key.Shot, 0, 0) { IsDesignCoordinate = true, IsMeasurementOffsetInitialized = true } |
| 27 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate = true |
| 28 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = true |
| 32 | assignment | 값을 대상에 대입합니다: confirm ??= (title, message) => CRecipeConfirmDialog.ShowConfirmation(title, message, "초기화", useDangerStyle: true) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowConfirmation(title, message, "초기화", useDangerStyle: true) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: confirm("OFFSET INIT", $"{recipe.Name}의 Review Offset 전체를 X/Y 0으로 초기화하시겠습니까?\n이전 파일은 유지하고 새 파일을 적용합니다.") |
| 33 | if | 조건에 따라 분기합니다: if (!confirm("OFFSET INIT", $"{recipe.Name}의 Review Offset 전체를 X/Y 0으로 초기화하시겠습니까?\n이전 파일은 유지하고 새 파일을 적용합니다.")) |
| 34 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 36 | await | 비동기 완료를 기다립니다: await LoadSelectedOutputViewerRecipe(CancellationToken.None, fallbackToFirst: false) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadSelectedOutputViewerRecipe(CancellationToken.None, fallbackToFirst: false) |
| 36 | local-declaration | 지역 변수를 선언합니다: var currentRecipe = await LoadSelectedOutputViewerRecipe(CancellationToken.None, fallbackToFirst: false); |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: currentRecipe = await LoadSelectedOutputViewerRecipe(CancellationToken.None, fallbackToFirst: false) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipe.Id.Equals(currentRecipe?.Id, StringComparison.OrdinalIgnoreCase) |
| 37 | if | 조건에 따라 분기합니다: if (!recipe.Id.Equals(currentRecipe?.Id, StringComparison.OrdinalIgnoreCase)) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("확인 중 선택 레시피가 변경되었습니다. 현재 값을 다시 확인해 주세요.") |
| 38 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("확인 중 선택 레시피가 변경되었습니다. 현재 값을 다시 확인해 주세요."); |
| 40 | await | 비동기 완료를 기다립니다: await _reviewOffsetFile.SaveNewIfLatestUnchanged(recipe.Id, basis, rows) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewOffsetFile.SaveNewIfLatestUnchanged(recipe.Id, basis, rows) |
| 40 | local-declaration | 지역 변수를 선언합니다: var saved = await _reviewOffsetFile.SaveNewIfLatestUnchanged(recipe.Id, basis, rows); |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: saved = await _reviewOffsetFile.SaveNewIfLatestUnchanged(recipe.Id, basis, rows) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Station().InvalidatePreparedReviewOffset() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Station() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ObserveSharedReviewInitialization(saved) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReporter($"OFFSET INIT 완료: {saved.FileName}") |
| 44 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 46 | finally | 종료 정리 구간입니다: finally |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetReviewOperationRunning(false) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteCommand.NotifyCanExecuteChanged() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteSampleOffsetInit"]
 N0["L10 if"]
 M -->|포함| N0
 N1["L13 try"]
 M -->|포함| N1
 N2["L21 if"]
 N1 -->|포함| N2
 N3["L33 if"]
 N1 -->|포함| N3
 N4["L37 if"]
 N1 -->|포함| N4
 N5["L46 finally"]
 N1 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.UI/Menu/Menus/CMenuCorrection.SampleOffsetHistory.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
