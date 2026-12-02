# tests/ManualInspection/CellCsvWorkflowCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | ab14bba53bb3d1060caf740e056b8710bb4218739bbb45574ef78a31a9285615 |
| 파일 분류 | code |
| 원본 크기/행 | 4,259 bytes / 56 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/CellCsvWorkflowCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../diagrams/files/931482ba3529564b816c.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 3–56 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunCellCsvWorkflowChecks | MethodDeclaration | L5–55 | void Program.RunCellCsvWorkflowChecks() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunCellCsvWorkflowChecks` · L5–55

[tests/ManualInspection/CellCsvWorkflowCases.cs:5–55](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/CellCsvWorkflowCases.cs#L5-L55)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunCellCsvWorkflowChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/CellCsvWorkflowCases.cs:50:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 7 | Check | candidate | OverloadResolutionFailure |
| 9 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 9 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 9 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 9 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 10 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:444 |
| 10 | w.Points.Where(p=>p.CellNo==1).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 10 | w.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 11 | True | candidate | OverloadResolutionFailure |
| 11 | c.Rows.Select(r=>r.Key).ToHashSet().SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 11 | c.Rows.Select(r=>r.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 11 | c.Rows.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>) |
| 11 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 12 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 13 | True | candidate | OverloadResolutionFailure |
| 13 | w.PreviewBulkCorrection([other.Key]).Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 13 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 13 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 15 | Check | candidate | OverloadResolutionFailure |
| 17 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | Throws | candidate | OverloadResolutionFailure |
| 17 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:444 |
| 17 | Array.Empty<string> | resolved | string[] System.Array.Empty<string>() |
| 18 | Throws | candidate | OverloadResolutionFailure |
| 18 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:444 |
| 18 | True | candidate | OverloadResolutionFailure |
| 20 | Check | candidate | OverloadResolutionFailure |
| 22 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 22 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 22 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 23 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 23 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 24 | c.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 25 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | True | candidate | OverloadResolutionFailure |
| 26 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 26 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 26 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 27 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | True | candidate | OverloadResolutionFailure |
| 27 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 29 | Check | candidate | OverloadResolutionFailure |
| 31 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 32 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 32 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 32 | w.ResolveReferenceValue | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REFERENCE_VALUE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveReferenceValue(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:693 |
| 33 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | True | candidate | OverloadResolutionFailure |
| 33 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 34 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 34 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 35 | True | candidate | OverloadResolutionFailure |
| 35 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 35 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | w.Candidate!.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 37 | Check | candidate | OverloadResolutionFailure |
| 39 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 40 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 41 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 41 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:444 |
| 42 | True | candidate | OverloadResolutionFailure |
| 42 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 42 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | w.Candidate!.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 43 | True | candidate | OverloadResolutionFailure |
| 43 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 43 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 45 | Check | candidate | OverloadResolutionFailure |
| 47 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | w.PreviewBulkCorrectionByCell | resolved | System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW> Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrectionByCell() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:389 |
| 48 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 49 | True | candidate | OverloadResolutionFailure |
| 49 | all.Keys.ToHashSet().SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 49 | all.Keys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 49 | cells.Values.SelectMany | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.SelectMany<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, System.Collections.Generic.IEnumerable<string>>) |
| 49 | cells.Values.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 50 | cells.Values.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 50 | cells.Values.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 51 | cells.Values.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>.Sum<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW, int>) |
| 53 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 53 | points.Where(p=>p.CellNo==cellNo).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 53 | points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 53 | True | candidate | OverloadResolutionFailure |
| 53 | exact.Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 7 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("scoped_bulk_builds_all_eligible_cell_points_without_other_cell_raw_or_base_changes",()=> { var a=Point(1);var b=Point(2,head:2);var other=Point(1,cell:2);var w=Workspace([a,b,other]); var c=w.BuildBulkCandidate(w.… |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,head:2) |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,cell:2) |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b,other]) |
| 9 | local-declaration | 지역 변수를 선언합니다: var a=Point(1); |
| 9 | local-declaration | 지역 변수를 선언합니다: var b=Point(2,head:2); |
| 9 | local-declaration | 지역 변수를 선언합니다: var other=Point(1,cell:2); |
| 9 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b,other]); |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1) |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2,head:2) |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: other=Point(1,cell:2) |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b,other]) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate(w.Points.Where(p=>p.CellNo==1).Select(p=>p.Key)) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.Where(p=>p.CellNo==1).Select(p=>p.Key) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.Where(p=>p.CellNo==1) |
| 10 | local-declaration | 지역 변수를 선언합니다: var c=w.BuildBulkCandidate(w.Points.Where(p=>p.CellNo==1).Select(p=>p.Key)); |
| 10 | variable-initializer | 변수의 초기값을 지정합니다: c=w.BuildBulkCandidate(w.Points.Where(p=>p.CellNo==1).Select(p=>p.Key)) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Rows.Select(r=>r.Key).ToHashSet().SetEquals([a.Key,b.Key])&&w.ValidateCandidate(false).Ok) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Rows.Select(r=>r.Key).ToHashSet().SetEquals([a.Key,b.Key]) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Rows.Select(r=>r.Key).ToHashSet() |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Rows.Select(r=>r.Key) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"CELL1-SAVED") |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[other.Key],0,0) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewBulkCorrection([other.Key]).Keys.SequenceEqual([other.Key])&&w.GetPoint(other.Key).OriginalMeasurement==other.OriginalMeasurement) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection([other.Key]).Keys.SequenceEqual([other.Key]) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection([other.Key]) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(other.Key) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("scoped_bulk_empty_or_unknown_scope_cannot_expand_to_model",()=> { var w=Workspace();Throws(()=>w.BuildBulkCandidate(Array.Empty<string>())); Throws(()=>w.BuildBulkCandidate(["UNKNOWN"]));True(w.Candidate is null&&… |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.BuildBulkCandidate(Array.Empty<string>())) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate(Array.Empty<string>()) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.Empty<string>() |
| 17 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.BuildBulkCandidate(["UNKNOWN"])) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate(["UNKNOWN"]) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Candidate is null&&w.UndoCount==0) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("measured_representative_review_final_replaces_nonzero_target_instead_of_adding",()=> { var a=Point(1,3,1);var b=Point(2);var w=Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}); var preview=w.PreviewRef… |
| 22 | assignment | 값을 대상에 대입합니다: [a.Key]=new(10,-2) |
| 22 | assignment | 값을 대상에 대입합니다: [b.Key]=new(20,5) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)} |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10,-2) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,5) |
| 22 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,3,1); |
| 22 | local-declaration | 지역 변수를 선언합니다: var b=Point(2); |
| 22 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}); |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,3,1) |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2) |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(a.Key,[b.Key]) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(preview.Final,13,-1) |
| 23 | local-declaration | 지역 변수를 선언합니다: var preview=w.PreviewReferenceCopy(a.Key,[b.Key]); |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: preview=w.PreviewReferenceCopy(a.Key,[b.Key]) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(preview,[b.Key],"absolute Review F") |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Rows.Single() |
| 24 | local-declaration | 지역 변수를 선언합니다: var c=w.ConfirmReferenceCopy(preview,[b.Key],"absolute Review F"); |
| 24 | local-declaration | 지역 변수를 선언합니다: var row=c.Rows.Single(); |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: c=w.ConfirmReferenceCopy(preview,[b.Key],"absolute Review F") |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: row=c.Rows.Single() |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(row.Base,20,5) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(row.Delta,-7,-6) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(row.Final,13,-1) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(true).Ok) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(true) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(write,"ABSOLUTE-SAVED","synthetic writer") |
| 26 | local-declaration | 지역 변수를 선언합니다: var write=w.CreateApplySnapshot(true); |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: write=w.CreateApplySnapshot(true) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],13,-1) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewBulkCorrection([b.Key]).Keys.Count==0) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection([b.Key]) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("saved_representative_review_final_is_not_a_residual_or_invented_measurement",()=> { var a=Point(1,judge:"UNMEASURED") with{OriginalMeasurement=null,HasAppliedOffsetEvidence=true};var b=Point(2); var w=Workspace([a… |
| 31 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 31 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=true |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"UNMEASURED") |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 31 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,judge:"UNMEASURED") with{OriginalMeasurement=null,HasAppliedOffsetEvidence=true}; |
| 31 | local-declaration | 지역 변수를 선언합니다: var b=Point(2); |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,judge:"UNMEASURED") with{OriginalMeasurement=null,HasAppliedOffsetEvidence=true} |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2) |
| 32 | assignment | 값을 대상에 대입합니다: [a.Key]=new(12,-3) |
| 32 | assignment | 값을 대상에 대입합니다: [b.Key]=new(20,5) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b],new(){[a.Key]=new(12,-3),[b.Key]=new(20,5)}) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(12,-3),[b.Key]=new(20,5)} |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(12,-3) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,5) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ResolveReferenceValue(a.Key) |
| 32 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b],new(){[a.Key]=new(12,-3),[b.Key]=new(20,5)}); |
| 32 | local-declaration | 지역 변수를 선언합니다: var value=w.ResolveReferenceValue(a.Key); |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b],new(){[a.Key]=new(12,-3),[b.Key]=new(20,5)}) |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: value=w.ResolveReferenceValue(a.Key) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(value.Final,12,-3) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(value.Kind=="APPLIED_OFFSET"&&value.Judge=="OK"&&value.ErrorXUm is null&&w.GetPoint(a.Key).Judge=="UNMEASURED") |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(a.Key,[b.Key]) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(copy,[b.Key],"known saved Review F") |
| 34 | local-declaration | 지역 변수를 선언합니다: var copy=w.PreviewReferenceCopy(a.Key,[b.Key]); |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: copy=w.PreviewReferenceCopy(a.Key,[b.Key]) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(true).Ok) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.Candidate!.Rows.Single().Final,12,-3) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Candidate!.Rows.Single() |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("scoped_bulk_preserves_other_cell_guard_exclusions_and_frozen_proxy_final",()=> { var a=Point(1,2,1);var b=Point(2);var other=Point(1,cell:2,judge:"NG");var w=Workspace([a,b,other]); var copy=w.PreviewReferenceCopy… |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,2,1) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,cell:2,judge:"NG") |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b,other]) |
| 39 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,2,1); |
| 39 | local-declaration | 지역 변수를 선언합니다: var b=Point(2); |
| 39 | local-declaration | 지역 변수를 선언합니다: var other=Point(1,cell:2,judge:"NG"); |
| 39 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b,other]); |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,2,1) |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2) |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: other=Point(1,cell:2,judge:"NG") |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b,other]) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(a.Key,[b.Key]) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(copy,[b.Key],"frozen F") |
| 40 | local-declaration | 지역 변수를 선언합니다: var copy=w.PreviewReferenceCopy(a.Key,[b.Key]); |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: copy=w.PreviewReferenceCopy(a.Key,[b.Key]) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(a.Key,Measurement(9,9,raw:"NEWER-SOURCE")) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(9,9,raw:"NEWER-SOURCE") |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate([b.Key]) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(true).Ok) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.Candidate!.Rows.Single().Final,2,1) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Candidate!.Rows.Single() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(other.Key).Judge=="NG"&&w.GetPoint(other.Key).OriginalMeasurement==other.OriginalMeasurement) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(other.Key) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(other.Key) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("cell_bulk_one_pass_summaries_equal_whole_preview_and_each_explicit_cell",()=> { var points=new[]{Point(1),Point(2,judge:"NG"),Point(3,cell:2),Point(4,cell:2) with{Masked=true},Point(5,cell:3,judge:"UNMEASURED")}; … |
| 47 | assignment | 값을 대상에 대입합니다: Masked=true |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,judge:"NG") |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,cell:2) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(4,cell:2) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(5,cell:3,judge:"UNMEASURED") |
| 47 | local-declaration | 지역 변수를 선언합니다: var points=new[]{Point(1),Point(2,judge:"NG"),Point(3,cell:2),Point(4,cell:2) with{Masked=true},Point(5,cell:3,judge:"UNMEASURED")}; |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: points=new[]{Point(1),Point(2,judge:"NG"),Point(3,cell:2),Point(4,cell:2) with{Masked=true},Point(5,cell:3,judge:"UNMEASURED")} |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace(points) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrectionByCell() |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 48 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(points); |
| 48 | local-declaration | 지역 변수를 선언합니다: var cells=w.PreviewBulkCorrectionByCell(); |
| 48 | local-declaration | 지역 변수를 선언합니다: var all=w.PreviewBulkCorrection(); |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace(points) |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: cells=w.PreviewBulkCorrectionByCell() |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: all=w.PreviewBulkCorrection() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Keys.ToHashSet().SetEquals(cells.Values.SelectMany(p=>p.Keys)) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: all.Keys.ToHashSet() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Values.SelectMany(p=>p.Keys) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Values.Sum(p=>p.Total) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(cells.Count==3&&all.Keys.ToHashSet().SetEquals(cells.Values.SelectMany(p=>p.Keys))&&all.Total==cells.Values.Sum(p=>p.Total) &&all.ExcludedNg==cells.Values.Sum(p=>p.ExcludedNg)&&all.ExcludedMasked==cells.Values.Sum(p… |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Values.Sum(p=>p.ExcludedNg) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Values.Sum(p=>p.ExcludedMasked) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Values.Sum(p=>p.ExcludedUnmeasured) |
| 52 | foreach | 컬렉션 요소를 순회합니다: foreach(var (cellNo,cell) in cells) {var exact=w.PreviewBulkCorrection(points.Where(p=>p.CellNo==cellNo).Select(p=>p.Key));True(exact.Keys.SequenceEqual(cell.Keys)&&exact.Total==cell.Total);} |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection(points.Where(p=>p.CellNo==cellNo).Select(p=>p.Key)) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(p=>p.CellNo==cellNo).Select(p=>p.Key) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(p=>p.CellNo==cellNo) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(exact.Keys.SequenceEqual(cell.Keys)&&exact.Total==cell.Total) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: exact.Keys.SequenceEqual(cell.Keys) |
| 53 | local-declaration | 지역 변수를 선언합니다: var exact=w.PreviewBulkCorrection(points.Where(p=>p.CellNo==cellNo).Select(p=>p.Key)); |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: exact=w.PreviewBulkCorrection(points.Where(p=>p.CellNo==cellNo).Select(p=>p.Key)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunCellCsvWorkflowChecks"]
 N0["L52 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/tests/ManualInspection/CellCsvWorkflowCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
