# tests/ManualInspection/BackendReadHarness/MasterCompatibilityCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | c9aac7fdc17c51a2c45ebd937772477eba91ff91f4c29105bd52a01b795df3a9 |
| 파일 분류 | code |
| 원본 크기/행 | 6,297 bytes / 80 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/MasterCompatibilityCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/6e527ec0bab827ca447d.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 9–80 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| MasterCompatibilityCases | MethodDeclaration | L11–79 | System.Threading.Tasks.Task Program.MasterCompatibilityCases() |
| StageFields | LocalFunctionStatement | L13–18 | System.Collections.Generic.Dictionary<string, string> StageFields() |
| Info | LocalFunctionStatement | L21–23 | Drilling.Common.Product.ST_PRODUCT_INFO Info(System.Collections.Generic.IReadOnlyDictionary<string, string>, System.DateTimeOffset, string) |
| Product | LocalFunctionStatement | L24–28 | Drilling.Common.Product.ST_PRODUCT_DATA Product(Drilling.Common.Product.ST_PRODUCT_INFO) |
| Store | LocalFunctionStatement | L29–33 | (Drilling.File.Product.CProductFile File, string Root) Store() |
| Run | LocalFunctionStatement | L70–71 | string Run(Drilling.Common.Product.ST_PRODUCT_DATA, string) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `MasterCompatibilityCases` · L11–79

[tests/ManualInspection/BackendReadHarness/MasterCompatibilityCases.cs:11–79](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/MasterCompatibilityCases.cs#L11-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.MasterCompatibilityCases() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MasterCompatibilityCases.cs:202:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 34 | DateTimeOffset.Parse | resolved | System.DateTimeOffset System.DateTimeOffset.Parse(string, System.IFormatProvider?) |
| 35 | Check | candidate | OverloadResolutionFailure |
| 37 | StageFields | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | new ST_STAGE_GLASS_DATA_SNAPSHOT | resolved | Drilling.Common.Interface.ST_STAGE_GLASS_DATA_SNAPSHOT.ST_STAGE_GLASS_DATA_SNAPSHOT(System.Collections.Generic.IReadOnlyDictionary<string, string>, System.DateTimeOffset) · Drilling.Common/Interface/Melsec/CStageGlassDataMap.cs:17 |
| 38 | Info | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | True | candidate | OverloadResolutionFailure |
| 40 | True | candidate | OverloadResolutionFailure |
| 40 | info.Get | resolved | string Drilling.Common.Product.ST_PRODUCT_INFO.Get(string) · Drilling.Common/Product/CProductManager.cs:963 |
| 40 | info.Get | resolved | string Drilling.Common.Product.ST_PRODUCT_INFO.Get(string) · Drilling.Common/Product/CProductManager.cs:963 |
| 40 | info.Get | resolved | string Drilling.Common.Product.ST_PRODUCT_INFO.Get(string) · Drilling.Common/Product/CProductManager.cs:963 |
| 41 | Store | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | store.SaveActive | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.File.Product.CProductFile.SaveActive(Drilling.Common.Product.ST_PRODUCT_DATA, System.Threading.CancellationToken) · Drilling.File/Product/CProductFile.cs:98 |
| 41 | Product | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | store.LoadActive | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.Common.Product.ST_PRODUCT_DATA?> Drilling.File.Product.CProductFile.LoadActive(System.Threading.CancellationToken) · Drilling.File/Product/CProductFile.cs:12 |
| 42 | True | candidate | OverloadResolutionFailure |
| 42 | CStageGlassDataMap.ProductFieldNames.All | resolved | bool System.Collections.Generic.IEnumerable<string>.All<string>(System.Func<string, bool>) |
| 42 | loaded.Product.Get | resolved | string Drilling.Common.Product.ST_PRODUCT_INFO.Get(string) · Drilling.Common/Product/CProductManager.cs:963 |
| 43 | True | candidate | OverloadResolutionFailure |
| 44 | loaded.Parameters.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.ContainsKey(string) |
| 44 | loaded.Parameters.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.ContainsKey(string) |
| 45 | True | candidate | OverloadResolutionFailure |
| 45 | Info(snapshot.Values,created,"SELECTED-OVERRIDE").Get | resolved | string Drilling.Common.Product.ST_PRODUCT_INFO.Get(string) · Drilling.Common/Product/CProductManager.cs:963 |
| 45 | Info | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | Check | candidate | OverloadResolutionFailure |
| 51 | StageFields | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Product | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Info(stage,created).Set("PRODUCT_RESULT",values.Process).Set | resolved | Drilling.Common.Product.ST_PRODUCT_INFO Drilling.Common.Product.ST_PRODUCT_INFO.Set(string, string) · Drilling.Common/Product/CProductManager.cs:968 |
| 52 | Info(stage,created).Set | resolved | Drilling.Common.Product.ST_PRODUCT_INFO Drilling.Common.Product.ST_PRODUCT_INFO.Set(string, string) · Drilling.Common/Product/CProductManager.cs:968 |
| 52 | Info | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Store | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | store.SaveActive | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.File.Product.CProductFile.SaveActive(Drilling.Common.Product.ST_PRODUCT_DATA, System.Threading.CancellationToken) · Drilling.File/Product/CProductFile.cs:98 |
| 53 | store.LoadActive | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.Common.Product.ST_PRODUCT_DATA?> Drilling.File.Product.CProductFile.LoadActive(System.Threading.CancellationToken) · Drilling.File/Product/CProductFile.cs:12 |
| 54 | True | candidate | OverloadResolutionFailure |
| 54 | loaded.Product.Get | resolved | string Drilling.Common.Product.ST_PRODUCT_INFO.Get(string) · Drilling.Common/Product/CProductManager.cs:963 |
| 54 | loaded.Product.Get | resolved | string Drilling.Common.Product.ST_PRODUCT_INFO.Get(string) · Drilling.Common/Product/CProductManager.cs:963 |
| 55 | store.SaveActive | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.File.Product.CProductFile.SaveActive(Drilling.Common.Product.ST_PRODUCT_DATA, System.Threading.CancellationToken) · Drilling.File/Product/CProductFile.cs:98 |
| 55 | True | candidate | OverloadResolutionFailure |
| 55 | store.LoadActive | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.Common.Product.ST_PRODUCT_DATA?> Drilling.File.Product.CProductFile.LoadActive(System.Threading.CancellationToken) · Drilling.File/Product/CProductFile.cs:12 |
| 58 | Check | candidate | OverloadResolutionFailure |
| 60 | Store | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 60 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 61 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 61 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 63 | store.LoadActive | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.Common.Product.ST_PRODUCT_DATA?> Drilling.File.Product.CProductFile.LoadActive(System.Threading.CancellationToken) · Drilling.File/Product/CProductFile.cs:12 |
| 63 | True | candidate | OverloadResolutionFailure |
| 63 | old.Product.Get | resolved | string Drilling.Common.Product.ST_PRODUCT_INFO.Get(string) · Drilling.Common/Product/CProductManager.cs:963 |
| 64 | store.SaveActive | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.File.Product.CProductFile.SaveActive(Drilling.Common.Product.ST_PRODUCT_DATA, System.Threading.CancellationToken) · Drilling.File/Product/CProductFile.cs:98 |
| 64 | store.LoadActive | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.Common.Product.ST_PRODUCT_DATA?> Drilling.File.Product.CProductFile.LoadActive(System.Threading.CancellationToken) · Drilling.File/Product/CProductFile.cs:12 |
| 65 | True | candidate | OverloadResolutionFailure |
| 65 | loaded.Product.Get | resolved | string Drilling.Common.Product.ST_PRODUCT_INFO.Get(string) · Drilling.Common/Product/CProductManager.cs:963 |
| 67 | Check | candidate | OverloadResolutionFailure |
| 69 | typeof(CManualInspectionBackend).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |
| 72 | Product | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | Info | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | StageFields | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | Product | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | Info | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | StageFields | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | created.AddSeconds | resolved | System.DateTimeOffset System.DateTimeOffset.AddSeconds(double) |
| 73 | Store | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | store.SaveActive | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.File.Product.CProductFile.SaveActive(Drilling.Common.Product.ST_PRODUCT_DATA, System.Threading.CancellationToken) · Drilling.File/Product/CProductFile.cs:98 |
| 73 | store.LoadActive | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.Common.Product.ST_PRODUCT_DATA?> Drilling.File.Product.CProductFile.LoadActive(System.Threading.CancellationToken) · Drilling.File/Product/CProductFile.cs:12 |
| 74 | True | candidate | OverloadResolutionFailure |
| 74 | Run | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | Run | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | store.SaveActive | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.File.Product.CProductFile.SaveActive(Drilling.Common.Product.ST_PRODUCT_DATA, System.Threading.CancellationToken) · Drilling.File/Product/CProductFile.cs:98 |
| 75 | store.LoadActive | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.Common.Product.ST_PRODUCT_DATA?> Drilling.File.Product.CProductFile.LoadActive(System.Threading.CancellationToken) · Drilling.File/Product/CProductFile.cs:12 |
| 76 | True | candidate | OverloadResolutionFailure |
| 76 | Run | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | Run | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | True | candidate | OverloadResolutionFailure |
| 77 | Run | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Run | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.Parse("2026-11-24T10:20:30+09:00",CultureInfo.InvariantCulture) |
| 34 | local-declaration | 지역 변수를 선언합니다: var created=DateTimeOffset.Parse("2026-11-24T10:20:30+09:00",CultureInfo.InvariantCulture); |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: created=DateTimeOffset.Parse("2026-11-24T10:20:30+09:00",CultureInfo.InvariantCulture) |
| 35 | await | 비동기 완료를 기다립니다: await Check("master_stage_product_fields_roundtrip_preserves_ppid_and_separate_recipe_parameters",async()=> { var stage=StageFields();stage["UNTRUSTED_EXTRA"]="not-a-host-field";stage["PRODUCT_RESULT"]="OK"; var snapshot=new ST_ST |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("master_stage_product_fields_roundtrip_preserves_ppid_and_separate_recipe_parameters",async()=> { var stage=StageFields();stage["UNTRUSTED_EXTRA"]="not-a-host-field";stage["PRODUCT_RESULT"]="OK"; var snapshot=new S… |
| 37 | assignment | 값을 대상에 대입합니다: stage["UNTRUSTED_EXTRA"]="not-a-host-field" |
| 37 | assignment | 값을 대상에 대입합니다: stage["PRODUCT_RESULT"]="OK" |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageFields() |
| 37 | local-declaration | 지역 변수를 선언합니다: var stage=StageFields(); |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: stage=StageFields() |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_STAGE_GLASS_DATA_SNAPSHOT(stage,created) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Info(snapshot.Values,created) |
| 38 | local-declaration | 지역 변수를 선언합니다: var snapshot=new ST_STAGE_GLASS_DATA_SNAPSHOT(stage,created); |
| 38 | local-declaration | 지역 변수를 선언합니다: var info=Info(snapshot.Values,created); |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: snapshot=new ST_STAGE_GLASS_DATA_SNAPSHOT(stage,created) |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: info=Info(snapshot.Values,created) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(snapshot.GlassId=="SYNTHETIC-GLASS"&&snapshot.LotId=="SYNTHETIC-LOT"&&snapshot.Ppid=="QA") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(info.Get("PPID")==snapshot.Ppid&&info.Get("PRODUCT_RESULT")=="PENDING"&&info.Get("UNTRUSTED_EXTRA")=="") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: info.Get("PPID") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: info.Get("PRODUCT_RESULT") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: info.Get("UNTRUSTED_EXTRA") |
| 41 | assignment | 값을 대상에 대입합니다: var(store,_)=Store() |
| 41 | await | 비동기 완료를 기다립니다: await store.SaveActive(Product(info)) |
| 41 | await | 비동기 완료를 기다립니다: await store.LoadActive() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Store() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.SaveActive(Product(info)) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Product(info) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.LoadActive() |
| 41 | local-declaration | 지역 변수를 선언합니다: var loaded=(await store.LoadActive())!; |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: loaded=(await store.LoadActive())! |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(CStageGlassDataMap.ProductFieldNames.All(name=>loaded.Product.Get(name)==stage[name])) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CStageGlassDataMap.ProductFieldNames.All(name=>loaded.Product.Get(name)==stage[name]) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.Product.Get(name) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(loaded.GlassId==snapshot.GlassId&&loaded.RecipeId==snapshot.Ppid&&loaded.CreatedAt==created &&loaded.Parameters["CUSTOM_PROCESS_FACTOR"]=="1.25"&&!loaded.Parameters.ContainsKey("JUDGEMENT")&&!loaded.Parameters.Conta… |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.Parameters.ContainsKey("JUDGEMENT") |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.Parameters.ContainsKey("PPID") |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Info(snapshot.Values,created,"SELECTED-OVERRIDE").Get("PPID")=="SELECTED-OVERRIDE") |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Info(snapshot.Values,created,"SELECTED-OVERRIDE").Get("PPID") |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Info(snapshot.Values,created,"SELECTED-OVERRIDE") |
| 47 | await | 비동기 완료를 기다립니다: await Check("master_product_result_and_stage_judgement_remain_distinct_after_actual_file_roundtrip",async()=> { foreach(var values in new[]{(Stage:"NG",Process:"OK",Expected:EN_PRODUCT_RESULT.OK),(Stage:"OK",Process:"NG",Expected: |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("master_product_result_and_stage_judgement_remain_distinct_after_actual_file_roundtrip",async()=> { foreach(var values in new[]{(Stage:"NG",Process:"OK",Expected:EN_PRODUCT_RESULT.OK),(Stage:"OK",Process:"NG",Expec… |
| 49 | foreach | 컬렉션 요소를 순회합니다: foreach (var values in new[]{(Stage:"NG",Process:"OK",Expected:EN_PRODUCT_RESULT.OK),(Stage:"OK",Process:"NG",Expected:EN_PRODUCT_RESULT.NG)}) |
| 51 | assignment | 값을 대상에 대입합니다: stage["JUDGEMENT"]=values.Stage |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageFields() |
| 51 | local-declaration | 지역 변수를 선언합니다: var stage=StageFields(); |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: stage=StageFields() |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Product(Info(stage,created).Set("PRODUCT_RESULT",values.Process).Set("PRODUCT_STATE","COMPLETED")) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Info(stage,created).Set("PRODUCT_RESULT",values.Process).Set("PRODUCT_STATE","COMPLETED") |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Info(stage,created).Set("PRODUCT_RESULT",values.Process) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Info(stage,created) |
| 52 | local-declaration | 지역 변수를 선언합니다: var product=Product(Info(stage,created).Set("PRODUCT_RESULT",values.Process).Set("PRODUCT_STATE","COMPLETED")); |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: product=Product(Info(stage,created).Set("PRODUCT_RESULT",values.Process).Set("PRODUCT_STATE","COMPLETED")) |
| 53 | assignment | 값을 대상에 대입합니다: var(store,_)=Store() |
| 53 | await | 비동기 완료를 기다립니다: await store.SaveActive(product) |
| 53 | await | 비동기 완료를 기다립니다: await store.LoadActive() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Store() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.SaveActive(product) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.LoadActive() |
| 53 | local-declaration | 지역 변수를 선언합니다: var loaded=(await store.LoadActive())!; |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: loaded=(await store.LoadActive())! |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(loaded.Result==values.Expected&&loaded.Product.Get("JUDGEMENT")==values.Stage&&loaded.Product.Get("PRODUCT_RESULT")==values.Process&&loaded.State==EN_PRODUCT_STATE.Completed) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.Product.Get("JUDGEMENT") |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.Product.Get("PRODUCT_RESULT") |
| 55 | await | 비동기 완료를 기다립니다: await store.SaveActive(loaded) |
| 55 | await | 비동기 완료를 기다립니다: await store.LoadActive() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.SaveActive(loaded) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await store.LoadActive())!.Result==values.Expected) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.LoadActive() |
| 58 | await | 비동기 완료를 기다립니다: await Check("master_legacy_judgement_only_active_product_fallback_survives_new_writer",async()=> { var(store,root)=Store();var directory=Path.Combine(root,"Data","Product");Directory.CreateDirectory(directory); await System.IO.Fil |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("master_legacy_judgement_only_active_product_fallback_survives_new_writer",async()=> { var(store,root)=Store();var directory=Path.Combine(root,"Data","Product");Directory.CreateDirectory(directory); await System.IO… |
| 60 | assignment | 값을 대상에 대입합니다: var(store,root)=Store() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Store() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(root,"Data","Product") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 60 | local-declaration | 지역 변수를 선언합니다: var directory=Path.Combine(root,"Data","Product"); |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: directory=Path.Combine(root,"Data","Product") |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory,"ActiveProduct.csv") |
| 61 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(Path.Combine(directory,"ActiveProduct.csv"), "TYPE,NAME,VALUE\r\nPRODUCT,H_GLASSID,LEGACY-SYNTHETIC\r\nPRODUCT,PPID,QA\r\nPRODUCT,JUDGEMENT,NG\r\nPRODUCT,PRODUCT_STATE,COMPLETED\r\nRECIPE,CUS |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(Path.Combine(directory,"ActiveProduct.csv"), "TYPE,NAME,VALUE\r\nPRODUCT,H_GLASSID,LEGACY-SYNTHETIC\r\nPRODUCT,PPID,QA\r\nPRODUCT,JUDGEMENT,NG\r\nPRODUCT,PRODUCT_STATE,COMPLETED\r\nRECIPE… |
| 63 | await | 비동기 완료를 기다립니다: await store.LoadActive() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.LoadActive() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(old.Result==EN_PRODUCT_RESULT.NG&&old.Product.Get("PRODUCT_RESULT")==""&&old.RecipeId=="QA") |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Product.Get("PRODUCT_RESULT") |
| 63 | local-declaration | 지역 변수를 선언합니다: var old=(await store.LoadActive())!; |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: old=(await store.LoadActive())! |
| 64 | await | 비동기 완료를 기다립니다: await store.SaveActive(old) |
| 64 | await | 비동기 완료를 기다립니다: await store.LoadActive() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.SaveActive(old) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.LoadActive() |
| 64 | local-declaration | 지역 변수를 선언합니다: var loaded=(await store.LoadActive())!; |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: loaded=(await store.LoadActive())! |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(loaded.Result==EN_PRODUCT_RESULT.NG&&loaded.Product.Get("JUDGEMENT")=="NG"&&loaded.Parameters["CUSTOM_PROCESS_FACTOR"]=="1.25") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.Product.Get("JUDGEMENT") |
| 67 | await | 비동기 완료를 기다립니다: await Check("master_stage_product_roundtrip_retains_review_run_identity_and_separates_repeated_glass_runs",async()=> { var mapper=typeof(CManualInspectionBackend).GetMethod("CreateRunIdentity",BindingFlags.NonPublic&#124;BindingFlags.S |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("master_stage_product_roundtrip_retains_review_run_identity_and_separates_repeated_glass_runs",async()=> { var mapper=typeof(CManualInspectionBackend).GetMethod("CreateRunIdentity",BindingFlags.NonPublic&#124;BindingFla… |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionBackend).GetMethod("CreateRunIdentity",BindingFlags.NonPublic&#124;BindingFlags.Static) |
| 69 | local-declaration | 지역 변수를 선언합니다: var mapper=typeof(CManualInspectionBackend).GetMethod("CreateRunIdentity",BindingFlags.NonPublic&#124;BindingFlags.Static)!; |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: mapper=typeof(CManualInspectionBackend).GetMethod("CreateRunIdentity",BindingFlags.NonPublic&#124;BindingFlags.Static)! |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Product(Info(StageFields(),created)) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Info(StageFields(),created) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageFields() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Product(Info(StageFields(),created.AddSeconds(1))) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Info(StageFields(),created.AddSeconds(1)) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageFields() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: created.AddSeconds(1) |
| 72 | local-declaration | 지역 변수를 선언합니다: var first=Product(Info(StageFields(),created)); |
| 72 | local-declaration | 지역 변수를 선언합니다: var second=Product(Info(StageFields(),created.AddSeconds(1))); |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: first=Product(Info(StageFields(),created)) |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: second=Product(Info(StageFields(),created.AddSeconds(1))) |
| 73 | assignment | 값을 대상에 대입합니다: var(store,_)=Store() |
| 73 | await | 비동기 완료를 기다립니다: await store.SaveActive(first) |
| 73 | await | 비동기 완료를 기다립니다: await store.LoadActive() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Store() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.SaveActive(first) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.LoadActive() |
| 73 | local-declaration | 지역 변수를 선언합니다: var loadedFirst=(await store.LoadActive())!; |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: loadedFirst=(await store.LoadActive())! |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Run(first)==Run(loadedFirst)&&loadedFirst.ProductId=="PRODUCT-1"&&loadedFirst.CreatedAt==created) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Run(first) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Run(loadedFirst) |
| 75 | await | 비동기 완료를 기다립니다: await store.SaveActive(second) |
| 75 | await | 비동기 완료를 기다립니다: await store.LoadActive() |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.SaveActive(second) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.LoadActive() |
| 75 | local-declaration | 지역 변수를 선언합니다: var loadedSecond=(await store.LoadActive())!; |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: loadedSecond=(await store.LoadActive())! |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(loadedFirst.GlassId==loadedSecond.GlassId&&loadedFirst.ProductId==loadedSecond.ProductId&&Run(loadedFirst)!=Run(loadedSecond)) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Run(loadedFirst) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Run(loadedSecond) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Run(loadedSecond,"OTHER-SELECTED-RECIPE")!=Run(loadedSecond)) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Run(loadedSecond,"OTHER-SELECTED-RECIPE") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Run(loadedSecond) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["MasterCompatibilityCases"]
 N0["L49 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `StageFields` · L13–18

[tests/ManualInspection/BackendReadHarness/MasterCompatibilityCases.cs:13–18](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/MasterCompatibilityCases.cs#L13-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, string> StageFields() |
| 접근/수식자 | Private / static |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, string> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MasterCompatibilityCases.cs:202:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | CStageGlassDataMap.ProductFieldNames.Select((name,index)=>(name,index)) .ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<(string name, int index)>.ToDictionary<(string name, int index), string, string>(System.Func<(string name, int index), string>, System.Func<(string name, int index), string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 13 | CStageGlassDataMap.ProductFieldNames.Select | resolved | System.Collections.Generic.IEnumerable<(string name, int index)> System.Collections.Generic.IEnumerable<string>.Select<string, (string name, int index)>(System.Func<string, int, (string name, int index)>) |
| 17 | pair.index.ToString | resolved | string int.ToString(System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CStageGlassDataMap.ProductFieldNames.Select((name,index)=>(name,index)) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CStageGlassDataMap.ProductFieldNames.Select((name,index)=>(name,index)) .ToDictionary(pair=>pair.name,pair=>pair.name switch { "H_GLASSID"=>"SYNTHETIC-GLASS", "LOTID"=>"SYNTHETIC-LOT", "PPID"=>"QA", "PRODUCTID"=>"PRODUCT… |
| 14 | switch-expression | 값별 결과식을 선택합니다: pair.name switch { "H_GLASSID"=>"SYNTHETIC-GLASS", "LOTID"=>"SYNTHETIC-LOT", "PPID"=>"QA", "PRODUCTID"=>"PRODUCT-1", "JUDGEMENT"=>"NG", _=>"V"+pair.index.ToString(CultureInfo.InvariantCulture) } |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pair.index.ToString(CultureInfo.InvariantCulture) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StageFields"]
 N0["L14 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Info` · L21–23

[tests/ManualInspection/BackendReadHarness/MasterCompatibilityCases.cs:21–23](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/MasterCompatibilityCases.cs#L21-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Product.ST_PRODUCT_INFO Info(System.Collections.Generic.IReadOnlyDictionary<string, string>, System.DateTimeOffset, string) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Drilling.Common.Product.ST_PRODUCT_INFO |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MasterCompatibilityCases.cs:202:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| fields | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| created | System.DateTimeOffset | None | False /  |
| ppid | string | None | True / "" |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 22 | typeof(CProductManager).GetMethod("CreateProductInfo",BindingFlags.NonPublic&#124;BindingFlags.Static)! .Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |
| 22 | typeof(CProductManager).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CProductManager).GetMethod("CreateProductInfo",BindingFlags.NonPublic&#124;BindingFlags.Static) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CProductManager).GetMethod("CreateProductInfo",BindingFlags.NonPublic&#124;BindingFlags.Static)! .Invoke(null,[fields["H_GLASSID"],fields["LOTID"],"SYNTHETIC-PROCESS",ppid,fields,created]) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Product` · L24–28

[tests/ManualInspection/BackendReadHarness/MasterCompatibilityCases.cs:24–28](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/MasterCompatibilityCases.cs#L24-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Product.ST_PRODUCT_DATA Product(Drilling.Common.Product.ST_PRODUCT_INFO) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Drilling.Common.Product.ST_PRODUCT_DATA |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MasterCompatibilityCases.cs:202:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| info | Drilling.Common.Product.ST_PRODUCT_INFO | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 24 | new | resolved | Drilling.Common.Product.ST_PRODUCT_DATA.ST_PRODUCT_DATA(Drilling.Common.Product.ST_PRODUCT_INFO, Drilling.Common.Product.ST_PRODUCT_RECIPE_DATA, Drilling.Common.Product.ST_PRODUCT_ALIGN_DATA, Drilling.Common.Product.ST_PRODUCT_DISTORTION_DATA, Drilling.Common.Product.ST_PRODUCT_REVIEW_DATA, Drilling.Common.Product.ST_PRODUCT_RUNTIME_DATA) · Drilling.Common/Product/CProductManager.cs:991 |
| 25 | new | resolved | Drilling.Common.Product.ST_PRODUCT_RECIPE_DATA.ST_PRODUCT_RECIPE_DATA(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Product/CProductManager.cs:978 |
| 25 | new Dictionary<string,string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 26 | new | resolved | Drilling.Common.Product.ST_PRODUCT_ALIGN_DATA.ST_PRODUCT_ALIGN_DATA(Drilling.Common.Product.EN_PRODUCT_PROCESS_STATE, string, double?, double?, double?) · Drilling.Common/Product/CProductManager.cs:940 |
| 27 | new | resolved | Drilling.Common.Product.ST_PRODUCT_DISTORTION_DATA.ST_PRODUCT_DISTORTION_DATA(Drilling.Common.Product.EN_PRODUCT_PROCESS_STATE, string, double?) · Drilling.Common/Product/CProductManager.cs:941 |
| 28 | new | resolved | Drilling.Common.Product.ST_PRODUCT_REVIEW_DATA.ST_PRODUCT_REVIEW_DATA(Drilling.Common.Product.EN_PRODUCT_PROCESS_STATE, System.DateTimeOffset?, System.Collections.Generic.IReadOnlyList<Drilling.Common.Product.ST_PRODUCT_REVIEW_RESULT>) · Drilling.Common/Product/CProductManager.cs:947 |
| 28 | new | resolved | Drilling.Common.Product.ST_PRODUCT_RUNTIME_DATA.ST_PRODUCT_RUNTIME_DATA(System.Collections.Generic.IReadOnlyList<Drilling.Common.Product.ST_PRODUCT_HEAD_RESULT>) · Drilling.Common/Product/CProductManager.cs:979 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(info, new(new Dictionary<string,string>{{"CUSTOM_PROCESS_FACTOR","1.25"}}), new(EN_PRODUCT_PROCESS_STATE.NotStarted,"PENDING",null,null,null), new(EN_PRODUCT_PROCESS_STATE.NotStarted,"PENDING",null), new(EN_PRODUCT_P… |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(new Dictionary<string,string>{{"CUSTOM_PROCESS_FACTOR","1.25"}}) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,string>{{"CUSTOM_PROCESS_FACTOR","1.25"}} |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(EN_PRODUCT_PROCESS_STATE.NotStarted,"PENDING",null,null,null) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(EN_PRODUCT_PROCESS_STATE.NotStarted,"PENDING",null) |
| 28 | assignment | 값을 대상에 대입합니다: RecipeId="QA" |
| 28 | assignment | 값을 대상에 대입합니다: BeamNo=11 |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(EN_PRODUCT_PROCESS_STATE.NotStarted,null,[]){RecipeId="QA",BeamNo=11} |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([]) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Store` · L29–33

[tests/ManualInspection/BackendReadHarness/MasterCompatibilityCases.cs:29–33](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/MasterCompatibilityCases.cs#L29-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (Drilling.File.Product.CProductFile File, string Root) Store() |
| 접근/수식자 | Private / static |
| 반환/값 타입 | (Drilling.File.Product.CProductFile File, string Root) |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MasterCompatibilityCases.cs:202:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 31 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 31 | Path.GetTempPath | resolved | string System.IO.Path.GetTempPath() |
| 31 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 31 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 32 | new CProductFile | resolved | Drilling.File.Product.CProductFile.CProductFile(string) · Drilling.File/Product/CProductFile.cs:6 |
| 32 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Path.GetTempPath(),"A3MasterCompatibilityTests",Guid.NewGuid().ToString("N")) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetTempPath() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 31 | local-declaration | 지역 변수를 선언합니다: var root=Path.Combine(Path.GetTempPath(),"A3MasterCompatibilityTests",Guid.NewGuid().ToString("N")); |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: root=Path.Combine(Path.GetTempPath(),"A3MasterCompatibilityTests",Guid.NewGuid().ToString("N")) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CProductFile(Path.Combine(root,"Config")) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(root,"Config") |
| 32 | return | 호출자에게 값 또는 제어를 반환합니다: return(new CProductFile(Path.Combine(root,"Config")),root); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Run` · L70–71

[tests/ManualInspection/BackendReadHarness/MasterCompatibilityCases.cs:70–71](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/MasterCompatibilityCases.cs#L70-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Run(Drilling.Common.Product.ST_PRODUCT_DATA, string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MasterCompatibilityCases.cs:202:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| p | Drilling.Common.Product.ST_PRODUCT_DATA | None | False /  |
| selected | string | None | True / "QA" |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 70 | mapper.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: mapper.Invoke(null, [selected,p.ProductId,p.GlassId,p.RecipeId,p.CreatedAt,null,0d,0d]) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/BackendReadHarness/MasterCompatibilityCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
