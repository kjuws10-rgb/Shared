# tests/ManualInspection/ControllerHarness/BulkHistoryCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 50e87df44a405ce38b0eabcf1773a056147cb7853f2d23b77ab592fa0ca61eb2 |
| 파일 분류 | code |
| 원본 크기/행 | 11,025 bytes / 113 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/BulkHistoryCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/ce98dcef15bdc8f2a4a4.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 7–113 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunBulkHistoryChecks | MethodDeclaration | L9–112 | System.Threading.Tasks.Task Program.RunBulkHistoryChecks() |
| SaveFresh | LocalFunctionStatement | L11–12 | System.Threading.Tasks.Task SaveFresh(Program.FakeBackend, Drilling.UI.Menu.Menus.CManualInspectionController, int) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunBulkHistoryChecks` · L9–112

[tests/ManualInspection/ControllerHarness/BulkHistoryCases.cs:9–112](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/BulkHistoryCases.cs#L9-L112)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunBulkHistoryChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/BulkHistoryCases.cs:150:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | Check | candidate | OverloadResolutionFailure |
| 15 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | True | candidate | OverloadResolutionFailure |
| 16 | c.Snapshot.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 17 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 17 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 19 | Check | candidate | OverloadResolutionFailure |
| 21 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | f.Source.Points.Select(p=>p.Key=="P2"?p with{Judge="NG"}:p.Key=="P3"?p with{Judge="UNMEASURED",ErrorXUm=null,ErrorYUm=null,Source="KEPT",OriginalMeasurement=null}:p).ToArray | unresolved | None |
| 21 | f.Source.Points.Select | unresolved | None |
| 22 | Do | candidate | OverloadResolutionFailure |
| 22 | True | candidate | OverloadResolutionFailure |
| 22 | Do | candidate | OverloadResolutionFailure |
| 23 | Near | candidate | OverloadResolutionFailure |
| 23 | c.Snapshot.Points.Single | unresolved | None |
| 23 | Near | candidate | OverloadResolutionFailure |
| 23 | c.Snapshot.Points.Single | unresolved | None |
| 23 | True | candidate | OverloadResolutionFailure |
| 25 | Check | candidate | OverloadResolutionFailure |
| 27 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | True | candidate | OverloadResolutionFailure |
| 28 | c.Snapshot.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 29 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | True | candidate | OverloadResolutionFailure |
| 31 | Check | candidate | OverloadResolutionFailure |
| 33 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | True | candidate | OverloadResolutionFailure |
| 34 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | True | candidate | OverloadResolutionFailure |
| 37 | Check | candidate | OverloadResolutionFailure |
| 39 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | f.Source.Points.Select(p=>p.Key=="P2"?p with{ErrorXUm=999,OriginalMeasurement=p.OriginalMeasurement! with{ErrorXUm=999}}:p).ToArray | unresolved | None |
| 39 | f.Source.Points.Select | unresolved | None |
| 40 | Do | candidate | OverloadResolutionFailure |
| 40 | Do | candidate | OverloadResolutionFailure |
| 41 | True | candidate | OverloadResolutionFailure |
| 41 | c.Snapshot.Points.Single | unresolved | None |
| 41 | c.Snapshot.Points.Single | unresolved | None |
| 43 | Check | candidate | OverloadResolutionFailure |
| 45 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | SaveFresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | True | candidate | OverloadResolutionFailure |
| 47 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | True | candidate | OverloadResolutionFailure |
| 50 | Check | candidate | OverloadResolutionFailure |
| 52 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | SaveFresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | True | candidate | OverloadResolutionFailure |
| 53 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | True | candidate | OverloadResolutionFailure |
| 54 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | True | candidate | OverloadResolutionFailure |
| 55 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | True | candidate | OverloadResolutionFailure |
| 57 | Check | candidate | OverloadResolutionFailure |
| 59 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | SaveFresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | SaveFresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | True | candidate | OverloadResolutionFailure |
| 60 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | True | candidate | OverloadResolutionFailure |
| 63 | Check | candidate | OverloadResolutionFailure |
| 65 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | SaveFresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | SaveFresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | SaveFresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | SaveFresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | True | candidate | OverloadResolutionFailure |
| 66 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Check | candidate | OverloadResolutionFailure |
| 70 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | SaveFresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | True | candidate | OverloadResolutionFailure |
| 71 | f.SavedConsumption.Any | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Any<System.Collections.Generic.KeyValuePair<string, string>>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, bool>) |
| 72 | JsonSerializer.Deserialize<JsonElement> | resolved | System.Text.Json.JsonElement System.Text.Json.JsonSerializer.Deserialize<System.Text.Json.JsonElement>(string, System.Text.Json.JsonSerializerOptions?) |
| 72 | f.SourceIds.Last | resolved | string System.Collections.Generic.IEnumerable<string>.Last<string>() |
| 72 | True | candidate | OverloadResolutionFailure |
| 72 | identity.GetProperty("Kind").GetString | resolved | string? System.Text.Json.JsonElement.GetString() |
| 72 | identity.GetProperty | resolved | System.Text.Json.JsonElement System.Text.Json.JsonElement.GetProperty(string) |
| 74 | Check | candidate | OverloadResolutionFailure |
| 76 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | True | candidate | OverloadResolutionFailure |
| 78 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | True | candidate | OverloadResolutionFailure |
| 80 | Check | candidate | OverloadResolutionFailure |
| 82 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | SaveFresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | SaveFresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 83 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Do | candidate | OverloadResolutionFailure |
| 85 | True | candidate | OverloadResolutionFailure |
| 85 | Do | candidate | OverloadResolutionFailure |
| 85 | Near | candidate | OverloadResolutionFailure |
| 87 | Check | candidate | OverloadResolutionFailure |
| 89 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | f.Source.Points.Select(p=>p.OffsetKey).ToHashSet | unresolved | None |
| 89 | f.Source.Points.Select | unresolved | None |
| 90 | f.Source.Points.Select(p=>p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,IsMeasurementOffsetInitialized=true}).ToArray | unresolved | None |
| 90 | f.Source.Points.Select | unresolved | None |
| 91 | Do | candidate | OverloadResolutionFailure |
| 91 | True | candidate | OverloadResolutionFailure |
| 91 | c.Snapshot.Points.All | unresolved | None |
| 92 | Do | candidate | OverloadResolutionFailure |
| 92 | Do | candidate | OverloadResolutionFailure |
| 92 | True | candidate | OverloadResolutionFailure |
| 93 | Do | candidate | OverloadResolutionFailure |
| 93 | True | candidate | OverloadResolutionFailure |
| 95 | Check | candidate | OverloadResolutionFailure |
| 97 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | f.Source.Points.Select(p=>p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,IsMeasurementOffsetInitialized=true}).ToArray | unresolved | None |
| 97 | f.Source.Points.Select | unresolved | None |
| 98 | empty.Select(p=>p.OffsetKey).ToHashSet | unresolved | None |
| 98 | empty.Select | unresolved | None |
| 98 | Do | candidate | OverloadResolutionFailure |
| 99 | Archive | candidate | OverloadResolutionFailure |
| 99 | OpenFile | candidate | OverloadResolutionFailure |
| 100 | Do | candidate | OverloadResolutionFailure |
| 100 | Do | candidate | OverloadResolutionFailure |
| 101 | Do | candidate | OverloadResolutionFailure |
| 101 | True | candidate | OverloadResolutionFailure |
| 102 | c.Snapshot.Points.Single | unresolved | None |
| 102 | Near | candidate | OverloadResolutionFailure |
| 102 | True | candidate | OverloadResolutionFailure |
| 104 | Check | candidate | OverloadResolutionFailure |
| 106 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | SaveFresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | SaveFresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | Archive | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | OpenFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | True | candidate | OverloadResolutionFailure |
| 107 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | True | candidate | OverloadResolutionFailure |
| 109 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | True | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | await | 비동기 완료를 기다립니다: await Check("bulk_apply_uses_entire_model_not_selected_or_filtered_subset",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,["P1"]); True(f.Saves==1&&f.Executed.Count==0&&c.Snapshot.Points.Al |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_apply_uses_entire_model_not_selected_or_filtered_subset",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,["P1"]); True(f.Saves==1&&f.Executed.Count==0&&c.Snapshot.Point… |
| 15 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 15 | await | 비동기 완료를 기다립니다: await Loaded() |
| 15 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,["P1"]) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,["P1"]) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.Executed.Count==0&&c.Snapshot.Points.All(p=>p.BaseXUm!=0)&&c.Snapshot.UndoOffsetCount==1) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p=>p.BaseXUm!=0) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points.Single(p=>p.Key=="P1").BaseXUm,3) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points.Single(p=>p.Key=="P3").BaseXUm,1) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 19 | await | 비동기 완료를 기다립니다: await Check("bulk_apply_skips_ng_and_unmeasured_without_saving_them_as_zero_results",async()=> { var(f,c)=Fixture();f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P2"?p with{Judge="NG"}:p.Key=="P3"?p with{Judge="U |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_apply_skips_ng_and_unmeasured_without_saving_them_as_zero_results",async()=> { var(f,c)=Fixture();f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P2"?p with{Judge="NG"}:p.Key=="P3"?p with{Judg… |
| 21 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 21 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P2"?p with{Judge="NG"}:p.Key=="P3"?p with{Judge="UNMEASURED",ErrorXUm=null,ErrorYUm=null,Source="KEPT",OriginalMeasurement=null}:p).ToArray()} |
| 21 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p.Key=="P2"?p with{Judge="NG"}:p.Key=="P3"?p with{Judge="UNMEASURED",ErrorXUm=null,ErrorYUm=null,Source="KEPT",OriginalMeasurement=null}:p).ToArray() |
| 21 | assignment | 값을 대상에 대입합니다: Judge="NG" |
| 21 | assignment | 값을 대상에 대입합니다: Judge="UNMEASURED" |
| 21 | assignment | 값을 대상에 대입합니다: ErrorXUm=null |
| 21 | assignment | 값을 대상에 대입합니다: ErrorYUm=null |
| 21 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 21 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P2"?p with{Judge="NG"}:p.Key=="P3"?p with{Judge="UNMEASURED",ErrorXUm=null,ErrorYUm=null,Source="KEPT",OriginalMeasurement=null}:p).ToArray() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P2"?p with{Judge="NG"}:p.Key=="P3"?p with{Judge="UNMEASURED",ErrorXUm=null,ErrorYUm=null,Source="KEPT",OriginalMeasurement=null}:p) |
| 21 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P2"?p with{Judge="NG"}:p.Key=="P3"?p with{Judge="UNMEASURED",ErrorXUm=null,ErrorYUm=null,Source="KEPT",OriginalMeasurement=null}:p |
| 21 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P3"?p with{Judge="UNMEASURED",ErrorXUm=null,ErrorYUm=null,Source="KEPT",OriginalMeasurement=null}:p |
| 22 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 22 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.BulkEligibleCount==1) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points.Single(p=>p.Key=="P1").BaseXUm,3) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points.Single(p=>p.Key=="P2").BaseXUm,0) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&!c.Snapshot.CanBulkApply) |
| 25 | await | 비동기 완료를 기다립니다: await Check("bulk_failed_save_keeps_original_baseline_and_history_then_allows_retry",async()=> { var(f,c)=await Loaded();f.FailSave=true;await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)); True(f.Saves==0&&c.Snapshot |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_failed_save_keeps_original_baseline_and_history_then_allows_retry",async()=> { var(f,c)=await Loaded();f.FailSave=true;await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)); True(f.Saves==0&&c.Snap… |
| 27 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 27 | assignment | 값을 대상에 대입합니다: f.FailSave=true |
| 27 | await | 비동기 완료를 기다립니다: await Loaded() |
| 27 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&c.Snapshot.UndoOffsetCount==0&&c.Snapshot.RedoOffsetCount==0&&c.Snapshot.Points.All(p=>p.BaseXUm==0)&&!c.IsBusy) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p=>p.BaseXUm==0) |
| 29 | assignment | 값을 대상에 대입합니다: f.FailSave=false |
| 29 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.UndoOffsetCount==1) |
| 31 | await | 비동기 완료를 기다립니다: await Check("bulk_already_consumed_measurements_do_not_create_another_revision",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply);var revision=c.Snapshot.ActiveRevisionId; True(!c.Snapshot.Ca |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_already_consumed_measurements_do_not_create_another_revision",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply);var revision=c.Snapshot.ActiveRevisionId; True(!c.Snapsho… |
| 33 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 33 | await | 비동기 완료를 기다립니다: await Loaded() |
| 33 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 33 | local-declaration | 지역 변수를 선언합니다: var revision=c.Snapshot.ActiveRevisionId; |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: revision=c.Snapshot.ActiveRevisionId |
| 34 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.CanBulkApply&&c.Snapshot.BulkEligibleCount==0) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply)) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.ActiveRevisionId==revision&&c.Snapshot.UndoOffsetCount==1) |
| 37 | await | 비동기 완료를 기다립니다: await Check("bulk_numeric_exclusion_keeps_invalid_rows_and_saves_valid_points",async()=> { var(f,c)=Fixture();f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P2"?p with{ErrorXUm=999,OriginalMeasurement=p.OriginalMe |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_numeric_exclusion_keeps_invalid_rows_and_saves_valid_points",async()=> { var(f,c)=Fixture();f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P2"?p with{ErrorXUm=999,OriginalMeasurement=p.Origin… |
| 39 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 39 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P2"?p with{ErrorXUm=999,OriginalMeasurement=p.OriginalMeasurement! with{ErrorXUm=999}}:p).ToArray()} |
| 39 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p.Key=="P2"?p with{ErrorXUm=999,OriginalMeasurement=p.OriginalMeasurement! with{ErrorXUm=999}}:p).ToArray() |
| 39 | assignment | 값을 대상에 대입합니다: ErrorXUm=999 |
| 39 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=p.OriginalMeasurement! with{ErrorXUm=999} |
| 39 | assignment | 값을 대상에 대입합니다: ErrorXUm=999 |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P2"?p with{ErrorXUm=999,OriginalMeasurement=p.OriginalMeasurement! with{ErrorXUm=999}}:p).ToArray() |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P2"?p with{ErrorXUm=999,OriginalMeasurement=p.OriginalMeasurement! with{ErrorXUm=999}}:p) |
| 39 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P2"?p with{ErrorXUm=999,OriginalMeasurement=p.OriginalMeasurement! with{ErrorXUm=999}}:p |
| 40 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 40 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&c.Snapshot.Points.Single(p=>p.Key=="P2").BaseXUm==0&&c.Snapshot.Points.Single(p=>p.Key=="P1").BaseXUm==3&&c.Snapshot.UndoOffsetCount==1) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P2") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 43 | await | 비동기 완료를 기다립니다: await Check("undo_and_redo_restore_actual_written_values_without_motion",async()=> { var(f,c)=await Loaded();for(var n=1;n<=3;n++)await SaveFresh(f,c,n);var moves=f.Executed.Count; await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOff |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("undo_and_redo_restore_actual_written_values_without_motion",async()=> { var(f,c)=await Loaded();for(var n=1;n<=3;n++)await SaveFresh(f,c,n);var moves=f.Executed.Count; await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Und… |
| 45 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 45 | await | 비동기 완료를 기다립니다: await Loaded() |
| 45 | await | 비동기 완료를 기다립니다: await SaveFresh(f,c,n) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveFresh(f,c,n) |
| 45 | for | 초기화·조건·증감이 있는 반복입니다: for (var n=1; n<=3; n++) |
| 45 | local-declaration | 지역 변수를 선언합니다: var moves=f.Executed.Count; |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: n=1 |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: moves=f.Executed.Count |
| 46 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 46 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points[0].BaseXUm,3) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points[0].BaseXUm,1) |
| 47 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.UndoOffsetCount==1&&c.Snapshot.RedoOffsetCount==2) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points[0].BaseXUm,3) |
| 48 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points[0].BaseXUm,6) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.Count==moves&&f.Saves==7&&!c.Snapshot.CanRedoOffsets) |
| 50 | await | 비동기 완료를 기다립니다: await Check("undo_redo_are_bounded_at_ten_and_never_pass_either_end",async()=> { var(f,c)=await Loaded();for(var n=1;n<=14;n++)await SaveFresh(f,c,n);True(c.Snapshot.UndoOffsetCount==10); for(var n=0;n<10;n++)await Do(c,EN_MANUAL_ |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("undo_redo_are_bounded_at_ten_and_never_pass_either_end",async()=> { var(f,c)=await Loaded();for(var n=1;n<=14;n++)await SaveFresh(f,c,n);True(c.Snapshot.UndoOffsetCount==10); for(var n=0;n<10;n++)await Do(c,EN_MAN… |
| 52 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 52 | await | 비동기 완료를 기다립니다: await Loaded() |
| 52 | await | 비동기 완료를 기다립니다: await SaveFresh(f,c,n) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveFresh(f,c,n) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.UndoOffsetCount==10) |
| 52 | for | 초기화·조건·증감이 있는 반복입니다: for (var n=1; n<=14; n++) |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: n=1 |
| 53 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points[0].BaseXUm,10) |
| 53 | for | 초기화·조건·증감이 있는 반복입니다: for (var n=0; n<10; n++) |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: n=0 |
| 54 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets)) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.CanUndoOffsets&&c.Snapshot.RedoOffsetCount==10) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets)) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==saves) |
| 54 | local-declaration | 지역 변수를 선언합니다: var saves=f.Saves; |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: saves=f.Saves |
| 55 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points[0].BaseXUm,105) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.CanRedoOffsets) |
| 55 | for | 초기화·조건·증감이 있는 반복입니다: for (var n=0; n<10; n++) |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: n=0 |
| 57 | await | 비동기 완료를 기다립니다: await Check("failed_undo_or_redo_save_preserves_cursor_and_active_value",async()=> { var(f,c)=await Loaded();await SaveFresh(f,c,1);await SaveFresh(f,c,2);f.FailSave=true;await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOf |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("failed_undo_or_redo_save_preserves_cursor_and_active_value",async()=> { var(f,c)=await Loaded();await SaveFresh(f,c,1);await SaveFresh(f,c,2);f.FailSave=true;await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Un… |
| 59 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 59 | assignment | 값을 대상에 대입합니다: f.FailSave=true |
| 59 | await | 비동기 완료를 기다립니다: await Loaded() |
| 59 | await | 비동기 완료를 기다립니다: await SaveFresh(f,c,1) |
| 59 | await | 비동기 완료를 기다립니다: await SaveFresh(f,c,2) |
| 59 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets)) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveFresh(f,c,1) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveFresh(f,c,2) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets)) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 60 | assignment | 값을 대상에 대입합니다: f.FailSave=false |
| 60 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points[0].BaseXUm,3) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.UndoOffsetCount==2&&c.Snapshot.RedoOffsetCount==0) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 61 | assignment | 값을 대상에 대입합니다: f.FailSave=true |
| 61 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets)) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets)) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points[0].BaseXUm,1) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.UndoOffsetCount==1&&c.Snapshot.RedoOffsetCount==1&&!c.IsBusy) |
| 63 | await | 비동기 완료를 기다립니다: await Check("new_bulk_apply_after_undo_truncates_redo_and_uses_restored_base",async()=> { var(f,c)=await Loaded();await SaveFresh(f,c,1);await SaveFresh(f,c,2);await SaveFresh(f,c,3);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoO |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("new_bulk_apply_after_undo_truncates_redo_and_uses_restored_base",async()=> { var(f,c)=await Loaded();await SaveFresh(f,c,1);await SaveFresh(f,c,2);await SaveFresh(f,c,3);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.U… |
| 65 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 65 | await | 비동기 완료를 기다립니다: await Loaded() |
| 65 | await | 비동기 완료를 기다립니다: await SaveFresh(f,c,1) |
| 65 | await | 비동기 완료를 기다립니다: await SaveFresh(f,c,2) |
| 65 | await | 비동기 완료를 기다립니다: await SaveFresh(f,c,3) |
| 65 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 65 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveFresh(f,c,1) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveFresh(f,c,2) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveFresh(f,c,3) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 66 | await | 비동기 완료를 기다립니다: await SaveFresh(f,c,7) |
| 66 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets)) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveFresh(f,c,7) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points[0].BaseXUm,8) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.UndoOffsetCount==2&&!c.Snapshot.CanRedoOffsets) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets)) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 68 | await | 비동기 완료를 기다립니다: await Check("undo_persists_consumption_of_unsaved_results_from_the_old_coordinate_basis",async()=> { var(f,c)=await Loaded();await SaveFresh(f,c,1);f.NewX=4;await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]);await Do(c, |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("undo_persists_consumption_of_unsaved_results_from_the_old_coordinate_basis",async()=> { var(f,c)=await Loaded();await SaveFresh(f,c,1);f.NewX=4;await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]);await D… |
| 70 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 70 | assignment | 값을 대상에 대입합니다: f.NewX=4 |
| 70 | await | 비동기 완료를 기다립니다: await Loaded() |
| 70 | await | 비동기 완료를 기다립니다: await SaveFresh(f,c,1) |
| 70 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 70 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveFresh(f,c,1) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.SavedConsumption.Any(x=>x.Key=="P1")&&!c.Snapshot.Points[0].HasWorkingMeasurement&&!c.Snapshot.CanBulkApply) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.SavedConsumption.Any(x=>x.Key=="P1") |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Deserialize<JsonElement>(f.SourceIds.Last()) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.SourceIds.Last() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(identity.GetProperty("Kind").GetString()=="UNDO") |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: identity.GetProperty("Kind").GetString() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: identity.GetProperty("Kind") |
| 72 | local-declaration | 지역 변수를 선언합니다: var identity=JsonSerializer.Deserialize<JsonElement>(f.SourceIds.Last()); |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: identity=JsonSerializer.Deserialize<JsonElement>(f.SourceIds.Last()) |
| 74 | await | 비동기 완료를 기다립니다: await Check("pending_offset_init_uses_current_cell_bulk_but_blocks_undo_and_redo_until_save",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply);await StageLegacyInitDraft(c);var saves=f.Saves; |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("pending_offset_init_uses_current_cell_bulk_but_blocks_undo_and_redo_until_save",async()=> { var(f,c)=await Loaded();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply);await StageLegacyInitDraft(c);var saves=f.Sa… |
| 76 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 76 | await | 비동기 완료를 기다립니다: await Loaded() |
| 76 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 76 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 76 | local-declaration | 지역 변수를 선언합니다: var saves=f.Saves; |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: saves=f.Saves |
| 77 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,action)) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,action)) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,action) |
| 77 | foreach | 컬렉션 요소를 순회합니다: foreach (var action in new[]{EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets}) |
| 78 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==saves&&c.Snapshot.IsOffsetEditPending) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CanUndoOffsets&&!c.Snapshot.IsOffsetEditPending&&f.Saves==saves+1) |
| 80 | await | 비동기 완료를 기다립니다: await Check("bulk_history_roundtrip_restores_undo_cursor_and_redo_without_automatic_write",async()=> { var(f,c)=await Loaded();await SaveFresh(f,c,1);await SaveFresh(f,c,2);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets); v |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_history_roundtrip_restores_undo_cursor_and_redo_without_automatic_write",async()=> { var(f,c)=await Loaded();await SaveFresh(f,c,1);await SaveFresh(f,c,2);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets… |
| 82 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 82 | await | 비동기 완료를 기다립니다: await Loaded() |
| 82 | await | 비동기 완료를 기다립니다: await SaveFresh(f,c,1) |
| 82 | await | 비동기 완료를 기다립니다: await SaveFresh(f,c,2) |
| 82 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveFresh(f,c,1) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveFresh(f,c,2) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 83 | assignment | 값을 대상에 대입합니다: c.ChooseFile=(_,_)=>path |
| 83 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportSession) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"bulk-history.json") |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportSession) |
| 83 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.StateDirectory,"bulk-history.json"); |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.StateDirectory,"bulk-history.json") |
| 84 | assignment | 값을 대상에 대입합니다: var(fresh,g)=Fixture() |
| 84 | assignment | 값을 대상에 대입합니다: fresh.Source=f.Source |
| 84 | assignment | 값을 대상에 대입합니다: g.ChooseFile=(_,_)=>path |
| 84 | await | 비동기 완료를 기다립니다: await Do(g,EN_MANUAL_INSPECTION_UI_ACTION.ImportSession) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(g,EN_MANUAL_INSPECTION_UI_ACTION.ImportSession) |
| 85 | await | 비동기 완료를 기다립니다: await Do(g,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(g.Snapshot.UndoOffsetCount==1&&g.Snapshot.RedoOffsetCount==1&&fresh.Saves==0&&fresh.Executed.Count==0) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(g,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(g.Snapshot.Points[0].BaseXUm,3) |
| 87 | await | 비동기 완료를 기다립니다: await Check("fresh_model_first_bulk_then_undo_restores_absent_measurement_state",async()=> { var(f,c)=Fixture();var keys=f.Source.Points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal); f.Source=f.Source with{StoredInitia |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("fresh_model_first_bulk_then_undo_restores_absent_measurement_state",async()=> { var(f,c)=Fixture();var keys=f.Source.Points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal); f.Source=f.Source with{StoredIn… |
| 89 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.OffsetKey) |
| 89 | local-declaration | 지역 변수를 선언합니다: var keys=f.Source.Points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal); |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: keys=f.Source.Points.Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 90 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{StoredInitializedOffsetKeys=keys,Points=f.Source.Points.Select(p=>p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,IsMeasurementOffsetInitialized=true}).ToArray()} |
| 90 | assignment | 값을 대상에 대입합니다: StoredInitializedOffsetKeys=keys |
| 90 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,IsMeasurementOffsetInitialized=true}).ToArray() |
| 90 | assignment | 값을 대상에 대입합니다: Judge="UNMEASURED" |
| 90 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 90 | assignment | 값을 대상에 대입합니다: ErrorXUm=null |
| 90 | assignment | 값을 대상에 대입합니다: ErrorYUm=null |
| 90 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 90 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,IsMeasurementOffsetInitialized=true}).ToArray() |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,IsMeasurementOffsetInitialized=true}) |
| 91 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.All(p=>!p.HasMeasurementHistory)&&!c.Snapshot.CanBulkApply) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p=>!p.HasMeasurementHistory) |
| 92 | assignment | 값을 대상에 대입합니다: f.NewX=0 |
| 92 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 92 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points[0].HasMeasurementHistory) |
| 93 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points[0].IsMeasurementOffsetInitialized&&!c.Snapshot.Points[0].HasMeasurementHistory&&!c.Snapshot.Points[0].HasWorkingMeasurement) |
| 95 | await | 비동기 완료를 기다립니다: await Check("return_from_file_after_first_bulk_reconnects_new_nonzero_base_instead_of_stale_init_flag",async()=> { var(f,c)=Fixture();var empty=f.Source.Points.Select(p=>p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorY |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("return_from_file_after_first_bulk_reconnects_new_nonzero_base_instead_of_stale_init_flag",async()=> { var(f,c)=Fixture();var empty=f.Source.Points.Select(p=>p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,Er… |
| 97 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 97 | assignment | 값을 대상에 대입합니다: Judge="UNMEASURED" |
| 97 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 97 | assignment | 값을 대상에 대입합니다: ErrorXUm=null |
| 97 | assignment | 값을 대상에 대입합니다: ErrorYUm=null |
| 97 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 97 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,IsMeasurementOffsetInitialized=true}).ToArray() |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,IsMeasurementOffsetInitialized=true}) |
| 97 | local-declaration | 지역 변수를 선언합니다: var empty=f.Source.Points.Select(p=>p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,IsMeasurementOffsetInitialized=true}).ToArray(); |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: empty=f.Source.Points.Select(p=>p with{Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null,IsMeasurementOffsetInitialized=true}).ToArray() |
| 98 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Points=empty,StoredInitializedOffsetKeys=empty.Select(p=>p.OffsetKey).ToHashSet()} |
| 98 | assignment | 값을 대상에 대입합니다: Points=empty |
| 98 | assignment | 값을 대상에 대입합니다: StoredInitializedOffsetKeys=empty.Select(p=>p.OffsetKey).ToHashSet() |
| 98 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: empty.Select(p=>p.OffsetKey).ToHashSet() |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: empty.Select(p=>p.OffsetKey) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 99 | assignment | 값을 대상에 대입합니다: f.FileSources[file.SourcePath]=file |
| 99 | await | 비동기 완료를 기다립니다: await OpenFile(c,file.SourcePath) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"first-bulk-return",3) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,file.SourcePath) |
| 99 | local-declaration | 지역 변수를 선언합니다: var file=Archive(f,"first-bulk-return",3); |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: file=Archive(f,"first-bulk-return",3) |
| 100 | assignment | 값을 대상에 대입합니다: f.NewX=2 |
| 100 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 100 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 101 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.CanReturnToPreviousWorkspace&&!c.Snapshot.IsReadOnly) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(point.BaseXUm,2) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!point.IsMeasurementOffsetInitialized) |
| 102 | local-declaration | 지역 변수를 선언합니다: var point=c.Snapshot.Points.Single(p=>p.Key=="P1"); |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: point=c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 104 | await | 비동기 완료를 기다립니다: await Check("file_open_bulk_and_return_keep_native_and_file_correction_history_in_one_timeline",async()=> { var(f,c)=await Loaded();await SaveFresh(f,c,1);await SaveFresh(f,c,2);var file=Archive(f,"shared-correction-history",4);f. |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("file_open_bulk_and_return_keep_native_and_file_correction_history_in_one_timeline",async()=> { var(f,c)=await Loaded();await SaveFresh(f,c,1);await SaveFresh(f,c,2);var file=Archive(f,"shared-correction-history",4… |
| 106 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 106 | assignment | 값을 대상에 대입합니다: f.FileSources[file.SourcePath]=file |
| 106 | await | 비동기 완료를 기다립니다: await Loaded() |
| 106 | await | 비동기 완료를 기다립니다: await SaveFresh(f,c,1) |
| 106 | await | 비동기 완료를 기다립니다: await SaveFresh(f,c,2) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveFresh(f,c,1) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveFresh(f,c,2) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"shared-correction-history",4) |
| 106 | local-declaration | 지역 변수를 선언합니다: var file=Archive(f,"shared-correction-history",4); |
| 106 | variable-initializer | 변수의 초기값을 지정합니다: file=Archive(f,"shared-correction-history",4) |
| 107 | await | 비동기 완료를 기다립니다: await OpenFile(c,file.SourcePath) |
| 107 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,file.SourcePath) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.UndoOffsetCount==2) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points[0].BaseXUm,7) |
| 108 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.UndoOffsetCount==3&&!c.Snapshot.CanReturnToPreviousWorkspace) |
| 109 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points[0].BaseXUm,value) |
| 109 | foreach | 컬렉션 요소를 순회합니다: foreach (var value in new[]{3d,1d,0d}) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.UndoOffsetCount==0&&c.Snapshot.RedoOffsetCount==3) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunBulkHistoryChecks"]
 N0["L45 for"]
 M -->|포함| N0
 N1["L52 for"]
 M -->|포함| N1
 N2["L53 for"]
 M -->|포함| N2
 N3["L55 for"]
 M -->|포함| N3
 N4["L77 foreach"]
 M -->|포함| N4
 N5["L109 foreach"]
 M -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SaveFresh` · L11–12

[tests/ManualInspection/ControllerHarness/BulkHistoryCases.cs:11–12](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/BulkHistoryCases.cs#L11-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task SaveFresh(Program.FakeBackend, Drilling.UI.Menu.Menus.CManualInspectionController, int) |
| 접근/수식자 | Private / static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/BulkHistoryCases.cs:150:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.FakeBackend | None | False /  |
| c | Drilling.UI.Menu.Menus.CManualInspectionController | None | False /  |
| n | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 12 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | assignment | 값을 대상에 대입합니다: f.NewX=n |
| 12 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 12 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ControllerHarness/BulkHistoryCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
