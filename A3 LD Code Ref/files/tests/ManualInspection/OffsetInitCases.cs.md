# tests/ManualInspection/OffsetInitCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | 5b6127b74d9a1a64da80c481246d2d893a7528793715d0aa85c7ffc56a3a9b5c |
| 파일 분류 | code |
| 원본 크기/행 | 9,765 bytes / 119 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/OffsetInitCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../diagrams/files/5c66f47800ce58d2b7d7.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 3–119 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunOffsetInitChecks | MethodDeclaration | L5–118 | void Program.RunOffsetInitChecks() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunOffsetInitChecks` · L5–118

[tests/ManualInspection/OffsetInitCases.cs:5–118](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/OffsetInitCases.cs#L5-L118)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunOffsetInitChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/OffsetInitCases.cs:50:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 7 | Check | candidate | OverloadResolutionFailure |
| 9 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 9 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 9 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 10 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 10 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 10 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 10 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 10 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 11 | w.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 11 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 12 | True | candidate | OverloadResolutionFailure |
| 13 | True | candidate | OverloadResolutionFailure |
| 13 | w.Candidate!.Rows.Select(r=>r.Key).ToHashSet().SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 13 | w.Candidate!.Rows.Select(r=>r.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 13 | w.Candidate!.Rows.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>) |
| 14 | True | candidate | OverloadResolutionFailure |
| 14 | w.Candidate.Rows.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 15 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | True | candidate | OverloadResolutionFailure |
| 16 | w.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 18 | Check | candidate | OverloadResolutionFailure |
| 20 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 21 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 21 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 22 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 22 | True | candidate | OverloadResolutionFailure |
| 22 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 24 | Check | candidate | OverloadResolutionFailure |
| 26 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 26 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 26 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 27 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 27 | True | candidate | OverloadResolutionFailure |
| 27 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |
| 28 | bad.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 28 | True | candidate | OverloadResolutionFailure |
| 28 | bad.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 30 | Check | candidate | OverloadResolutionFailure |
| 32 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 32 | Workspace | candidate | OverloadResolutionFailure |
| 32 | visited.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 32 | True | candidate | OverloadResolutionFailure |
| 32 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |
| 33 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 33 | True | candidate | OverloadResolutionFailure |
| 33 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 33 | visited.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 33 | w.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 35 | Check | candidate | OverloadResolutionFailure |
| 37 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 37 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | w.Points.ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 37 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 37 | w.CancelOffsetReplacement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CancelOffsetReplacement() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:673 |
| 38 | True | candidate | OverloadResolutionFailure |
| 38 | w.Points.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.SequenceEqual<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 38 | w.ActiveOffsets.Values.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, bool>) |
| 40 | Check | candidate | OverloadResolutionFailure |
| 42 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 42 | Throws | candidate | OverloadResolutionFailure |
| 42 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 42 | True | candidate | OverloadResolutionFailure |
| 42 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 43 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 43 | True | candidate | OverloadResolutionFailure |
| 43 | s.ValuesByPointKey.Values.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, bool>) |
| 43 | w.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1217 |
| 45 | Check | candidate | OverloadResolutionFailure |
| 47 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 47 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 47 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 47 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 47 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 47 | w.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1217 |
| 48 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | True | candidate | OverloadResolutionFailure |
| 48 | True | candidate | OverloadResolutionFailure |
| 48 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 50 | Check | candidate | OverloadResolutionFailure |
| 52 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 52 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 52 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 52 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 53 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 53 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | True | candidate | OverloadResolutionFailure |
| 54 | w.ActiveOffsets.Values.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, bool>) |
| 54 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 54 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | True | candidate | OverloadResolutionFailure |
| 55 | w.History.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY, bool>) |
| 56 | Throws | candidate | OverloadResolutionFailure |
| 56 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 58 | Check | candidate | OverloadResolutionFailure |
| 60 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 60 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 60 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 60 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 61 | old.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 61 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 61 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 61 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | True | candidate | OverloadResolutionFailure |
| 61 | w.WasConsumed | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.WasConsumed(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1442 |
| 61 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 62 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 62 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | True | candidate | OverloadResolutionFailure |
| 62 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 64 | Check | candidate | OverloadResolutionFailure |
| 66 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 66 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 66 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 66 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 66 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 67 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 67 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | c.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 68 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | c.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 68 | True | candidate | OverloadResolutionFailure |
| 68 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 70 | Check | candidate | OverloadResolutionFailure |
| 72 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 72 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 72 | w.ActiveOffsets.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 72 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 73 | w.BuildOffsetReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildOffsetReplacementCandidate(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, bool, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:597 |
| 74 | True | candidate | OverloadResolutionFailure |
| 74 | c.Rows.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 74 | c.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 74 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | True | candidate | OverloadResolutionFailure |
| 75 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 75 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Check | candidate | OverloadResolutionFailure |
| 79 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | w.ActiveOffsets.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 79 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 80 | w.BuildOffsetReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildOffsetReplacementCandidate(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, bool, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:597 |
| 80 | True | candidate | OverloadResolutionFailure |
| 80 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 82 | Check | candidate | OverloadResolutionFailure |
| 84 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Throws | candidate | OverloadResolutionFailure |
| 85 | w.BuildOffsetReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildOffsetReplacementCandidate(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, bool, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:597 |
| 85 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 85 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 86 | Throws | candidate | OverloadResolutionFailure |
| 86 | w.BuildOffsetReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildOffsetReplacementCandidate(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, bool, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:597 |
| 86 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 86 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 86 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 87 | Throws | candidate | OverloadResolutionFailure |
| 87 | w.BuildOffsetReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildOffsetReplacementCandidate(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, bool, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:597 |
| 87 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 87 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 87 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 88 | Throws | candidate | OverloadResolutionFailure |
| 88 | w.BuildOffsetReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildOffsetReplacementCandidate(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, bool, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:597 |
| 90 | Check | candidate | OverloadResolutionFailure |
| 92 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 93 | Throws | candidate | OverloadResolutionFailure |
| 93 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 93 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | Throws | candidate | OverloadResolutionFailure |
| 93 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 93 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | Throws | candidate | OverloadResolutionFailure |
| 94 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 94 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | Throws | candidate | OverloadResolutionFailure |
| 94 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 94 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | w.CancelOffsetReplacement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CancelOffsetReplacement() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:673 |
| 95 | True | candidate | OverloadResolutionFailure |
| 95 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 95 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | Check | candidate | OverloadResolutionFailure |
| 99 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 99 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 99 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 100 | True | candidate | OverloadResolutionFailure |
| 100 | Throws | candidate | OverloadResolutionFailure |
| 100 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 102 | Check | candidate | OverloadResolutionFailure |
| 104 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 104 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 104 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 104 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 104 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 104 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 105 | next.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 106 | True | candidate | OverloadResolutionFailure |
| 106 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | Throws | candidate | OverloadResolutionFailure |
| 106 | next.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 106 | True | candidate | OverloadResolutionFailure |
| 106 | next.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 108 | Check | candidate | OverloadResolutionFailure |
| 110 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 110 | Throws | candidate | OverloadResolutionFailure |
| 110 | w.Load | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.Load(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:79 |
| 110 | True | candidate | OverloadResolutionFailure |
| 112 | Check | candidate | OverloadResolutionFailure |
| 114 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 114 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 114 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 114 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 115 | next.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 115 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 115 | next.CancelOffsetReplacement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CancelOffsetReplacement() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:673 |
| 116 | True | candidate | OverloadResolutionFailure |
| 116 | next.Candidate.Rows.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.SequenceEqual<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>) |
| 116 | Throws | candidate | OverloadResolutionFailure |
| 116 | next.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 116 | True | candidate | OverloadResolutionFailure |
| 116 | next.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 7 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_stages_zero_for_all_cells_without_changing_active_values",()=> { var a=Point(1);var b=Point(2,cell:2);var sibling=Point(1,beam:1); var w=Workspace([a,b,sibling],new(){[a.Key]=new(8,-3),[b.Key]=new(-6,4… |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,cell:2) |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,beam:1) |
| 9 | local-declaration | 지역 변수를 선언합니다: var a=Point(1); |
| 9 | local-declaration | 지역 변수를 선언합니다: var b=Point(2,cell:2); |
| 9 | local-declaration | 지역 변수를 선언합니다: var sibling=Point(1,beam:1); |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1) |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2,cell:2) |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: sibling=Point(1,beam:1) |
| 10 | assignment | 값을 대상에 대입합니다: [a.Key]=new(8,-3) |
| 10 | assignment | 값을 대상에 대입합니다: [b.Key]=new(-6,4) |
| 10 | assignment | 값을 대상에 대입합니다: [sibling.Key]=new(8,-3) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b,sibling],new(){[a.Key]=new(8,-3),[b.Key]=new(-6,4),[sibling.Key]=new(8,-3)}) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(8,-3),[b.Key]=new(-6,4),[sibling.Key]=new(8,-3)} |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(8,-3) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(-6,4) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(8,-3) |
| 10 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b,sibling],new(){[a.Key]=new(8,-3),[b.Key]=new(-6,4),[sibling.Key]=new(8,-3)}); |
| 10 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b,sibling],new(){[a.Key]=new(8,-3),[b.Key]=new(-6,4),[sibling.Key]=new(8,-3)}) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.ToDictionary(p=>p.Key) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets() |
| 11 | local-declaration | 지역 변수를 선언합니다: var originals=w.Points.ToDictionary(p=>p.Key); |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: originals=w.Points.ToDictionary(p=>p.Key) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Candidate is {IsOffsetReplacement:true,InitializeAllReviewRows:true}) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Candidate!.Rows.Select(r=>r.Key).ToHashSet().SetEquals([a.Key,b.Key,sibling.Key])) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Candidate!.Rows.Select(r=>r.Key).ToHashSet().SetEquals([a.Key,b.Key,sibling.Key]) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Candidate!.Rows.Select(r=>r.Key).ToHashSet() |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Candidate!.Rows.Select(r=>r.Key) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Candidate.Rows.All(r=>r.Source=="OFFSET_INIT"&&r.Final==ST_MANUAL_OFFSET.Zero)) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Candidate.Rows.All(r=>r.Source=="OFFSET_INIT"&&r.Final==ST_MANUAL_OFFSET.Zero) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],8,-3) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],-6,4) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Points.All(p=>p==originals[p.Key])) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.All(p=>p==originals[p.Key]) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_needs_no_successful_measurement_and_can_clear_ng_or_unmeasured_values",()=> { var a=Point(1,judge:"NG");var b=Point(2,judge:"UNMEASURED") with{OriginalMeasurement=null}; var w=Workspace([a,b],new(){[a.… |
| 20 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"NG") |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,judge:"UNMEASURED") |
| 20 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,judge:"NG"); |
| 20 | local-declaration | 지역 변수를 선언합니다: var b=Point(2,judge:"UNMEASURED") with{OriginalMeasurement=null}; |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,judge:"NG") |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2,judge:"UNMEASURED") with{OriginalMeasurement=null} |
| 21 | assignment | 값을 대상에 대입합니다: [a.Key]=new(4,5) |
| 21 | assignment | 값을 대상에 대입합니다: [b.Key]=new(7,-2) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b],new(){[a.Key]=new(4,5),[b.Key]=new(7,-2)}) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(4,5),[b.Key]=new(7,-2)} |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(4,5) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(7,-2) |
| 21 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b],new(){[a.Key]=new(4,5),[b.Key]=new(7,-2)}); |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b],new(){[a.Key]=new(4,5),[b.Key]=new(7,-2)}) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_can_remove_large_legacy_base_but_still_uses_total_and_field_validation",()=> { var w=Workspace(values:new(){[Key(1)]=new(700,-800)});w.InitializeMeasurementOffsets(); var v=w.ValidateCandidate(false);T… |
| 26 | assignment | 값을 대상에 대입합니다: [Key(1)]=new(700,-800) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace(values:new(){[Key(1)]=new(700,-800)}) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[Key(1)]=new(700,-800)} |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(700,-800) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets() |
| 26 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(values:new(){[Key(1)]=new(700,-800)}); |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace(values:new(){[Key(1)]=new(700,-800)}) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(v.Ok&&v.MaxTotalUm==0) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],700,-800) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 27 | local-declaration | 지역 변수를 선언합니다: var v=w.ValidateCandidate(false); |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: v=w.ValidateCandidate(false) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace(evaluator:(_,_,_)=>new(false,"synthetic protected hardware field limit")) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(false,"synthetic protected hardware field limit") |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bad.InitializeMeasurementOffsets() |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!bad.ValidateCandidate(false).Ok) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bad.ValidateCandidate(false) |
| 28 | local-declaration | 지역 변수를 선언합니다: var bad=Workspace(evaluator:(_,_,_)=>new(false,"synthetic protected hardware field limit")); |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: bad=Workspace(evaluator:(_,_,_)=>new(false,"synthetic protected hardware field limit")) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_checks_entire_workspace_field_even_outside_selection",()=> { var visited=new HashSet<string>();var w=Workspace(evaluator:(p,f,_)=>{visited.Add(p.Key);True(f==ST_MANUAL_OFFSET.Zero);return new(true,"");… |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>() |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace(evaluator:(p,f,_)=>{visited.Add(p.Key);True(f==ST_MANUAL_OFFSET.Zero);return new(true,"");}) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: visited.Add(p.Key) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f==ST_MANUAL_OFFSET.Zero) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(true,"") |
| 32 | local-declaration | 지역 변수를 선언합니다: var visited=new HashSet<string>(); |
| 32 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(evaluator:(p,f,_)=>{visited.Add(p.Key);True(f==ST_MANUAL_OFFSET.Zero);return new(true,"");}); |
| 32 | return | 호출자에게 값 또는 제어를 반환합니다: return new(true,""); |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: visited=new HashSet<string>() |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace(evaluator:(p,f,_)=>{visited.Add(p.Key);True(f==ST_MANUAL_OFFSET.Zero);return new(true,"");}) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets() |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok&&visited.SetEquals(w.Points.Select(p=>p.Key))) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: visited.SetEquals(w.Points.Select(p=>p.Key)) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.Select(p=>p.Key) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_cancel_restores_previous_candidate_and_working_provenance",()=> { var w=Workspace();var old=w.BuildDirectCandidate([Key(2)]);var p=w.Points.ToArray();w.InitializeMeasurementOffsets();w.CancelOffsetRepl… |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(2)]) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.ToArray() |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets() |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CancelOffsetReplacement() |
| 37 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 37 | local-declaration | 지역 변수를 선언합니다: var old=w.BuildDirectCandidate([Key(2)]); |
| 37 | local-declaration | 지역 변수를 선언합니다: var p=w.Points.ToArray(); |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: old=w.BuildDirectCandidate([Key(2)]) |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: p=w.Points.ToArray() |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Candidate==old&&w.Points.SequenceEqual(p)&&w.ActiveOffsets.Values.All(v=>v==ST_MANUAL_OFFSET.Zero)) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.SequenceEqual(p) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ActiveOffsets.Values.All(v=>v==ST_MANUAL_OFFSET.Zero) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_requires_validation_before_write_and_flags_full_replacement",()=> { var w=Workspace();w.InitializeMeasurementOffsets();Throws(()=>w.CreateApplySnapshot(false));True(w.ValidateCandidate(false).Ok); var … |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.CreateApplySnapshot(false)) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 42 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(s.IsOffsetReplacement&&s.InitializeAllReviewRows&&s.ValuesByPointKey.Values.All(v=>v==ST_MANUAL_OFFSET.Zero)) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.ValuesByPointKey.Values.All(v=>v==ST_MANUAL_OFFSET.Zero) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.AbortApply(s) |
| 43 | local-declaration | 지역 변수를 선언합니다: var s=w.CreateApplySnapshot(false); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: s=w.CreateApplySnapshot(false) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_abort_keeps_active_base_and_retryable_draft",()=> { var w=Workspace(values:new(){[Key(1)]=new(9,10)});w.InitializeMeasurementOffsets();w.ValidateCandidate(false);var s=w.CreateApplySnapshot(false);w.Ab… |
| 47 | assignment | 값을 대상에 대입합니다: [Key(1)]=new(9,10) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace(values:new(){[Key(1)]=new(9,10)}) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[Key(1)]=new(9,10)} |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(9,10) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.AbortApply(s) |
| 47 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(values:new(){[Key(1)]=new(9,10)}); |
| 47 | local-declaration | 지역 변수를 선언합니다: var s=w.CreateApplySnapshot(false); |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace(values:new(){[Key(1)]=new(9,10)}) |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: s=w.CreateApplySnapshot(false) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],9,10) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Candidate is {IsOffsetReplacement:true}&&!w.IsBusy) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_commit_clears_working_values_but_preserves_original_and_history",()=> { var w=Workspace(values:new(){[Key(1)]=new(9,10)});var raw=w.GetPoint(Key(1)).OriginalMeasurement; w.InitializeMeasurementOffsets(… |
| 52 | assignment | 값을 대상에 대입합니다: [Key(1)]=new(9,10) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace(values:new(){[Key(1)]=new(9,10)}) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[Key(1)]=new(9,10)} |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(9,10) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 52 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(values:new(){[Key(1)]=new(9,10)}); |
| 52 | local-declaration | 지역 변수를 선언합니다: var raw=w.GetPoint(Key(1)).OriginalMeasurement; |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace(values:new(){[Key(1)]=new(9,10)}) |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: raw=w.GetPoint(Key(1)).OriginalMeasurement |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"INIT_REV") |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ActiveOffsets.Values.All(v=>v==ST_MANUAL_OFFSET.Zero)) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ActiveOffsets.Values.All(v=>v==ST_MANUAL_OFFSET.Zero) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 54 | local-declaration | 지역 변수를 선언합니다: var point=w.GetPoint(Key(1)); |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: point=w.GetPoint(Key(1)) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(point.OriginalMeasurement==raw&&!point.IsDirectMeasurement&&point.ProxySource is null&&!point.HasFiniteError&&w.History.Any(h=>h.Key==point.Key)) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.History.Any(h=>h.Key==point.Key) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.BuildDirectCandidate([point.Key])) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([point.Key]) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_cannot_reenable_previously_consumed_camera_raw",()=> { var w=Workspace();w.BuildDirectCandidate([Key(1)]);w.ValidateCandidate(false);var old=w.CreateApplySnapshot(false);w.CommitApplied(old,"OLD_APPLY"… |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(old,"OLD_APPLY","synthetic apply") |
| 60 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 60 | local-declaration | 지역 변수를 선언합니다: var old=w.CreateApplySnapshot(false); |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: old=w.CreateApplySnapshot(false) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Rows.Single() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"INIT_REV") |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.WasConsumed(Key(1),token)) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.WasConsumed(Key(1),token) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 61 | local-declaration | 지역 변수를 선언합니다: var token=old.Rows.Single().MeasurementToken; |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: token=old.Rows.Single().MeasurementToken |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1),oldPoint.OriginalMeasurement!) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 62 | local-declaration | 지역 변수를 선언합니다: var oldPoint=Point(1); |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: oldPoint=Point(1) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_after_commit_fresh_camera_raw_accumulates_from_zero",()=> { var w=Workspace(values:new(){[Key(1)]=new(9,10)});w.InitializeMeasurementOffsets();w.ValidateCandidate(false);Apply(w,"INIT_REV"); w.RecordMe… |
| 66 | assignment | 값을 대상에 대입합니다: [Key(1)]=new(9,10) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace(values:new(){[Key(1)]=new(9,10)}) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[Key(1)]=new(9,10)} |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(9,10) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"INIT_REV") |
| 66 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(values:new(){[Key(1)]=new(9,10)}); |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace(values:new(){[Key(1)]=new(9,10)}) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1),Measurement(.5,-.25,raw:"AFTER_INIT_NEW_HOLE")) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(.5,-.25,raw:"AFTER_INIT_NEW_HOLE") |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 67 | local-declaration | 지역 변수를 선언합니다: var c=w.BuildDirectCandidate([Key(1)]); |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: c=w.BuildDirectCandidate([Key(1)]) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(c.Rows.Single().Base,0,0) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Rows.Single() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(c.Rows.Single().Final,.5,-.25) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Rows.Single() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_replacement_import_is_absolute_not_another_accumulation",()=> { var w=Workspace(values:new(){[Key(1)]=new(7,8)});var values=w.ActiveOffsets.ToDictionary(p=>p.Key,p=>p.Key==Key(1)?new ST_MANUAL_OFFSET(10,12)… |
| 72 | assignment | 값을 대상에 대입합니다: [Key(1)]=new(7,8) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace(values:new(){[Key(1)]=new(7,8)}) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[Key(1)]=new(7,8)} |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(7,8) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ActiveOffsets.ToDictionary(p=>p.Key,p=>p.Key==Key(1)?new ST_MANUAL_OFFSET(10,12):p.Value) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(10,12) |
| 72 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key==Key(1)?new ST_MANUAL_OFFSET(10,12):p.Value |
| 72 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(values:new(){[Key(1)]=new(7,8)}); |
| 72 | local-declaration | 지역 변수를 선언합니다: var values=w.ActiveOffsets.ToDictionary(p=>p.Key,p=>p.Key==Key(1)?new ST_MANUAL_OFFSET(10,12):p.Value); |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace(values:new(){[Key(1)]=new(7,8)}) |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: values=w.ActiveOffsets.ToDictionary(p=>p.Key,p=>p.Key==Key(1)?new ST_MANUAL_OFFSET(10,12):p.Value) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildOffsetReplacementCandidate(values,"Synthetic portable cumulative result",false) |
| 73 | local-declaration | 지역 변수를 선언합니다: var c=w.BuildOffsetReplacementCandidate(values,"Synthetic portable cumulative result",false); |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: c=w.BuildOffsetReplacementCandidate(values,"Synthetic portable cumulative result",false) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.IsOffsetReplacement&&c.Rows.All(r=>r.Source=="OFFSET_FILE")) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Rows.All(r=>r.Source=="OFFSET_FILE") |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Rows.Single(r=>r.Key==Key(1)) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(row.Base,7,8) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(row.Delta,3,4) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(row.Final,10,12) |
| 74 | local-declaration | 지역 변수를 선언합니다: var row=c.Rows.Single(r=>r.Key==Key(1)); |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: row=c.Rows.Single(r=>r.Key==Key(1)) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"FILE_REV") |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],10,12) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_replacement_import_still_enforces_delta_limit",()=> { var w=Workspace();var values=w.ActiveOffsets.ToDictionary(p=>p.Key,p=>p.Key==Key(1)?new ST_MANUAL_OFFSET(31,0):p.Value); w.BuildOffsetReplacementCandida… |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ActiveOffsets.ToDictionary(p=>p.Key,p=>p.Key==Key(1)?new ST_MANUAL_OFFSET(31,0):p.Value) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(31,0) |
| 79 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key==Key(1)?new ST_MANUAL_OFFSET(31,0):p.Value |
| 79 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 79 | local-declaration | 지역 변수를 선언합니다: var values=w.ActiveOffsets.ToDictionary(p=>p.Key,p=>p.Key==Key(1)?new ST_MANUAL_OFFSET(31,0):p.Value); |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: values=w.ActiveOffsets.ToDictionary(p=>p.Key,p=>p.Key==Key(1)?new ST_MANUAL_OFFSET(31,0):p.Value) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildOffsetReplacementCandidate(values,"Synthetic too large imported change",false) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_replacement_rejects_partial_unknown_nonfinite_or_conflicting_beam_values",()=> { var a=Point(1);var sibling=Point(1,beam:1);var w=Workspace([a,sibling]); Throws(()=>w.BuildOffsetReplacementCandidate(new Dic… |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,beam:1) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,sibling]) |
| 84 | local-declaration | 지역 변수를 선언합니다: var a=Point(1); |
| 84 | local-declaration | 지역 변수를 선언합니다: var sibling=Point(1,beam:1); |
| 84 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,sibling]); |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1) |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: sibling=Point(1,beam:1) |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,sibling]) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.BuildOffsetReplacementCandidate(new Dictionary<string,ST_MANUAL_OFFSET>{{a.Key,new(1,2)}},"partial",false)) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildOffsetReplacementCandidate(new Dictionary<string,ST_MANUAL_OFFSET>{{a.Key,new(1,2)}},"partial",false) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>{{a.Key,new(1,2)}} |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,2) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.BuildOffsetReplacementCandidate(new Dictionary<string,ST_MANUAL_OFFSET>{{a.Key,new(1,2)},{sibling.Key,new(1,3)}},"conflict",false)) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildOffsetReplacementCandidate(new Dictionary<string,ST_MANUAL_OFFSET>{{a.Key,new(1,2)},{sibling.Key,new(1,3)}},"conflict",false) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>{{a.Key,new(1,2)},{sibling.Key,new(1,3)}} |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,2) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,3) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.BuildOffsetReplacementCandidate(new Dictionary<string,ST_MANUAL_OFFSET>{{a.Key,new(double.NaN,0)},{sibling.Key,new(double.NaN,0)}},"invalid",false)) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildOffsetReplacementCandidate(new Dictionary<string,ST_MANUAL_OFFSET>{{a.Key,new(double.NaN,0)},{sibling.Key,new(double.NaN,0)}},"invalid",false) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>{{a.Key,new(double.NaN,0)},{sibling.Key,new(double.NaN,0)}} |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(double.NaN,0) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(double.NaN,0) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.BuildOffsetReplacementCandidate(w.ActiveOffsets,"",false)) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildOffsetReplacementCandidate(w.ActiveOffsets,"",false) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_draft_blocks_measurement_and_motion_until_save_or_cancel",()=> { var w=Workspace();w.InitializeMeasurementOffsets(); Throws(()=>w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Move,[Key(1)]));Throws(()=>w.… |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets() |
| 92 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Move,[Key(1)])) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Move,[Key(1)]) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)])) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)]) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.PreviewReferenceCopy(Key(1),[Key(2)])) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1),[Key(2)]) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.BuildDirectCandidate([Key(1)])) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CancelOffsetReplacement() |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Move,[Key(1)]).Keys.Count==1) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Move,[Key(1)]) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_cannot_erase_an_incomplete_measurement_batch",()=> { var w=Workspace();var p=w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1),Key(2)]);var operation=w.BeginOperation(p);w.CompleteOperati… |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1),Key(2)]) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(p) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(operation.Id,EN_MANUAL_OPERATION_STATE.Stopped,"synthetic interrupted") |
| 99 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 99 | local-declaration | 지역 변수를 선언합니다: var p=w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1),Key(2)]); |
| 99 | local-declaration | 지역 변수를 선언합니다: var operation=w.BeginOperation(p); |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: p=w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1),Key(2)]) |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: operation=w.BeginOperation(p) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.HasIncompleteMeasurements) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.InitializeMeasurementOffsets()) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_session_restore_keeps_draft_and_demands_validation",()=> { var w=Workspace(values:new(){[Key(1)]=new(5,-4)});w.InitializeMeasurementOffsets();w.ValidateCandidate(false);var session=w.CaptureSession();v… |
| 104 | assignment | 값을 대상에 대입합니다: [Key(1)]=new(5,-4) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace(values:new(){[Key(1)]=new(5,-4)}) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[Key(1)]=new(5,-4)} |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(5,-4) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets() |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 104 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(values:new(){[Key(1)]=new(5,-4)}); |
| 104 | local-declaration | 지역 변수를 선언합니다: var session=w.CaptureSession(); |
| 104 | local-declaration | 지역 변수를 선언합니다: var next=new CManualInspectionWorkspace(); |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace(values:new(){[Key(1)]=new(5,-4)}) |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: session=w.CaptureSession() |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: next=new CManualInspectionWorkspace() |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.RestoreSession(session,w.Context!,w.Points,w.ActiveOffsets,InsideField) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(next.Candidate is {IsOffsetReplacement:true,InitializeAllReviewRows:true}) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(next.ActiveOffsets[Key(1)],5,-4) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>next.CreateApplySnapshot(false)) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.CreateApplySnapshot(false) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(next.ValidateCandidate(false).Ok) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.ValidateCandidate(false) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_same_run_reload_cannot_silently_erase_draft",()=> { var w=Workspace();w.InitializeMeasurementOffsets();Throws(()=>w.Load(w.Context!,w.Points,w.ActiveOffsets,DefaultLimits,InsideField));True(w.Candidate… |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets() |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.Load(w.Context!,w.Points,w.ActiveOffsets,DefaultLimits,InsideField)) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Load(w.Context!,w.Points,w.ActiveOffsets,DefaultLimits,InsideField) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Candidate is {IsOffsetReplacement:true}) |
| 110 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_cancel_after_session_restore_restores_prior_candidate_without_old_approval",()=> { var w=Workspace();var prior=w.BuildDirectCandidate([Key(2)]);w.ValidateCandidate(false);w.InitializeMeasurementOffsets… |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(2)]) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets() |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 114 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 114 | local-declaration | 지역 변수를 선언합니다: var prior=w.BuildDirectCandidate([Key(2)]); |
| 114 | local-declaration | 지역 변수를 선언합니다: var next=new CManualInspectionWorkspace(); |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: prior=w.BuildDirectCandidate([Key(2)]) |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: next=new CManualInspectionWorkspace() |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.RestoreSession(w.CaptureSession(),w.Context!,w.Points,w.ActiveOffsets,InsideField) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.CancelOffsetReplacement() |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(next.Candidate is {IsOffsetReplacement:false}&&next.Candidate.Rows.SequenceEqual(prior.Rows)&&next.Candidate.Validation is null) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Candidate.Rows.SequenceEqual(prior.Rows) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>next.CreateApplySnapshot(false)) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.CreateApplySnapshot(false) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(next.ValidateCandidate(false).Ok) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.ValidateCandidate(false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/tests/ManualInspection/OffsetInitCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
