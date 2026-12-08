# tests/ManualInspection/InitRecoveryCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | ed08e35ff74a6925c2b3322ab06aab3543258f1edb565f501e74aff7c846ffec |
| 파일 분류 | code |
| 원본 크기/행 | 10,316 bytes / 101 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/InitRecoveryCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../diagrams/files/3e45e0d8ac2aaf16e8b0.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 3–101 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunInitRecoveryChecks | MethodDeclaration | L5–100 | void Program.RunInitRecoveryChecks() |
| Large | LocalFunctionStatement | L7–8 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Large(Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunInitRecoveryChecks` · L5–100

[tests/ManualInspection/InitRecoveryCases.cs:5–100](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/InitRecoveryCases.cs#L5-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunInitRecoveryChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/InitRecoveryCases.cs:50:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 9 | Check | candidate | OverloadResolutionFailure |
| 11 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 11 | Large | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 11 | checkedKeys.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 11 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |
| 12 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 12 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 12 | True | candidate | OverloadResolutionFailure |
| 12 | checkedKeys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 12 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 13 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 13 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 14 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | True | candidate | OverloadResolutionFailure |
| 14 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 14 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 14 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 15 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 15 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 15 | True | candidate | OverloadResolutionFailure |
| 15 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | Check | candidate | OverloadResolutionFailure |
| 19 | Large | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 19 | True | candidate | OverloadResolutionFailure |
| 19 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 19 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | True | candidate | OverloadResolutionFailure |
| 20 | w.ActiveOffsets.Values.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, bool>) |
| 20 | w.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 22 | Check | candidate | OverloadResolutionFailure |
| 24 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 25 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 25 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 25 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 26 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 26 | True | candidate | OverloadResolutionFailure |
| 26 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 26 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | True | candidate | OverloadResolutionFailure |
| 27 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 27 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 27 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | Check | candidate | OverloadResolutionFailure |
| 31 | Large | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 31 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 31 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 31 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | True | candidate | OverloadResolutionFailure |
| 31 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 31 | w.CancelOffsetReplacement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CancelOffsetReplacement() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:673 |
| 32 | True | candidate | OverloadResolutionFailure |
| 32 | w.Candidate!.Rows.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.SequenceEqual<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>) |
| 32 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 32 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 33 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | True | candidate | OverloadResolutionFailure |
| 33 | move.Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 33 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | Check | candidate | OverloadResolutionFailure |
| 37 | Large | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |
| 37 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 37 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | True | candidate | OverloadResolutionFailure |
| 37 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 37 | Throws | candidate | OverloadResolutionFailure |
| 37 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 37 | w.CancelOffsetReplacement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CancelOffsetReplacement() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:673 |
| 38 | True | candidate | OverloadResolutionFailure |
| 38 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Check | candidate | OverloadResolutionFailure |
| 42 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 42 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 42 | w.SetLimits | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SetLimits(Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:218 |
| 42 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 42 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 42 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | True | candidate | OverloadResolutionFailure |
| 43 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 43 | w.Candidate!.Validation!.Errors.Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>(System.Func<string, bool>) |
| 43 | e.Contains | resolved | bool string.Contains(string) |
| 44 | Large | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | w.BuildOffsetReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildOffsetReplacementCandidate(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, bool, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:597 |
| 44 | True | candidate | OverloadResolutionFailure |
| 44 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 46 | Check | candidate | OverloadResolutionFailure |
| 48 | Large | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 48 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 48 | session.Candidate!.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 48 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | session.Candidate.Rows.Select(r=>r.Key==keep.Key?r with{Final=new(251,-900),Delta=new(1,0)}:r).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 49 | session.Candidate.Rows.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>) |
| 49 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 49 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 50 | session.Candidate.Rows.Select(r=>r.Key==Key(1)?r with{Final=new(1,0),Delta=new(-399,700)}:r).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 50 | session.Candidate.Rows.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>) |
| 50 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 50 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 52 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 52 | f.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 52 | f.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 52 | True | candidate | OverloadResolutionFailure |
| 54 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 54 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 54 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 54 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 54 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 54 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | session.Candidate!.InitializedOffsetKeys.Append(outside).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 55 | session.Candidate!.InitializedOffsetKeys.Append | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Append<string>(string) |
| 56 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 56 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 56 | True | candidate | OverloadResolutionFailure |
| 56 | restored.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 58 | Check | candidate | OverloadResolutionFailure |
| 62 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 62 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 62 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 63 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 63 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | True | candidate | OverloadResolutionFailure |
| 63 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 63 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 63 | write.ValuesByPointKey.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 64 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 64 | True | candidate | OverloadResolutionFailure |
| 64 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Large | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | bad.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 66 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | True | candidate | OverloadResolutionFailure |
| 66 | bad.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 66 | bad.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 66 | snapshot.ValuesByPointKey.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 66 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 67 | Throws | candidate | OverloadResolutionFailure |
| 67 | bad.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 67 | bad.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1217 |
| 67 | True | candidate | OverloadResolutionFailure |
| 67 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | Check | candidate | OverloadResolutionFailure |
| 71 | Large | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |
| 71 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 71 | True | candidate | OverloadResolutionFailure |
| 71 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 71 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | Throws | candidate | OverloadResolutionFailure |
| 72 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 73 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 73 | w.CommitRestored | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitRestored(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1261 |
| 73 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | w.CreateRestoreNextSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestoreNextSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1227 |
| 74 | w.CommitRestored | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitRestored(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1261 |
| 74 | True | candidate | OverloadResolutionFailure |
| 74 | w.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 76 | Check | candidate | OverloadResolutionFailure |
| 78 | Large | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 78 | True | candidate | OverloadResolutionFailure |
| 78 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 78 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 79 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 79 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 79 | Throws | candidate | OverloadResolutionFailure |
| 79 | fresh.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 80 | first.ValuesByPointKey.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 80 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 81 | session.Revisions.Select(r=>r.Id==first.Id?altered:r).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>() |
| 81 | session.Revisions.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION, Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION, Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>) |
| 82 | w.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 82 | Throws | candidate | OverloadResolutionFailure |
| 82 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 83 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 83 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 83 | ordinary.BuildOffsetReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildOffsetReplacementCandidate(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, bool, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:597 |
| 83 | True | candidate | OverloadResolutionFailure |
| 83 | ordinary.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 85 | Check | candidate | OverloadResolutionFailure |
| 87 | Large | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 87 | True | candidate | OverloadResolutionFailure |
| 87 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 87 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 88 | w.Load | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.Load(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:79 |
| 88 | w.ActiveInitializedOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 89 | w.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 89 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 89 | w.CommitRestored | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitRestored(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1261 |
| 89 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | Large | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | f.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 91 | True | candidate | OverloadResolutionFailure |
| 91 | f.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 91 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | f.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 91 | f.ActiveOffsets.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 91 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 92 | f.Points.Select(p=>p.Key==Key(1)?p with{IsMeasurementOffsetInitialized=false}:p).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 92 | f.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 92 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | f.Load | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.Load(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:79 |
| 93 | Throws | candidate | OverloadResolutionFailure |
| 93 | f.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 95 | Check | candidate | OverloadResolutionFailure |
| 97 | Large | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 97 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | True | candidate | OverloadResolutionFailure |
| 97 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 97 | w.SetLimits | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SetLimits(Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:218 |
| 97 | True | candidate | OverloadResolutionFailure |
| 97 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 98 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | ordinary.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 98 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | ordinary.SetLimits | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SetLimits(Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:218 |
| 98 | True | candidate | OverloadResolutionFailure |
| 98 | ordinary.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("init_recovery_scoped_large_legacy_keep_is_not_a_new_total_or_field_request",()=> { var checkedKeys=new List<string>();var w=Large((p,f,_)=>{checkedKeys.Add(p.Key);return new(p.CellNo==1&&f==ST_MANUAL_OFFSET.Zero,"… |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large((p,f,_)=>{checkedKeys.Add(p.Key);return new(p.CellNo==1&&f==ST_MANUAL_OFFSET.Zero,"unchanged legacy field");}) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: checkedKeys.Add(p.Key) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(p.CellNo==1&&f==ST_MANUAL_OFFSET.Zero,"unchanged legacy field") |
| 11 | local-declaration | 지역 변수를 선언합니다: var checkedKeys=new List<string>(); |
| 11 | local-declaration | 지역 변수를 선언합니다: var w=Large((p,f,_)=>{checkedKeys.Add(p.Key);return new(p.CellNo==1&&f==ST_MANUAL_OFFSET.Zero,"unchanged legacy field");}); |
| 11 | return | 호출자에게 값 또는 제어를 반환합니다: return new(p.CellNo==1&&f==ST_MANUAL_OFFSET.Zero,"unchanged legacy field"); |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: checkedKeys=new List<string>() |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: w=Large((p,f,_)=>{checkedKeys.Add(p.Key);return new(p.CellNo==1&&f==ST_MANUAL_OFFSET.Zero,"unchanged legacy field");}) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([Key(1)],[1]) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(v.Ok&&v.MaxTotalUm==0&&checkedKeys.SequenceEqual([Key(1)])) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: checkedKeys.SequenceEqual([Key(1)]) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 12 | local-declaration | 지역 변수를 선언합니다: var v=w.ValidateCandidate(false); |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: v=w.ValidateCandidate(false) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(write,"SCOPED-LARGE-INIT","synthetic reset") |
| 13 | local-declaration | 지역 변수를 선언합니다: var write=w.CreateApplySnapshot(false); |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: write=w.CreateApplySnapshot(false) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],0,0) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(2,2,2)],250,-900) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2,2,2) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(1)).IsMeasurementOffsetInitialized&&!w.GetPoint(Key(2,2,2)).IsMeasurementOffsetInitialized) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2,2,2)) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2,2,2) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(w.CaptureSession(),w.Context!,w.Points,w.ActiveOffsets,InsideField) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.ActiveOffsets[Key(2,2,2)]==w.ActiveOffsets[Key(2,2,2)]) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2,2,2) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2,2,2) |
| 15 | local-declaration | 지역 변수를 선언합니다: var restored=new CManualInspectionWorkspace(); |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: restored=new CManualInspectionWorkspace() |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("init_recovery_all_removes_large_delta_without_increasing_limits",()=> { var w=Large();w.InitializeMeasurementOffsets();True(w.ValidateCandidate(false).Ok);Apply(w,"ALL-LARGE-INIT"); True(w.ActiveOffsets.Values.All… |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large() |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets() |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"ALL-LARGE-INIT") |
| 19 | local-declaration | 지역 변수를 선언합니다: var w=Large(); |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: w=Large() |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ActiveOffsets.Values.All(v=>v==ST_MANUAL_OFFSET.Zero)&&w.Points.All(p=>p.IsMeasurementOffsetInitialized)&&w.Limits==DefaultLimits) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ActiveOffsets.Values.All(v=>v==ST_MANUAL_OFFSET.Zero) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.All(p=>p.IsMeasurementOffsetInitialized) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("init_recovery_head_scope_includes_shared_shot_siblings_but_keeps_other_large_cells",()=> { var a=Point(1);var sibling=Point(1,head:2,beam:12);var other=Point(2,cell:2,head:2); var w=Workspace([a,sibling,other],new… |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,head:2,beam:12) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,cell:2,head:2) |
| 24 | local-declaration | 지역 변수를 선언합니다: var a=Point(1); |
| 24 | local-declaration | 지역 변수를 선언합니다: var sibling=Point(1,head:2,beam:12); |
| 24 | local-declaration | 지역 변수를 선언합니다: var other=Point(2,cell:2,head:2); |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1) |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: sibling=Point(1,head:2,beam:12) |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: other=Point(2,cell:2,head:2) |
| 25 | assignment | 값을 대상에 대입합니다: [a.Key]=new(400,700) |
| 25 | assignment | 값을 대상에 대입합니다: [sibling.Key]=new(400,700) |
| 25 | assignment | 값을 대상에 대입합니다: [other.Key]=new(250,900) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,sibling,other],new(){[a.Key]=new(400,700),[sibling.Key]=new(400,700),[other.Key]=new(250,900)}) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(400,700),[sibling.Key]=new(400,700),[other.Key]=new(250,900)} |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(400,700) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(400,700) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(250,900) |
| 25 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,sibling,other],new(){[a.Key]=new(400,700),[sibling.Key]=new(400,700),[other.Key]=new(250,900)}); |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,sibling,other],new(){[a.Key]=new(400,700),[sibling.Key]=new(400,700),[other.Key]=new(250,900)}) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([a.Key]) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"HEAD-SHARED-INIT") |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(a.Key).IsMeasurementOffsetInitialized&&w.GetPoint(sibling.Key).IsMeasurementOffsetInitialized) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(sibling.Key) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[other.Key],250,900) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("init_recovery_cancel_returns_original_candidate_raw_and_large_active_base",()=> { var w=Large();var candidate=w.BuildDirectCandidate([Key(1)]);var original=w.GetPoint(Key(1));w.InitializeMeasurementOffsets([Key(1)… |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([Key(1)],[1]) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CancelOffsetReplacement() |
| 31 | local-declaration | 지역 변수를 선언합니다: var w=Large(); |
| 31 | local-declaration | 지역 변수를 선언합니다: var candidate=w.BuildDirectCandidate([Key(1)]); |
| 31 | local-declaration | 지역 변수를 선언합니다: var original=w.GetPoint(Key(1)); |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: w=Large() |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: candidate=w.BuildDirectCandidate([Key(1)]) |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: original=w.GetPoint(Key(1)) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.HasPendingOffsetEdit&&w.Candidate!.Rows.SequenceEqual(candidate.Rows)&&w.GetPoint(Key(1))==original) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Candidate!.Rows.SequenceEqual(candidate.Rows) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],400,-700) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)]) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(move.Keys.SequenceEqual([Key(1)])) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: move.Keys.SequenceEqual([Key(1)]) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 33 | local-declaration | 지역 변수를 선언합니다: var move=w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)]); |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: move=w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)]) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("init_recovery_target_field_failure_still_blocks_and_can_cancel",()=> { var w=Large((_,_,_)=>new(false,"protected target field"));w.InitializeMeasurementOffsets([Key(1)],[1]);True(!w.ValidateCandidate(false).Ok);Th… |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large((_,_,_)=>new(false,"protected target field")) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(false,"protected target field") |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([Key(1)],[1]) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.CreateApplySnapshot(false)) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CancelOffsetReplacement() |
| 37 | local-declaration | 지역 변수를 선언합니다: var w=Large((_,_,_)=>new(false,"protected target field")); |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: w=Large((_,_,_)=>new(false,"protected target field")) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.HasPendingOffsetEdit) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],400,-700) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("init_recovery_normal_measurement_and_absolute_file_do_not_inherit_keep_exemption",()=> { var w=Workspace(values:new(){[Key(1)]=new(200,0)});w.SetLimits(DefaultLimits with{MaxDeltaUm=500});w.RecordMeasurement(Key(1… |
| 42 | assignment | 값을 대상에 대입합니다: [Key(1)]=new(200,0) |
| 42 | assignment | 값을 대상에 대입합니다: MaxDeltaUm=500 |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace(values:new(){[Key(1)]=new(200,0)}) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[Key(1)]=new(200,0)} |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(200,0) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.SetLimits(DefaultLimits with{MaxDeltaUm=500}) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1),Measurement(1,0)) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1,0) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 42 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(values:new(){[Key(1)]=new(200,0)}); |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace(values:new(){[Key(1)]=new(200,0)}) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok&&w.Candidate!.Validation!.Errors.Any(e=>e.Contains("누적 총량"))) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Candidate!.Validation!.Errors.Any(e=>e.Contains("누적 총량")) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.Contains("누적 총량") |
| 44 | assignment | 값을 대상에 대입합니다: w=Large() |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large() |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildOffsetReplacementCandidate(w.ActiveOffsets,"absolute input not init",false) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("init_recovery_keep_forgery_or_metadata_change_is_rejected",()=> { var w=Large();w.InitializeMeasurementOffsets([Key(1)],[1]);var session=w.CaptureSession();var keep=session.Candidate!.Rows.Single(r=>r.Key==Key(2,2… |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large() |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([Key(1)],[1]) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Candidate!.Rows.Single(r=>r.Key==Key(2,2,2)) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2,2,2) |
| 48 | local-declaration | 지역 변수를 선언합니다: var w=Large(); |
| 48 | local-declaration | 지역 변수를 선언합니다: var session=w.CaptureSession(); |
| 48 | local-declaration | 지역 변수를 선언합니다: var keep=session.Candidate!.Rows.Single(r=>r.Key==Key(2,2,2)); |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: w=Large() |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: session=w.CaptureSession() |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: keep=session.Candidate!.Rows.Single(r=>r.Key==Key(2,2,2)) |
| 49 | assignment | 값을 대상에 대입합니다: Candidate=session.Candidate with{Rows=session.Candidate.Rows.Select(r=>r.Key==keep.Key?r with{Final=new(251,-900),Delta=new(1,0)}:r).ToArray()} |
| 49 | assignment | 값을 대상에 대입합니다: Rows=session.Candidate.Rows.Select(r=>r.Key==keep.Key?r with{Final=new(251,-900),Delta=new(1,0)}:r).ToArray() |
| 49 | assignment | 값을 대상에 대입합니다: Final=new(251,-900) |
| 49 | assignment | 값을 대상에 대입합니다: Delta=new(1,0) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Candidate.Rows.Select(r=>r.Key==keep.Key?r with{Final=new(251,-900),Delta=new(1,0)}:r).ToArray() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Candidate.Rows.Select(r=>r.Key==keep.Key?r with{Final=new(251,-900),Delta=new(1,0)}:r) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(251,-900) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,0) |
| 49 | conditional-expression | 조건에 따라 결과식을 선택합니다: r.Key==keep.Key?r with{Final=new(251,-900),Delta=new(1,0)}:r |
| 49 | foreach | 컬렉션 요소를 순회합니다: foreach (var bad in new[]{session with{Candidate=session.Candidate with{Rows=session.Candidate.Rows.Select(r=>r.Key==keep.Key?r with{Final=new(251,-900),Delta=new(1,0)}:r).ToArray()}}, session with{Candidate=session.Candidate with |
| 50 | assignment | 값을 대상에 대입합니다: Candidate=session.Candidate with{Rows=session.Candidate.Rows.Select(r=>r.Key==Key(1)?r with{Final=new(1,0),Delta=new(-399,700)}:r).ToArray()} |
| 50 | assignment | 값을 대상에 대입합니다: Rows=session.Candidate.Rows.Select(r=>r.Key==Key(1)?r with{Final=new(1,0),Delta=new(-399,700)}:r).ToArray() |
| 50 | assignment | 값을 대상에 대입합니다: Final=new(1,0) |
| 50 | assignment | 값을 대상에 대입합니다: Delta=new(-399,700) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Candidate.Rows.Select(r=>r.Key==Key(1)?r with{Final=new(1,0),Delta=new(-399,700)}:r).ToArray() |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Candidate.Rows.Select(r=>r.Key==Key(1)?r with{Final=new(1,0),Delta=new(-399,700)}:r) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,0) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(-399,700) |
| 50 | conditional-expression | 조건에 따라 결과식을 선택합니다: r.Key==Key(1)?r with{Final=new(1,0),Delta=new(-399,700)}:r |
| 52 | assignment | 값을 대상에 대입합니다: rejected=!f.ValidateCandidate(false).Ok |
| 52 | assignment | 값을 대상에 대입합니다: rejected=true |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.RestoreSession(bad,Initial,w.Points,w.ActiveOffsets,InsideField) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.ValidateCandidate(false) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(rejected) |
| 52 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException) |
| 52 | local-declaration | 지역 변수를 선언합니다: var rejected=false; |
| 52 | local-declaration | 지역 변수를 선언합니다: var f=new CManualInspectionWorkspace(); |
| 52 | try | 예외 처리 범위입니다: try |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: rejected=false |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: f=new CManualInspectionWorkspace() |
| 54 | assignment | 값을 대상에 대입합니다: w=Workspace(values:new(){[Key(1)]=new(400,0)}) |
| 54 | assignment | 값을 대상에 대입합니다: [Key(1)]=new(400,0) |
| 54 | assignment | 값을 대상에 대입합니다: session=w.CaptureSession() |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace(values:new(){[Key(1)]=new(400,0)}) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[Key(1)]=new(400,0)} |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(400,0) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([Key(1)]) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 54 | local-declaration | 지역 변수를 선언합니다: var outside=w.GetPoint(Key(2)).OffsetKey; |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: outside=w.GetPoint(Key(2)).OffsetKey |
| 55 | assignment | 값을 대상에 대입합니다: Candidate=session.Candidate! with{InitializedOffsetKeys=session.Candidate!.InitializedOffsetKeys.Append(outside).ToArray()} |
| 55 | assignment | 값을 대상에 대입합니다: InitializedOffsetKeys=session.Candidate!.InitializedOffsetKeys.Append(outside).ToArray() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Candidate!.InitializedOffsetKeys.Append(outside).ToArray() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Candidate!.InitializedOffsetKeys.Append(outside) |
| 55 | local-declaration | 지역 변수를 선언합니다: var altered=session with{Candidate=session.Candidate! with{InitializedOffsetKeys=session.Candidate!.InitializedOffsetKeys.Append(outside).ToArray()}}; |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: altered=session with{Candidate=session.Candidate! with{InitializedOffsetKeys=session.Candidate!.InitializedOffsetKeys.Append(outside).ToArray()}} |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(altered,Initial,w.Points,w.ActiveOffsets,InsideField) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!restored.ValidateCandidate(false).Ok) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.ValidateCandidate(false) |
| 56 | local-declaration | 지역 변수를 선언합니다: var restored=new CManualInspectionWorkspace(); |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: restored=new CManualInspectionWorkspace() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("init_recovery_commit_keeps_exact_or_file_rounded_legacy_precision_but_rejects_drift",()=> { foreach(var originalPrecision in new[]{true,false}) { var w=Workspace([Point(1),Point(2)],new(){[Key(1)]=new(400,0),[Key(… |
| 60 | foreach | 컬렉션 요소를 순회합니다: foreach (var originalPrecision in new[]{true,false}) |
| 62 | assignment | 값을 대상에 대입합니다: [Key(1)]=new(400,0) |
| 62 | assignment | 값을 대상에 대입합니다: [Key(2)]=new(250.123456,-300.654321) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1),Point(2)],new(){[Key(1)]=new(400,0),[Key(2)]=new(250.123456,-300.654321)}) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[Key(1)]=new(400,0),[Key(2)]=new(250.123456,-300.654321)} |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(400,0) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(250.123456,-300.654321) |
| 62 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Point(1),Point(2)],new(){[Key(1)]=new(400,0),[Key(2)]=new(250.123456,-300.654321)}); |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Point(1),Point(2)],new(){[Key(1)]=new(400,0),[Key(2)]=new(250.123456,-300.654321)}) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([Key(1)]) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: write.ValuesByPointKey.ToDictionary(p=>p.Key,p=>p.Value) |
| 63 | local-declaration | 지역 변수를 선언합니다: var write=w.CreateApplySnapshot(false); |
| 63 | local-declaration | 지역 변수를 선언합니다: var actual=write.ValuesByPointKey.ToDictionary(p=>p.Key,p=>p.Value); |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: write=w.CreateApplySnapshot(false) |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: actual=write.ValuesByPointKey.ToDictionary(p=>p.Key,p=>p.Value) |
| 64 | assignment | 값을 대상에 대입합니다: actual[Key(2)]=w.ActiveOffsets[Key(2)] |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(write,"PRECISION-INIT","synthetic writer",actual) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ActiveOffsets[Key(2)]==actual[Key(2)]) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 64 | if | 조건에 따라 분기합니다: if (originalPrecision) |
| 66 | assignment | 값을 대상에 대입합니다: values[Key(2,2,2)]=new(250.0001,-900) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bad.InitializeMeasurementOffsets([Key(1)],[1]) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(bad.ValidateCandidate(false).Ok) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bad.ValidateCandidate(false) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bad.CreateApplySnapshot(false) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.ValuesByPointKey.ToDictionary(p=>p.Key,p=>p.Value) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2,2,2) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(250.0001,-900) |
| 66 | local-declaration | 지역 변수를 선언합니다: var bad=Large(); |
| 66 | local-declaration | 지역 변수를 선언합니다: var snapshot=bad.CreateApplySnapshot(false); |
| 66 | local-declaration | 지역 변수를 선언합니다: var values=snapshot.ValuesByPointKey.ToDictionary(p=>p.Key,p=>p.Value); |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: bad=Large() |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: snapshot=bad.CreateApplySnapshot(false) |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: values=snapshot.ValuesByPointKey.ToDictionary(p=>p.Key,p=>p.Value) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>bad.CommitApplied(snapshot,"BAD-KEEP","tampered writer",values)) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bad.CommitApplied(snapshot,"BAD-KEEP","tampered writer",values) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bad.AbortApply(snapshot) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(bad.HasPendingOffsetEdit) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(bad.ActiveOffsets[Key(2,2,2)],250,-900) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2,2,2) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("init_recovery_verified_loaded_large_revision_can_undo_redo_but_field_guard_stays",()=> { var fieldOk=true;var w=Large((_,_,_)=>new(fieldOk,"protected field"));w.InitializeMeasurementOffsets();True(w.ValidateCandid… |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large((_,_,_)=>new(fieldOk,"protected field")) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(fieldOk,"protected field") |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets() |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"INIT-UNDO-LARGE") |
| 71 | local-declaration | 지역 변수를 선언합니다: var fieldOk=true; |
| 71 | local-declaration | 지역 변수를 선언합니다: var w=Large((_,_,_)=>new(fieldOk,"protected field")); |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: fieldOk=true |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: w=Large((_,_,_)=>new(fieldOk,"protected field")) |
| 72 | assignment | 값을 대상에 대입합니다: fieldOk=false |
| 72 | assignment | 값을 대상에 대입합니다: fieldOk=true |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.CreateRestorePreviousSnapshot()) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitRestored(undo,"UNDO-LARGE","known actual baseline") |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],400,-700) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 73 | local-declaration | 지역 변수를 선언합니다: var undo=w.CreateRestorePreviousSnapshot(); |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: undo=w.CreateRestorePreviousSnapshot() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestoreNextSnapshot() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitRestored(redo,"REDO-INIT","known committed init") |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Points.All(p=>p.IsMeasurementOffsetInitialized)) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.All(p=>p.IsMeasurementOffsetInitialized) |
| 74 | local-declaration | 지역 변수를 선언합니다: var redo=w.CreateRestoreNextSnapshot(); |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: redo=w.CreateRestoreNextSnapshot() |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("init_recovery_external_or_tampered_large_history_cannot_forge_trusted_revision",()=> { var w=Large();w.InitializeMeasurementOffsets();True(w.ValidateCandidate(false).Ok);Apply(w,"INIT-PROOF");var session=w.Capture… |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"INIT-PROOF") |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 78 | local-declaration | 지역 변수를 선언합니다: var w=Large(); |
| 78 | local-declaration | 지역 변수를 선언합니다: var session=w.CaptureSession(); |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: w=Large() |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: session=w.CaptureSession() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(session,w.Context!,w.Points,w.ActiveOffsets,InsideField) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>fresh.CreateRestorePreviousSnapshot()) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.CreateRestorePreviousSnapshot() |
| 79 | local-declaration | 지역 변수를 선언합니다: var fresh=new CManualInspectionWorkspace(); |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: fresh=new CManualInspectionWorkspace() |
| 80 | assignment | 값을 대상에 대입합니다: ValuesByPointKey=first.ValuesByPointKey.ToDictionary(p=>p.Key,p=>new ST_MANUAL_OFFSET(p.Value.XUm+1,p.Value.YUm)) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: first.ValuesByPointKey.ToDictionary(p=>p.Key,p=>new ST_MANUAL_OFFSET(p.Value.XUm+1,p.Value.YUm)) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(p.Value.XUm+1,p.Value.YUm) |
| 80 | local-declaration | 지역 변수를 선언합니다: var first=session.Revisions[0]; |
| 80 | local-declaration | 지역 변수를 선언합니다: var altered=first with{ValuesByPointKey=first.ValuesByPointKey.ToDictionary(p=>p.Key,p=>new ST_MANUAL_OFFSET(p.Value.XUm+1,p.Value.YUm))}; |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: first=session.Revisions[0] |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: altered=first with{ValuesByPointKey=first.ValuesByPointKey.ToDictionary(p=>p.Key,p=>new ST_MANUAL_OFFSET(p.Value.XUm+1,p.Value.YUm))} |
| 81 | assignment | 값을 대상에 대입합니다: Revisions=session.Revisions.Select(r=>r.Id==first.Id?altered:r).ToArray() |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Revisions.Select(r=>r.Id==first.Id?altered:r).ToArray() |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Revisions.Select(r=>r.Id==first.Id?altered:r) |
| 81 | conditional-expression | 조건에 따라 결과식을 선택합니다: r.Id==first.Id?altered:r |
| 81 | local-declaration | 지역 변수를 선언합니다: var forged=session with{Revisions=session.Revisions.Select(r=>r.Id==first.Id?altered:r).ToArray()}; |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: forged=session with{Revisions=session.Revisions.Select(r=>r.Id==first.Id?altered:r).ToArray()} |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RestoreSession(forged,w.Context!,w.Points,w.ActiveOffsets,InsideField) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.CreateRestorePreviousSnapshot()) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 83 | assignment | 값을 대상에 대입합니다: [Key(1)]=new(250,0) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace(values:new(){[Key(1)]=new(250,0)}) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[Key(1)]=new(250,0)} |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(250,0) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ordinary.BuildOffsetReplacementCandidate(ordinary.ActiveOffsets,"arbitrary import",false) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!ordinary.ValidateCandidate(false).Ok) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ordinary.ValidateCandidate(false) |
| 83 | local-declaration | 지역 변수를 선언합니다: var ordinary=Workspace(values:new(){[Key(1)]=new(250,0)}); |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: ordinary=Workspace(values:new(){[Key(1)]=new(250,0)}) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("init_recovery_same_native_load_keeps_only_process_known_exact_history",()=> { var w=Large();w.InitializeMeasurementOffsets();True(w.ValidateCandidate(false).Ok);Apply(w,"INIT-REFRESH");var session=w.CaptureSession… |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large() |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets() |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"INIT-REFRESH") |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 87 | local-declaration | 지역 변수를 선언합니다: var w=Large(); |
| 87 | local-declaration | 지역 변수를 선언합니다: var session=w.CaptureSession(); |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: w=Large() |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: session=w.CaptureSession() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Load(w.Context!,w.Points,w.ActiveOffsets,DefaultLimits,InsideField,w.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal)) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ActiveInitializedOffsetKeys.ToHashSet(StringComparer.Ordinal) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RestoreSession(session,w.Context!,w.Points,w.ActiveOffsets,InsideField) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitRestored(undo,"UNDO-REFRESH","same native values") |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],400,-700) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 89 | local-declaration | 지역 변수를 선언합니다: var undo=w.CreateRestorePreviousSnapshot(); |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: undo=w.CreateRestorePreviousSnapshot() |
| 91 | assignment | 값을 대상에 대입합니다: actual[Key(1)]=new(1,0) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large() |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.InitializeMeasurementOffsets() |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.ValidateCandidate(false).Ok) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.ValidateCandidate(false) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(f,"INIT-CHANGED") |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.CaptureSession() |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.ActiveOffsets.ToDictionary(p=>p.Key,p=>p.Value) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,0) |
| 91 | local-declaration | 지역 변수를 선언합니다: var f=Large(); |
| 91 | local-declaration | 지역 변수를 선언합니다: var captured=f.CaptureSession(); |
| 91 | local-declaration | 지역 변수를 선언합니다: var actual=f.ActiveOffsets.ToDictionary(p=>p.Key,p=>p.Value); |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: f=Large() |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: captured=f.CaptureSession() |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: actual=f.ActiveOffsets.ToDictionary(p=>p.Key,p=>p.Value) |
| 92 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=false |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Points.Select(p=>p.Key==Key(1)?p with{IsMeasurementOffsetInitialized=false}:p).ToArray() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Points.Select(p=>p.Key==Key(1)?p with{IsMeasurementOffsetInitialized=false}:p) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 92 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key==Key(1)?p with{IsMeasurementOffsetInitialized=false}:p |
| 92 | local-declaration | 지역 변수를 선언합니다: var actualPoints=f.Points.Select(p=>p.Key==Key(1)?p with{IsMeasurementOffsetInitialized=false}:p).ToArray(); |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: actualPoints=f.Points.Select(p=>p.Key==Key(1)?p with{IsMeasurementOffsetInitialized=false}:p).ToArray() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Load(f.Context!,actualPoints,actual,DefaultLimits,InsideField) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>f.RestoreSession(captured,f.Context!,actualPoints,actual,InsideField)) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.RestoreSession(captured,f.Context!,actualPoints,actual,InsideField) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("init_recovery_limit_edit_revalidates_current_absolute_draft_but_never_a_stale_measurement_candidate",()=> { var w=Large();w.InitializeMeasurementOffsets([Key(1)],[1]);True(w.ValidateCandidate(false).Ok);w.SetLimit… |
| 97 | assignment | 값을 대상에 대입합니다: MaxTotalUm=50 |
| 97 | assignment | 값을 대상에 대입합니다: MaxDeltaUm=1 |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Large() |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([Key(1)],[1]) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.SetLimits(DefaultLimits with{MaxTotalUm=50,MaxDeltaUm=1}) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Candidate!.Validation is null&&w.ValidateCandidate(false).Ok) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 97 | local-declaration | 지역 변수를 선언합니다: var w=Large(); |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: w=Large() |
| 98 | assignment | 값을 대상에 대입합니다: MaxTotalUm=50 |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ordinary.BuildDirectCandidate([Key(1)]) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ordinary.SetLimits(DefaultLimits with{MaxTotalUm=50}) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!ordinary.ValidateCandidate(false).Ok) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ordinary.ValidateCandidate(false) |
| 98 | local-declaration | 지역 변수를 선언합니다: var ordinary=Workspace(); |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: ordinary=Workspace() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunInitRecoveryChecks"]
 N0["L49 foreach"]
 M -->|포함| N0
 N1["L52 catch"]
 N0 -->|포함| N1
 N2["L52 try"]
 N0 -->|포함| N2
 N3["L60 foreach"]
 M -->|포함| N3
 N4["L64 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Large` · L7–8

[tests/ManualInspection/InitRecoveryCases.cs:7–8](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/InitRecoveryCases.cs#L7-L8)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Large(Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace |
| 소속 타입 | source:tests/ManualInspection/InitRecoveryCases.cs:50:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| field | Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 8 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 8 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 8 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 8 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 8 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 8 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 8 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 8 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 8 | assignment | 값을 대상에 대입합니다: [Key(1)]=new(400,-700) |
| 8 | assignment | 값을 대상에 대입합니다: [Key(2,2,2)]=new(250,-900) |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1),Point(2,cell:2,head:2)],new(){[Key(1)]=new(400,-700),[Key(2,2,2)]=new(250,-900)},field??InsideField) |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,cell:2,head:2) |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[Key(1)]=new(400,-700),[Key(2,2,2)]=new(250,-900)} |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(400,-700) |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2,2,2) |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(250,-900) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/tests/ManualInspection/InitRecoveryCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
