# tests/ManualInspection/ControllerHarness/InitRecoveryCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | 545c8688a1435005ba73e843f1351a169dbae1516b8ad7bda604ab733d4b1cbb |
| 파일 분류 | code |
| 원본 크기/행 | 18,085 bytes / 168 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/ControllerHarness/InitRecoveryCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/058b9f027f1937913748.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 7–168 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunInitRecoveryChecks | MethodDeclaration | L9–167 | System.Threading.Tasks.Task Program.RunInitRecoveryChecks() |
| Large | LocalFunctionStatement | L11–17 | void Large(Program.FakeBackend, bool) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunInitRecoveryChecks` · L9–167

[tests/ManualInspection/ControllerHarness/InitRecoveryCases.cs:9–167](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/ControllerHarness/InitRecoveryCases.cs#L9-L167)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunInitRecoveryChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/InitRecoveryCases.cs:150:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 18 | Check | candidate | OverloadResolutionFailure |
| 20 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | new | unresolved | None |
| 20 | c.EnsureLoaded | unresolved | None |
| 21 | Throws | candidate | OverloadResolutionFailure |
| 21 | Do | candidate | OverloadResolutionFailure |
| 22 | c.Snapshot.Points.Select(p=>(p.Key,p.OriginalXUm,p.WorkingXUm,p.BaseXUm)).ToArray | unresolved | None |
| 22 | c.Snapshot.Points.Select | unresolved | None |
| 23 | Throws | candidate | OverloadResolutionFailure |
| 23 | Do | candidate | OverloadResolutionFailure |
| 24 | Throws | candidate | OverloadResolutionFailure |
| 24 | Do | candidate | OverloadResolutionFailure |
| 25 | True | candidate | OverloadResolutionFailure |
| 26 | True | candidate | OverloadResolutionFailure |
| 26 | before.SequenceEqual | unresolved | None |
| 26 | c.Snapshot.Points.Select | unresolved | None |
| 26 | c.Snapshot.StatusText.Contains | unresolved | None |
| 27 | Do | candidate | OverloadResolutionFailure |
| 27 | True | candidate | OverloadResolutionFailure |
| 27 | f.Executed.Last | unresolved | None |
| 29 | Check | candidate | OverloadResolutionFailure |
| 31 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Large | candidate | OverloadResolutionFailure |
| 31 | f.Source.Values.ToDictionary | unresolved | None |
| 31 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 32 | c.EnsureLoaded | unresolved | None |
| 32 | Do | candidate | OverloadResolutionFailure |
| 33 | True | candidate | OverloadResolutionFailure |
| 33 | c.Snapshot.Points.Where(p=>p.CellNo==1).All | unresolved | None |
| 33 | c.Snapshot.Points.Where | unresolved | None |
| 34 | True | candidate | OverloadResolutionFailure |
| 34 | c.Snapshot.Points.Single | unresolved | None |
| 34 | f.CumulativeInitializations.SequenceEqual | unresolved | None |
| 35 | c.EnsureLoaded | unresolved | None |
| 35 | True | candidate | OverloadResolutionFailure |
| 35 | c.Snapshot.Points.Where(p=>p.CellNo==1).All | unresolved | None |
| 35 | c.Snapshot.Points.Where | unresolved | None |
| 36 | Do | candidate | OverloadResolutionFailure |
| 36 | Do | candidate | OverloadResolutionFailure |
| 37 | True | candidate | OverloadResolutionFailure |
| 37 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 37 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 39 | Check | candidate | OverloadResolutionFailure |
| 41 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Large | candidate | OverloadResolutionFailure |
| 41 | c.EnsureLoaded | unresolved | None |
| 41 | Throws | candidate | OverloadResolutionFailure |
| 41 | Do | candidate | OverloadResolutionFailure |
| 42 | c.Snapshot.Points.Select(p=>(p.Key,p.OriginalXUm,p.OriginalJudge,p.WorkingXUm,p.BaseXUm)).ToArray | unresolved | None |
| 42 | c.Snapshot.Points.Select | unresolved | None |
| 43 | Throws | candidate | OverloadResolutionFailure |
| 43 | Do | candidate | OverloadResolutionFailure |
| 44 | True | candidate | OverloadResolutionFailure |
| 45 | True | candidate | OverloadResolutionFailure |
| 45 | old.SequenceEqual | unresolved | None |
| 45 | c.Snapshot.Points.Select | unresolved | None |
| 46 | Do | candidate | OverloadResolutionFailure |
| 46 | True | candidate | OverloadResolutionFailure |
| 46 | c.Snapshot.Points.Where(p=>p.CellNo==1).All | unresolved | None |
| 46 | c.Snapshot.Points.Where | unresolved | None |
| 48 | Check | candidate | OverloadResolutionFailure |
| 50 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | Large | candidate | OverloadResolutionFailure |
| 50 | c.EnsureLoaded | unresolved | None |
| 50 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 51 | entered.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 51 | Task.Delay | candidate | OverloadResolutionFailure |
| 52 | Do | candidate | OverloadResolutionFailure |
| 52 | entered.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 52 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 53 | True | candidate | OverloadResolutionFailure |
| 53 | c.StopAsync | unresolved | None |
| 54 | True | candidate | OverloadResolutionFailure |
| 54 | c.Snapshot.Points.Single | unresolved | None |
| 56 | Check | candidate | OverloadResolutionFailure |
| 58 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Large | candidate | OverloadResolutionFailure |
| 58 | c.EnsureLoaded | unresolved | None |
| 61 | f.Source.Points.Where(p=>p.CellNo==1).Select(p=>p.OffsetKey).ToHashSet | unresolved | None |
| 61 | f.Source.Points.Where(p=>p.CellNo==1).Select | unresolved | None |
| 61 | f.Source.Points.Where | unresolved | None |
| 62 | f.Source.Values.ToDictionary | unresolved | None |
| 63 | f.Source.Points.Select(p=>p.CellNo==1?p with{IsMeasurementOffsetInitialized=true,Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null}:p).ToArray | unresolved | None |
| 63 | f.Source.Points.Select | unresolved | None |
| 64 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 66 | Throws | candidate | OverloadResolutionFailure |
| 66 | Do | candidate | OverloadResolutionFailure |
| 67 | True | candidate | OverloadResolutionFailure |
| 67 | c.Snapshot.Points.Where(p=>p.CellNo==1).All | unresolved | None |
| 67 | c.Snapshot.Points.Where | unresolved | None |
| 68 | True | candidate | OverloadResolutionFailure |
| 68 | c.Snapshot.Points.Single | unresolved | None |
| 70 | Check | candidate | OverloadResolutionFailure |
| 72 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | Large | candidate | OverloadResolutionFailure |
| 72 | c.EnsureLoaded | unresolved | None |
| 72 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 72 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 73 | Throws | candidate | OverloadResolutionFailure |
| 73 | Do | candidate | OverloadResolutionFailure |
| 74 | True | candidate | OverloadResolutionFailure |
| 74 | c.Snapshot.Points.Single | unresolved | None |
| 74 | c.Snapshot.Points.Single | unresolved | None |
| 75 | True | candidate | OverloadResolutionFailure |
| 75 | c.Snapshot.StatusText.Contains | unresolved | None |
| 77 | Check | candidate | OverloadResolutionFailure |
| 81 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | Large | candidate | OverloadResolutionFailure |
| 81 | Do | candidate | OverloadResolutionFailure |
| 82 | StageLegacyInitDraft | candidate | OverloadResolutionFailure |
| 83 | True | candidate | OverloadResolutionFailure |
| 84 | Do | candidate | OverloadResolutionFailure |
| 84 | c.Snapshot.Points.Single | unresolved | None |
| 85 | True | candidate | OverloadResolutionFailure |
| 86 | c.Snapshot.Points.Where(p=>p.Key!="P3").All | unresolved | None |
| 86 | c.Snapshot.Points.Where | unresolved | None |
| 87 | Do | candidate | OverloadResolutionFailure |
| 87 | True | candidate | OverloadResolutionFailure |
| 87 | f.Executed.SequenceEqual | unresolved | None |
| 90 | Check | candidate | OverloadResolutionFailure |
| 92 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | Large | candidate | OverloadResolutionFailure |
| 92 | Do | candidate | OverloadResolutionFailure |
| 92 | StageLegacyInitDraft | candidate | OverloadResolutionFailure |
| 92 | Do | candidate | OverloadResolutionFailure |
| 93 | True | candidate | OverloadResolutionFailure |
| 93 | c.Snapshot.Points.Where(p=>p.CellNo==1).All | unresolved | None |
| 93 | c.Snapshot.Points.Where | unresolved | None |
| 93 | c.Snapshot.Points.Single | unresolved | None |
| 94 | Do | candidate | OverloadResolutionFailure |
| 94 | True | candidate | OverloadResolutionFailure |
| 94 | c.Snapshot.Points.Single | unresolved | None |
| 96 | Check | candidate | OverloadResolutionFailure |
| 98 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | new | unresolved | None |
| 98 | Do | candidate | OverloadResolutionFailure |
| 98 | Prepared | candidate | OverloadResolutionFailure |
| 99 | c.Snapshot.CandidateRows.ToArray | unresolved | None |
| 99 | c.Snapshot.Points.Select(p=>p.OriginalXUm).ToArray | unresolved | None |
| 99 | c.Snapshot.Points.Select | unresolved | None |
| 100 | Throws | candidate | OverloadResolutionFailure |
| 100 | StageLegacyInitDraft | candidate | OverloadResolutionFailure |
| 100 | True | candidate | OverloadResolutionFailure |
| 100 | c.Snapshot.CandidateRows.SequenceEqual | unresolved | None |
| 100 | raw.SequenceEqual | unresolved | None |
| 100 | c.Snapshot.Points.Select | unresolved | None |
| 101 | Do | candidate | OverloadResolutionFailure |
| 101 | True | candidate | OverloadResolutionFailure |
| 101 | f.Executed.SequenceEqual | unresolved | None |
| 103 | Check | candidate | OverloadResolutionFailure |
| 105 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | new | unresolved | None |
| 105 | Do | candidate | OverloadResolutionFailure |
| 106 | Throws | candidate | OverloadResolutionFailure |
| 106 | Do | candidate | OverloadResolutionFailure |
| 106 | c.Snapshot.Points.Select(p=>p.OriginalXUm).ToArray | unresolved | None |
| 106 | c.Snapshot.Points.Select | unresolved | None |
| 108 | Throws | candidate | OverloadResolutionFailure |
| 108 | StageLegacyInitDraft | candidate | OverloadResolutionFailure |
| 108 | True | candidate | OverloadResolutionFailure |
| 109 | True | candidate | OverloadResolutionFailure |
| 109 | before.SequenceEqual | unresolved | None |
| 109 | c.Snapshot.Points.Select | unresolved | None |
| 110 | Do | candidate | OverloadResolutionFailure |
| 110 | True | candidate | OverloadResolutionFailure |
| 110 | f.Executed.Last | unresolved | None |
| 112 | Check | candidate | OverloadResolutionFailure |
| 114 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | Large | candidate | OverloadResolutionFailure |
| 114 | Directory.CreateDirectory | candidate | OverloadResolutionFailure |
| 114 | Path.Combine | candidate | OverloadResolutionFailure |
| 114 | File.WriteAllTextAsync | unresolved | None |
| 114 | File.ReadAllBytesAsync | unresolved | None |
| 115 | Do | candidate | OverloadResolutionFailure |
| 115 | StageLegacyInitDraft | candidate | OverloadResolutionFailure |
| 116 | Throws | candidate | OverloadResolutionFailure |
| 116 | Do | candidate | OverloadResolutionFailure |
| 116 | True | candidate | OverloadResolutionFailure |
| 116 | c.Snapshot.Points.Single | unresolved | None |
| 116 | File.ReadAllBytes(path).SequenceEqual | unresolved | None |
| 116 | File.ReadAllBytes | unresolved | None |
| 117 | Do | candidate | OverloadResolutionFailure |
| 117 | Do | candidate | OverloadResolutionFailure |
| 117 | True | candidate | OverloadResolutionFailure |
| 117 | f.Executed.Last | unresolved | None |
| 118 | StageLegacyInitDraft | candidate | OverloadResolutionFailure |
| 118 | Do | candidate | OverloadResolutionFailure |
| 118 | True | candidate | OverloadResolutionFailure |
| 120 | Check | candidate | OverloadResolutionFailure |
| 122 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | Large | candidate | OverloadResolutionFailure |
| 122 | Do | candidate | OverloadResolutionFailure |
| 122 | StageLegacyInitDraft | candidate | OverloadResolutionFailure |
| 123 | Do | candidate | OverloadResolutionFailure |
| 123 | Do | candidate | OverloadResolutionFailure |
| 123 | True | candidate | OverloadResolutionFailure |
| 124 | Do | candidate | OverloadResolutionFailure |
| 124 | Throws | candidate | OverloadResolutionFailure |
| 124 | Do | candidate | OverloadResolutionFailure |
| 124 | True | candidate | OverloadResolutionFailure |
| 126 | Check | candidate | OverloadResolutionFailure |
| 128 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | Large | candidate | OverloadResolutionFailure |
| 128 | Do | candidate | OverloadResolutionFailure |
| 128 | StageLegacyInitDraft | candidate | OverloadResolutionFailure |
| 128 | Do | candidate | OverloadResolutionFailure |
| 129 | Do | candidate | OverloadResolutionFailure |
| 129 | True | candidate | OverloadResolutionFailure |
| 129 | c.Snapshot.Points.Single | unresolved | None |
| 129 | c.Snapshot.Points.Single | unresolved | None |
| 130 | Do | candidate | OverloadResolutionFailure |
| 130 | True | candidate | OverloadResolutionFailure |
| 130 | c.Snapshot.Points.Where(p=>p.CellNo==1).All | unresolved | None |
| 130 | c.Snapshot.Points.Where | unresolved | None |
| 130 | c.Snapshot.Points.Single | unresolved | None |
| 131 | Throws | candidate | OverloadResolutionFailure |
| 131 | Do | candidate | OverloadResolutionFailure |
| 131 | True | candidate | OverloadResolutionFailure |
| 133 | Check | candidate | OverloadResolutionFailure |
| 135 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 135 | Large | candidate | OverloadResolutionFailure |
| 135 | Do | candidate | OverloadResolutionFailure |
| 136 | StageLegacyInitDraft | candidate | OverloadResolutionFailure |
| 136 | Do | candidate | OverloadResolutionFailure |
| 139 | c.NotifyFilesChanged | unresolved | None |
| 140 | c.EnsureLoaded | unresolved | None |
| 140 | True | candidate | OverloadResolutionFailure |
| 141 | Do | candidate | OverloadResolutionFailure |
| 141 | True | candidate | OverloadResolutionFailure |
| 141 | c.Snapshot.Points.Single | unresolved | None |
| 143 | c.SynchronizeExternalAsync | unresolved | None |
| 143 | Do | candidate | OverloadResolutionFailure |
| 144 | True | candidate | OverloadResolutionFailure |
| 144 | c.Snapshot.Points.Where(p=>p.CellNo==1).All | unresolved | None |
| 144 | c.Snapshot.Points.Where | unresolved | None |
| 144 | c.Snapshot.Points.Single | unresolved | None |
| 146 | Check | candidate | OverloadResolutionFailure |
| 148 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 148 | Large | candidate | OverloadResolutionFailure |
| 148 | Do | candidate | OverloadResolutionFailure |
| 149 | StageLegacyInitDraft | candidate | OverloadResolutionFailure |
| 150 | Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single | resolved | string System.Collections.Generic.IEnumerable<string>.Single<string>() |
| 150 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 150 | Path.Combine | candidate | OverloadResolutionFailure |
| 150 | File.ReadAllBytesAsync | unresolved | None |
| 151 | Path.Combine | candidate | OverloadResolutionFailure |
| 151 | File.WriteAllBytesAsync | unresolved | None |
| 152 | new CManualInspectionController | candidate | OverloadResolutionFailure |
| 152 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 153 | True | candidate | OverloadResolutionFailure |
| 153 | Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"offset-draft-*.json").Any | candidate | OverloadResolutionFailure |
| 153 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 153 | Path.Combine | candidate | OverloadResolutionFailure |
| 153 | File.ReadAllBytes(p).SequenceEqual | unresolved | None |
| 153 | File.ReadAllBytes | unresolved | None |
| 154 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 154 | True | candidate | OverloadResolutionFailure |
| 155 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 155 | True | candidate | OverloadResolutionFailure |
| 155 | reopened.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 157 | Check | candidate | OverloadResolutionFailure |
| 159 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 159 | Large | candidate | OverloadResolutionFailure |
| 159 | new | unresolved | None |
| 159 | Do | candidate | OverloadResolutionFailure |
| 160 | StageLegacyInitDraft | candidate | OverloadResolutionFailure |
| 160 | Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single | resolved | string System.Collections.Generic.IEnumerable<string>.Single<string>() |
| 160 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 160 | Path.Combine | candidate | OverloadResolutionFailure |
| 160 | File.ReadAllBytesAsync | unresolved | None |
| 161 | Path.Combine | candidate | OverloadResolutionFailure |
| 161 | File.WriteAllBytesAsync | unresolved | None |
| 162 | new CManualInspectionController | candidate | OverloadResolutionFailure |
| 162 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 162 | True | candidate | OverloadResolutionFailure |
| 163 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 163 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 163 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 164 | True | candidate | OverloadResolutionFailure |
| 164 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 165 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 165 | True | candidate | OverloadResolutionFailure |
| 165 | f.Executed.SequenceEqual | unresolved | None |
| 165 | File.ReadAllBytes(imported).SequenceEqual | unresolved | None |
| 165 | File.ReadAllBytes | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 18 | await | 비동기 완료를 기다립니다: await Check("immediate_init_invalid_scope_or_field_keeps_interrupted_queue_and_writable_source_without_attempting_restore",async()=> { var(f,c)=Fixture();var fieldOk=true;f.Source=f.Source with{FieldEvaluator=(_,_,_)=>new(fieldOk, |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("immediate_init_invalid_scope_or_field_keeps_interrupted_queue_and_writable_source_without_attempting_restore",async()=> { var(f,c)=Fixture();var fieldOk=true;f.Source=f.Source with{FieldEvaluator=(_,_,_)=>new(fiel… |
| 20 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 20 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{FieldEvaluator=(_,_,_)=>new(fieldOk,"synthetic Init field")} |
| 20 | assignment | 값을 대상에 대입합니다: FieldEvaluator=(_,_,_)=>new(fieldOk,"synthetic Init field") |
| 20 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(fieldOk,"synthetic Init field") |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 20 | local-declaration | 지역 변수를 선언합니다: var fieldOk=true; |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: fieldOk=true |
| 21 | assignment | 값을 대상에 대입합니다: f.FailKey="P2" |
| 21 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p=>(p.Key,p.OriginalXUm,p.WorkingXUm,p.BaseXUm)).ToArray() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p=>(p.Key,p.OriginalXUm,p.WorkingXUm,p.BaseXUm)) |
| 22 | local-declaration | 지역 변수를 선언합니다: var before=c.Snapshot.Points.Select(p=>(p.Key,p.OriginalXUm,p.WorkingXUm,p.BaseXUm)).ToArray(); |
| 22 | local-declaration | 지역 변수를 선언합니다: var loads=f.Loads; |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: before=c.Snapshot.Points.Select(p=>(p.Key,p.OriginalXUm,p.WorkingXUm,p.BaseXUm)).ToArray() |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: loads=f.Loads |
| 23 | assignment | 값을 대상에 대입합니다: CurrentCellNo=99 |
| 23 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets,[],r=>r with{CurrentCellNo=99})) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets,[],r=>r with{CurrentCellNo=99})) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets,[],r=>r with{CurrentCellNo=99}) |
| 24 | assignment | 값을 대상에 대입합니다: fieldOk=false |
| 24 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets)) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets)) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&f.Loads==loads&&!c.Snapshot.IsOffsetEditPending&&c.Snapshot.HasIncomplete&&c.Snapshot.CompletedCount==1&&c.Snapshot.RemainingCount==1) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(before.SequenceEqual(c.Snapshot.Points.Select(p=>(p.Key,p.OriginalXUm,p.WorkingXUm,p.BaseXUm)))&&!c.Snapshot.StatusText.Contains("저장 상태를 확인할 수 없습니다")) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before.SequenceEqual(c.Snapshot.Points.Select(p=>(p.Key,p.OriginalXUm,p.WorkingXUm,p.BaseXUm))) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p=>(p.Key,p.OriginalXUm,p.WorkingXUm,p.BaseXUm)) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.StatusText.Contains("저장 상태를 확인할 수 없습니다") |
| 27 | assignment | 값을 대상에 대입합니다: fieldOk=true |
| 27 | assignment | 값을 대상에 대입합니다: f.FailKey=null |
| 27 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.HasIncomplete&&f.Executed.Last()=="P3"&&f.Saves==0) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.Last() |
| 29 | await | 비동기 완료를 기다립니다: await Check("immediate_init_clears_latest_current_cell_then_fresh_measurement_starts_from_zero_and_keeps_other_cell500",async()=> { var(f,c)=Fixture();Large(f);f.Source=f.Source with{Values=f.Source.Values.ToDictionary(p=>p.Key,p= |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("immediate_init_clears_latest_current_cell_then_fresh_measurement_starts_from_zero_and_keeps_other_cell500",async()=> { var(f,c)=Fixture();Large(f);f.Source=f.Source with{Values=f.Source.Values.ToDictionary(p=>p.Ke… |
| 31 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 31 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Values=f.Source.Values.ToDictionary(p=>p.Key,p=>p.Key=="P3"?new ST_MANUAL_OFFSET(500,-900):p.Value)} |
| 31 | assignment | 값을 대상에 대입합니다: Values=f.Source.Values.ToDictionary(p=>p.Key,p=>p.Key=="P3"?new ST_MANUAL_OFFSET(500,-900):p.Value) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large(f) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Values.ToDictionary(p=>p.Key,p=>p.Key=="P3"?new ST_MANUAL_OFFSET(500,-900):p.Value) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(500,-900) |
| 31 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P3"?new ST_MANUAL_OFFSET(500,-900):p.Value |
| 32 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 32 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&!c.Snapshot.IsOffsetEditPending&&c.Snapshot.Points.Where(p=>p.CellNo==1).All(p=>p.IsMeasurementOffsetInitialized&&p.MeasurementXUm is null&&p.BaseXUm==0&&p.BaseYUm==0)) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==1).All(p=>p.IsMeasurementOffsetInitialized&&p.MeasurementXUm is null&&p.BaseXUm==0&&p.BaseYUm==0) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==1) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Single(p=>p.Key=="P3").BaseXUm==500&&f.CumulativeInitializations.SequenceEqual([false])) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.CumulativeInitializations.SequenceEqual([false]) |
| 35 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Where(p=>p.CellNo==1).All(p=>p.MeasurementXUm is null&&p.BaseXUm==0)) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==1).All(p=>p.MeasurementXUm is null&&p.BaseXUm==0) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==1) |
| 36 | assignment | 값을 대상에 대입합니다: f.NewX=5 |
| 36 | assignment | 값을 대상에 대입합니다: f.NewY=2 |
| 36 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 36 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==2&&f.Source.Values["P1"]==new ST_MANUAL_OFFSET(5,2)&&f.Source.Values["P3"]==new ST_MANUAL_OFFSET(500,-900)) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(5,2) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(500,-900) |
| 39 | await | 비동기 완료를 기다립니다: await Check("immediate_init_failed_uncommitted_save_restores_raw_queue_candidate_and_allows_safe_retry",async()=> { var(f,c)=Fixture();Large(f);await c.EnsureLoaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_AC |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("immediate_init_failed_uncommitted_save_restores_raw_queue_candidate_and_allows_safe_retry",async()=> { var(f,c)=Fixture();Large(f);await c.EnsureLoaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_U… |
| 41 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 41 | assignment | 값을 대상에 대입합니다: f.FailKey="P2" |
| 41 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 41 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large(f) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p=>(p.Key,p.OriginalXUm,p.OriginalJudge,p.WorkingXUm,p.BaseXUm)).ToArray() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p=>(p.Key,p.OriginalXUm,p.OriginalJudge,p.WorkingXUm,p.BaseXUm)) |
| 42 | local-declaration | 지역 변수를 선언합니다: var old=c.Snapshot.Points.Select(p=>(p.Key,p.OriginalXUm,p.OriginalJudge,p.WorkingXUm,p.BaseXUm)).ToArray(); |
| 42 | local-declaration | 지역 변수를 선언합니다: var revision=c.Snapshot.ActiveRevisionId; |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: old=c.Snapshot.Points.Select(p=>(p.Key,p.OriginalXUm,p.OriginalJudge,p.WorkingXUm,p.BaseXUm)).ToArray() |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: revision=c.Snapshot.ActiveRevisionId |
| 43 | assignment | 값을 대상에 대입합니다: f.FailSave=true |
| 43 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets)) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets)) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&!c.Snapshot.IsOffsetEditPending&&!c.Snapshot.IsReadOnly&&c.Snapshot.ActiveRevisionId==revision&&c.Snapshot.HasIncomplete&&c.Snapshot.CompletedCount==1&&c.Snapshot.RemainingCount==1) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(old.SequenceEqual(c.Snapshot.Points.Select(p=>(p.Key,p.OriginalXUm,p.OriginalJudge,p.WorkingXUm,p.BaseXUm)))) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.SequenceEqual(c.Snapshot.Points.Select(p=>(p.Key,p.OriginalXUm,p.OriginalJudge,p.WorkingXUm,p.BaseXUm))) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p=>(p.Key,p.OriginalXUm,p.OriginalJudge,p.WorkingXUm,p.BaseXUm)) |
| 46 | assignment | 값을 대상에 대입합니다: f.FailSave=false |
| 46 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&!c.Snapshot.HasIncomplete&&!c.Snapshot.IsOffsetEditPending&&c.Snapshot.Points.Where(p=>p.CellNo==1).All(p=>p.BaseXUm==0)) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==1).All(p=>p.BaseXUm==0) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==1) |
| 48 | await | 비동기 완료를 기다립니다: await Check("immediate_init_stop_waits_for_cancelled_writer_and_restores_uncommitted_state",async()=> { var(f,c)=Fixture();Large(f);await c.EnsureLoaded();var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAs |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("immediate_init_stop_waits_for_cancelled_writer_and_restores_uncommitted_state",async()=> { var(f,c)=Fixture();Large(f);await c.EnsureLoaded();var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuatio… |
| 50 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 50 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large(f) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 50 | local-declaration | 지역 변수를 선언합니다: var entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: entered=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 51 | assignment | 값을 대상에 대입합니다: f.SaveHook=async token=>{entered.TrySetResult();await Task.Delay(Timeout.Infinite,token);} |
| 51 | await | 비동기 완료를 기다립니다: await Task.Delay(Timeout.Infinite,token) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.TrySetResult() |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(Timeout.Infinite,token) |
| 52 | await | 비동기 완료를 기다립니다: await entered.Task.WaitAsync(TimeSpan.FromSeconds(5)) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.Task.WaitAsync(TimeSpan.FromSeconds(5)) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(5) |
| 52 | local-declaration | 지역 변수를 선언합니다: var saving=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets); |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: saving=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets) |
| 53 | await | 비동기 완료를 기다립니다: await c.StopAsync() |
| 53 | await | 비동기 완료를 기다립니다: await saving |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.IsBusy) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.StopAsync() |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.IsBusy&&f.Saves==0&&!c.Snapshot.IsOffsetEditPending&&!c.Snapshot.IsReadOnly&&c.Snapshot.Points.Single(p=>p.Key=="P1").BaseXUm==400) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 56 | await | 비동기 완료를 기다립니다: await Check("immediate_init_changed_authoritative_revision_after_write_error_is_reloaded_never_restored_to_old_B",async()=> { var(f,c)=Fixture();Large(f);await c.EnsureLoaded(); f.SaveHook=_=> { var keys=f.Source.Points.Where(p=>p |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("immediate_init_changed_authoritative_revision_after_write_error_is_reloaded_never_restored_to_old_B",async()=> { var(f,c)=Fixture();Large(f);await c.EnsureLoaded(); f.SaveHook=_=> { var keys=f.Source.Points.Where(… |
| 58 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 58 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large(f) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 59 | assignment | 값을 대상에 대입합니다: f.SaveHook=_=> { var keys=f.Source.Points.Where(p=>p.CellNo==1).Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal); f.Source=f.Source with{Context=f.Source.Context with{RevisionId="COMMITTED-INIT"},Values=f.Source.Values.ToD |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Where(p=>p.CellNo==1).Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Where(p=>p.CellNo==1).Select(p=>p.OffsetKey) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Where(p=>p.CellNo==1) |
| 61 | local-declaration | 지역 변수를 선언합니다: var keys=f.Source.Points.Where(p=>p.CellNo==1).Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal); |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: keys=f.Source.Points.Where(p=>p.CellNo==1).Select(p=>p.OffsetKey).ToHashSet(StringComparer.Ordinal) |
| 62 | assignment | 값을 대상에 대입합니다: Context=f.Source.Context with{RevisionId="COMMITTED-INIT"} |
| 62 | assignment | 값을 대상에 대입합니다: RevisionId="COMMITTED-INIT" |
| 62 | assignment | 값을 대상에 대입합니다: Values=f.Source.Values.ToDictionary(p=>p.Key,p=>p.Key=="P3"?p.Value:ST_MANUAL_OFFSET.Zero) |
| 62 | assignment | 값을 대상에 대입합니다: StoredInitializedOffsetKeys=keys |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Values.ToDictionary(p=>p.Key,p=>p.Key=="P3"?p.Value:ST_MANUAL_OFFSET.Zero) |
| 62 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P3"?p.Value:ST_MANUAL_OFFSET.Zero |
| 62 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Context=f.Source.Context with{RevisionId="COMMITTED-INIT"},Values=f.Source.Values.ToDictionary(p=>p.Key,p=>p.Key=="P3"?p.Value:ST_MANUAL_OFFSET.Zero),StoredInitializedOffsetKeys=keys, Points=f.Source.Points. |
| 63 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p.CellNo==1?p with{IsMeasurementOffsetInitialized=true,Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null}:p).ToArray() |
| 63 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 63 | assignment | 값을 대상에 대입합니다: Judge="UNMEASURED" |
| 63 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 63 | assignment | 값을 대상에 대입합니다: ErrorXUm=null |
| 63 | assignment | 값을 대상에 대입합니다: ErrorYUm=null |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.CellNo==1?p with{IsMeasurementOffsetInitialized=true,Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null}:p).ToArray() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.CellNo==1?p with{IsMeasurementOffsetInitialized=true,Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null}:p) |
| 63 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.CellNo==1?p with{IsMeasurementOffsetInitialized=true,Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null}:p |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("synthetic writer reports error after authoritative file changed") |
| 64 | throw | 예외를 발생/전달합니다: throw new IOException("synthetic writer reports error after authoritative file changed"); |
| 66 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets)) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets)) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.ActiveRevisionId=="COMMITTED-INIT"&&!c.Snapshot.IsOffsetEditPending&&c.Snapshot.Points.Where(p=>p.CellNo==1).All(p=>p.BaseXUm==0&&p.IsMeasurementOffsetInitialized)) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==1).All(p=>p.BaseXUm==0&&p.IsMeasurementOffsetInitialized) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==1) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Single(p=>p.Key=="P3").BaseXUm==250) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 70 | await | 비동기 완료를 기다립니다: await Check("immediate_init_unreadable_authority_after_error_reports_unknown_without_false_gray_draft",async()=> { var(f,c)=Fixture();Large(f);await c.EnsureLoaded();f.SaveHook=_=>{f.LoadHook=(_,_)=>throw new IOException("syntheti |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("immediate_init_unreadable_authority_after_error_reports_unknown_without_false_gray_draft",async()=> { var(f,c)=Fixture();Large(f);await c.EnsureLoaded();f.SaveHook=_=>{f.LoadHook=(_,_)=>throw new IOException("synt… |
| 72 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 72 | assignment | 값을 대상에 대입합니다: f.SaveHook=_=>{f.LoadHook=(_,_)=>throw new IOException("synthetic authority unavailable");throw new IOException("synthetic write failed ambiguously");} |
| 72 | assignment | 값을 대상에 대입합니다: f.LoadHook=(_,_)=>throw new IOException("synthetic authority unavailable") |
| 72 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large(f) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("synthetic authority unavailable") |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("synthetic write failed ambiguously") |
| 72 | throw | 예외를 발생/전달합니다: throw new IOException("synthetic authority unavailable") |
| 72 | throw | 예외를 발생/전달합니다: throw new IOException("synthetic write failed ambiguously"); |
| 73 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets)) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets)) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&!c.Snapshot.CanBulkApply&&!c.Snapshot.CanUndoOffsets&&!c.Snapshot.IsOffsetEditPending&&!c.Snapshot.HasFinalOffsetSnapshot&&c.Snapshot.Points.Single(p=>p.Key=="P1").BaseXUm==400&&!c.Snapshot.Points.Single… |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.StatusText.Contains("저장 상태를 확인할 수 없습니다")) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.StatusText.Contains("저장 상태를 확인할 수 없습니다") |
| 77 | await | 비동기 완료를 기다립니다: await Check("init_recovery_controller_cell_and_head_init_can_save_with_unchanged_legacy_over_limit",async()=> { foreach(var scope in new[]{"CELL","HEAD"}) { var(f,c)=Fixture();Large(f,true);await Do(c,EN_MANUAL_INSPECTION_UI_ACTIO |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("init_recovery_controller_cell_and_head_init_can_save_with_unchanged_legacy_over_limit",async()=> { foreach(var scope in new[]{"CELL","HEAD"}) { var(f,c)=Fixture();Large(f,true);await Do(c,EN_MANUAL_INSPECTION_UI_A… |
| 79 | foreach | 컬렉션 요소를 순회합니다: foreach (var scope in new[]{"CELL","HEAD"}) |
| 81 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 81 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large(f,true) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 82 | assignment | 값을 대상에 대입합니다: OffsetInitScope=scope |
| 82 | assignment | 값을 대상에 대입합니다: OffsetInitCellNo=1 |
| 82 | assignment | 값을 대상에 대입합니다: OffsetInitHeadNo=1 |
| 82 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c,null,r=>r with{OffsetInitScope=scope,OffsetInitCellNo=1,OffsetInitHeadNo=1}) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c,null,r=>r with{OffsetInitScope=scope,OffsetInitCellNo=1,OffsetInitHeadNo=1}) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.IsOffsetEditPending&&c.Snapshot.CanApply&&c.Snapshot.TotalLimitUm==200&&f.Saves==0) |
| 84 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 84 | local-declaration | 지역 변수를 선언합니다: var outside=c.Snapshot.Points.Single(p=>p.Key=="P3"); |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: outside=c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsOffsetEditPending&&f.Saves==1&&outside.BaseXUm==250&&outside.BaseYUm==-900&&!outside.IsMeasurementOffsetInitialized &&c.Snapshot.Points.Where(p=>p.Key!="P3").All(p=>p.IsMeasurementOffsetInitialized&&p.… |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.Key!="P3").All(p=>p.IsMeasurementOffsetInitialized&&p.MeasurementXUm is null) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.Key!="P3") |
| 87 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.SequenceEqual(["P3"])&&f.Saves==1) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P3"]) |
| 90 | await | 비동기 완료를 기다립니다: await Check("init_recovery_controller_all_init_saves_large_negative_base_without_raising_limits",async()=> { var(f,c)=Fixture();Large(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await StageLegacyInitDraft(c);aw |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("init_recovery_controller_all_init_saves_large_negative_base_without_raising_limits",async()=> { var(f,c)=Fixture();Large(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await StageLegacyInitDraft(c… |
| 92 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 92 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 92 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 92 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large(f) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Where(p=>p.CellNo==1).All(p=>p.BaseXUm==0&&p.BaseYUm==0&&p.IsMeasurementOffsetInitialized)&&c.Snapshot.Points.Single(p=>p.CellNo==2).BaseXUm==250&&c.Snapshot.TotalLimitUm==200&&f.Saves==1) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==1).All(p=>p.BaseXUm==0&&p.BaseYUm==0&&p.IsMeasurementOffsetInitialized) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==1) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.CellNo==2) |
| 94 | assignment | 값을 대상에 대입합니다: f.NewX=f.NewY=0 |
| 94 | assignment | 값을 대상에 대입합니다: f.NewY=0 |
| 94 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Single(p=>p.Key=="P1").HasWorkingMeasurement&&f.Saves==1) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 96 | await | 비동기 완료를 기다립니다: await Check("init_recovery_controller_failed_field_preflight_preserves_previous_candidate_and_measurement_access",async()=> { var(f,c)=Fixture();var fieldOk=true;f.Source=f.Source with{FieldEvaluator=(_,_,_)=>new(fieldOk,"protecte |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("init_recovery_controller_failed_field_preflight_preserves_previous_candidate_and_measurement_access",async()=> { var(f,c)=Fixture();var fieldOk=true;f.Source=f.Source with{FieldEvaluator=(_,_,_)=>new(fieldOk,"prot… |
| 98 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 98 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{FieldEvaluator=(_,_,_)=>new(fieldOk,"protected target field")} |
| 98 | assignment | 값을 대상에 대입합니다: FieldEvaluator=(_,_,_)=>new(fieldOk,"protected target field") |
| 98 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 98 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(fieldOk,"protected target field") |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 98 | local-declaration | 지역 변수를 선언합니다: var fieldOk=true; |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: fieldOk=true |
| 99 | assignment | 값을 대상에 대입합니다: fieldOk=false |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.ToArray() |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p=>p.OriginalXUm).ToArray() |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p=>p.OriginalXUm) |
| 99 | local-declaration | 지역 변수를 선언합니다: var old=c.Snapshot.CandidateRows.ToArray(); |
| 99 | local-declaration | 지역 변수를 선언합니다: var raw=c.Snapshot.Points.Select(p=>p.OriginalXUm).ToArray(); |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: old=c.Snapshot.CandidateRows.ToArray() |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: raw=c.Snapshot.Points.Select(p=>p.OriginalXUm).ToArray() |
| 100 | await | 비동기 완료를 기다립니다: await Throws(()=>StageLegacyInitDraft(c)) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>StageLegacyInitDraft(c)) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsOffsetEditPending&&c.Snapshot.CandidateRows.SequenceEqual(old)&&raw.SequenceEqual(c.Snapshot.Points.Select(p=>p.OriginalXUm))&&f.Saves==0) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.SequenceEqual(old) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: raw.SequenceEqual(c.Snapshot.Points.Select(p=>p.OriginalXUm)) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p=>p.OriginalXUm) |
| 101 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P2"]) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P2"]) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.SequenceEqual(["P2"])) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P2"]) |
| 103 | await | 비동기 완료를 기다립니다: await Check("init_recovery_controller_invalid_scope_and_field_failure_do_not_retire_remaining_queue",async()=> { var(f,c)=Fixture();f.Source=f.Source with{FieldEvaluator=(_,_,_)=>new(false,"protected target field")};await Do(c,EN_ |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("init_recovery_controller_invalid_scope_and_field_failure_do_not_retire_remaining_queue",async()=> { var(f,c)=Fixture();f.Source=f.Source with{FieldEvaluator=(_,_,_)=>new(false,"protected target field")};await Do(c… |
| 105 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 105 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{FieldEvaluator=(_,_,_)=>new(false,"protected target field")} |
| 105 | assignment | 값을 대상에 대입합니다: FieldEvaluator=(_,_,_)=>new(false,"protected target field") |
| 105 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(false,"protected target field") |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 106 | assignment | 값을 대상에 대입합니다: f.FailKey="P2" |
| 106 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p=>p.OriginalXUm).ToArray() |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p=>p.OriginalXUm) |
| 106 | local-declaration | 지역 변수를 선언합니다: var before=c.Snapshot.Points.Select(p=>p.OriginalXUm).ToArray(); |
| 106 | variable-initializer | 변수의 초기값을 지정합니다: before=c.Snapshot.Points.Select(p=>p.OriginalXUm).ToArray() |
| 107 | assignment | 값을 대상에 대입합니다: OffsetInitScope="CELL" |
| 107 | assignment | 값을 대상에 대입합니다: OffsetInitCellNo=99 |
| 107 | assignment | 값을 대상에 대입합니다: CurrentCellNo=99 |
| 107 | foreach | 컬렉션 요소를 순회합니다: foreach (var edit in new Func<CManualInspectionUiRequest,CManualInspectionUiRequest>[] {r=>r with{OffsetInitScope="CELL",OffsetInitCellNo=99,CurrentCellNo=99},r=>r}) |
| 108 | await | 비동기 완료를 기다립니다: await Throws(()=>StageLegacyInitDraft(c,null,edit)) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>StageLegacyInitDraft(c,null,edit)) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c,null,edit) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.HasIncomplete&&c.Snapshot.CompletedCount==1&&c.Snapshot.RemainingCount==1&&!c.Snapshot.IsOffsetEditPending) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(before.SequenceEqual(c.Snapshot.Points.Select(p=>p.OriginalXUm))&&f.Saves==0&&f.Executed.Count==2) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before.SequenceEqual(c.Snapshot.Points.Select(p=>p.OriginalXUm)) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Select(p=>p.OriginalXUm) |
| 110 | assignment | 값을 대상에 대입합니다: f.FailKey=null |
| 110 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.HasIncomplete&&f.Executed.Last()=="P3") |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.Last() |
| 112 | await | 비동기 완료를 기다립니다: await Check("init_recovery_controller_failed_save_keeps_retry_cancel_and_original_source_bytes",async()=> { var(f,c)=Fixture();Large(f,true);Directory.CreateDirectory(f.StateDirectory);var path=Path.Combine(f.StateDirectory,"synth |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("init_recovery_controller_failed_save_keeps_retry_cancel_and_original_source_bytes",async()=> { var(f,c)=Fixture();Large(f,true);Directory.CreateDirectory(f.StateDirectory);var path=Path.Combine(f.StateDirectory,"s… |
| 114 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 114 | await | 비동기 완료를 기다립니다: await File.WriteAllTextAsync(path,"synthetic source bytes") |
| 114 | await | 비동기 완료를 기다립니다: await File.ReadAllBytesAsync(path) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large(f,true) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(f.StateDirectory) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"synthetic-active-offset.csv") |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllTextAsync(path,"synthetic source bytes") |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytesAsync(path) |
| 114 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.StateDirectory,"synthetic-active-offset.csv"); |
| 114 | local-declaration | 지역 변수를 선언합니다: var bytes=await File.ReadAllBytesAsync(path); |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.StateDirectory,"synthetic-active-offset.csv") |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: bytes=await File.ReadAllBytesAsync(path) |
| 115 | assignment | 값을 대상에 대입합니다: OffsetInitScope="CELL" |
| 115 | assignment | 값을 대상에 대입합니다: OffsetInitCellNo=1 |
| 115 | assignment | 값을 대상에 대입합니다: f.FailSave=true |
| 115 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 115 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c,null,r=>r with{OffsetInitScope="CELL",OffsetInitCellNo=1}) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c,null,r=>r with{OffsetInitScope="CELL",OffsetInitCellNo=1}) |
| 116 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.IsOffsetEditPending&&c.Snapshot.Points.Single(p=>p.Key=="P3").BaseXUm==250&&f.Saves==0&&File.ReadAllBytes(path).SequenceEqual(bytes)) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P3") |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(path).SequenceEqual(bytes) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(path) |
| 117 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit) |
| 117 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsOffsetEditPending&&f.Executed.Last()=="P3") |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.Last() |
| 118 | assignment | 값을 대상에 대입합니다: f.FailSave=false |
| 118 | assignment | 값을 대상에 대입합니다: OffsetInitScope="CELL" |
| 118 | assignment | 값을 대상에 대입합니다: OffsetInitCellNo=1 |
| 118 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c,null,r=>r with{OffsetInitScope="CELL",OffsetInitCellNo=1}) |
| 118 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c,null,r=>r with{OffsetInitScope="CELL",OffsetInitCellNo=1}) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&!c.Snapshot.IsOffsetEditPending) |
| 120 | await | 비동기 완료를 기다립니다: await Check("init_recovery_controller_limit_edits_do_not_reject_unchanged_keep_but_new_correction_is_checked",async()=> { var(f,c)=Fixture();Large(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await StageLegacyIn |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("init_recovery_controller_limit_edits_do_not_reject_unchanged_keep_but_new_correction_is_checked",async()=> { var(f,c)=Fixture();Large(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await StageLega… |
| 122 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 122 | assignment | 값을 대상에 대입합니다: OffsetInitScope="CELL" |
| 122 | assignment | 값을 대상에 대입합니다: OffsetInitCellNo=1 |
| 122 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 122 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c,null,r=>r with{OffsetInitScope="CELL",OffsetInitCellNo=1}) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large(f) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c,null,r=>r with{OffsetInitScope="CELL",OffsetInitCellNo=1}) |
| 123 | assignment | 값을 대상에 대입합니다: DeltaLimitUm=1 |
| 123 | assignment | 값을 대상에 대입합니다: TotalLimitUm=50 |
| 123 | assignment | 값을 대상에 대입합니다: ScannerFieldMm=5 |
| 123 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLimits,null,r=>r with{DeltaLimitUm=1,TotalLimitUm=50,ScannerFieldMm=5}) |
| 123 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UpdateLimits,null,r=>r with{DeltaLimitUm=1,TotalLimitUm=50,ScannerFieldMm=5}) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1) |
| 124 | assignment | 값을 대상에 대입합니다: f.NewX=2 |
| 124 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]) |
| 124 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P3"])) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P3"]) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P3"])) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets,["P3"]) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&!c.Snapshot.IsOffsetEditPending) |
| 126 | await | 비동기 완료를 기다립니다: await Check("init_recovery_controller_known_large_history_undo_redo_is_exact_not_a_new_measurement",async()=> { var(f,c)=Fixture();Large(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await StageLegacyInitDraft(c) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("init_recovery_controller_known_large_history_undo_redo_is_exact_not_a_new_measurement",async()=> { var(f,c)=Fixture();Large(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await StageLegacyInitDraf… |
| 128 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 128 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 128 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 128 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large(f) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 129 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==2&&c.Snapshot.Points.Single(p=>p.Key=="P1").BaseXUm==400&&c.Snapshot.Points.Single(p=>p.Key=="P1").BaseYUm==-700) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 130 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==3&&c.Snapshot.Points.Where(p=>p.CellNo==1).All(p=>p.IsMeasurementOffsetInitialized)&&!c.Snapshot.Points.Single(p=>p.CellNo==2).IsMeasurementOffsetInitialized) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==1).All(p=>p.IsMeasurementOffsetInitialized) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==1) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.CellNo==2) |
| 131 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets)) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets)) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==3&&f.Executed.Count==0) |
| 133 | await | 비동기 완료를 기다립니다: await Check("init_recovery_controller_same_frame_ensureloaded_preserves_verified_large_undo_redo",async()=> { var(f,c)=Fixture();Large(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); await StageLegacyInitDraft(c); |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("init_recovery_controller_same_frame_ensureloaded_preserves_verified_large_undo_redo",async()=> { var(f,c)=Fixture();Large(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); await StageLegacyInitDraft… |
| 135 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 135 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large(f) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 136 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 136 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 139 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{ObservationFingerprint="fresh-native-observation-after-init"} |
| 139 | assignment | 값을 대상에 대입합니다: ObservationFingerprint="fresh-native-observation-after-init" |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.NotifyFilesChanged() |
| 140 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Loads>=2&&c.Snapshot.UndoOffsetCount==1&&!c.Snapshot.IsOffsetEditPending) |
| 141 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==2&&c.Snapshot.Points.Single(p=>p.Key=="P1").BaseXUm==400) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 142 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{ObservationFingerprint="fresh-native-observation-after-undo"} |
| 142 | assignment | 값을 대상에 대입합니다: ObservationFingerprint="fresh-native-observation-after-undo" |
| 143 | await | 비동기 완료를 기다립니다: await c.SynchronizeExternalAsync() |
| 143 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.SynchronizeExternalAsync() |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RedoOffsets) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==3&&c.Snapshot.Points.Where(p=>p.CellNo==1).All(p=>p.IsMeasurementOffsetInitialized)&&!c.Snapshot.Points.Single(p=>p.CellNo==2).IsMeasurementOffsetInitialized&&f.Executed.Count==0) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==1).All(p=>p.IsMeasurementOffsetInitialized) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Where(p=>p.CellNo==1) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.CellNo==2) |
| 146 | await | 비동기 완료를 기다립니다: await Check("init_recovery_controller_old_scoped_draft_startup_archives_but_explicit_import_can_save_after_revalidation",async()=> { var(f,c)=Fixture();Large(f,true);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); aw |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("init_recovery_controller_old_scoped_draft_startup_archives_but_explicit_import_can_save_after_revalidation",async()=> { var(f,c)=Fixture();Large(f,true);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe)… |
| 148 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 148 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large(f,true) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 149 | assignment | 값을 대상에 대입합니다: OffsetInitScope="CELL" |
| 149 | assignment | 값을 대상에 대입합니다: OffsetInitCellNo=1 |
| 149 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c,null,r=>r with{OffsetInitScope="CELL",OffsetInitCellNo=1}) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c,null,r=>r with{OffsetInitScope="CELL",OffsetInitCellNo=1}) |
| 150 | await | 비동기 완료를 기다립니다: await File.ReadAllBytesAsync(checkpoint) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single() |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json") |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Sessions") |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytesAsync(checkpoint) |
| 150 | local-declaration | 지역 변수를 선언합니다: var checkpoint=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single(); |
| 150 | local-declaration | 지역 변수를 선언합니다: var bytes=await File.ReadAllBytesAsync(checkpoint); |
| 150 | variable-initializer | 변수의 초기값을 지정합니다: checkpoint=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single() |
| 150 | variable-initializer | 변수의 초기값을 지정합니다: bytes=await File.ReadAllBytesAsync(checkpoint) |
| 151 | await | 비동기 완료를 기다립니다: await File.WriteAllBytesAsync(imported,bytes) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"explicit-old-scoped-draft.json") |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllBytesAsync(imported,bytes) |
| 151 | local-declaration | 지역 변수를 선언합니다: var imported=Path.Combine(f.StateDirectory,"explicit-old-scoped-draft.json"); |
| 151 | variable-initializer | 변수의 초기값을 지정합니다: imported=Path.Combine(f.StateDirectory,"explicit-old-scoped-draft.json") |
| 152 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(f) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 152 | local-declaration | 지역 변수를 선언합니다: var reopened=new CManualInspectionController(f); |
| 152 | variable-initializer | 변수의 초기값을 지정합니다: reopened=new CManualInspectionController(f) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!reopened.Snapshot.IsOffsetEditPending&&Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"offset-draft-*.json").Any(p=>File.ReadAllBytes(p).SequenceEqual(bytes))) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"offset-draft-*.json").Any(p=>File.ReadAllBytes(p).SequenceEqual(bytes)) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"offset-draft-*.json") |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Recovery") |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(p).SequenceEqual(bytes) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(p) |
| 154 | assignment | 값을 대상에 대입합니다: reopened.ChooseFile=(_,_)=>imported |
| 154 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.ImportSession) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.ImportSession) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(reopened.Snapshot.IsOffsetEditPending&&!reopened.Snapshot.ValidationPassed) |
| 155 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&reopened.Snapshot.Points.Single(p=>p.Key=="P3").BaseXUm==250) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reopened.Snapshot.Points.Single(p=>p.Key=="P3") |
| 157 | await | 비동기 완료를 기다립니다: await Check("init_recovery_controller_explicit_old_field_invalid_draft_requires_cancel_and_never_writes",async()=> { var(f,c)=Fixture();Large(f);var fieldOk=true;f.Source=f.Source with{FieldEvaluator=(_,_,_)=>new(fieldOk,"target f |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("init_recovery_controller_explicit_old_field_invalid_draft_requires_cancel_and_never_writes",async()=> { var(f,c)=Fixture();Large(f);var fieldOk=true;f.Source=f.Source with{FieldEvaluator=(_,_,_)=>new(fieldOk,"targ… |
| 159 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 159 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{FieldEvaluator=(_,_,_)=>new(fieldOk,"target field")} |
| 159 | assignment | 값을 대상에 대입합니다: FieldEvaluator=(_,_,_)=>new(fieldOk,"target field") |
| 159 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large(f) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(fieldOk,"target field") |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 159 | local-declaration | 지역 변수를 선언합니다: var fieldOk=true; |
| 159 | variable-initializer | 변수의 초기값을 지정합니다: fieldOk=true |
| 160 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 160 | await | 비동기 완료를 기다립니다: await File.ReadAllBytesAsync(checkpoint) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single() |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json") |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Sessions") |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytesAsync(checkpoint) |
| 160 | local-declaration | 지역 변수를 선언합니다: var checkpoint=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single(); |
| 160 | local-declaration | 지역 변수를 선언합니다: var bytes=await File.ReadAllBytesAsync(checkpoint); |
| 160 | variable-initializer | 변수의 초기값을 지정합니다: checkpoint=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single() |
| 160 | variable-initializer | 변수의 초기값을 지정합니다: bytes=await File.ReadAllBytesAsync(checkpoint) |
| 161 | assignment | 값을 대상에 대입합니다: fieldOk=false |
| 161 | await | 비동기 완료를 기다립니다: await File.WriteAllBytesAsync(imported,bytes) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"explicit-old-field-draft.json") |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllBytesAsync(imported,bytes) |
| 161 | local-declaration | 지역 변수를 선언합니다: var imported=Path.Combine(f.StateDirectory,"explicit-old-field-draft.json"); |
| 161 | variable-initializer | 변수의 초기값을 지정합니다: imported=Path.Combine(f.StateDirectory,"explicit-old-field-draft.json") |
| 162 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(f) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!reopened.Snapshot.IsOffsetEditPending) |
| 162 | local-declaration | 지역 변수를 선언합니다: var reopened=new CManualInspectionController(f); |
| 162 | variable-initializer | 변수의 초기값을 지정합니다: reopened=new CManualInspectionController(f) |
| 163 | assignment | 값을 대상에 대입합니다: reopened.ChooseFile=(_,_)=>imported |
| 163 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.ImportSession) |
| 163 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.ImportSession) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 164 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(reopened.Snapshot.IsOffsetEditPending&&f.Saves==0) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit) |
| 165 | await | 비동기 완료를 기다립니다: await Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(reopened,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!reopened.Snapshot.IsOffsetEditPending&&f.Executed.SequenceEqual(["P1"])&&f.Saves==0&&File.ReadAllBytes(imported).SequenceEqual(bytes)) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1"]) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(imported).SequenceEqual(bytes) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(imported) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunInitRecoveryChecks"]
 N0["L79 foreach"]
 M -->|포함| N0
 N1["L107 foreach"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Large` · L11–17

[tests/ManualInspection/ControllerHarness/InitRecoveryCases.cs:11–17](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/ControllerHarness/InitRecoveryCases.cs#L11-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Large(Program.FakeBackend, bool) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/InitRecoveryCases.cs:150:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.FakeBackend | None | False /  |
| rejectOutside | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | f.Source.Points.Select(p=>p.Key=="P3"?p with{CellNo=2,HeadNo=2}:p).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 13 | f.Source.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 14 | f.Source.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 14 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 14 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 15 | f.Source.Points.Select(p=>p.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 15 | f.Source.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 16 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p.Key=="P3"?p with{CellNo=2,HeadNo=2}:p).ToArray() |
| 13 | assignment | 값을 대상에 대입합니다: CellNo=2 |
| 13 | assignment | 값을 대상에 대입합니다: HeadNo=2 |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P3"?p with{CellNo=2,HeadNo=2}:p).ToArray() |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key=="P3"?p with{CellNo=2,HeadNo=2}:p) |
| 13 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P3"?p with{CellNo=2,HeadNo=2}:p |
| 13 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Points=f.Source.Points.Select(p=>p.Key=="P3"?p with{CellNo=2,HeadNo=2}:p).ToArray(), Values=f.Source.Points.ToDictionary(p=>p.Key,p=>p.Key=="P3"?new ST_MANUAL_OFFSET(250,-900):new ST_MANUAL_OFFSET(400,-700)) |
| 14 | assignment | 값을 대상에 대입합니다: Values=f.Source.Points.ToDictionary(p=>p.Key,p=>p.Key=="P3"?new ST_MANUAL_OFFSET(250,-900):new ST_MANUAL_OFFSET(400,-700)) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.ToDictionary(p=>p.Key,p=>p.Key=="P3"?new ST_MANUAL_OFFSET(250,-900):new ST_MANUAL_OFFSET(400,-700)) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(250,-900) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(400,-700) |
| 14 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key=="P3"?new ST_MANUAL_OFFSET(250,-900):new ST_MANUAL_OFFSET(400,-700) |
| 15 | assignment | 값을 대상에 대입합니다: AppliedOffsetKeys=f.Source.Points.Select(p=>p.Key).ToHashSet(StringComparer.Ordinal) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key).ToHashSet(StringComparer.Ordinal) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key) |
| 16 | assignment | 값을 대상에 대입합니다: FieldEvaluator=(p,value,_)=>new(!rejectOutside &#124;&#124; p.CellNo==1 &#124;&#124; value==ST_MANUAL_OFFSET.Zero,"synthetic unchanged outside field") |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(!rejectOutside &#124;&#124; p.CellNo==1 &#124;&#124; value==ST_MANUAL_OFFSET.Zero,"synthetic unchanged outside field") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ControllerHarness/InitRecoveryCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
