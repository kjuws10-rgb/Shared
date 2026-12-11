# tests/ManualInspection/MeasurementWorkflowCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 16cf5c5d939956b45dd52170847f874e3c44455ec6e609b34ef0777b14131f29 |
| 파일 분류 | code |
| 원본 크기/행 | 13,794 bytes / 148 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/MeasurementWorkflowCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../diagrams/files/2554bdec215bcb77a18d.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 3–148 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunMeasurementWorkflowChecks | MethodDeclaration | L5–147 | void Program.RunMeasurementWorkflowChecks() |
| Scoped | LocalFunctionStatement | L7–11 | (Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace W, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT A, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Sibling, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Other, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT OtherCell) Scoped() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunMeasurementWorkflowChecks` · L5–147

[tests/ManualInspection/MeasurementWorkflowCases.cs:5–147](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/MeasurementWorkflowCases.cs#L5-L147)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunMeasurementWorkflowChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/MeasurementWorkflowCases.cs:50:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 12 | Check | candidate | OverloadResolutionFailure |
| 14 | Scoped | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | w.Points.ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 14 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 15 | True | candidate | OverloadResolutionFailure |
| 16 | True | candidate | OverloadResolutionFailure |
| 16 | w.Candidate!.InitializationOffsetKeys.ToHashSet().SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 16 | w.Candidate!.InitializationOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 17 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | w.Candidate.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 18 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | w.Candidate.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 18 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | w.Candidate.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 19 | True | candidate | OverloadResolutionFailure |
| 19 | w.Points.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.SequenceEqual<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 19 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | Check | candidate | OverloadResolutionFailure |
| 23 | Scoped | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 23 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 24 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 24 | True | candidate | OverloadResolutionFailure |
| 24 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 24 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | True | candidate | OverloadResolutionFailure |
| 25 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 25 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 26 | True | candidate | OverloadResolutionFailure |
| 26 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 26 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 27 | True | candidate | OverloadResolutionFailure |
| 27 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 27 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 27 | True | candidate | OverloadResolutionFailure |
| 27 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 29 | Check | candidate | OverloadResolutionFailure |
| 31 | Scoped | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 31 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 31 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 32 | True | candidate | OverloadResolutionFailure |
| 32 | s.InitializationOffsetKeys.ToHashSet().SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 32 | s.InitializationOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 32 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 33 | True | candidate | OverloadResolutionFailure |
| 33 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 33 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 34 | True | candidate | OverloadResolutionFailure |
| 34 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 34 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 36 | Check | candidate | OverloadResolutionFailure |
| 38 | Scoped | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Throws | candidate | OverloadResolutionFailure |
| 38 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 38 | True | candidate | OverloadResolutionFailure |
| 38 | Throws | candidate | OverloadResolutionFailure |
| 38 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 39 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 39 | True | candidate | OverloadResolutionFailure |
| 39 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Check | candidate | OverloadResolutionFailure |
| 43 | Scoped | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 43 | w.Points.ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 44 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 44 | w.CancelOffsetReplacement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CancelOffsetReplacement() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:673 |
| 44 | True | candidate | OverloadResolutionFailure |
| 44 | w.Points.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.SequenceEqual<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 46 | Check | candidate | OverloadResolutionFailure |
| 48 | Scoped | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 48 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 48 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 48 | w.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1217 |
| 49 | True | candidate | OverloadResolutionFailure |
| 49 | w.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 49 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | True | candidate | OverloadResolutionFailure |
| 51 | Check | candidate | OverloadResolutionFailure |
| 53 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 53 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 53 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 53 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 54 | seen.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 54 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |
| 55 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 55 | True | candidate | OverloadResolutionFailure |
| 55 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 55 | seen.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 55 | seen.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 57 | Check | candidate | OverloadResolutionFailure |
| 59 | Scoped | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 59 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 59 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 60 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 61 | True | candidate | OverloadResolutionFailure |
| 62 | True | candidate | OverloadResolutionFailure |
| 62 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 62 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 62 | True | candidate | OverloadResolutionFailure |
| 62 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 62 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | True | candidate | OverloadResolutionFailure |
| 63 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 63 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 63 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Check | candidate | OverloadResolutionFailure |
| 67 | Scoped | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 67 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 67 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 67 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 68 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 69 | True | candidate | OverloadResolutionFailure |
| 69 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 69 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 69 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 71 | Check | candidate | OverloadResolutionFailure |
| 73 | Scoped | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 73 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 73 | w.ExportSessionJson | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ExportSessionJson(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1465 |
| 74 | Scoped | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | restored.RestoreSessionJson | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSessionJson(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1472 |
| 75 | True | candidate | OverloadResolutionFailure |
| 76 | True | candidate | OverloadResolutionFailure |
| 76 | restored.Candidate!.InitializationOffsetKeys.ToHashSet().SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 76 | restored.Candidate!.InitializationOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 76 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | restored.Candidate.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 76 | Throws | candidate | OverloadResolutionFailure |
| 76 | restored.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 78 | Check | candidate | OverloadResolutionFailure |
| 80 | Scoped | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 80 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 80 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 80 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 80 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | True | candidate | OverloadResolutionFailure |
| 81 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 81 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 81 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 83 | Check | candidate | OverloadResolutionFailure |
| 85 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 85 | True | candidate | OverloadResolutionFailure |
| 85 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 85 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 86 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 86 | True | candidate | OverloadResolutionFailure |
| 86 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 88 | Check | candidate | OverloadResolutionFailure |
| 90 | Scoped | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 90 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 90 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 90 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 91 | True | candidate | OverloadResolutionFailure |
| 91 | restore.InitializedOffsetKeys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 91 | w.CommitRestored | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitRestored(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1261 |
| 92 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | True | candidate | OverloadResolutionFailure |
| 92 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 92 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 94 | Check | candidate | OverloadResolutionFailure |
| 96 | Scoped | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 96 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 96 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 96 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 96 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 96 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 97 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 97 | True | candidate | OverloadResolutionFailure |
| 97 | restore.InitializedOffsetKeys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 97 | w.CommitRestored | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitRestored(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1261 |
| 98 | True | candidate | OverloadResolutionFailure |
| 98 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 98 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 98 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 98 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | Check | candidate | OverloadResolutionFailure |
| 102 | Scoped | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 105 | s.Revisions.Select((r,i)=>i==0?r with{InitializedOffsetKeys=keys!}:r).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>() |
| 105 | s.Revisions.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION, Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION, int, Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>) |
| 105 | Scoped | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | Throws | candidate | OverloadResolutionFailure |
| 106 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 109 | Check | candidate | OverloadResolutionFailure |
| 111 | Scoped | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 111 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 111 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 112 | Throws | candidate | OverloadResolutionFailure |
| 112 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 112 | w.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1217 |
| 112 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 112 | True | candidate | OverloadResolutionFailure |
| 114 | Check | candidate | OverloadResolutionFailure |
| 116 | Scoped | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 116 | s.Points.Select(p=>p.Key==a.Key?p with{IsMeasurementOffsetInitialized=true}:p).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 116 | s.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 116 | Scoped | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | Throws | candidate | OverloadResolutionFailure |
| 117 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 119 | Check | candidate | OverloadResolutionFailure |
| 121 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 121 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 121 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 122 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | True | candidate | OverloadResolutionFailure |
| 122 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 122 | w.ActiveInitializedOffsetKeys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 123 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 123 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 123 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 123 | True | candidate | OverloadResolutionFailure |
| 123 | s.InitializedOffsetKeys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 123 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 124 | True | candidate | OverloadResolutionFailure |
| 124 | w.ActiveInitializedOffsetKeys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 124 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 124 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | Check | candidate | OverloadResolutionFailure |
| 128 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 129 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 129 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 129 | current.ExportSessionJson | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ExportSessionJson(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1465 |
| 130 | Workspace([raw],values).CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 130 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 130 | True | candidate | OverloadResolutionFailure |
| 130 | old.Revisions.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>() |
| 130 | old.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 131 | Throws | candidate | OverloadResolutionFailure |
| 131 | current.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 131 | True | candidate | OverloadResolutionFailure |
| 131 | current.ExportSessionJson | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ExportSessionJson(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1465 |
| 131 | current.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 133 | Check | candidate | OverloadResolutionFailure |
| 135 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 135 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 136 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 136 | measured.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 136 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 136 | measured.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 137 | True | candidate | OverloadResolutionFailure |
| 137 | session.Revisions.Single().InitializedOffsetKeys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 137 | session.Revisions.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>() |
| 137 | session.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 138 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 138 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 139 | True | candidate | OverloadResolutionFailure |
| 139 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 139 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 139 | restored.ActiveInitializedOffsetKeys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 141 | Check | candidate | OverloadResolutionFailure |
| 143 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 143 | Workspace([raw],values).CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 143 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 144 | current.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 144 | True | candidate | OverloadResolutionFailure |
| 144 | current.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 144 | current.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 145 | current.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 145 | True | candidate | OverloadResolutionFailure |
| 145 | current.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("scoped_init_stages_shared_offset_siblings_and_keeps_every_other_base",()=> { var(w,a,sibling,other,otherCell)=Scoped();var original=w.Points.ToArray();w.InitializeMeasurementOffsets([a.Key]); True(w.Candidate is {… |
| 14 | assignment | 값을 대상에 대입합니다: var(w,a,sibling,other,otherCell)=Scoped() |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Scoped() |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.ToArray() |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([a.Key]) |
| 14 | local-declaration | 지역 변수를 선언합니다: var original=w.Points.ToArray(); |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: original=w.Points.ToArray() |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Candidate is {IsOffsetReplacement:true,InitializeAllReviewRows:false,IsMeasurementOffsetInitialization:true}) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Candidate!.InitializationOffsetKeys.ToHashSet().SetEquals([a.OffsetKey])) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Candidate!.InitializationOffsetKeys.ToHashSet().SetEquals([a.OffsetKey]) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Candidate!.InitializationOffsetKeys.ToHashSet() |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.Candidate.Rows.Single(r=>r.Key==p.Key).Final,0,0) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Candidate.Rows.Single(r=>r.Key==p.Key) |
| 17 | foreach | 컬렉션 요소를 순회합니다: foreach (var p in new[]{a,sibling}) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.Candidate.Rows.Single(r=>r.Key==other.Key).Final,4,5) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Candidate.Rows.Single(r=>r.Key==other.Key) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.Candidate.Rows.Single(r=>r.Key==otherCell.Key).Final,-7,6) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Candidate.Rows.Single(r=>r.Key==otherCell.Key) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Points.SequenceEqual(original)) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.SequenceEqual(original) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],8,-3) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("scoped_init_validates_every_final_field_and_retains_outside_raw_eligibility",()=> { var(w,a,_,other,otherCell)=Scoped();var otherBefore=w.GetPoint(other.Key);var cellBefore=w.GetPoint(otherCell.Key); w.InitializeM… |
| 23 | assignment | 값을 대상에 대입합니다: var(w,a,_,other,otherCell)=Scoped() |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Scoped() |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(other.Key) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(otherCell.Key) |
| 23 | local-declaration | 지역 변수를 선언합니다: var otherBefore=w.GetPoint(other.Key); |
| 23 | local-declaration | 지역 변수를 선언합니다: var cellBefore=w.GetPoint(otherCell.Key); |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: otherBefore=w.GetPoint(other.Key) |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: cellBefore=w.GetPoint(otherCell.Key) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([a.Key]) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"SCOPED_INIT") |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(a.Key).IsMeasurementOffsetInitialized&&!w.GetPoint(a.Key).HasFiniteError) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(other.Key)==otherBefore&&w.GetPoint(otherCell.Key)==cellBefore) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(other.Key) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(otherCell.Key) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(other.Key).IsDirectMeasurement) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(other.Key) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([other.Key]) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("scoped_init_commit_gray_metadata_propagates_across_head_siblings",()=> { var(w,a,sibling,other,otherCell)=Scoped();w.InitializeMeasurementOffsets([a.Key]);w.ValidateCandidate(false);var s=w.CreateApplySnapshot(fal… |
| 31 | assignment | 값을 대상에 대입합니다: var(w,a,sibling,other,otherCell)=Scoped() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Scoped() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([a.Key]) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 31 | local-declaration | 지역 변수를 선언합니다: var s=w.CreateApplySnapshot(false); |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: s=w.CreateApplySnapshot(false) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!s.InitializeAllReviewRows&&s.InitializationOffsetKeys.ToHashSet().SetEquals([a.OffsetKey])) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.InitializationOffsetKeys.ToHashSet().SetEquals([a.OffsetKey]) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.InitializationOffsetKeys.ToHashSet() |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(s,"SCOPED","scope QA") |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(a.Key).IsMeasurementOffsetInitialized&&w.GetPoint(sibling.Key).IsMeasurementOffsetInitialized) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(sibling.Key) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.GetPoint(other.Key).IsMeasurementOffsetInitialized&&!w.GetPoint(otherCell.Key).IsMeasurementOffsetInitialized) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(other.Key) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(otherCell.Key) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("scoped_init_rejects_unknown_empty_scope_and_deduplicates_selected_keys",()=> { var(w,a,_,_,_)=Scoped();Throws(()=>w.InitializeMeasurementOffsets(["NO_SUCH_POINT"]));True(w.Candidate is null);Throws(()=>w.Initializ… |
| 38 | assignment | 값을 대상에 대입합니다: var(w,a,_,_,_)=Scoped() |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Scoped() |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.InitializeMeasurementOffsets(["NO_SUCH_POINT"])) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets(["NO_SUCH_POINT"]) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Candidate is null) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.InitializeMeasurementOffsets([])) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([]) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([a.Key,a.Key]) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Candidate!.InitializationOffsetKeys.Count==1) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],8,-3) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("scoped_init_cancel_restores_candidate_and_gray_provenance_exactly",()=> { var(w,a,_,other,_)=Scoped();w.BuildDirectCandidate([other.Key]);var c=w.Candidate;var p=w.Points.ToArray(); w.InitializeMeasurementOffsets(… |
| 43 | assignment | 값을 대상에 대입합니다: var(w,a,_,other,_)=Scoped() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Scoped() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([other.Key]) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.ToArray() |
| 43 | local-declaration | 지역 변수를 선언합니다: var c=w.Candidate; |
| 43 | local-declaration | 지역 변수를 선언합니다: var p=w.Points.ToArray(); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: c=w.Candidate |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: p=w.Points.ToArray() |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([a.Key]) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CancelOffsetReplacement() |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Candidate==c&&w.Points.SequenceEqual(p)) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.SequenceEqual(p) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("scoped_init_abort_never_changes_active_values_or_initialized_flags",()=> { var(w,a,_,_,_)=Scoped();w.InitializeMeasurementOffsets([a.Key]);w.ValidateCandidate(false);var s=w.CreateApplySnapshot(false);w.AbortApply… |
| 48 | assignment | 값을 대상에 대입합니다: var(w,a,_,_,_)=Scoped() |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Scoped() |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([a.Key]) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.AbortApply(s) |
| 48 | local-declaration | 지역 변수를 선언합니다: var s=w.CreateApplySnapshot(false); |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: s=w.CreateApplySnapshot(false) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Points.All(p=>!p.IsMeasurementOffsetInitialized)) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.All(p=>!p.IsMeasurementOffsetInitialized) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],8,-3) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Candidate!.IsMeasurementOffsetInitialization) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("scoped_init_keeps_unchanged_legacy_fields_without_treating_them_as_new_commands",()=> { var a=Point(1);var b=Point(2);var seen=new HashSet<string>();var w=Workspace([a,b],new(){[a.Key]=new(700,-800),[b.Key]=new(2,… |
| 53 | assignment | 값을 대상에 대입합니다: [a.Key]=new(700,-800) |
| 53 | assignment | 값을 대상에 대입합니다: [b.Key]=new(2,3) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(700,-800),[b.Key]=new(2,3)} |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(700,-800) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(2,3) |
| 53 | local-declaration | 지역 변수를 선언합니다: var a=Point(1); |
| 53 | local-declaration | 지역 변수를 선언합니다: var b=Point(2); |
| 53 | local-declaration | 지역 변수를 선언합니다: var seen=new HashSet<string>(); |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1) |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2) |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: seen=new HashSet<string>() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b],new(){[a.Key]=new(700,-800),[b.Key]=new(2,3)}, (p,offset,_)=>{seen.Add(p.Key);return new(p.Key!=b.Key,"synthetic preserved location outside field");}) |
| 53 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b],new(){[a.Key]=new(700,-800),[b.Key]=new(2,3)}, (p,offset,_)=>{seen.Add(p.Key);return new(p.Key!=b.Key,"synthetic preserved location outside field");}); |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b],new(){[a.Key]=new(700,-800),[b.Key]=new(2,3)}, (p,offset,_)=>{seen.Add(p.Key);return new(p.Key!=b.Key,"synthetic preserved location outside field");}) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: seen.Add(p.Key) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(p.Key!=b.Key,"synthetic preserved location outside field") |
| 54 | return | 호출자에게 값 또는 제어를 반환합니다: return new(p.Key!=b.Key,"synthetic preserved location outside field"); |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([a.Key]) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok&&seen.Contains(a.Key)&&!seen.Contains(b.Key)) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: seen.Contains(a.Key) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: seen.Contains(b.Key) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("real_zero_measurement_clears_initialized_state_but_is_still_direct_valid_measurement",()=> { var(w,a,sibling,other,_)=Scoped();w.InitializeMeasurementOffsets([a.Key]);w.ValidateCandidate(false);Apply(w,"INIT"); w.… |
| 59 | assignment | 값을 대상에 대입합니다: var(w,a,sibling,other,_)=Scoped() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Scoped() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([a.Key]) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"INIT") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(a.Key,Measurement(0,0,raw:"NEW_REAL_ZERO")) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(0,0,raw:"NEW_REAL_ZERO") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 60 | local-declaration | 지역 변수를 선언합니다: var p=w.GetPoint(a.Key); |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: p=w.GetPoint(a.Key) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!p.IsMeasurementOffsetInitialized&&p.HasFiniteError&&p.IsDirectMeasurement&&p.Judge=="OK") |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(sibling.Key).IsMeasurementOffsetInitialized) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(sibling.Key) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([a.Key]) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"ZERO_APPLY") |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.GetPoint(a.Key).IsMeasurementOffsetInitialized&&!w.GetPoint(sibling.Key).IsMeasurementOffsetInitialized) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(sibling.Key) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[other.Key],4,5) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("copy_to_initialized_target_restores_proxy_state_without_fabricating_original",()=> { var(w,a,_,other,_)=Scoped();var original=w.GetPoint(a.Key).OriginalMeasurement;w.InitializeMeasurementOffsets([a.Key]);w.Validat… |
| 67 | assignment | 값을 대상에 대입합니다: var(w,a,_,other,_)=Scoped() |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Scoped() |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([a.Key]) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"INIT") |
| 67 | local-declaration | 지역 변수를 선언합니다: var original=w.GetPoint(a.Key).OriginalMeasurement; |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: original=w.GetPoint(a.Key).OriginalMeasurement |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(other.Key,[a.Key]) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(copy,[a.Key],"synthetic explicit replacement") |
| 68 | local-declaration | 지역 변수를 선언합니다: var copy=w.PreviewReferenceCopy(other.Key,[a.Key]); |
| 68 | variable-initializer | 변수의 초기값을 지정합니다: copy=w.PreviewReferenceCopy(other.Key,[a.Key]) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.GetPoint(a.Key).IsMeasurementOffsetInitialized&&w.GetPoint(a.Key).ProxySource is not null&&w.GetPoint(a.Key).OriginalMeasurement==original) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("scoped_init_session_roundtrip_preserves_scope_without_write_approval",()=> { var(w,a,_,other,_)=Scoped();w.InitializeMeasurementOffsets([a.Key]);w.ValidateCandidate(false);var json=w.ExportSessionJson(); var resto… |
| 73 | assignment | 값을 대상에 대입합니다: var(w,a,_,other,_)=Scoped() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Scoped() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([a.Key]) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ExportSessionJson() |
| 73 | local-declaration | 지역 변수를 선언합니다: var json=w.ExportSessionJson(); |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: json=w.ExportSessionJson() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Scoped() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSessionJson(json,Initial,w.Points,restored.ActiveOffsets,InsideField) |
| 74 | local-declaration | 지역 변수를 선언합니다: var restored=Scoped().W; |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: restored=Scoped().W |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.Candidate is {IsMeasurementOffsetInitialization:true,InitializeAllReviewRows:false,Validation:null}) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.Candidate!.InitializationOffsetKeys.ToHashSet().SetEquals([a.OffsetKey])) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.Candidate!.InitializationOffsetKeys.ToHashSet().SetEquals([a.OffsetKey]) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.Candidate!.InitializationOffsetKeys.ToHashSet() |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(restored.Candidate.Rows.Single(r=>r.Key==other.Key).Final,4,5) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.Candidate.Rows.Single(r=>r.Key==other.Key) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>restored.CreateApplySnapshot(false)) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.CreateApplySnapshot(false) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("scoped_init_after_a_prior_init_keeps_preexisting_gray_scope",()=> { var(w,a,_,other,otherCell)=Scoped();w.InitializeMeasurementOffsets([a.Key]);w.ValidateCandidate(false);Apply(w,"FIRST");w.InitializeMeasurementOf… |
| 80 | assignment | 값을 대상에 대입합니다: var(w,a,_,other,otherCell)=Scoped() |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Scoped() |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([a.Key]) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"FIRST") |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([other.Key]) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"SECOND") |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(a.Key).IsMeasurementOffsetInitialized&&w.GetPoint(other.Key).IsMeasurementOffsetInitialized&&!w.GetPoint(otherCell.Key).IsMeasurementOffsetInitialized) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(other.Key) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(otherCell.Key) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("valid_measured_zero_initial_load_is_not_classified_as_explicit_offset_init",()=> { var p=Point(1,0,0);var w=Workspace([p],new(){[p.Key]=ST_MANUAL_OFFSET.Zero});True(!w.GetPoint(p.Key).IsMeasurementOffsetInitialize… |
| 85 | assignment | 값을 대상에 대입합니다: [p.Key]=ST_MANUAL_OFFSET.Zero |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,0,0) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([p],new(){[p.Key]=ST_MANUAL_OFFSET.Zero}) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[p.Key]=ST_MANUAL_OFFSET.Zero} |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.GetPoint(p.Key).IsMeasurementOffsetInitialized&&w.GetPoint(p.Key).HasFiniteError) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(p.Key) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(p.Key) |
| 85 | local-declaration | 지역 변수를 선언합니다: var p=Point(1,0,0); |
| 85 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([p],new(){[p.Key]=ST_MANUAL_OFFSET.Zero}); |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: p=Point(1,0,0) |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([p],new(){[p.Key]=ST_MANUAL_OFFSET.Zero}) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([p.Key]) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("rollback_of_init_restores_previous_nonzero_base_and_noninit_state",()=> { var(w,a,_,_,_)=Scoped();var raw=w.GetPoint(a.Key).OriginalMeasurement;w.InitializeMeasurementOffsets([a.Key]);w.ValidateCandidate(false);Ap… |
| 90 | assignment | 값을 대상에 대입합니다: var(w,a,_,_,_)=Scoped() |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Scoped() |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([a.Key]) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"INIT") |
| 90 | local-declaration | 지역 변수를 선언합니다: var raw=w.GetPoint(a.Key).OriginalMeasurement; |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: raw=w.GetPoint(a.Key).OriginalMeasurement |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!restore.InitializedOffsetKeys.Contains(a.OffsetKey)) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restore.InitializedOffsetKeys.Contains(a.OffsetKey) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitRestored(restore,"BACK","synthetic rollback") |
| 91 | local-declaration | 지역 변수를 선언합니다: var restore=w.CreateRestorePreviousSnapshot(); |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: restore=w.CreateRestorePreviousSnapshot() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],8,-3) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.GetPoint(a.Key).IsMeasurementOffsetInitialized&&w.GetPoint(a.Key).OriginalMeasurement==raw) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("rollback_from_real_zero_measurement_to_init_zero_restores_gray_metadata",()=> { var(w,a,_,_,_)=Scoped();w.InitializeMeasurementOffsets([a.Key]);w.ValidateCandidate(false);Apply(w,"INIT");w.RecordMeasurement(a.Key,… |
| 96 | assignment | 값을 대상에 대입합니다: var(w,a,_,_,_)=Scoped() |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Scoped() |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([a.Key]) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"INIT") |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(a.Key,Measurement(0,0,raw:"FRESH_ZERO")) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(0,0,raw:"FRESH_ZERO") |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([a.Key]) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"REAL_ZERO") |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restore.InitializedOffsetKeys.Contains(a.OffsetKey)) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restore.InitializedOffsetKeys.Contains(a.OffsetKey) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitRestored(restore,"BACK_TO_INIT","synthetic rollback") |
| 97 | local-declaration | 지역 변수를 선언합니다: var raw=w.GetPoint(a.Key).OriginalMeasurement; |
| 97 | local-declaration | 지역 변수를 선언합니다: var restore=w.CreateRestorePreviousSnapshot(); |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: raw=w.GetPoint(a.Key).OriginalMeasurement |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: restore=w.CreateRestorePreviousSnapshot() |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(a.Key).IsMeasurementOffsetInitialized&&!w.GetPoint(a.Key).HasFiniteError&&w.GetPoint(a.Key).OriginalMeasurement==raw) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],0,0) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("session_rejects_null_foreign_duplicate_and_nonzero_initialized_revision_metadata",()=> { var(w,a,_,_,_)=Scoped();var s=w.CaptureSession(); foreach(var keys in new IReadOnlyList<string>?[]{null,["C99/S999"],[a.Offs… |
| 102 | assignment | 값을 대상에 대입합니다: var(w,a,_,_,_)=Scoped() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Scoped() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 102 | local-declaration | 지역 변수를 선언합니다: var s=w.CaptureSession(); |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: s=w.CaptureSession() |
| 103 | foreach | 컬렉션 요소를 순회합니다: foreach (var keys in new IReadOnlyList<string>?[]{null,["C99/S999"],[a.OffsetKey,a.OffsetKey],[a.OffsetKey]}) |
| 105 | assignment | 값을 대상에 대입합니다: Revisions=s.Revisions.Select((r,i)=>i==0?r with{InitializedOffsetKeys=keys!}:r).ToArray() |
| 105 | assignment | 값을 대상에 대입합니다: InitializedOffsetKeys=keys! |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Revisions.Select((r,i)=>i==0?r with{InitializedOffsetKeys=keys!}:r).ToArray() |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Revisions.Select((r,i)=>i==0?r with{InitializedOffsetKeys=keys!}:r) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Scoped() |
| 105 | conditional-expression | 조건에 따라 결과식을 선택합니다: i==0?r with{InitializedOffsetKeys=keys!}:r |
| 105 | local-declaration | 지역 변수를 선언합니다: var bad=s with{Revisions=s.Revisions.Select((r,i)=>i==0?r with{InitializedOffsetKeys=keys!}:r).ToArray()}; |
| 105 | local-declaration | 지역 변수를 선언합니다: var fresh=Scoped().W; |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: bad=s with{Revisions=s.Revisions.Select((r,i)=>i==0?r with{InitializedOffsetKeys=keys!}:r).ToArray()} |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: fresh=Scoped().W |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>fresh.RestoreSession(bad,Initial,s.Points,s.ActiveValuesByPointKey,InsideField)) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(bad,Initial,s.Points,s.ActiveValuesByPointKey,InsideField) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("tampered_init_scope_snapshot_is_rejected_and_untampered_snapshot_can_abort",()=> { var(w,a,_,other,_)=Scoped();w.InitializeMeasurementOffsets([a.Key]);w.ValidateCandidate(false);var snapshot=w.CreateApplySnapshot(… |
| 111 | assignment | 값을 대상에 대입합니다: var(w,a,_,other,_)=Scoped() |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Scoped() |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([a.Key]) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 111 | local-declaration | 지역 변수를 선언합니다: var snapshot=w.CreateApplySnapshot(false); |
| 111 | variable-initializer | 변수의 초기값을 지정합니다: snapshot=w.CreateApplySnapshot(false) |
| 112 | assignment | 값을 대상에 대입합니다: InitializationOffsetKeys=[other.OffsetKey] |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.CommitApplied(snapshot with{InitializationOffsetKeys=[other.OffsetKey]},"BAD","scope tampering")) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(snapshot with{InitializationOffsetKeys=[other.OffsetKey]},"BAD","scope tampering") |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.AbortApply(snapshot) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],8,-3) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.IsBusy) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("session_initialized_point_with_nonzero_active_value_is_rejected",()=> { var(w,a,_,_,_)=Scoped();var s=w.CaptureSession();var bad=s with{Points=s.Points.Select(p=>p.Key==a.Key?p with{IsMeasurementOffsetInitialized=… |
| 116 | assignment | 값을 대상에 대입합니다: var(w,a,_,_,_)=Scoped() |
| 116 | assignment | 값을 대상에 대입합니다: Points=s.Points.Select(p=>p.Key==a.Key?p with{IsMeasurementOffsetInitialized=true}:p).ToArray() |
| 116 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Scoped() |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p.Key==a.Key?p with{IsMeasurementOffsetInitialized=true}:p).ToArray() |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p.Key==a.Key?p with{IsMeasurementOffsetInitialized=true}:p) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Scoped() |
| 116 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key==a.Key?p with{IsMeasurementOffsetInitialized=true}:p |
| 116 | local-declaration | 지역 변수를 선언합니다: var s=w.CaptureSession(); |
| 116 | local-declaration | 지역 변수를 선언합니다: var bad=s with{Points=s.Points.Select(p=>p.Key==a.Key?p with{IsMeasurementOffsetInitialized=true}:p).ToArray()}; |
| 116 | local-declaration | 지역 변수를 선언합니다: var fresh=Scoped().W; |
| 116 | variable-initializer | 변수의 초기값을 지정합니다: s=w.CaptureSession() |
| 116 | variable-initializer | 변수의 초기값을 지정합니다: bad=s with{Points=s.Points.Select(p=>p.Key==a.Key?p with{IsMeasurementOffsetInitialized=true}:p).ToArray()} |
| 116 | variable-initializer | 변수의 초기값을 지정합니다: fresh=Scoped().W |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>fresh.RestoreSession(bad,Initial,s.Points,s.ActiveValuesByPointKey,InsideField)) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(bad,Initial,s.Points,s.ActiveValuesByPointKey,InsideField) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("unsaved_fresh_measurement_does_not_clear_saved_init_state_when_other_shot_is_applied",()=> { var a=Point(1);var b=Point(2);var w=Workspace([a,b]);w.InitializeMeasurementOffsets([a.Key]);w.ValidateCandidate(false);… |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b]) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([a.Key]) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"INIT") |
| 121 | local-declaration | 지역 변수를 선언합니다: var a=Point(1); |
| 121 | local-declaration | 지역 변수를 선언합니다: var b=Point(2); |
| 121 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b]); |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1) |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2) |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b]) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(a.Key,Measurement(0,0,raw:"UNSAVED_REAL_ZERO")) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(0,0,raw:"UNSAVED_REAL_ZERO") |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.GetPoint(a.Key).IsMeasurementOffsetInitialized&&w.ActiveInitializedOffsetKeys.Contains(a.OffsetKey)) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ActiveInitializedOffsetKeys.Contains(a.OffsetKey) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([b.Key]) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(s.InitializedOffsetKeys.Contains(a.OffsetKey)) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.InitializedOffsetKeys.Contains(a.OffsetKey) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(s,"OTHER_SHOT","synthetic other correction") |
| 123 | local-declaration | 지역 변수를 선언합니다: var s=w.CreateApplySnapshot(false); |
| 123 | variable-initializer | 변수의 초기값을 지정합니다: s=w.CreateApplySnapshot(false) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ActiveInitializedOffsetKeys.Contains(a.OffsetKey)&&!w.GetPoint(a.Key).IsMeasurementOffsetInitialized) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ActiveInitializedOffsetKeys.Contains(a.OffsetKey) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],0,0) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("legacy_session_without_init_metadata_cannot_erase_proven_native_init_state",()=> { var raw=Point(1,0,0);var native=raw with{IsMeasurementOffsetInitialized=true,Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorY… |
| 128 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 128 | assignment | 값을 대상에 대입합니다: Judge="UNMEASURED" |
| 128 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 128 | assignment | 값을 대상에 대입합니다: ErrorXUm=null |
| 128 | assignment | 값을 대상에 대입합니다: ErrorYUm=null |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,0,0) |
| 128 | local-declaration | 지역 변수를 선언합니다: var raw=Point(1,0,0); |
| 128 | local-declaration | 지역 변수를 선언합니다: var native=raw with{IsMeasurementOffsetInitialized=true,Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null}; |
| 128 | variable-initializer | 변수의 초기값을 지정합니다: raw=Point(1,0,0) |
| 128 | variable-initializer | 변수의 초기값을 지정합니다: native=raw with{IsMeasurementOffsetInitialized=true,Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null} |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>{{raw.Key,ST_MANUAL_OFFSET.Zero}} |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([native],values) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.ExportSessionJson() |
| 129 | local-declaration | 지역 변수를 선언합니다: var values=new Dictionary<string,ST_MANUAL_OFFSET>{{raw.Key,ST_MANUAL_OFFSET.Zero}}; |
| 129 | local-declaration | 지역 변수를 선언합니다: var current=Workspace([native],values); |
| 129 | local-declaration | 지역 변수를 선언합니다: var before=current.ExportSessionJson(); |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: values=new Dictionary<string,ST_MANUAL_OFFSET>{{raw.Key,ST_MANUAL_OFFSET.Zero}} |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: current=Workspace([native],values) |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: before=current.ExportSessionJson() |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([raw],values).CaptureSession() |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([raw],values) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(old.Revisions.Single().InitializedOffsetKeys.Count==0&&!old.Points.Single().IsMeasurementOffsetInitialized) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Revisions.Single() |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Points.Single() |
| 130 | local-declaration | 지역 변수를 선언합니다: var old=Workspace([raw],values).CaptureSession(); |
| 130 | variable-initializer | 변수의 초기값을 지정합니다: old=Workspace([raw],values).CaptureSession() |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>current.RestoreSession(old,Initial,[native],values,InsideField)) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.RestoreSession(old,Initial,[native],values,InsideField) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(current.ExportSessionJson()==before&&current.GetPoint(raw.Key).IsMeasurementOffsetInitialized) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.ExportSessionJson() |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.GetPoint(raw.Key) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("native_init_revision_can_restore_new_unsaved_measurement_with_clear_point_flag",()=> { var raw=Point(1,0,0);var native=raw with{IsMeasurementOffsetInitialized=true,Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,Er… |
| 135 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 135 | assignment | 값을 대상에 대입합니다: Judge="UNMEASURED" |
| 135 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 135 | assignment | 값을 대상에 대입합니다: ErrorXUm=null |
| 135 | assignment | 값을 대상에 대입합니다: ErrorYUm=null |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,0,0) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>{{raw.Key,ST_MANUAL_OFFSET.Zero}} |
| 135 | local-declaration | 지역 변수를 선언합니다: var raw=Point(1,0,0); |
| 135 | local-declaration | 지역 변수를 선언합니다: var native=raw with{IsMeasurementOffsetInitialized=true,Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null}; |
| 135 | local-declaration | 지역 변수를 선언합니다: var values=new Dictionary<string,ST_MANUAL_OFFSET>{{raw.Key,ST_MANUAL_OFFSET.Zero}}; |
| 135 | variable-initializer | 변수의 초기값을 지정합니다: raw=Point(1,0,0) |
| 135 | variable-initializer | 변수의 초기값을 지정합니다: native=raw with{IsMeasurementOffsetInitialized=true,Judge="UNMEASURED",Source="KEPT",ErrorXUm=null,ErrorYUm=null} |
| 135 | variable-initializer | 변수의 초기값을 지정합니다: values=new Dictionary<string,ST_MANUAL_OFFSET>{{raw.Key,ST_MANUAL_OFFSET.Zero}} |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([native],values) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measured.RecordMeasurement(raw.Key,Measurement(0,0,raw:"POST_INIT_UNSAVED_ZERO")) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(0,0,raw:"POST_INIT_UNSAVED_ZERO") |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measured.CaptureSession() |
| 136 | local-declaration | 지역 변수를 선언합니다: var measured=Workspace([native],values); |
| 136 | local-declaration | 지역 변수를 선언합니다: var session=measured.CaptureSession(); |
| 136 | variable-initializer | 변수의 초기값을 지정합니다: measured=Workspace([native],values) |
| 136 | variable-initializer | 변수의 초기값을 지정합니다: session=measured.CaptureSession() |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(session.Revisions.Single().InitializedOffsetKeys.Contains(raw.OffsetKey)&&!session.Points.Single().IsMeasurementOffsetInitialized) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Revisions.Single().InitializedOffsetKeys.Contains(raw.OffsetKey) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Revisions.Single() |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Points.Single() |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([native],values) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(session,Initial,[native],values,InsideField) |
| 138 | local-declaration | 지역 변수를 선언합니다: var restored=Workspace([native],values); |
| 138 | variable-initializer | 변수의 초기값을 지정합니다: restored=Workspace([native],values) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!restored.GetPoint(raw.Key).IsMeasurementOffsetInitialized&&restored.GetPoint(raw.Key).HasFiniteError&&restored.ActiveInitializedOffsetKeys.Contains(raw.OffsetKey)) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(raw.Key) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(raw.Key) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.ActiveInitializedOffsetKeys.Contains(raw.OffsetKey) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("legacy_measured_zero_session_without_init_metadata_remains_valid_measured_zero",()=> { var raw=Point(1,0,0);var values=new Dictionary<string,ST_MANUAL_OFFSET>{{raw.Key,ST_MANUAL_OFFSET.Zero}};var old=Workspace([ra… |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,0,0) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>{{raw.Key,ST_MANUAL_OFFSET.Zero}} |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([raw],values).CaptureSession() |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([raw],values) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([raw],values) |
| 143 | local-declaration | 지역 변수를 선언합니다: var raw=Point(1,0,0); |
| 143 | local-declaration | 지역 변수를 선언합니다: var values=new Dictionary<string,ST_MANUAL_OFFSET>{{raw.Key,ST_MANUAL_OFFSET.Zero}}; |
| 143 | local-declaration | 지역 변수를 선언합니다: var old=Workspace([raw],values).CaptureSession(); |
| 143 | local-declaration | 지역 변수를 선언합니다: var current=Workspace([raw],values); |
| 143 | variable-initializer | 변수의 초기값을 지정합니다: raw=Point(1,0,0) |
| 143 | variable-initializer | 변수의 초기값을 지정합니다: values=new Dictionary<string,ST_MANUAL_OFFSET>{{raw.Key,ST_MANUAL_OFFSET.Zero}} |
| 143 | variable-initializer | 변수의 초기값을 지정합니다: old=Workspace([raw],values).CaptureSession() |
| 143 | variable-initializer | 변수의 초기값을 지정합니다: current=Workspace([raw],values) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.RestoreSession(old,Initial,[raw],values,InsideField) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!current.GetPoint(raw.Key).IsMeasurementOffsetInitialized&&current.ActiveInitializedOffsetKeys.Count==0&&current.GetPoint(raw.Key).HasFiniteError) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.GetPoint(raw.Key) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.GetPoint(raw.Key) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.BuildDirectCandidate([raw.Key]) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(current.ValidateCandidate(false).Ok) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.ValidateCandidate(false) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunMeasurementWorkflowChecks"]
 N0["L17 foreach"]
 M -->|포함| N0
 N1["L103 foreach"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Scoped` · L7–11

[tests/ManualInspection/MeasurementWorkflowCases.cs:7–11](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/MeasurementWorkflowCases.cs#L7-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace W, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT A, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Sibling, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Other, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT OtherCell) Scoped() |
| 접근/수식자 | Private / static |
| 반환/값 타입 | (Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace W, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT A, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Sibling, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Other, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT OtherCell) |
| 소속 타입 | source:tests/ManualInspection/MeasurementWorkflowCases.cs:50:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 9 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 9 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 9 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 9 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 10 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 10 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 10 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 10 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 10 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 10 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,beam:1,head:2) |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,head:2) |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,cell:2) |
| 9 | local-declaration | 지역 변수를 선언합니다: var a=Point(1); |
| 9 | local-declaration | 지역 변수를 선언합니다: var sibling=Point(1,beam:1,head:2); |
| 9 | local-declaration | 지역 변수를 선언합니다: var other=Point(2,head:2); |
| 9 | local-declaration | 지역 변수를 선언합니다: var otherCell=Point(1,cell:2); |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1) |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: sibling=Point(1,beam:1,head:2) |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: other=Point(2,head:2) |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: otherCell=Point(1,cell:2) |
| 10 | assignment | 값을 대상에 대입합니다: [a.Key]=new(8,-3) |
| 10 | assignment | 값을 대상에 대입합니다: [sibling.Key]=new(8,-3) |
| 10 | assignment | 값을 대상에 대입합니다: [other.Key]=new(4,5) |
| 10 | assignment | 값을 대상에 대입합니다: [otherCell.Key]=new(-7,6) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,sibling,other,otherCell],new(){[a.Key]=new(8,-3),[sibling.Key]=new(8,-3),[other.Key]=new(4,5),[otherCell.Key]=new(-7,6)}) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(8,-3),[sibling.Key]=new(8,-3),[other.Key]=new(4,5),[otherCell.Key]=new(-7,6)} |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(8,-3) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(8,-3) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(4,5) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(-7,6) |
| 10 | return | 호출자에게 값 또는 제어를 반환합니다: return (Workspace([a,sibling,other,otherCell],new(){[a.Key]=new(8,-3),[sibling.Key]=new(8,-3),[other.Key]=new(4,5),[otherCell.Key]=new(-7,6)}),a,sibling,other,otherCell); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/tests/ManualInspection/MeasurementWorkflowCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
