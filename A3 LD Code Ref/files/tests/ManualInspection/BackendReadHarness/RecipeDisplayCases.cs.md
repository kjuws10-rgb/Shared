# tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 1ae1e0ec14397888be6f3d084c575f7c210c34af |
| 원본 SHA256 | da8cf56729f7d17cc8a9fefafb8806d4adb71444bcf74edf69980f10f758c06a |
| 파일 분류 | code |
| 원본 크기/행 | 17,119 bytes / 213 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/86f4f822fd032282dc5c.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 8–213 | Program |
| RecipeDisplayFixture | ClassDeclaration | 169–182 | RecipeDisplayFixture |
| RecipeDisplayRecipes | ClassDeclaration | 183–192 | RecipeDisplayRecipes:CRecipeFileBase |
| RecipeDisplayOffsets | ClassDeclaration | 193–212 | RecipeDisplayOffsets:CReviewOffsetFileBase |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunRecipeDisplayChecks | MethodDeclaration | L10–153 | System.Threading.Tasks.Task Program.RunRecipeDisplayChecks() |
| RecipeSaveRows | MethodDeclaration | L155–156 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_PARAMETER> Program.RecipeSaveRows(Drilling.UI.Menu.Menus.CMenuRecipe) |
| RecipeFinalOffsets | MethodDeclaration | L157–158 | System.Collections.Generic.IReadOnlyDictionary<(int, int), (double, double)> Program.RecipeFinalOffsets(Drilling.UI.Menu.Menus.CMenuRecipe) |
| AssertRecipePreview | MethodDeclaration | L159–167 | void Program.AssertRecipePreview(Program.RecipeDisplayFixture) |
| View | FieldDeclaration | L171–171 | string Program.RecipeDisplayFixture.View |
| Selected | FieldDeclaration | L171–171 | string Program.RecipeDisplayFixture.Selected |
| Category | FieldDeclaration | L171–171 | string Program.RecipeDisplayFixture.Category |
| Messages | FieldDeclaration | L172–172 | System.Collections.Generic.List<string> Program.RecipeDisplayFixture.Messages |
| Store | FieldDeclaration | L173–173 | Program.RecipeDisplayOffsets Program.RecipeDisplayFixture.Store |
| Menu | FieldDeclaration | L174–174 | Drilling.UI.Menu.Menus.CMenuRecipe Program.RecipeDisplayFixture.Menu |
| .ctor | ConstructorDeclaration | L175–181 | Program.RecipeDisplayFixture.RecipeDisplayFixture() |
| LoadAll | MethodDeclaration | L185–185 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>> Program.RecipeDisplayRecipes.LoadAll(System.Threading.CancellationToken) |
| Find | MethodDeclaration | L186–186 | System.Threading.Tasks.Task<Drilling.Common.Managers.ST_RECIPE_DEFINITION?> Program.RecipeDisplayRecipes.Find(string, System.Threading.CancellationToken) |
| Save | MethodDeclaration | L187–187 | System.Threading.Tasks.Task Program.RecipeDisplayRecipes.Save(Drilling.Common.Managers.ST_RECIPE_DEFINITION, System.Threading.CancellationToken) |
| Rename | MethodDeclaration | L188–188 | System.Threading.Tasks.Task Program.RecipeDisplayRecipes.Rename(string, string, System.Threading.CancellationToken) |
| Delete | MethodDeclaration | L189–189 | System.Threading.Tasks.Task Program.RecipeDisplayRecipes.Delete(string, System.Threading.CancellationToken) |
| LoadHistory | MethodDeclaration | L190–190 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_HISTORY>> Program.RecipeDisplayRecipes.LoadHistory(System.Threading.CancellationToken) |
| RecordSelection | MethodDeclaration | L191–191 | System.Threading.Tasks.Task Program.RecipeDisplayRecipes.RecordSelection(string, string, System.Threading.CancellationToken) |
| Files | FieldDeclaration | L195–195 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Program.RecipeDisplayOffsets.Files |
| OnRead | FieldDeclaration | L196–196 | System.Func<string, System.Threading.CancellationToken, System.Threading.Tasks.Task>? Program.RecipeDisplayOffsets.OnRead |
| Reads | FieldDeclaration | L197–197 | int Program.RecipeDisplayOffsets.Reads |
| LastReadThread | FieldDeclaration | L197–197 | int Program.RecipeDisplayOffsets.LastReadThread |
| LastRecipe | FieldDeclaration | L198–198 | string Program.RecipeDisplayOffsets.LastRecipe |
| Put | MethodDeclaration | L199–200 | void Program.RecipeDisplayOffsets.Put(string, double, double, bool) |
| RootPath | PropertyDeclaration | L201–201 | string Program.RecipeDisplayOffsets.RootPath |
| LoadLatest | MethodDeclaration | L202–207 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Program.RecipeDisplayOffsets.LoadLatest(string, System.Threading.CancellationToken) |
| SaveNew | MethodDeclaration | L208–208 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Program.RecipeDisplayOffsets.SaveNew(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, System.Threading.CancellationToken) |
| FindSourceApplication | MethodDeclaration | L209–209 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?> Program.RecipeDisplayOffsets.FindSourceApplication(string, string, System.Threading.CancellationToken) |
| SaveNewFromSource | MethodDeclaration | L210–210 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Program.RecipeDisplayOffsets.SaveNewFromSource(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, bool, System.Threading.CancellationToken) |
| RollbackLatest | MethodDeclaration | L211–211 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_ROLLBACK_RESULT> Program.RecipeDisplayOffsets.RollbackLatest(string, string, System.Threading.CancellationToken) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunRecipeDisplayChecks` · L10–153

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:10–153](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L10-L153)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunRecipeDisplayChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:172:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 12 | Check | candidate | OverloadResolutionFailure |
| 14 | new RecipeDisplayFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | f.Menu.Build | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CScreenViewModel> Drilling.UI.Menu.Menus.CMenuRecipe.Build(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:578 |
| 15 | f.Menu.AllManagedItems.ToArray | resolved | Drilling.UI.Menu.Menus.ST_RECIPE_PARAMETER_EDITOR_ITEM[] System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_RECIPE_PARAMETER_EDITOR_ITEM>.ToArray<Drilling.UI.Menu.Menus.ST_RECIPE_PARAMETER_EDITOR_ITEM>() |
| 16 | rows.Select(r=>(r.Key,r.Value,r.OriginalValue,r.IsEdited)).ToArray | resolved | (string Key, string Value, string OriginalValue, bool IsEdited)[] System.Collections.Generic.IEnumerable<(string Key, string Value, string OriginalValue, bool IsEdited)>.ToArray<(string Key, string Value, string OriginalValue, bool IsEdited)>() |
| 16 | rows.Select | resolved | System.Collections.Generic.IEnumerable<(string Key, string Value, string OriginalValue, bool IsEdited)> System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_RECIPE_PARAMETER_EDITOR_ITEM>.Select<Drilling.UI.Menu.Menus.ST_RECIPE_PARAMETER_EDITOR_ITEM, (string Key, string Value, string OriginalValue, bool IsEdited)>(System.Func<Drilling.UI.Menu.Menus.ST_RECIPE_PARAMETER_EDITOR_ITEM, (string Key, string Value, string OriginalValue, bool IsEdited)>) |
| 17 | RecipeSaveRows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | f.Store.Put | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | f.Menu.RefreshSavedReviewOffsetPreview | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuRecipe.RefreshSavedReviewOffsetPreview(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:728 |
| 19 | AssertRecipePreview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | True | candidate | OverloadResolutionFailure |
| 20 | rows.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_RECIPE_PARAMETER_EDITOR_ITEM>.SequenceEqual<Drilling.UI.Menu.Menus.ST_RECIPE_PARAMETER_EDITOR_ITEM>(System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_RECIPE_PARAMETER_EDITOR_ITEM>) |
| 21 | True | candidate | OverloadResolutionFailure |
| 21 | before.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<(string Key, string Value, string OriginalValue, bool IsEdited)>.SequenceEqual<(string Key, string Value, string OriginalValue, bool IsEdited)>(System.Collections.Generic.IEnumerable<(string Key, string Value, string OriginalValue, bool IsEdited)>) |
| 21 | rows.Select | resolved | System.Collections.Generic.IEnumerable<(string Key, string Value, string OriginalValue, bool IsEdited)> System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_RECIPE_PARAMETER_EDITOR_ITEM>.Select<Drilling.UI.Menu.Menus.ST_RECIPE_PARAMETER_EDITOR_ITEM, (string Key, string Value, string OriginalValue, bool IsEdited)>(System.Func<Drilling.UI.Menu.Menus.ST_RECIPE_PARAMETER_EDITOR_ITEM, (string Key, string Value, string OriginalValue, bool IsEdited)>) |
| 22 | True | candidate | OverloadResolutionFailure |
| 22 | saveBefore.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.SequenceEqual<Drilling.Common.Managers.ST_RECIPE_PARAMETER>(System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>) |
| 22 | RecipeSaveRows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | True | candidate | OverloadResolutionFailure |
| 23 | RecipeSaveRows(f.Menu).Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.Any<Drilling.Common.Managers.ST_RECIPE_PARAMETER>(System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, bool>) |
| 23 | RecipeSaveRows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | CReviewOffsetData.IsParameterKey | resolved | bool Drilling.Common.Recipe.CReviewOffsetData.IsParameterKey(string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1139 |
| 25 | Check | candidate | OverloadResolutionFailure |
| 27 | new RecipeDisplayFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | f.Menu.Build | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CScreenViewModel> Drilling.UI.Menu.Menus.CMenuRecipe.Build(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:578 |
| 28 | RecipeFinalOffsets | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | f.Store.Put | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | f.Menu.RefreshSavedReviewOffsetPreview | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuRecipe.RefreshSavedReviewOffsetPreview(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:728 |
| 31 | AssertRecipePreview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | f.Store.Put | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | f.Menu.RefreshSavedReviewOffsetPreview | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuRecipe.RefreshSavedReviewOffsetPreview(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:728 |
| 33 | AssertRecipePreview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | True | candidate | OverloadResolutionFailure |
| 34 | RecipeFinalOffsets(f.Menu).OrderBy(p=>p.Key).SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<(int, int), (double, double)>>.SequenceEqual<System.Collections.Generic.KeyValuePair<(int, int), (double, double)>>(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<(int, int), (double, double)>>) |
| 34 | RecipeFinalOffsets(f.Menu).OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Collections.Generic.KeyValuePair<(int, int), (double, double)>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<(int, int), (double, double)>>.OrderBy<System.Collections.Generic.KeyValuePair<(int, int), (double, double)>, (int, int)>(System.Func<System.Collections.Generic.KeyValuePair<(int, int), (double, double)>, (int, int)>) |
| 34 | RecipeFinalOffsets | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | initial.OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Collections.Generic.KeyValuePair<(int, int), (double, double)>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<(int, int), (double, double)>>.OrderBy<System.Collections.Generic.KeyValuePair<(int, int), (double, double)>, (int, int)>(System.Func<System.Collections.Generic.KeyValuePair<(int, int), (double, double)>, (int, int)>) |
| 35 | ST_REVIEW_OFFSET_FILE_DATA.Empty | candidate | OverloadResolutionFailure |
| 36 | f.Menu.RefreshSavedReviewOffsetPreview | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuRecipe.RefreshSavedReviewOffsetPreview(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:728 |
| 36 | AssertRecipePreview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Check | candidate | OverloadResolutionFailure |
| 40 | new RecipeDisplayFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | f.Store.Put | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | f.Menu.Build | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CScreenViewModel> Drilling.UI.Menu.Menus.CMenuRecipe.Build(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:578 |
| 41 | True | candidate | OverloadResolutionFailure |
| 42 | f.Menu.RefreshSavedReviewOffsetPreview | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuRecipe.RefreshSavedReviewOffsetPreview(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:728 |
| 42 | True | candidate | OverloadResolutionFailure |
| 42 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 43 | f.Store.Put | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | f.Menu.RefreshSavedReviewOffsetPreview | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuRecipe.RefreshSavedReviewOffsetPreview(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:728 |
| 44 | True | candidate | OverloadResolutionFailure |
| 44 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 46 | f.Menu.RefreshSavedReviewOffsetPreview | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuRecipe.RefreshSavedReviewOffsetPreview(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:728 |
| 46 | True | candidate | OverloadResolutionFailure |
| 46 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 48 | Check | candidate | OverloadResolutionFailure |
| 50 | new RecipeDisplayFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | f.Store.Put | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | f.Store.Put | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | f.Menu.Build | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CScreenViewModel> Drilling.UI.Menu.Menus.CMenuRecipe.Build(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:578 |
| 52 | AssertRecipePreview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | True | candidate | OverloadResolutionFailure |
| 54 | f.Store.Put | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | f.Menu.RefreshSavedReviewOffsetPreview | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuRecipe.RefreshSavedReviewOffsetPreview(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:728 |
| 55 | True | candidate | OverloadResolutionFailure |
| 55 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 57 | Check | candidate | OverloadResolutionFailure |
| 59 | new List<ST_REVIEW_OFFSET_ROW> | resolved | System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.List() |
| 59 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | CReviewOffsetDisplaySnapshot.Create | resolved | Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.Create(string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:38 |
| 60 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | original.Clear | resolved | void System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Clear() |
| 62 | new Dictionary<string,string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 63 | snapshot.ApplyToCopy | resolved | System.Collections.Generic.Dictionary<string, string> Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.ApplyToCopy(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:45 |
| 64 | True | candidate | OverloadResolutionFailure |
| 65 | True | candidate | OverloadResolutionFailure |
| 66 | True | candidate | OverloadResolutionFailure |
| 66 | snapshot.ApplyToCopy | resolved | System.Collections.Generic.Dictionary<string, string> Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.ApplyToCopy(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:45 |
| 67 | CReviewOffsetDisplaySnapshot.Create | resolved | Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot Drilling.UI.Menu.Menus.CReviewOffsetDisplaySnapshot.Create(string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) · Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs:38 |
| 67 | ST_REVIEW_OFFSET_FILE_DATA.Empty | candidate | OverloadResolutionFailure |
| 67 | new Exception | resolved | System.Exception.Exception(string?) |
| 70 | Check | candidate | OverloadResolutionFailure |
| 72 | new RecipeDisplayFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | f.Store.Put | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | f.Menu.Build | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CScreenViewModel> Drilling.UI.Menu.Menus.CMenuRecipe.Build(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:578 |
| 75 | f.Menu.RefreshSavedReviewOffsetPreview | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuRecipe.RefreshSavedReviewOffsetPreview(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:728 |
| 75 | True | candidate | OverloadResolutionFailure |
| 75 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 75 | AssertRecipePreview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Check | candidate | OverloadResolutionFailure |
| 79 | new RecipeDisplayFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | f.Store.Put | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | f.Menu.Build | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CScreenViewModel> Drilling.UI.Menu.Menus.CMenuRecipe.Build(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:578 |
| 82 | f.Menu.RefreshSavedReviewOffsetPreview | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuRecipe.RefreshSavedReviewOffsetPreview(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:728 |
| 82 | f.Menu.RefreshSavedReviewOffsetPreview | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuRecipe.RefreshSavedReviewOffsetPreview(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:728 |
| 83 | True | candidate | OverloadResolutionFailure |
| 83 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 83 | f.Messages.Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>(System.Func<string, bool>) |
| 83 | m.Contains | resolved | bool string.Contains(string) |
| 85 | f.Menu.RefreshSavedReviewOffsetPreview | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuRecipe.RefreshSavedReviewOffsetPreview(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:728 |
| 85 | f.Menu.RefreshSavedReviewOffsetPreview | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuRecipe.RefreshSavedReviewOffsetPreview(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:728 |
| 86 | True | candidate | OverloadResolutionFailure |
| 86 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 86 | f.Messages.Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>(System.Func<string, bool>) |
| 86 | m.Contains | resolved | bool string.Contains(string) |
| 87 | f.Store.Put | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | f.Menu.RefreshSavedReviewOffsetPreview | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuRecipe.RefreshSavedReviewOffsetPreview(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:728 |
| 87 | AssertRecipePreview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | Check | candidate | OverloadResolutionFailure |
| 91 | new RecipeDisplayFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | f.Menu.Build | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CScreenViewModel> Drilling.UI.Menu.Menus.CMenuRecipe.Build(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:578 |
| 91 | f.Store.Put | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 93 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 95 | entered.SetResult | resolved | void System.Threading.Tasks.TaskCompletionSource.SetResult() |
| 95 | release.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.Threading.CancellationToken) |
| 96 | f.Menu.RefreshSavedReviewOffsetPreview | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuRecipe.RefreshSavedReviewOffsetPreview(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:728 |
| 97 | f.Menu.RefreshSavedReviewOffsetPreview | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuRecipe.RefreshSavedReviewOffsetPreview(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:728 |
| 98 | True | candidate | OverloadResolutionFailure |
| 98 | release.SetResult | resolved | void System.Threading.Tasks.TaskCompletionSource.SetResult() |
| 98 | AssertRecipePreview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | Check | candidate | OverloadResolutionFailure |
| 102 | new RecipeDisplayFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | f.Menu.Build | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CScreenViewModel> Drilling.UI.Menu.Menus.CMenuRecipe.Build(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:578 |
| 102 | f.Store.Put | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | f.Store.Put | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 104 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 105 | entered.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 105 | release.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.Threading.CancellationToken) |
| 106 | f.Menu.RefreshSavedReviewOffsetPreview | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuRecipe.RefreshSavedReviewOffsetPreview(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:728 |
| 107 | f.Menu.Build | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CScreenViewModel> Drilling.UI.Menu.Menus.CMenuRecipe.Build(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:578 |
| 108 | release.SetResult | resolved | void System.Threading.Tasks.TaskCompletionSource.SetResult() |
| 108 | True | candidate | OverloadResolutionFailure |
| 108 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 108 | AssertRecipePreview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | Check | candidate | OverloadResolutionFailure |
| 112 | new RecipeDisplayFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 112 | f.Menu.Build | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CScreenViewModel> Drilling.UI.Menu.Menus.CMenuRecipe.Build(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:578 |
| 113 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 114 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 115 | entered.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 115 | release.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.Threading.CancellationToken) |
| 116 | f.Menu.Build | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CScreenViewModel> Drilling.UI.Menu.Menus.CMenuRecipe.Build(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:578 |
| 116 | release.SetResult | resolved | void System.Threading.Tasks.TaskCompletionSource.SetResult() |
| 117 | new Exception | resolved | System.Exception.Exception(string?) |
| 118 | True | candidate | OverloadResolutionFailure |
| 118 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 119 | f.Menu.Build | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CScreenViewModel> Drilling.UI.Menu.Menus.CMenuRecipe.Build(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:578 |
| 119 | True | candidate | OverloadResolutionFailure |
| 119 | AssertRecipePreview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | Check | candidate | OverloadResolutionFailure |
| 123 | new RecipeDisplayFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 123 | f.Menu.Build | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CScreenViewModel> Drilling.UI.Menu.Menus.CMenuRecipe.Build(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:578 |
| 124 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 125 | f.Menu.RefreshSavedReviewOffsetPreview | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuRecipe.RefreshSavedReviewOffsetPreview(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:728 |
| 125 | f.Menu.RefreshSavedReviewOffsetPreview | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuRecipe.RefreshSavedReviewOffsetPreview(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:728 |
| 126 | True | candidate | OverloadResolutionFailure |
| 126 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 126 | f.Messages.Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>(System.Func<string, bool>) |
| 126 | m.Contains | resolved | bool string.Contains(string) |
| 127 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 128 | cancel.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 129 | f.Menu.RefreshSavedReviewOffsetPreview | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuRecipe.RefreshSavedReviewOffsetPreview(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:728 |
| 129 | new Exception | resolved | System.Exception.Exception(string?) |
| 130 | f.Store.Put | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 130 | f.Menu.RefreshSavedReviewOffsetPreview | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuRecipe.RefreshSavedReviewOffsetPreview(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:728 |
| 130 | AssertRecipePreview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 132 | Check | candidate | OverloadResolutionFailure |
| 134 | new RecipeDisplayFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 134 | f.Menu.Build | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CScreenViewModel> Drilling.UI.Menu.Menus.CMenuRecipe.Build(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:578 |
| 135 | typeof(CMenuRecipe).GetMethod("SchedulePreviewRefresh",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |
| 135 | typeof(CMenuRecipe).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |
| 136 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int) |
| 136 | True | candidate | OverloadResolutionFailure |
| 136 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 137 | typeof(CMenuRecipe).GetMethod("SchedulePreviewRefresh",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |
| 137 | typeof(CMenuRecipe).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |
| 138 | f.Menu.Build | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CScreenViewModel> Drilling.UI.Menu.Menus.CMenuRecipe.Build(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:578 |
| 138 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int) |
| 138 | True | candidate | OverloadResolutionFailure |
| 138 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 140 | Check | candidate | OverloadResolutionFailure |
| 142 | new RecipeDisplayFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 142 | f.Menu.Build | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CScreenViewModel> Drilling.UI.Menu.Menus.CMenuRecipe.Build(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:578 |
| 143 | f.Store.Put | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 144 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 145 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 146 | entered.SetResult | resolved | void System.Threading.Tasks.TaskCompletionSource.SetResult() |
| 147 | f.Menu.RefreshSavedReviewOffsetPreview | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuRecipe.RefreshSavedReviewOffsetPreview(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:728 |
| 148 | True | candidate | OverloadResolutionFailure |
| 148 | entered.Task.Wait | resolved | bool System.Threading.Tasks.Task.Wait(System.TimeSpan) |
| 148 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 148 | True | candidate | OverloadResolutionFailure |
| 149 | release.SetResult | resolved | void System.Threading.Tasks.TaskCompletionSource.SetResult() |
| 150 | AssertRecipePreview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 151 | True | candidate | OverloadResolutionFailure |
| 151 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | await | 비동기 완료를 기다립니다: await Check("recipe_saved_review_overlay_uses_real_planner_and_never_changes_editor_or_save_input",async()=> { var f=new RecipeDisplayFixture(); await f.Menu.Build(); var rows=f.Menu.AllManagedItems.ToArray(); var before=rows.Sele |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("recipe_saved_review_overlay_uses_real_planner_and_never_changes_editor_or_save_input",async()=> { var f=new RecipeDisplayFixture(); await f.Menu.Build(); var rows=f.Menu.AllManagedItems.ToArray(); var before=rows.… |
| 14 | await | 비동기 완료를 기다립니다: await f.Menu.Build() |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RecipeDisplayFixture() |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.Build() |
| 14 | local-declaration | 지역 변수를 선언합니다: var f=new RecipeDisplayFixture(); |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: f=new RecipeDisplayFixture() |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.AllManagedItems.ToArray() |
| 15 | local-declaration | 지역 변수를 선언합니다: var rows=f.Menu.AllManagedItems.ToArray(); |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: rows=f.Menu.AllManagedItems.ToArray() |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Select(r=>(r.Key,r.Value,r.OriginalValue,r.IsEdited)).ToArray() |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Select(r=>(r.Key,r.Value,r.OriginalValue,r.IsEdited)) |
| 16 | local-declaration | 지역 변수를 선언합니다: var before=rows.Select(r=>(r.Key,r.Value,r.OriginalValue,r.IsEdited)).ToArray(); |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: before=rows.Select(r=>(r.Key,r.Value,r.OriginalValue,r.IsEdited)).ToArray() |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RecipeSaveRows(f.Menu) |
| 17 | local-declaration | 지역 변수를 선언합니다: var saveBefore=RecipeSaveRows(f.Menu); |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: saveBefore=RecipeSaveRows(f.Menu) |
| 18 | await | 비동기 완료를 기다립니다: await f.Menu.RefreshSavedReviewOffsetPreview() |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.Put("QA",.012,-.023) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.RefreshSavedReviewOffsetPreview() |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AssertRecipePreview(f) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(rows.SequenceEqual(f.Menu.AllManagedItems)) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.SequenceEqual(f.Menu.AllManagedItems) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(before.SequenceEqual(rows.Select(r=>(r.Key,r.Value,r.OriginalValue,r.IsEdited)))) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before.SequenceEqual(rows.Select(r=>(r.Key,r.Value,r.OriginalValue,r.IsEdited))) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Select(r=>(r.Key,r.Value,r.OriginalValue,r.IsEdited)) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(saveBefore.SequenceEqual(RecipeSaveRows(f.Menu))) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saveBefore.SequenceEqual(RecipeSaveRows(f.Menu)) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RecipeSaveRows(f.Menu) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!RecipeSaveRows(f.Menu).Any(r=>CReviewOffsetData.IsParameterKey(r.Key))) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RecipeSaveRows(f.Menu).Any(r=>CReviewOffsetData.IsParameterKey(r.Key)) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RecipeSaveRows(f.Menu) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.IsParameterKey(r.Key) |
| 25 | await | 비동기 완료를 기다립니다: await Check("recipe_live_overlay_tracks_save_undo_redo_and_init_without_recipe_reload",async()=> { var f=new RecipeDisplayFixture(); await f.Menu.Build(); var initial=RecipeFinalOffsets(f.Menu); foreach(var xy in new[]{(.012,-.023 |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("recipe_live_overlay_tracks_save_undo_redo_and_init_without_recipe_reload",async()=> { var f=new RecipeDisplayFixture(); await f.Menu.Build(); var initial=RecipeFinalOffsets(f.Menu); foreach(var xy in new[]{(.012,-… |
| 27 | await | 비동기 완료를 기다립니다: await f.Menu.Build() |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RecipeDisplayFixture() |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.Build() |
| 27 | local-declaration | 지역 변수를 선언합니다: var f=new RecipeDisplayFixture(); |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: f=new RecipeDisplayFixture() |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RecipeFinalOffsets(f.Menu) |
| 28 | local-declaration | 지역 변수를 선언합니다: var initial=RecipeFinalOffsets(f.Menu); |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: initial=RecipeFinalOffsets(f.Menu) |
| 29 | foreach | 컬렉션 요소를 순회합니다: foreach (var xy in new[]{(.012,-.023),(.035,.007),(.012,-.023),(.035,.007)}) |
| 31 | await | 비동기 완료를 기다립니다: await f.Menu.RefreshSavedReviewOffsetPreview() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.Put("QA",xy.Item1,xy.Item2) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.RefreshSavedReviewOffsetPreview() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AssertRecipePreview(f) |
| 33 | await | 비동기 완료를 기다립니다: await f.Menu.RefreshSavedReviewOffsetPreview() |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.Put("QA",0,0,init:true) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.RefreshSavedReviewOffsetPreview() |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AssertRecipePreview(f) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(RecipeFinalOffsets(f.Menu).OrderBy(p=>p.Key).SequenceEqual(initial.OrderBy(p=>p.Key))) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RecipeFinalOffsets(f.Menu).OrderBy(p=>p.Key).SequenceEqual(initial.OrderBy(p=>p.Key)) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RecipeFinalOffsets(f.Menu).OrderBy(p=>p.Key) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RecipeFinalOffsets(f.Menu) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.OrderBy(p=>p.Key) |
| 35 | assignment | 값을 대상에 대입합니다: f.Store.Files["QA"]=ST_REVIEW_OFFSET_FILE_DATA.Empty("QA") |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_REVIEW_OFFSET_FILE_DATA.Empty("QA") |
| 36 | await | 비동기 완료를 기다립니다: await f.Menu.RefreshSavedReviewOffsetPreview() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.RefreshSavedReviewOffsetPreview() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AssertRecipePreview(f) |
| 38 | await | 비동기 완료를 기다립니다: await Check("recipe_unchanged_revision_keeps_rows_but_state_only_and_same_path_sha_change_refresh",async()=> { var f=new RecipeDisplayFixture(); f.Store.Put("QA",0,0); await f.Menu.Build(); var rows=f.Menu.ShotGroupRows;True(rows. |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("recipe_unchanged_revision_keeps_rows_but_state_only_and_same_path_sha_change_refresh",async()=> { var f=new RecipeDisplayFixture(); f.Store.Put("QA",0,0); await f.Menu.Build(); var rows=f.Menu.ShotGroupRows;True(r… |
| 40 | await | 비동기 완료를 기다립니다: await f.Menu.Build() |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RecipeDisplayFixture() |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.Put("QA",0,0) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.Build() |
| 40 | local-declaration | 지역 변수를 선언합니다: var f=new RecipeDisplayFixture(); |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: f=new RecipeDisplayFixture() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(rows.Count>0) |
| 41 | local-declaration | 지역 변수를 선언합니다: var rows=f.Menu.ShotGroupRows; |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: rows=f.Menu.ShotGroupRows |
| 42 | await | 비동기 완료를 기다립니다: await f.Menu.RefreshSavedReviewOffsetPreview() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.RefreshSavedReviewOffsetPreview() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(ReferenceEquals(rows,f.Menu.ShotGroupRows)) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(rows,f.Menu.ShotGroupRows) |
| 43 | await | 비동기 완료를 기다립니다: await f.Menu.RefreshSavedReviewOffsetPreview() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.Put("QA",0,0,init:true) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.RefreshSavedReviewOffsetPreview() |
| 44 | assignment | 값을 대상에 대입합니다: rows=f.Menu.ShotGroupRows |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!ReferenceEquals(rows,f.Menu.ShotGroupRows)) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(rows,f.Menu.ShotGroupRows) |
| 45 | assignment | 값을 대상에 대입합니다: f.Store.Files["QA"]=same with{Rows=[same.Rows[0] with{IsMeasurementOffsetInitialized=false}],ContentSha256="same-path-new-state"} |
| 45 | assignment | 값을 대상에 대입합니다: Rows=[same.Rows[0] with{IsMeasurementOffsetInitialized=false}] |
| 45 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=false |
| 45 | assignment | 값을 대상에 대입합니다: ContentSha256="same-path-new-state" |
| 45 | local-declaration | 지역 변수를 선언합니다: var same=f.Store.Files["QA"]; |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: same=f.Store.Files["QA"] |
| 46 | await | 비동기 완료를 기다립니다: await f.Menu.RefreshSavedReviewOffsetPreview() |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.RefreshSavedReviewOffsetPreview() |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!ReferenceEquals(rows,f.Menu.ShotGroupRows)) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(rows,f.Menu.ShotGroupRows) |
| 48 | await | 비동기 완료를 기다립니다: await Check("recipe_viewed_model_overlay_is_separate_from_selected_process_model",async()=> { var f=new RecipeDisplayFixture{View="OTHER",Selected="QA"}; f.Store.Put("QA",.4,.5);f.Store.Put("OTHER",-.012,.023); await f.Menu.Build( |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("recipe_viewed_model_overlay_is_separate_from_selected_process_model",async()=> { var f=new RecipeDisplayFixture{View="OTHER",Selected="QA"}; f.Store.Put("QA",.4,.5);f.Store.Put("OTHER",-.012,.023); await f.Menu.Bu… |
| 50 | assignment | 값을 대상에 대입합니다: View="OTHER" |
| 50 | assignment | 값을 대상에 대입합니다: Selected="QA" |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RecipeDisplayFixture{View="OTHER",Selected="QA"} |
| 50 | local-declaration | 지역 변수를 선언합니다: var f=new RecipeDisplayFixture{View="OTHER",Selected="QA"}; |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: f=new RecipeDisplayFixture{View="OTHER",Selected="QA"} |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.Put("QA",.4,.5) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.Put("OTHER",-.012,.023) |
| 52 | await | 비동기 완료를 기다립니다: await f.Menu.Build() |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.Build() |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AssertRecipePreview(f) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Menu.SelectedRecipeFile=="OTHER.csv"&&f.Store.LastRecipe=="OTHER") |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.Put("QA",.6,.7) |
| 54 | local-declaration | 지역 변수를 선언합니다: var rows=f.Menu.ShotGroupRows; |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: rows=f.Menu.ShotGroupRows |
| 55 | await | 비동기 완료를 기다립니다: await f.Menu.RefreshSavedReviewOffsetPreview() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.RefreshSavedReviewOffsetPreview() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(ReferenceEquals(rows,f.Menu.ShotGroupRows)) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(rows,f.Menu.ShotGroupRows) |
| 57 | await | 비동기 완료를 기다립니다: await Check("recipe_snapshot_is_immutable_model_scoped_and_preserves_protected_offsets",()=> { var original=new List<ST_REVIEW_OFFSET_ROW>{new(1,"A1",.012,-.023){IsDesignCoordinate=true}}; var snapshot=CReviewOffsetDisplaySnapshot |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("recipe_snapshot_is_immutable_model_scoped_and_preserves_protected_offsets",()=> { var original=new List<ST_REVIEW_OFFSET_ROW>{new(1,"A1",.012,-.023){IsDesignCoordinate=true}}; var snapshot=CReviewOffsetDisplaySnap… |
| 59 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_REVIEW_OFFSET_ROW>{new(1,"A1",.012,-.023){IsDesignCoordinate=true}} |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.012,-.023){IsDesignCoordinate=true} |
| 59 | local-declaration | 지역 변수를 선언합니다: var original=new List<ST_REVIEW_OFFSET_ROW>{new(1,"A1",.012,-.023){IsDesignCoordinate=true}}; |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: original=new List<ST_REVIEW_OFFSET_ROW>{new(1,"A1",.012,-.023){IsDesignCoordinate=true}} |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetDisplaySnapshot.Create("QA",new("QA","same","same",DateTimeOffset.UnixEpoch,original)) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("QA","same","same",DateTimeOffset.UnixEpoch,original) |
| 60 | local-declaration | 지역 변수를 선언합니다: var snapshot=CReviewOffsetDisplaySnapshot.Create("QA",new("QA","same","same",DateTimeOffset.UnixEpoch,original)); |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: snapshot=CReviewOffsetDisplaySnapshot.Create("QA",new("QA","same","same",DateTimeOffset.UnixEpoch,original)) |
| 61 | assignment | 값을 대상에 대입합니다: original[0]=original[0] with{ReviewOffsetX=9} |
| 61 | assignment | 값을 대상에 대입합니다: ReviewOffsetX=9 |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: original.Clear() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,string>{{"H01_DEFAULT_OFFSET_X","8"},{"H01_1ST_BEAM_OFFSET_X","7"},{"DISTORTION_BASE_X","6"},{"CELL1_A1_REVIEW_OFFSET_X","5"},{"CELL1_A1_REVIEW_OFFSET_Y","4"}} |
| 62 | local-declaration | 지역 변수를 선언합니다: var parameters=new Dictionary<string,string>{{"H01_DEFAULT_OFFSET_X","8"},{"H01_1ST_BEAM_OFFSET_X","7"},{"DISTORTION_BASE_X","6"},{"CELL1_A1_REVIEW_OFFSET_X","5"},{"CELL1_A1_REVIEW_OFFSET_Y","4"}}; |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: parameters=new Dictionary<string,string>{{"H01_DEFAULT_OFFSET_X","8"},{"H01_1ST_BEAM_OFFSET_X","7"},{"DISTORTION_BASE_X","6"},{"CELL1_A1_REVIEW_OFFSET_X","5"},{"CELL1_A1_REVIEW_OFFSET_Y","4"}} |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.ApplyToCopy(parameters) |
| 63 | local-declaration | 지역 변수를 선언합니다: var copy=snapshot.ApplyToCopy(parameters); |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: copy=snapshot.ApplyToCopy(parameters) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(copy["CELL1_A1_REVIEW_OFFSET_X"]=="0.012"&&parameters["CELL1_A1_REVIEW_OFFSET_X"]=="5") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(copy["H01_DEFAULT_OFFSET_X"]=="8"&&copy["H01_1ST_BEAM_OFFSET_X"]=="7"&&copy["DISTORTION_BASE_X"]=="6") |
| 66 | assignment | 값을 대상에 대입합니다: copy["CELL1_A1_REVIEW_OFFSET_X"]="99" |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(snapshot.ApplyToCopy(parameters)["CELL1_A1_REVIEW_OFFSET_X"]=="0.012") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.ApplyToCopy(parameters) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetDisplaySnapshot.Create("OTHER",ST_REVIEW_OFFSET_FILE_DATA.Empty("QA")) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_REVIEW_OFFSET_FILE_DATA.Empty("QA") |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Exception("Expected model rejection") |
| 67 | catch | 지정 예외를 처리합니다: catch (InvalidDataException) |
| 67 | throw | 예외를 발생/전달합니다: throw new Exception("Expected model rejection"); |
| 67 | try | 예외 처리 범위입니다: try |
| 68 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 70 | await | 비동기 완료를 기다립니다: await Check("recipe_same_path_without_sha_uses_row_digest_instead_of_missing_update",async()=> { var f=new RecipeDisplayFixture();f.Store.Put("QA",.012,-.023);f.Store.Files["QA"]=f.Store.Files["QA"] with{ContentSha256=""}; await f |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("recipe_same_path_without_sha_uses_row_digest_instead_of_missing_update",async()=> { var f=new RecipeDisplayFixture();f.Store.Put("QA",.012,-.023);f.Store.Files["QA"]=f.Store.Files["QA"] with{ContentSha256=""}; awa… |
| 72 | assignment | 값을 대상에 대입합니다: f.Store.Files["QA"]=f.Store.Files["QA"] with{ContentSha256=""} |
| 72 | assignment | 값을 대상에 대입합니다: ContentSha256="" |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RecipeDisplayFixture() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.Put("QA",.012,-.023) |
| 72 | local-declaration | 지역 변수를 선언합니다: var f=new RecipeDisplayFixture(); |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: f=new RecipeDisplayFixture() |
| 73 | await | 비동기 완료를 기다립니다: await f.Menu.Build() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.Build() |
| 73 | local-declaration | 지역 변수를 선언합니다: var rows=f.Menu.ShotGroupRows; |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: rows=f.Menu.ShotGroupRows |
| 74 | assignment | 값을 대상에 대입합니다: f.Store.Files["QA"]=saved with{Rows=[saved.Rows[0] with{ReviewOffsetX=.031}]} |
| 74 | assignment | 값을 대상에 대입합니다: Rows=[saved.Rows[0] with{ReviewOffsetX=.031}] |
| 74 | assignment | 값을 대상에 대입합니다: ReviewOffsetX=.031 |
| 74 | local-declaration | 지역 변수를 선언합니다: var saved=f.Store.Files["QA"]; |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: saved=f.Store.Files["QA"] |
| 75 | await | 비동기 완료를 기다립니다: await f.Menu.RefreshSavedReviewOffsetPreview() |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.RefreshSavedReviewOffsetPreview() |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!ReferenceEquals(rows,f.Menu.ShotGroupRows)) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(rows,f.Menu.ShotGroupRows) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AssertRecipePreview(f) |
| 77 | await | 비동기 완료를 기다립니다: await Check("recipe_invalid_or_foreign_saved_file_is_reported_once_without_replacing_valid_preview",async()=> { var f=new RecipeDisplayFixture();f.Store.Put("QA",.012,-.023);await f.Menu.Build();var rows=f.Menu.ShotGroupRows; var  |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("recipe_invalid_or_foreign_saved_file_is_reported_once_without_replacing_valid_preview",async()=> { var f=new RecipeDisplayFixture();f.Store.Put("QA",.012,-.023);await f.Menu.Build();var rows=f.Menu.ShotGroupRows; … |
| 79 | await | 비동기 완료를 기다립니다: await f.Menu.Build() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RecipeDisplayFixture() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.Put("QA",.012,-.023) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.Build() |
| 79 | local-declaration | 지역 변수를 선언합니다: var f=new RecipeDisplayFixture(); |
| 79 | local-declaration | 지역 변수를 선언합니다: var rows=f.Menu.ShotGroupRows; |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: f=new RecipeDisplayFixture() |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: rows=f.Menu.ShotGroupRows |
| 80 | local-declaration | 지역 변수를 선언합니다: var valid=f.Store.Files["QA"]; |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: valid=f.Store.Files["QA"] |
| 81 | assignment | 값을 대상에 대입합니다: f.Store.Files["QA"]=valid with{Rows=[valid.Rows[0] with{ReviewOffsetX=double.NaN}],ContentSha256="invalid"} |
| 81 | assignment | 값을 대상에 대입합니다: Rows=[valid.Rows[0] with{ReviewOffsetX=double.NaN}] |
| 81 | assignment | 값을 대상에 대입합니다: ReviewOffsetX=double.NaN |
| 81 | assignment | 값을 대상에 대입합니다: ContentSha256="invalid" |
| 82 | await | 비동기 완료를 기다립니다: await f.Menu.RefreshSavedReviewOffsetPreview() |
| 82 | await | 비동기 완료를 기다립니다: await f.Menu.RefreshSavedReviewOffsetPreview() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.RefreshSavedReviewOffsetPreview() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.RefreshSavedReviewOffsetPreview() |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(ReferenceEquals(rows,f.Menu.ShotGroupRows)&&f.Messages.Count(m=>m.Contains("미리보기 갱신 실패"))==1) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(rows,f.Menu.ShotGroupRows) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Messages.Count(m=>m.Contains("미리보기 갱신 실패")) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: m.Contains("미리보기 갱신 실패") |
| 84 | assignment | 값을 대상에 대입합니다: f.Store.Files["QA"]=valid with{RecipeId="OTHER",ContentSha256="foreign"} |
| 84 | assignment | 값을 대상에 대입합니다: RecipeId="OTHER" |
| 84 | assignment | 값을 대상에 대입합니다: ContentSha256="foreign" |
| 85 | await | 비동기 완료를 기다립니다: await f.Menu.RefreshSavedReviewOffsetPreview() |
| 85 | await | 비동기 완료를 기다립니다: await f.Menu.RefreshSavedReviewOffsetPreview() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.RefreshSavedReviewOffsetPreview() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.RefreshSavedReviewOffsetPreview() |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(ReferenceEquals(rows,f.Menu.ShotGroupRows)&&f.Messages.Count(m=>m.Contains("미리보기 갱신 실패"))==2) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(rows,f.Menu.ShotGroupRows) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Messages.Count(m=>m.Contains("미리보기 갱신 실패")) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: m.Contains("미리보기 갱신 실패") |
| 87 | await | 비동기 완료를 기다립니다: await f.Menu.RefreshSavedReviewOffsetPreview() |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.Put("QA",.031,.042) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.RefreshSavedReviewOffsetPreview() |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AssertRecipePreview(f) |
| 89 | await | 비동기 완료를 기다립니다: await Check("recipe_slow_saved_offset_poll_is_single_flight_and_publishes_once",async()=> { var f=new RecipeDisplayFixture();await f.Menu.Build();f.Store.Put("QA",.012,-.023); var entered=new TaskCompletionSource(TaskCreationOptio |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("recipe_slow_saved_offset_poll_is_single_flight_and_publishes_once",async()=> { var f=new RecipeDisplayFixture();await f.Menu.Build();f.Store.Put("QA",.012,-.023); var entered=new TaskCompletionSource(TaskCreationO… |
| 91 | await | 비동기 완료를 기다립니다: await f.Menu.Build() |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RecipeDisplayFixture() |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.Build() |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.Put("QA",.012,-.023) |
| 91 | local-declaration | 지역 변수를 선언합니다: var f=new RecipeDisplayFixture(); |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: f=new RecipeDisplayFixture() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 92 | local-declaration | 지역 변수를 선언합니다: var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 93 | local-declaration | 지역 변수를 선언합니다: var release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 94 | local-declaration | 지역 변수를 선언합니다: var reads=f.Store.Reads; |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: reads=f.Store.Reads |
| 95 | assignment | 값을 대상에 대입합니다: f.Store.OnRead=async(_,token)=>{entered.SetResult();await release.Task.WaitAsync(token);} |
| 95 | await | 비동기 완료를 기다립니다: await release.Task.WaitAsync(token) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.SetResult() |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.Task.WaitAsync(token) |
| 96 | await | 비동기 완료를 기다립니다: await entered.Task |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.RefreshSavedReviewOffsetPreview() |
| 96 | local-declaration | 지역 변수를 선언합니다: var first=f.Menu.RefreshSavedReviewOffsetPreview(); |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: first=f.Menu.RefreshSavedReviewOffsetPreview() |
| 97 | await | 비동기 완료를 기다립니다: await f.Menu.RefreshSavedReviewOffsetPreview() |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.RefreshSavedReviewOffsetPreview() |
| 97 | for | 초기화·조건·증감이 있는 반복입니다: for (var i=0; i<4; i++) |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: i=0 |
| 98 | await | 비동기 완료를 기다립니다: await first |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Store.Reads==reads+1) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.SetResult() |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AssertRecipePreview(f) |
| 100 | await | 비동기 완료를 기다립니다: await Check("recipe_old_poll_cannot_overwrite_new_view_build",async()=> { var f=new RecipeDisplayFixture();await f.Menu.Build();f.Store.Put("QA",.012,-.023);f.Store.Put("OTHER",.031,.042); var entered=new TaskCompletionSource(Task |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("recipe_old_poll_cannot_overwrite_new_view_build",async()=> { var f=new RecipeDisplayFixture();await f.Menu.Build();f.Store.Put("QA",.012,-.023);f.Store.Put("OTHER",.031,.042); var entered=new TaskCompletionSource(… |
| 102 | await | 비동기 완료를 기다립니다: await f.Menu.Build() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RecipeDisplayFixture() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.Build() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.Put("QA",.012,-.023) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.Put("OTHER",.031,.042) |
| 102 | local-declaration | 지역 변수를 선언합니다: var f=new RecipeDisplayFixture(); |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: f=new RecipeDisplayFixture() |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 103 | local-declaration | 지역 변수를 선언합니다: var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 104 | local-declaration | 지역 변수를 선언합니다: var release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 105 | assignment | 값을 대상에 대입합니다: f.Store.OnRead=async(id,token)=>{if(id=="QA"){entered.TrySetResult();await release.Task.WaitAsync(token);}} |
| 105 | await | 비동기 완료를 기다립니다: await release.Task.WaitAsync(token) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.TrySetResult() |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.Task.WaitAsync(token) |
| 105 | if | 조건에 따라 분기합니다: if (id=="QA") |
| 106 | await | 비동기 완료를 기다립니다: await entered.Task |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.RefreshSavedReviewOffsetPreview() |
| 106 | local-declaration | 지역 변수를 선언합니다: var old=f.Menu.RefreshSavedReviewOffsetPreview(); |
| 106 | variable-initializer | 변수의 초기값을 지정합니다: old=f.Menu.RefreshSavedReviewOffsetPreview() |
| 107 | assignment | 값을 대상에 대입합니다: f.View="OTHER" |
| 107 | await | 비동기 완료를 기다립니다: await f.Menu.Build() |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.Build() |
| 107 | local-declaration | 지역 변수를 선언합니다: var rows=f.Menu.ShotGroupRows; |
| 107 | variable-initializer | 변수의 초기값을 지정합니다: rows=f.Menu.ShotGroupRows |
| 108 | await | 비동기 완료를 기다립니다: await old |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.SetResult() |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(ReferenceEquals(rows,f.Menu.ShotGroupRows)) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(rows,f.Menu.ShotGroupRows) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AssertRecipePreview(f) |
| 110 | await | 비동기 완료를 기다립니다: await Check("recipe_mid_build_model_switch_discards_old_publish_and_next_build_recovers",async()=> { var f=new RecipeDisplayFixture();await f.Menu.Build();var oldRows=f.Menu.AllManagedItems; var entered=new TaskCompletionSource(Ta |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("recipe_mid_build_model_switch_discards_old_publish_and_next_build_recovers",async()=> { var f=new RecipeDisplayFixture();await f.Menu.Build();var oldRows=f.Menu.AllManagedItems; var entered=new TaskCompletionSourc… |
| 112 | await | 비동기 완료를 기다립니다: await f.Menu.Build() |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RecipeDisplayFixture() |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.Build() |
| 112 | local-declaration | 지역 변수를 선언합니다: var f=new RecipeDisplayFixture(); |
| 112 | local-declaration | 지역 변수를 선언합니다: var oldRows=f.Menu.AllManagedItems; |
| 112 | variable-initializer | 변수의 초기값을 지정합니다: f=new RecipeDisplayFixture() |
| 112 | variable-initializer | 변수의 초기값을 지정합니다: oldRows=f.Menu.AllManagedItems |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 113 | local-declaration | 지역 변수를 선언합니다: var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 113 | variable-initializer | 변수의 초기값을 지정합니다: entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 114 | local-declaration | 지역 변수를 선언합니다: var release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 115 | assignment | 값을 대상에 대입합니다: f.Store.OnRead=async(_,token)=>{entered.TrySetResult();await release.Task.WaitAsync(token);} |
| 115 | await | 비동기 완료를 기다립니다: await release.Task.WaitAsync(token) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.TrySetResult() |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.Task.WaitAsync(token) |
| 116 | assignment | 값을 대상에 대입합니다: f.View="OTHER" |
| 116 | await | 비동기 완료를 기다립니다: await entered.Task |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.Build() |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.SetResult() |
| 116 | local-declaration | 지역 변수를 선언합니다: var build=f.Menu.Build(); |
| 116 | variable-initializer | 변수의 초기값을 지정합니다: build=f.Menu.Build() |
| 117 | await | 비동기 완료를 기다립니다: await build |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Exception("Expected stale cancellation") |
| 117 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 117 | throw | 예외를 발생/전달합니다: throw new Exception("Expected stale cancellation"); |
| 117 | try | 예외 처리 범위입니다: try |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(ReferenceEquals(oldRows,f.Menu.AllManagedItems)) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(oldRows,f.Menu.AllManagedItems) |
| 119 | assignment | 값을 대상에 대입합니다: f.Store.OnRead=null |
| 119 | await | 비동기 완료를 기다립니다: await f.Menu.Build() |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.Build() |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Menu.SelectedRecipeFile=="OTHER.csv") |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AssertRecipePreview(f) |
| 121 | await | 비동기 완료를 기다립니다: await Check("recipe_cancelled_poll_releases_guard_and_read_failure_keeps_last_valid_preview",async()=> { var f=new RecipeDisplayFixture();await f.Menu.Build();var rows=f.Menu.ShotGroupRows; f.Store.OnRead=(_,_)=>throw new IOExcept |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("recipe_cancelled_poll_releases_guard_and_read_failure_keeps_last_valid_preview",async()=> { var f=new RecipeDisplayFixture();await f.Menu.Build();var rows=f.Menu.ShotGroupRows; f.Store.OnRead=(_,_)=>throw new IOEx… |
| 123 | await | 비동기 완료를 기다립니다: await f.Menu.Build() |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RecipeDisplayFixture() |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.Build() |
| 123 | local-declaration | 지역 변수를 선언합니다: var f=new RecipeDisplayFixture(); |
| 123 | local-declaration | 지역 변수를 선언합니다: var rows=f.Menu.ShotGroupRows; |
| 123 | variable-initializer | 변수의 초기값을 지정합니다: f=new RecipeDisplayFixture() |
| 123 | variable-initializer | 변수의 초기값을 지정합니다: rows=f.Menu.ShotGroupRows |
| 124 | assignment | 값을 대상에 대입합니다: f.Store.OnRead=(_,_)=>throw new IOException("synthetic sharing failure") |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("synthetic sharing failure") |
| 124 | throw | 예외를 발생/전달합니다: throw new IOException("synthetic sharing failure") |
| 125 | await | 비동기 완료를 기다립니다: await f.Menu.RefreshSavedReviewOffsetPreview() |
| 125 | await | 비동기 완료를 기다립니다: await f.Menu.RefreshSavedReviewOffsetPreview() |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.RefreshSavedReviewOffsetPreview() |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.RefreshSavedReviewOffsetPreview() |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(ReferenceEquals(rows,f.Menu.ShotGroupRows)&&f.Messages.Count(m=>m.Contains("미리보기 갱신 실패"))==1) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(rows,f.Menu.ShotGroupRows) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Messages.Count(m=>m.Contains("미리보기 갱신 실패")) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: m.Contains("미리보기 갱신 실패") |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 127 | using-declaration | 정리할 자원을 선언합니다: using var cancel=new CancellationTokenSource(); |
| 127 | variable-initializer | 변수의 초기값을 지정합니다: cancel=new CancellationTokenSource() |
| 128 | assignment | 값을 대상에 대입합니다: f.Store.OnRead=(_,_)=>{cancel.Cancel();return Task.CompletedTask;} |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancel.Cancel() |
| 128 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 129 | await | 비동기 완료를 기다립니다: await f.Menu.RefreshSavedReviewOffsetPreview(cancel.Token) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.RefreshSavedReviewOffsetPreview(cancel.Token) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Exception("Expected cancellation") |
| 129 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 129 | throw | 예외를 발생/전달합니다: throw new Exception("Expected cancellation"); |
| 129 | try | 예외 처리 범위입니다: try |
| 130 | assignment | 값을 대상에 대입합니다: f.Store.OnRead=null |
| 130 | await | 비동기 완료를 기다립니다: await f.Menu.RefreshSavedReviewOffsetPreview() |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.Put("QA",.012,-.023) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.RefreshSavedReviewOffsetPreview() |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AssertRecipePreview(f) |
| 132 | await | 비동기 완료를 기다립니다: await Check("recipe_editor_debounce_cannot_rebuild_after_view_switch",async()=> { var f=new RecipeDisplayFixture();await f.Menu.Build();var rows=f.Menu.ShotGroupRows; typeof(CMenuRecipe).GetMethod("SchedulePreviewRefresh",BindingF |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("recipe_editor_debounce_cannot_rebuild_after_view_switch",async()=> { var f=new RecipeDisplayFixture();await f.Menu.Build();var rows=f.Menu.ShotGroupRows; typeof(CMenuRecipe).GetMethod("SchedulePreviewRefresh",Bind… |
| 134 | await | 비동기 완료를 기다립니다: await f.Menu.Build() |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RecipeDisplayFixture() |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.Build() |
| 134 | local-declaration | 지역 변수를 선언합니다: var f=new RecipeDisplayFixture(); |
| 134 | local-declaration | 지역 변수를 선언합니다: var rows=f.Menu.ShotGroupRows; |
| 134 | variable-initializer | 변수의 초기값을 지정합니다: f=new RecipeDisplayFixture() |
| 134 | variable-initializer | 변수의 초기값을 지정합니다: rows=f.Menu.ShotGroupRows |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMenuRecipe).GetMethod("SchedulePreviewRefresh",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke(f.Menu,null) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMenuRecipe).GetMethod("SchedulePreviewRefresh",BindingFlags.Instance&#124;BindingFlags.NonPublic) |
| 136 | assignment | 값을 대상에 대입합니다: f.View="OTHER" |
| 136 | await | 비동기 완료를 기다립니다: await Task.Delay(550) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(550) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(ReferenceEquals(rows,f.Menu.ShotGroupRows)) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(rows,f.Menu.ShotGroupRows) |
| 137 | assignment | 값을 대상에 대입합니다: f.View="QA" |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMenuRecipe).GetMethod("SchedulePreviewRefresh",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke(f.Menu,null) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMenuRecipe).GetMethod("SchedulePreviewRefresh",BindingFlags.Instance&#124;BindingFlags.NonPublic) |
| 138 | assignment | 값을 대상에 대입합니다: rows=f.Menu.ShotGroupRows |
| 138 | await | 비동기 완료를 기다립니다: await f.Menu.Build() |
| 138 | await | 비동기 완료를 기다립니다: await Task.Delay(550) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.Build() |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(550) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(ReferenceEquals(rows,f.Menu.ShotGroupRows)) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(rows,f.Menu.ShotGroupRows) |
| 140 | await | 비동기 완료를 기다립니다: await Check("recipe_latest_offset_poll_reads_off_calling_thread_and_rebuilds_actual_visible_shot",async()=> { var f=new RecipeDisplayFixture();await f.Menu.Build();var calling=Environment.CurrentManagedThreadId; var before=f.Menu. |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("recipe_latest_offset_poll_reads_off_calling_thread_and_rebuilds_actual_visible_shot",async()=> { var f=new RecipeDisplayFixture();await f.Menu.Build();var calling=Environment.CurrentManagedThreadId; var before=f.M… |
| 142 | await | 비동기 완료를 기다립니다: await f.Menu.Build() |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RecipeDisplayFixture() |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.Build() |
| 142 | local-declaration | 지역 변수를 선언합니다: var f=new RecipeDisplayFixture(); |
| 142 | local-declaration | 지역 변수를 선언합니다: var calling=Environment.CurrentManagedThreadId; |
| 142 | variable-initializer | 변수의 초기값을 지정합니다: f=new RecipeDisplayFixture() |
| 142 | variable-initializer | 변수의 초기값을 지정합니다: calling=Environment.CurrentManagedThreadId |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.Put("QA",.012,-.023) |
| 143 | local-declaration | 지역 변수를 선언합니다: var before=f.Menu.ShotGroupRows[0].CorrectedCenterX; |
| 143 | variable-initializer | 변수의 초기값을 지정합니다: before=f.Menu.ShotGroupRows[0].CorrectedCenterX |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 144 | local-declaration | 지역 변수를 선언합니다: var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 144 | variable-initializer | 변수의 초기값을 지정합니다: entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 145 | local-declaration | 지역 변수를 선언합니다: var release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 145 | variable-initializer | 변수의 초기값을 지정합니다: release=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 146 | assignment | 값을 대상에 대입합니다: f.Store.OnRead=async(_,_)=>{entered.SetResult();await release.Task;} |
| 146 | await | 비동기 완료를 기다립니다: await release.Task |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.SetResult() |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.RefreshSavedReviewOffsetPreview() |
| 147 | local-declaration | 지역 변수를 선언합니다: var refresh=f.Menu.RefreshSavedReviewOffsetPreview(); |
| 147 | variable-initializer | 변수의 초기값을 지정합니다: refresh=f.Menu.RefreshSavedReviewOffsetPreview() |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(entered.Task.Wait(TimeSpan.FromSeconds(5))) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.Task.Wait(TimeSpan.FromSeconds(5)) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(5) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Store.LastReadThread!=calling) |
| 148 | try | 예외 처리 범위입니다: try |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.SetResult() |
| 149 | finally | 종료 정리 구간입니다: finally |
| 150 | await | 비동기 완료를 기다립니다: await refresh |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AssertRecipePreview(f) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Math.Abs(f.Menu.ShotGroupRows[0].CorrectedCenterX-before)>1e-9) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(f.Menu.ShotGroupRows[0].CorrectedCenterX-before) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunRecipeDisplayChecks"]
 N0["L29 foreach"]
 M -->|포함| N0
 N1["L67 catch"]
 M -->|포함| N1
 N2["L67 try"]
 M -->|포함| N2
 N3["L97 for"]
 M -->|포함| N3
 N4["L105 if"]
 M -->|포함| N4
 N5["L117 catch"]
 M -->|포함| N5
 N6["L117 try"]
 M -->|포함| N6
 N7["L129 catch"]
 M -->|포함| N7
 N8["L129 try"]
 M -->|포함| N8
 N9["L148 try"]
 M -->|포함| N9
 N10["L149 finally"]
 N9 -->|포함| N10
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RecipeSaveRows` · L155–156

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:155–156](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L155-L156)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_PARAMETER> Program.RecipeSaveRows(Drilling.UI.Menu.Menus.CMenuRecipe) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_PARAMETER> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:172:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| menu | Drilling.UI.Menu.Menus.CMenuRecipe | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 156 | typeof(CMenuRecipe).GetMethod("BuildRecipeParameters",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |
| 156 | typeof(CMenuRecipe).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMenuRecipe).GetMethod("BuildRecipeParameters",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke(menu,["QA"]) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMenuRecipe).GetMethod("BuildRecipeParameters",BindingFlags.Instance&#124;BindingFlags.NonPublic) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RecipeFinalOffsets` · L157–158

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:157–158](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L157-L158)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<(int, int), (double, double)> Program.RecipeFinalOffsets(Drilling.UI.Menu.Menus.CMenuRecipe) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<(int, int), (double, double)> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:172:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| menu | Drilling.UI.Menu.Menus.CMenuRecipe | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 158 | typeof(CMenuRecipe).GetMethod("BuildFinalShotOffsets",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |
| 158 | typeof(CMenuRecipe).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |
| 158 | new ST_ALIGN_KEY_MARGINS | resolved | Drilling.Common.Managers.ST_ALIGN_KEY_MARGINS.ST_ALIGN_KEY_MARGINS(double, double) · Drilling.Common/Managers/CAlignKeyMarginSettings.cs:6 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMenuRecipe).GetMethod("BuildFinalShotOffsets",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke(menu,[menu.AllManagedItems,new ST_ALIGN_KEY_MARGINS(0,0)]) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMenuRecipe).GetMethod("BuildFinalShotOffsets",BindingFlags.Instance&#124;BindingFlags.NonPublic) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_ALIGN_KEY_MARGINS(0,0) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AssertRecipePreview` · L159–167

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:159–167](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L159-L167)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.AssertRecipePreview(Program.RecipeDisplayFixture) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:172:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.RecipeDisplayFixture | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 161 | f.Menu.AllManagedItems.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_RECIPE_PARAMETER_EDITOR_ITEM>.ToDictionary<Drilling.UI.Menu.Menus.ST_RECIPE_PARAMETER_EDITOR_ITEM, string, string>(System.Func<Drilling.UI.Menu.Menus.ST_RECIPE_PARAMETER_EDITOR_ITEM, string>, System.Func<Drilling.UI.Menu.Menus.ST_RECIPE_PARAMETER_EDITOR_ITEM, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 163 | CReviewOffsetData.ApplyToParameters | candidate | OverloadResolutionFailure |
| 163 | f.Store.Files.GetValueOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA>.GetValueOrDefault<string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA>(string) |
| 163 | ST_REVIEW_OFFSET_FILE_DATA.Empty | candidate | OverloadResolutionFailure |
| 164 | CShotCoordinatePlanBuilder.Build(parameters).Shots.GroupBy(s=>(s.CellNo,s.CellShotNo)).ToDictionary | resolved | System.Collections.Generic.Dictionary<(int CellNo, int CellShotNo), (double, double)> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int CellShotNo), Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>>.ToDictionary<System.Linq.IGrouping<(int CellNo, int CellShotNo), Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>, (int CellNo, int CellShotNo), (double, double)>(System.Func<System.Linq.IGrouping<(int CellNo, int CellShotNo), Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>, (int CellNo, int CellShotNo)>, System.Func<System.Linq.IGrouping<(int CellNo, int CellShotNo), Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>, (double, double)>) |
| 164 | CShotCoordinatePlanBuilder.Build(parameters).Shots.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int CellNo, int CellShotNo), Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.GroupBy<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, (int CellNo, int CellShotNo)>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, (int CellNo, int CellShotNo)>) |
| 164 | CShotCoordinatePlanBuilder.Build | resolved | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Drilling.Common.Recipe.CShotCoordinatePlanBuilder.Build(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:11 |
| 164 | g.First | resolved | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.First<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>() |
| 165 | RecipeFinalOffsets | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 165 | True | candidate | OverloadResolutionFailure |
| 166 | True | candidate | OverloadResolutionFailure |
| 166 | Math.Abs | resolved | double System.Math.Abs(double) |
| 166 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Menu.AllManagedItems.ToDictionary(r=>r.Key,r=>r.Value,StringComparer.OrdinalIgnoreCase) |
| 161 | local-declaration | 지역 변수를 선언합니다: var parameters=f.Menu.AllManagedItems.ToDictionary(r=>r.Key,r=>r.Value,StringComparer.OrdinalIgnoreCase); |
| 161 | variable-initializer | 변수의 초기값을 지정합니다: parameters=f.Menu.AllManagedItems.ToDictionary(r=>r.Key,r=>r.Value,StringComparer.OrdinalIgnoreCase) |
| 162 | assignment | 값을 대상에 대입합니다: parameters[CAlignKeyMarginSettings.MarginXKey]="0" |
| 162 | assignment | 값을 대상에 대입합니다: parameters[CAlignKeyMarginSettings.MarginYKey]="0" |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.ApplyToParameters(parameters,f.Store.Files.GetValueOrDefault(f.View)??ST_REVIEW_OFFSET_FILE_DATA.Empty(f.View)) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.Files.GetValueOrDefault(f.View) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_REVIEW_OFFSET_FILE_DATA.Empty(f.View) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.Build(parameters).Shots.GroupBy(s=>(s.CellNo,s.CellShotNo)).ToDictionary(g=>g.Key,g=>{var s=g.First();return(s.FinalScannerOffsetX-s.RecipeOffsetX,s.FinalScannerOffsetY-s.RecipeOffsetY);}) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.Build(parameters).Shots.GroupBy(s=>(s.CellNo,s.CellShotNo)) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.Build(parameters) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.First() |
| 164 | local-declaration | 지역 변수를 선언합니다: var expected=CShotCoordinatePlanBuilder.Build(parameters).Shots.GroupBy(s=>(s.CellNo,s.CellShotNo)).ToDictionary(g=>g.Key,g=>{var s=g.First();return(s.FinalScannerOffsetX-s.RecipeOffsetX,s.FinalScannerOffsetY-s.RecipeOffsetY);}); |
| 164 | local-declaration | 지역 변수를 선언합니다: var s=g.First(); |
| 164 | return | 호출자에게 값 또는 제어를 반환합니다: return(s.FinalScannerOffsetX-s.RecipeOffsetX,s.FinalScannerOffsetY-s.RecipeOffsetY); |
| 164 | variable-initializer | 변수의 초기값을 지정합니다: expected=CShotCoordinatePlanBuilder.Build(parameters).Shots.GroupBy(s=>(s.CellNo,s.CellShotNo)).ToDictionary(g=>g.Key,g=>{var s=g.First();return(s.FinalScannerOffsetX-s.RecipeOffsetX,s.FinalScannerOffsetY-s.RecipeOffsetY);}) |
| 164 | variable-initializer | 변수의 초기값을 지정합니다: s=g.First() |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RecipeFinalOffsets(f.Menu) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(actual.Count>0&&actual.Count==expected.Count) |
| 165 | local-declaration | 지역 변수를 선언합니다: var actual=RecipeFinalOffsets(f.Menu); |
| 165 | variable-initializer | 변수의 초기값을 지정합니다: actual=RecipeFinalOffsets(f.Menu) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Math.Abs(actual[p.Key].Item1-p.Value.Item1)<1e-9&&Math.Abs(actual[p.Key].Item2-p.Value.Item2)<1e-9) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(actual[p.Key].Item1-p.Value.Item1) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(actual[p.Key].Item2-p.Value.Item2) |
| 166 | foreach | 컬렉션 요소를 순회합니다: foreach (var p in expected) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AssertRecipePreview"]
 N0["L166 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `View` · L171–171

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:171–171](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L171-L171)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.RecipeDisplayFixture.View |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:13278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 171 | variable-initializer | 변수의 초기값을 지정합니다: View="QA" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Selected` · L171–171

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:171–171](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L171-L171)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.RecipeDisplayFixture.Selected |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:13278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 171 | variable-initializer | 변수의 초기값을 지정합니다: Selected="QA" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Category` · L171–171

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:171–171](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L171-L171)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.RecipeDisplayFixture.Category |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:13278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 171 | variable-initializer | 변수의 초기값을 지정합니다: Category="CELL" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Messages` · L172–172

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:172–172](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L172-L172)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<string> Program.RecipeDisplayFixture.Messages |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | System.Collections.Generic.List<string> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:13278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 172 | variable-initializer | 변수의 초기값을 지정합니다: Messages=[] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Store` · L173–173

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:173–173](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L173-L173)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Program.RecipeDisplayOffsets Program.RecipeDisplayFixture.Store |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | Program.RecipeDisplayOffsets |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:13278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 173 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 173 | variable-initializer | 변수의 초기값을 지정합니다: Store=new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Menu` · L174–174

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:174–174](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L174-L174)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CMenuRecipe Program.RecipeDisplayFixture.Menu |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CMenuRecipe |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:13278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L175–181

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:175–181](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L175-L181)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Program.RecipeDisplayFixture.RecipeDisplayFixture() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:13278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 177 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 177 | new CRecipeManager | resolved | Drilling.Common.Managers.CRecipeManager.CRecipeManager(Drilling.Common.Managers.CRecipeFileBase) · Drilling.Common/Managers/CRecipeManager.cs:11 |
| 177 | new RecipeDisplayRecipes | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 179 | new | resolved | Drilling.UI.Menu.Menus.CMenuRecipe.CMenuRecipe(Drilling.Common.Managers.CRecipeManager, Drilling.Common.Managers.CSettingManager, System.Func<string>, System.Action<string>, System.Func<string>, System.Action<string>, System.Func<string>, System.Action<string>, System.Func<Drilling.UI.Menu.Menus.CMenuRecipe?>, System.Action<string>, System.Action<Drilling.UI.Menu.Menus.EN_MENU, string>, System.Action, System.Func<System.Threading.Tasks.Task>, Drilling.Common.Review.CReviewOffsetFileBase?) · Drilling.UI/Menu/Menus/CMenuRecipe.cs:79 |
| 180 | typeof(CMenuRecipe).GetField("_isCellDetailVisible",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.SetValue | resolved | void System.Reflection.FieldInfo.SetValue(object?, object?) |
| 180 | typeof(CMenuRecipe).GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string, System.Reflection.BindingFlags) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 177 | assignment | 값을 대상에 대입합니다: Id="OTHER" |
| 177 | assignment | 값을 대상에 대입합니다: Name="OTHER" |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CRecipeManager(new RecipeDisplayRecipes([f.Recipe,f.Recipe with{Id="OTHER",Name="OTHER"}])) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RecipeDisplayRecipes([f.Recipe,f.Recipe with{Id="OTHER",Name="OTHER"}]) |
| 177 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 177 | local-declaration | 지역 변수를 선언합니다: var recipes=new CRecipeManager(new RecipeDisplayRecipes([f.Recipe,f.Recipe with{Id="OTHER",Name="OTHER"}])); |
| 177 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 177 | variable-initializer | 변수의 초기값을 지정합니다: recipes=new CRecipeManager(new RecipeDisplayRecipes([f.Recipe,f.Recipe with{Id="OTHER",Name="OTHER"}])) |
| 178 | local-declaration | 지역 변수를 선언합니다: CMenuRecipe? menu=null; |
| 178 | variable-initializer | 변수의 초기값을 지정합니다: menu=null |
| 179 | assignment | 값을 대상에 대입합니다: Menu=menu=new(recipes,f.Settings,()=>Selected,s=>Selected=s,()=>View,s=>View=s,()=>Category,s=>Category=s,()=>menu,Messages.Add,(_,_)=>{},()=>{},()=>Task.CompletedTask,Store) |
| 179 | assignment | 값을 대상에 대입합니다: menu=new(recipes,f.Settings,()=>Selected,s=>Selected=s,()=>View,s=>View=s,()=>Category,s=>Category=s,()=>menu,Messages.Add,(_,_)=>{},()=>{},()=>Task.CompletedTask,Store) |
| 179 | assignment | 값을 대상에 대입합니다: Selected=s |
| 179 | assignment | 값을 대상에 대입합니다: View=s |
| 179 | assignment | 값을 대상에 대입합니다: Category=s |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(recipes,f.Settings,()=>Selected,s=>Selected=s,()=>View,s=>View=s,()=>Category,s=>Category=s,()=>menu,Messages.Add,(_,_)=>{},()=>{},()=>Task.CompletedTask,Store) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMenuRecipe).GetField("_isCellDetailVisible",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.SetValue(Menu,true) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMenuRecipe).GetField("_isCellDetailVisible",BindingFlags.Instance&#124;BindingFlags.NonPublic) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadAll` · L185–185

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:185–185](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L185-L185)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>> Program.RecipeDisplayRecipes.LoadAll(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:14118:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 185 | Task.FromResult | resolved | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>> System.Threading.Tasks.Task.FromResult<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>>(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.FromResult(recipes) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Find` · L186–186

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:186–186](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L186-L186)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Managers.ST_RECIPE_DEFINITION?> Program.RecipeDisplayRecipes.Find(string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Managers.ST_RECIPE_DEFINITION?> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:14118:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | string | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 186 | Task.FromResult | resolved | System.Threading.Tasks.Task<Drilling.Common.Managers.ST_RECIPE_DEFINITION?> System.Threading.Tasks.Task.FromResult<Drilling.Common.Managers.ST_RECIPE_DEFINITION?>(Drilling.Common.Managers.ST_RECIPE_DEFINITION?) |
| 186 | recipes.FirstOrDefault | resolved | Drilling.Common.Managers.ST_RECIPE_DEFINITION? System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_DEFINITION>.FirstOrDefault<Drilling.Common.Managers.ST_RECIPE_DEFINITION>(System.Func<Drilling.Common.Managers.ST_RECIPE_DEFINITION, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.FromResult(recipes.FirstOrDefault(r=>r.Id==id)) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipes.FirstOrDefault(r=>r.Id==id) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Save` · L187–187

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:187–187](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L187-L187)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RecipeDisplayRecipes.Save(Drilling.Common.Managers.ST_RECIPE_DEFINITION, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:14118:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipe | Drilling.Common.Managers.ST_RECIPE_DEFINITION | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 187 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException() |
| 187 | throw | 예외를 발생/전달합니다: throw new NotSupportedException() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Rename` · L188–188

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:188–188](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L188-L188)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RecipeDisplayRecipes.Rename(string, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:14118:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| oldId | string | None | False /  |
| id | string | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 188 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException() |
| 188 | throw | 예외를 발생/전달합니다: throw new NotSupportedException() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Delete` · L189–189

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:189–189](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L189-L189)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RecipeDisplayRecipes.Delete(string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:14118:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | string | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 189 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException() |
| 189 | throw | 예외를 발생/전달합니다: throw new NotSupportedException() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadHistory` · L190–190

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:190–190](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L190-L190)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_HISTORY>> Program.RecipeDisplayRecipes.LoadHistory(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_HISTORY>> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:14118:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 190 | Task.FromResult<IReadOnlyList<ST_RECIPE_HISTORY>> | resolved | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_HISTORY>> System.Threading.Tasks.Task.FromResult<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_HISTORY>>(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_HISTORY>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.FromResult<IReadOnlyList<ST_RECIPE_HISTORY>>([]) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RecordSelection` · L191–191

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:191–191](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L191-L191)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RecipeDisplayRecipes.RecordSelection(string, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:14118:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| previous | string | None | False /  |
| id | string | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Files` · L195–195

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L195-L195)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Program.RecipeDisplayOffsets.Files |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:15199:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 195 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.OrdinalIgnoreCase) |
| 195 | variable-initializer | 변수의 초기값을 지정합니다: Files=new(StringComparer.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `OnRead` · L196–196

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:196–196](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L196-L196)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<string, System.Threading.CancellationToken, System.Threading.Tasks.Task>? Program.RecipeDisplayOffsets.OnRead |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Func<string, System.Threading.CancellationToken, System.Threading.Tasks.Task>? |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:15199:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Reads` · L197–197

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:197–197](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L197-L197)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.RecipeDisplayOffsets.Reads |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:15199:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `LastReadThread` · L197–197

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:197–197](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L197-L197)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.RecipeDisplayOffsets.LastReadThread |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:15199:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `LastRecipe` · L198–198

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:198–198](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L198-L198)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.RecipeDisplayOffsets.LastRecipe |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:15199:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 198 | variable-initializer | 변수의 초기값을 지정합니다: LastRecipe="" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Put` · L199–200

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:199–200](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L199-L200)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RecipeDisplayOffsets.Put(string, double, double, bool) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:15199:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | string | None | False /  |
| x | double | None | False /  |
| y | double | None | False /  |
| init | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 200 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 200 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 200 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 200 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 200 | assignment | 값을 대상에 대입합니다: Files[id]=new(id,"synthetic/same.csv","same.csv",DateTimeOffset.UnixEpoch,[new(1,"A1",x,y){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=init}]){ContentSha256=Guid.NewGuid().ToString("N")} |
| 200 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 200 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=init |
| 200 | assignment | 값을 대상에 대입합니다: ContentSha256=Guid.NewGuid().ToString("N") |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(id,"synthetic/same.csv","same.csv",DateTimeOffset.UnixEpoch,[new(1,"A1",x,y){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=init}]){ContentSha256=Guid.NewGuid().ToString("N")} |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",x,y){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=init} |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RootPath` · L201–201

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:201–201](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L201-L201)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.RecipeDisplayOffsets.RootPath |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:15199:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadLatest` · L202–207

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:202–207](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L202-L207)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Program.RecipeDisplayOffsets.LoadLatest(string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:15199:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | string | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 204 | Interlocked.Increment | resolved | int System.Threading.Interlocked.Increment(ref int) |
| 205 | OnRead | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<string, System.Threading.CancellationToken, System.Threading.Tasks.Task>.Invoke(string, System.Threading.CancellationToken) |
| 205 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 206 | Files.GetValueOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA>.GetValueOrDefault<string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA>(string) |
| 206 | ST_REVIEW_OFFSET_FILE_DATA.Empty | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 204 | assignment | 값을 대상에 대입합니다: LastReadThread=Environment.CurrentManagedThreadId |
| 204 | assignment | 값을 대상에 대입합니다: LastRecipe=id |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Increment(ref Reads) |
| 205 | await | 비동기 완료를 기다립니다: await OnRead(id,token) |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OnRead(id,token) |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 205 | if | 조건에 따라 분기합니다: if (OnRead is not null) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Files.GetValueOrDefault(id) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_REVIEW_OFFSET_FILE_DATA.Empty(id) |
| 206 | return | 호출자에게 값 또는 제어를 반환합니다: return Files.GetValueOrDefault(id)??ST_REVIEW_OFFSET_FILE_DATA.Empty(id); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LoadLatest"]
 N0["L205 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveNew` · L208–208

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:208–208](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L208-L208)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Program.RecipeDisplayOffsets.SaveNew(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:15199:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 208 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException() |
| 208 | throw | 예외를 발생/전달합니다: throw new NotSupportedException() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindSourceApplication` · L209–209

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:209–209](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L209-L209)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?> Program.RecipeDisplayOffsets.FindSourceApplication(string, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:15199:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | string | None | False /  |
| path | string | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 209 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException() |
| 209 | throw | 예외를 발생/전달합니다: throw new NotSupportedException() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveNewFromSource` · L210–210

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:210–210](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L210-L210)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Program.RecipeDisplayOffsets.SaveNewFromSource(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, bool, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:15199:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> | None | False /  |
| path | string | None | False /  |
| duplicate | bool | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 210 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException() |
| 210 | throw | 예외를 발생/전달합니다: throw new NotSupportedException() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RollbackLatest` · L211–211

[tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:211–211](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs#L211-L211)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_ROLLBACK_RESULT> Program.RecipeDisplayOffsets.RollbackLatest(string, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_ROLLBACK_RESULT> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs:15199:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | string | None | False /  |
| path | string | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 211 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException() |
| 211 | throw | 예외를 발생/전달합니다: throw new NotSupportedException() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/BackendReadHarness/RecipeDisplayCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
