# tests/ManualInspection/ReplacementWorkflowCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 1ae1e0ec14397888be6f3d084c575f7c210c34af |
| 원본 SHA256 | 5e7ae38386bf7d156dde8753443b690fea9aec4d3aa3e69d619837b03cba4923 |
| 파일 분류 | code |
| 원본 크기/행 | 12,961 bytes / 131 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/ReplacementWorkflowCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../diagrams/files/42e590b4750115eb1d89.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 3–131 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunReplacementWorkflowChecks | MethodDeclaration | L5–130 | void Program.RunReplacementWorkflowChecks() |
| Commit | LocalFunctionStatement | L7–8 | void Commit(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, string, bool) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunReplacementWorkflowChecks` · L5–130

[tests/ManualInspection/ReplacementWorkflowCases.cs:5–130](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/ReplacementWorkflowCases.cs#L5-L130)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunReplacementWorkflowChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/ReplacementWorkflowCases.cs:50:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 9 | Check | candidate | OverloadResolutionFailure |
| 11 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 11 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 11 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 11 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 11 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 12 | True | candidate | OverloadResolutionFailure |
| 12 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | c.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 12 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | c.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 13 | Commit | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 13 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 13 | True | candidate | OverloadResolutionFailure |
| 13 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 13 | w.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |
| 15 | Check | candidate | OverloadResolutionFailure |
| 17 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 17 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 17 | True | candidate | OverloadResolutionFailure |
| 17 | w.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |
| 18 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 18 | True | candidate | OverloadResolutionFailure |
| 18 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 18 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | True | candidate | OverloadResolutionFailure |
| 19 | bad.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |
| 19 | bad.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 19 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | True | candidate | OverloadResolutionFailure |
| 19 | bad.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 21 | Check | candidate | OverloadResolutionFailure |
| 23 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 23 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 23 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 24 | w.PreviewMeasurementReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:772 |
| 24 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | w.ConfirmMeasurementReferenceCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmMeasurementReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:847 |
| 25 | True | candidate | OverloadResolutionFailure |
| 25 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 26 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 26 | Commit | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | True | candidate | OverloadResolutionFailure |
| 26 | w.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |
| 28 | Check | candidate | OverloadResolutionFailure |
| 30 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 30 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 31 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 31 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 31 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 32 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | w.ResolveMeasurementReferenceValue | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REFERENCE_VALUE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveMeasurementReferenceValue(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:761 |
| 33 | w.RecordOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:271 |
| 33 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 33 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | w.ResolveMeasurementReferenceValue | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REFERENCE_VALUE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveMeasurementReferenceValue(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:761 |
| 35 | Check | candidate | OverloadResolutionFailure |
| 37 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 38 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 38 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 38 | Throws | candidate | OverloadResolutionFailure |
| 38 | w.ResolveMeasurementReferenceValue | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REFERENCE_VALUE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveMeasurementReferenceValue(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:761 |
| 38 | True | candidate | OverloadResolutionFailure |
| 38 | w.CanCopyMeasurementReferenceState | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CanCopyMeasurementReferenceState(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:878 |
| 39 | w.PreviewMeasurementReferenceStateCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceStateCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:887 |
| 39 | w.ConfirmReferenceStateCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceStateCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:903 |
| 40 | True | candidate | OverloadResolutionFailure |
| 40 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 40 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 40 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 40 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | True | candidate | OverloadResolutionFailure |
| 40 | w.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |
| 42 | Check | candidate | OverloadResolutionFailure |
| 44 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 44 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 44 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 45 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 45 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 45 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 46 | loaded.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 46 | True | candidate | OverloadResolutionFailure |
| 46 | loaded.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 47 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 47 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 47 | s.Candidate.Rows.Select(r=>r with{Final=new(3,1),Delta=new(-7,3)}).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 47 | s.Candidate.Rows.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>) |
| 47 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 47 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 48 | loaded.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 48 | True | candidate | OverloadResolutionFailure |
| 48 | loaded.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 50 | Check | candidate | OverloadResolutionFailure |
| 52 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 52 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 53 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 53 | True | candidate | OverloadResolutionFailure |
| 53 | Commit | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | True | candidate | OverloadResolutionFailure |
| 54 | fresh.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |
| 54 | fresh.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 54 | True | candidate | OverloadResolutionFailure |
| 54 | fresh.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 56 | Check | candidate | OverloadResolutionFailure |
| 58 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 58 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 58 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 58 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |
| 59 | w.ActiveOffsets.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 59 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 59 | w.BuildScopedOffsetReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildScopedOffsetReplacementCandidate(int, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IReadOnlySet<string>, string, bool, string, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:630 |
| 59 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 60 | True | candidate | OverloadResolutionFailure |
| 60 | c.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 60 | Commit | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | True | candidate | OverloadResolutionFailure |
| 61 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 61 | w.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |
| 63 | Check | candidate | OverloadResolutionFailure |
| 65 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 65 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 66 | w.BuildScopedOffsetReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildScopedOffsetReplacementCandidate(int, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IReadOnlySet<string>, string, bool, string, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:630 |
| 66 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 66 | Commit | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | True | candidate | OverloadResolutionFailure |
| 67 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 67 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 67 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 67 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 68 | True | candidate | OverloadResolutionFailure |
| 68 | w.PreviewMeasurementReplacement([b.Key]).Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 68 | w.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |
| 68 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | Check | candidate | OverloadResolutionFailure |
| 72 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | w.BuildScopedOffsetReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildScopedOffsetReplacementCandidate(int, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IReadOnlySet<string>, string, bool, string, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:630 |
| 72 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 73 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 73 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 74 | True | candidate | OverloadResolutionFailure |
| 74 | fresh.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 75 | session.Candidate!.Rows.Select(r=>r.CellNo==2?r with{Final=new(1,1),Delta=new(1,1)}:r).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 75 | session.Candidate!.Rows.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>) |
| 75 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 75 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 76 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 76 | True | candidate | OverloadResolutionFailure |
| 76 | fresh.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 78 | Check | candidate | OverloadResolutionFailure |
| 80 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 80 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 80 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 80 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 81 | w.BuildScopedOffsetReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildScopedOffsetReplacementCandidate(int, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IReadOnlySet<string>, string, bool, string, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:630 |
| 81 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 81 | Commit | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | w.BuildScopedOffsetReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildScopedOffsetReplacementCandidate(int, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IReadOnlySet<string>, string, bool, string, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:630 |
| 82 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 82 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 82 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 82 | True | candidate | OverloadResolutionFailure |
| 82 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 84 | Check | candidate | OverloadResolutionFailure |
| 86 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 86 | True | candidate | OverloadResolutionFailure |
| 86 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 87 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |
| 87 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 87 | True | candidate | OverloadResolutionFailure |
| 87 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 89 | Check | candidate | OverloadResolutionFailure |
| 91 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 91 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 91 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 91 | Commit | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 92 | w.CommitRestored | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitRestored(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1261 |
| 92 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | w.CreateRestoreNextSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestoreNextSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1227 |
| 93 | w.CommitRestored | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitRestored(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1261 |
| 93 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | Check | candidate | OverloadResolutionFailure |
| 97 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | w.PreviewMeasurementReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:772 |
| 98 | w.ConfirmMeasurementReferenceCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmMeasurementReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:847 |
| 99 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 99 | Commit | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | True | candidate | OverloadResolutionFailure |
| 100 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 100 | w.PreviewMeasurementReplacement([other.Key]).Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 100 | w.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |
| 101 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 101 | Commit | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | Check | candidate | OverloadResolutionFailure |
| 105 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 105 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 105 | w.RecordOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:271 |
| 106 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 106 | Commit | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 107 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 107 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 108 | True | candidate | OverloadResolutionFailure |
| 108 | w.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |
| 108 | w.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |
| 109 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 109 | True | candidate | OverloadResolutionFailure |
| 109 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 110 | w.RecordMeasurementOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurementOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:331 |
| 110 | True | candidate | OverloadResolutionFailure |
| 110 | w.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |
| 111 | w.RecordMeasurementOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurementOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:331 |
| 111 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 112 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 112 | Commit | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 112 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | Check | candidate | OverloadResolutionFailure |
| 116 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 116 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 116 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 117 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 117 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 117 | Commit | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 118 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 118 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 118 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 119 | True | candidate | OverloadResolutionFailure |
| 119 | w.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |
| 119 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | Throws | candidate | OverloadResolutionFailure |
| 120 | w.PreviewMeasurementReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:772 |
| 120 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 120 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | w.PreviewMeasurementReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:772 |
| 121 | w.ConfirmMeasurementReferenceCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmMeasurementReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:847 |
| 122 | True | candidate | OverloadResolutionFailure |
| 122 | w.PreviewMeasurementReplacement([b.Key]).Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 122 | w.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |
| 122 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 122 | Commit | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | Check | candidate | OverloadResolutionFailure |
| 126 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 126 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 126 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 127 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 127 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 128 | True | candidate | OverloadResolutionFailure |
| 128 | w.PreviewMeasurementReplacement([b.Key]).Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 128 | w.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("manual_measurement_adds_current_deviation_to_saved_base_once",()=> { var p=Point(1,3,1);var w=Workspace([p],new(){[p.Key]=new(20,5)});var c=w.BuildMeasurementReplacementCandidate([p.Key]); True(c.IsMeasurementRepl… |
| 11 | assignment | 값을 대상에 대입합니다: [p.Key]=new(20,5) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([p],new(){[p.Key]=new(20,5)}) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[p.Key]=new(20,5)} |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,5) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([p.Key]) |
| 11 | local-declaration | 지역 변수를 선언합니다: var p=Point(1,3,1); |
| 11 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([p],new(){[p.Key]=new(20,5)}); |
| 11 | local-declaration | 지역 변수를 선언합니다: var c=w.BuildMeasurementReplacementCandidate([p.Key]); |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: p=Point(1,3,1) |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([p],new(){[p.Key]=new(20,5)}) |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: c=w.BuildMeasurementReplacementCandidate([p.Key]) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.IsMeasurementReplacement&&!c.IsOffsetReplacement) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(c.Rows.Single().Final,23,6) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Rows.Single() |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(c.Rows.Single().Delta,3,1) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Rows.Single() |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Commit(w,"REPLACE-1") |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[p.Key],23,6) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(p.Key).OriginalMeasurement==p.OriginalMeasurement&&w.PreviewMeasurementReplacement().Keys.Count==0) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(p.Key) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReplacement() |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("manual_measurement_keeps_existing_base_and_both_input_total_limits",()=> { var p=Point(1,5,1);var w=Workspace([p],new(){[p.Key]=new(500,-700)});True(w.PreviewMeasurementReplacement().ExcludedNumeric==1); w.BuildMe… |
| 17 | assignment | 값을 대상에 대입합니다: [p.Key]=new(500,-700) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,5,1) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([p],new(){[p.Key]=new(500,-700)}) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[p.Key]=new(500,-700)} |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(500,-700) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewMeasurementReplacement().ExcludedNumeric==1) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReplacement() |
| 17 | local-declaration | 지역 변수를 선언합니다: var p=Point(1,5,1); |
| 17 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([p],new(){[p.Key]=new(500,-700)}); |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: p=Point(1,5,1) |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([p],new(){[p.Key]=new(500,-700)}) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([p.Key]) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[p.Key],500,-700) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1,x,0)]) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,x,0) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(bad.PreviewMeasurementReplacement().ExcludedNumeric==1) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bad.PreviewMeasurementReplacement() |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bad.BuildMeasurementReplacementCandidate([Key(1)]) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!bad.ValidateCandidate(false).Ok) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bad.ValidateCandidate(false) |
| 19 | foreach | 컬렉션 요소를 순회합니다: foreach (var x in new[]{30.0006,201d}) |
| 19 | local-declaration | 지역 변수를 선언합니다: var bad=Workspace([Point(1,x,0)]); |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: bad=Workspace([Point(1,x,0)]) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("manual_measurement_reference_stages_error_xy_only_and_defers_file_commit",()=> { var a=Point(1,3,1);var b=Point(2);var w=Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}); var copy=w.PreviewMeasurementR… |
| 23 | assignment | 값을 대상에 대입합니다: [a.Key]=new(10,-2) |
| 23 | assignment | 값을 대상에 대입합니다: [b.Key]=new(20,5) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)} |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10,-2) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,5) |
| 23 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,3,1); |
| 23 | local-declaration | 지역 변수를 선언합니다: var b=Point(2); |
| 23 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}); |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,3,1) |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2) |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReferenceCopy(a.Key,[b.Key]) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(copy.Final,3,1) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmMeasurementReferenceCopy(copy,[b.Key],"measurement XY only") |
| 24 | local-declaration | 지역 변수를 선언합니다: var copy=w.PreviewMeasurementReferenceCopy(a.Key,[b.Key]); |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: copy=w.PreviewMeasurementReferenceCopy(a.Key,[b.Key]) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Candidate is null&&w.CanUndoReferenceCopy&&w.UndoCount==0) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],20,5) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.GetPoint(b.Key).ProxySource!.FinalOffset,3,1) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(b.Key) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([b.Key]) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Commit(w,"COPY-BULK",true) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],23,6) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewMeasurementReplacement([b.Key]).Keys.Count==0) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReplacement([b.Key]) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("legacy_proxy_and_operator_final_do_not_leak_old_base_into_measurement_policy",()=> { var a=Point(1,3,1);var b=Point(2);var w=Workspace([a,b],new(){[a.Key]=new(10,-2)}); var old=w.PreviewReferenceCopy(a.Key,[b.Key]… |
| 30 | assignment | 값을 대상에 대입합니다: [a.Key]=new(10,-2) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b],new(){[a.Key]=new(10,-2)}) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(10,-2)} |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10,-2) |
| 30 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,3,1); |
| 30 | local-declaration | 지역 변수를 선언합니다: var b=Point(2); |
| 30 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b],new(){[a.Key]=new(10,-2)}); |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,3,1) |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2) |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b],new(){[a.Key]=new(10,-2)}) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(a.Key,[b.Key]) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(old,[b.Key],"legacy final") |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.GetPoint(b.Key).ProxySource!.FinalOffset,13,-1) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(b.Key) |
| 31 | local-declaration | 지역 변수를 선언합니다: var old=w.PreviewReferenceCopy(a.Key,[b.Key]); |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: old=w.PreviewReferenceCopy(a.Key,[b.Key]) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ResolveMeasurementReferenceValue(b.Key).Final,3,1) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ResolveMeasurementReferenceValue(b.Key) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordOperatorResults([a.Key],3,1,"legacy operator") |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.GetPoint(a.Key).OperatorResult!.FinalOffset,13,-1) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ResolveMeasurementReferenceValue(a.Key).Final,3,1) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ResolveMeasurementReferenceValue(a.Key) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("saved_base_only_has_no_current_measurement_reference_and_copies_empty_state",()=> { var a=Point(1,judge:"UNMEASURED") with{OriginalMeasurement=null,HasAppliedOffsetEvidence=true};var b=Point(2); var w=Workspace([a… |
| 37 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 37 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=true |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"UNMEASURED") |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 37 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,judge:"UNMEASURED") with{OriginalMeasurement=null,HasAppliedOffsetEvidence=true}; |
| 37 | local-declaration | 지역 변수를 선언합니다: var b=Point(2); |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,judge:"UNMEASURED") with{OriginalMeasurement=null,HasAppliedOffsetEvidence=true} |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2) |
| 38 | assignment | 값을 대상에 대입합니다: [a.Key]=new(10,-2) |
| 38 | assignment | 값을 대상에 대입합니다: [b.Key]=new(20,5) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)} |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10,-2) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,5) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.ResolveMeasurementReferenceValue(a.Key)) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ResolveMeasurementReferenceValue(a.Key) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.CanCopyMeasurementReferenceState(a.Key)) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CanCopyMeasurementReferenceState(a.Key) |
| 38 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}); |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReferenceStateCopy(a.Key,[b.Key]) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceStateCopy(copy,[b.Key],"no residual invented") |
| 39 | local-declaration | 지역 변수를 선언합니다: var copy=w.PreviewMeasurementReferenceStateCopy(a.Key,[b.Key]); |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: copy=w.PreviewMeasurementReferenceStateCopy(a.Key,[b.Key]) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(b.Key).IsMeasurementStateCleared&&w.GetPoint(b.Key).ErrorXUm is null&&w.GetPoint(b.Key).Judge=="UNMEASURED") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(b.Key) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(b.Key) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(b.Key) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],20,5) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewMeasurementReplacement([b.Key]).Keys.Count==0) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReplacement([b.Key]) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("manual_policy_preserves_valid_accumulation_but_rejects_old_absolute_deviation_candidate",()=> { var p=Point(1,3,1);var w=Workspace([p],new(){[p.Key]=new(10,-2)});w.BuildDirectCandidate([p.Key]); var s=w.CaptureSes… |
| 44 | assignment | 값을 대상에 대입합니다: [p.Key]=new(10,-2) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([p],new(){[p.Key]=new(10,-2)}) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[p.Key]=new(10,-2)} |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10,-2) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([p.Key]) |
| 44 | local-declaration | 지역 변수를 선언합니다: var p=Point(1,3,1); |
| 44 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([p],new(){[p.Key]=new(10,-2)}); |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: p=Point(1,3,1) |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([p],new(){[p.Key]=new(10,-2)}) |
| 45 | assignment | 값을 대상에 대입합니다: s=s with{Candidate=s.Candidate! with{IsMeasurementReplacement=true}} |
| 45 | assignment | 값을 대상에 대입합니다: Candidate=s.Candidate! with{IsMeasurementReplacement=true} |
| 45 | assignment | 값을 대상에 대입합니다: IsMeasurementReplacement=true |
| 45 | assignment | 값을 대상에 대입합니다: [p.Key]=new(10,-2) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([p],new(){[p.Key]=new(10,-2)}) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[p.Key]=new(10,-2)} |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10,-2) |
| 45 | local-declaration | 지역 변수를 선언합니다: var s=w.CaptureSession(); |
| 45 | local-declaration | 지역 변수를 선언합니다: var loaded=Workspace([p],new(){[p.Key]=new(10,-2)}); |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: s=w.CaptureSession() |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: loaded=Workspace([p],new(){[p.Key]=new(10,-2)}) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.RestoreSession(s,Initial,loaded.Points,loaded.ActiveOffsets,InsideField) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(loaded.ValidateCandidate(false).Ok) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.ValidateCandidate(false) |
| 47 | assignment | 값을 대상에 대입합니다: s=w.CaptureSession() |
| 47 | assignment | 값을 대상에 대입합니다: s=s with{Candidate=s.Candidate! with{Rows=s.Candidate.Rows.Select(r=>r with{Final=new(3,1),Delta=new(-7,3)}).ToArray()}} |
| 47 | assignment | 값을 대상에 대입합니다: Candidate=s.Candidate! with{Rows=s.Candidate.Rows.Select(r=>r with{Final=new(3,1),Delta=new(-7,3)}).ToArray()} |
| 47 | assignment | 값을 대상에 대입합니다: Rows=s.Candidate.Rows.Select(r=>r with{Final=new(3,1),Delta=new(-7,3)}).ToArray() |
| 47 | assignment | 값을 대상에 대입합니다: Final=new(3,1) |
| 47 | assignment | 값을 대상에 대입합니다: Delta=new(-7,3) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([p.Key]) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Candidate.Rows.Select(r=>r with{Final=new(3,1),Delta=new(-7,3)}).ToArray() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Candidate.Rows.Select(r=>r with{Final=new(3,1),Delta=new(-7,3)}) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(3,1) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(-7,3) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.RestoreSession(s,Initial,loaded.Points,loaded.ActiveOffsets,InsideField) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!loaded.ValidateCandidate(false).Ok) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.ValidateCandidate(false) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("replacement_roundtrip_preserves_policy_and_zero_raw_duplicate_guard",()=> { var p=Point(1,0,0);var w=Workspace([p]);w.BuildMeasurementReplacementCandidate([p.Key]);var fresh=Workspace([p]); fresh.RestoreSession(w.… |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,0,0) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([p]) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([p.Key]) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([p]) |
| 52 | local-declaration | 지역 변수를 선언합니다: var p=Point(1,0,0); |
| 52 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([p]); |
| 52 | local-declaration | 지역 변수를 선언합니다: var fresh=Workspace([p]); |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: p=Point(1,0,0) |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([p]) |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: fresh=Workspace([p]) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(w.CaptureSession(),Initial,fresh.Points,fresh.ActiveOffsets,InsideField) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(fresh.Candidate!.IsMeasurementReplacement) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Commit(fresh,"ZERO-REPLACE") |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(fresh.PreviewMeasurementReplacement().Keys.Count==0) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.PreviewMeasurementReplacement() |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.BuildMeasurementReplacementCandidate([p.Key]) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!fresh.ValidateCandidate(false).Ok) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.ValidateCandidate(false) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("scoped_import_retains_other_cell_values_init_state_raw_and_bad_existing_field",()=> { var a=Point(1,3,1);var b=Point(1,cell:2);var w=Workspace([a,b],new(){[a.Key]=new(5,0),[b.Key]=new(500,-700)},evaluator:(p,v,_)=… |
| 58 | assignment | 값을 대상에 대입합니다: [a.Key]=new(5,0) |
| 58 | assignment | 값을 대상에 대입합니다: [b.Key]=new(500,-700) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,cell:2) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b],new(){[a.Key]=new(5,0),[b.Key]=new(500,-700)},evaluator:(p,v,_)=>new(p.CellNo==1,"outside legacy field")) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(5,0),[b.Key]=new(500,-700)} |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(5,0) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(500,-700) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(p.CellNo==1,"outside legacy field") |
| 58 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,3,1); |
| 58 | local-declaration | 지역 변수를 선언합니다: var b=Point(1,cell:2); |
| 58 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b],new(){[a.Key]=new(5,0),[b.Key]=new(500,-700)},evaluator:(p,v,_)=>new(p.CellNo==1,"outside legacy field")); |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,3,1) |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(1,cell:2) |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b],new(){[a.Key]=new(5,0),[b.Key]=new(500,-700)},evaluator:(p,v,_)=>new(p.CellNo==1,"outside legacy field")) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ActiveOffsets.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(7,2)) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(7,2) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildScopedOffsetReplacementCandidate(1,imported,new HashSet<string>(),"current Cell import") |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>() |
| 59 | local-declaration | 지역 변수를 선언합니다: var imported=w.ActiveOffsets.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(7,2)); |
| 59 | local-declaration | 지역 변수를 선언합니다: var c=w.BuildScopedOffsetReplacementCandidate(1,imported,new HashSet<string>(),"current Cell import"); |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: imported=w.ActiveOffsets.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(7,2)) |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: c=w.BuildScopedOffsetReplacementCandidate(1,imported,new HashSet<string>(),"current Cell import") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.ReplacementCellNo==1&&c.Rows.Single(r=>r.Key==b.Key).Source=="OFFSET_KEEP") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Rows.Single(r=>r.Key==b.Key) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Commit(w,"CELL-IMPORT") |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],7,2) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],500,-700) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(b.Key)==b&&w.PreviewMeasurementReplacement([b.Key]).ExcludedNumeric==1) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(b.Key) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReplacement([b.Key]) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("scoped_init_is_value_absence_and_outside_measured_zero_stays_measured",()=> { var a=Point(1);var b=Point(1,cell:2,x:0,y:0) with{HasAppliedOffsetEvidence=true};var w=Workspace([a,b],new(){[a.Key]=new(500,-700),[b.K… |
| 65 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=true |
| 65 | assignment | 값을 대상에 대입합니다: [a.Key]=new(500,-700) |
| 65 | assignment | 값을 대상에 대입합니다: [b.Key]=ST_MANUAL_OFFSET.Zero |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,cell:2,x:0,y:0) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b],new(){[a.Key]=new(500,-700),[b.Key]=ST_MANUAL_OFFSET.Zero}) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(500,-700),[b.Key]=ST_MANUAL_OFFSET.Zero} |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(500,-700) |
| 65 | local-declaration | 지역 변수를 선언합니다: var a=Point(1); |
| 65 | local-declaration | 지역 변수를 선언합니다: var b=Point(1,cell:2,x:0,y:0) with{HasAppliedOffsetEvidence=true}; |
| 65 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b],new(){[a.Key]=new(500,-700),[b.Key]=ST_MANUAL_OFFSET.Zero}); |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1) |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(1,cell:2,x:0,y:0) with{HasAppliedOffsetEvidence=true} |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b],new(){[a.Key]=new(500,-700),[b.Key]=ST_MANUAL_OFFSET.Zero}) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildScopedOffsetReplacementCandidate(1,w.ActiveOffsets,new HashSet<string>(),"current Cell Init",true) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Commit(w,"CELL-INIT") |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(a.Key).IsMeasurementOffsetInitialized&&!w.GetPoint(b.Key).IsMeasurementOffsetInitialized&&w.GetPoint(b.Key).HasFiniteError&&w.GetPoint(b.Key).Judge=="OK") |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(b.Key) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(b.Key) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(b.Key) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewMeasurementReplacement([b.Key]).Keys.SequenceEqual([b.Key])) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReplacement([b.Key]).Keys.SequenceEqual([b.Key]) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReplacement([b.Key]) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],0,0) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("scoped_import_cannot_drop_its_scope_flag_or_forge_outside_keep",()=> { var a=Point(1);var b=Point(1,cell:2);var w=Workspace([a,b]);w.BuildScopedOffsetReplacementCandidate(1,w.ActiveOffsets,new HashSet<string>(),"s… |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,cell:2) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b]) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildScopedOffsetReplacementCandidate(1,w.ActiveOffsets,new HashSet<string>(),"scoped") |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>() |
| 72 | local-declaration | 지역 변수를 선언합니다: var a=Point(1); |
| 72 | local-declaration | 지역 변수를 선언합니다: var b=Point(1,cell:2); |
| 72 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b]); |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1) |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(1,cell:2) |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b]) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b]) |
| 73 | local-declaration | 지역 변수를 선언합니다: var session=w.CaptureSession(); |
| 73 | local-declaration | 지역 변수를 선언합니다: var fresh=Workspace([a,b]); |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: session=w.CaptureSession() |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: fresh=Workspace([a,b]) |
| 74 | assignment | 값을 대상에 대입합니다: Candidate=session.Candidate! with{ReplacementCellNo=null} |
| 74 | assignment | 값을 대상에 대입합니다: ReplacementCellNo=null |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(session with{Candidate=session.Candidate! with{ReplacementCellNo=null}},Initial,fresh.Points,fresh.ActiveOffsets,InsideField) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!fresh.ValidateCandidate(false).Ok) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.ValidateCandidate(false) |
| 75 | assignment | 값을 대상에 대입합니다: Rows=session.Candidate!.Rows.Select(r=>r.CellNo==2?r with{Final=new(1,1),Delta=new(1,1)}:r).ToArray() |
| 75 | assignment | 값을 대상에 대입합니다: Final=new(1,1) |
| 75 | assignment | 값을 대상에 대입합니다: Delta=new(1,1) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Candidate!.Rows.Select(r=>r.CellNo==2?r with{Final=new(1,1),Delta=new(1,1)}:r).ToArray() |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Candidate!.Rows.Select(r=>r.CellNo==2?r with{Final=new(1,1),Delta=new(1,1)}:r) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,1) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,1) |
| 75 | conditional-expression | 조건에 따라 결과식을 선택합니다: r.CellNo==2?r with{Final=new(1,1),Delta=new(1,1)}:r |
| 75 | local-declaration | 지역 변수를 선언합니다: var corrupt=session.Candidate! with{Rows=session.Candidate!.Rows.Select(r=>r.CellNo==2?r with{Final=new(1,1),Delta=new(1,1)}:r).ToArray()}; |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: corrupt=session.Candidate! with{Rows=session.Candidate!.Rows.Select(r=>r.CellNo==2?r with{Final=new(1,1),Delta=new(1,1)}:r).ToArray()} |
| 76 | assignment | 값을 대상에 대입합니다: Candidate=corrupt |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(session with{Candidate=corrupt},Initial,fresh.Points,fresh.ActiveOffsets,InsideField) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!fresh.ValidateCandidate(false).Ok) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.ValidateCandidate(false) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("scoped_absolute_file_replaces_large_old_base_without_using_removal_as_a_new_measurement_delta",()=> { var a=Point(1);var w=Workspace([a],new(){[a.Key]=new(500,-700)});var values=new Dictionary<string,ST_MANUAL_OFF… |
| 80 | assignment | 값을 대상에 대입합니다: [a.Key]=new(500,-700) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a],new(){[a.Key]=new(500,-700)}) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(500,-700)} |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(500,-700) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>{{a.Key,new(5,1)}} |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(5,1) |
| 80 | local-declaration | 지역 변수를 선언합니다: var a=Point(1); |
| 80 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a],new(){[a.Key]=new(500,-700)}); |
| 80 | local-declaration | 지역 변수를 선언합니다: var values=new Dictionary<string,ST_MANUAL_OFFSET>{{a.Key,new(5,1)}}; |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1) |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a],new(){[a.Key]=new(500,-700)}) |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: values=new Dictionary<string,ST_MANUAL_OFFSET>{{a.Key,new(5,1)}} |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildScopedOffsetReplacementCandidate(1,values,new HashSet<string>(),"explicit absolute file") |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>() |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Commit(w,"FILE-SMALL") |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],5,1) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildScopedOffsetReplacementCandidate(1,new Dictionary<string,ST_MANUAL_OFFSET>{{a.Key,new(201,0)}},new HashSet<string>(),"file total guard") |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>{{a.Key,new(201,0)}} |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(201,0) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("manual_replacement_field_and_shared_shot_conflicts_remain_atomic_guards",()=> { var a=Point(1);var sibling=Point(1,beam:12,x:9);var w=Workspace([a,sibling]);w.BuildMeasurementReplacementCandidate([a.Key,sibling.Ke… |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,beam:12,x:9) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,sibling]) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([a.Key,sibling.Key]) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 86 | local-declaration | 지역 변수를 선언합니다: var a=Point(1); |
| 86 | local-declaration | 지역 변수를 선언합니다: var sibling=Point(1,beam:12,x:9); |
| 86 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,sibling]); |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1) |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: sibling=Point(1,beam:12,x:9) |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,sibling]) |
| 87 | assignment | 값을 대상에 대입합니다: w=Workspace([a,sibling],evaluator:(p,_,_)=>new(p.BeamNo!=12,"sibling outside field")) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,sibling],evaluator:(p,_,_)=>new(p.BeamNo!=12,"sibling outside field")) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(p.BeamNo!=12,"sibling outside field") |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([a.Key]) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok&&w.UndoCount==0) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("manual_replacement_undo_redo_restores_exact_before_and_after_values",()=> { var p=Point(1,3,1);var w=Workspace([p],new(){[p.Key]=new(20,5)});w.BuildMeasurementReplacementCandidate([p.Key]);Commit(w,"FIRST"); var u… |
| 91 | assignment | 값을 대상에 대입합니다: [p.Key]=new(20,5) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([p],new(){[p.Key]=new(20,5)}) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[p.Key]=new(20,5)} |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,5) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([p.Key]) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Commit(w,"FIRST") |
| 91 | local-declaration | 지역 변수를 선언합니다: var p=Point(1,3,1); |
| 91 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([p],new(){[p.Key]=new(20,5)}); |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: p=Point(1,3,1) |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([p],new(){[p.Key]=new(20,5)}) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitRestored(undo,"UNDO","undo") |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[p.Key],20,5) |
| 92 | local-declaration | 지역 변수를 선언합니다: var undo=w.CreateRestorePreviousSnapshot(); |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: undo=w.CreateRestorePreviousSnapshot() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestoreNextSnapshot() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitRestored(redo,"REDO","redo") |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[p.Key],23,6) |
| 93 | local-declaration | 지역 변수를 선언합니다: var redo=w.CreateRestoreNextSnapshot(); |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: redo=w.CreateRestoreNextSnapshot() |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("copied_measurement_in_other_cell_remains_staged_after_first_cell_commit",()=> { var a=Point(1,3,1);var b=Point(2);var other=Point(1,cell:2);var w=Workspace([a,b,other]); var copy=w.PreviewMeasurementReferenceCopy(… |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,cell:2) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b,other]) |
| 97 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,3,1); |
| 97 | local-declaration | 지역 변수를 선언합니다: var b=Point(2); |
| 97 | local-declaration | 지역 변수를 선언합니다: var other=Point(1,cell:2); |
| 97 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b,other]); |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,3,1) |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2) |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: other=Point(1,cell:2) |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b,other]) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReferenceCopy(a.Key,[b.Key,other.Key]) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmMeasurementReferenceCopy(copy,[b.Key,other.Key],"two Cell stage") |
| 98 | local-declaration | 지역 변수를 선언합니다: var copy=w.PreviewMeasurementReferenceCopy(a.Key,[b.Key,other.Key]); |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: copy=w.PreviewMeasurementReferenceCopy(a.Key,[b.Key,other.Key]) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([b.Key]) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Commit(w,"CELL1",true) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[other.Key],0,0) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(other.Key).ProxySource is not null&&w.PreviewMeasurementReplacement([other.Key]).Keys.SequenceEqual([other.Key])) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(other.Key) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReplacement([other.Key]).Keys.SequenceEqual([other.Key]) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReplacement([other.Key]) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([other.Key]) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Commit(w,"CELL2",true) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[other.Key],3,1) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("already_applied_legacy_operator_requires_explicit_reacknowledgement_before_measurement_replacement",()=> { var p=Point(1);var w=Workspace([p],new(){[p.Key]=new(10,-2)});w.RecordOperatorResults([p.Key],3,1,"legacy … |
| 105 | assignment | 값을 대상에 대입합니다: [p.Key]=new(10,-2) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([p],new(){[p.Key]=new(10,-2)}) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[p.Key]=new(10,-2)} |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10,-2) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordOperatorResults([p.Key],3,1,"legacy value") |
| 105 | local-declaration | 지역 변수를 선언합니다: var p=Point(1); |
| 105 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([p],new(){[p.Key]=new(10,-2)}); |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: p=Point(1) |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([p],new(){[p.Key]=new(10,-2)}) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([p.Key]) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Commit(w,"LEGACY-APPLIED",true) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[p.Key],13,-1) |
| 107 | assignment | 값을 대상에 대입합니다: w=restored |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(w.CaptureSession(),w.Context!,w.Points,w.ActiveOffsets,InsideField) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 107 | local-declaration | 지역 변수를 선언합니다: var restored=new CManualInspectionWorkspace(); |
| 107 | variable-initializer | 변수의 초기값을 지정합니다: restored=new CManualInspectionWorkspace() |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewMeasurementReplacement().Keys.Count==0&&w.PreviewMeasurementReplacement().ExcludedConsumed==1) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReplacement() |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReplacement() |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([p.Key]) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(true).Ok) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurementOperatorResults([p.Key],3,1,"same input is not new permission") |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewMeasurementReplacement().Keys.Count==0) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReplacement() |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurementOperatorResults([p.Key],2,1,"explicit changed deviation") |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.GetPoint(p.Key).OperatorResult!.FinalOffset,2,1) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(p.Key) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([p.Key]) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Commit(w,"EXPLICIT-REPLACE",true) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[p.Key],15,0) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("already_applied_legacy_proxy_and_same_source_recopy_are_excluded_until_fresh_measurement",()=> { var a=Point(1,3,1);var b=Point(2);var w=Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}); var old=w.Prev… |
| 116 | assignment | 값을 대상에 대입합니다: [a.Key]=new(10,-2) |
| 116 | assignment | 값을 대상에 대입합니다: [b.Key]=new(20,5) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)} |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10,-2) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,5) |
| 116 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,3,1); |
| 116 | local-declaration | 지역 변수를 선언합니다: var b=Point(2); |
| 116 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}); |
| 116 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,3,1) |
| 116 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2) |
| 116 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(a.Key,[b.Key]) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(old,[b.Key],"legacy proxy") |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Commit(w,"LEGACY-COPY",true) |
| 117 | local-declaration | 지역 변수를 선언합니다: var old=w.PreviewReferenceCopy(a.Key,[b.Key]); |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: old=w.PreviewReferenceCopy(a.Key,[b.Key]) |
| 118 | assignment | 값을 대상에 대입합니다: w=restored |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(w.CaptureSession(),w.Context!,w.Points,w.ActiveOffsets,InsideField) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 118 | local-declaration | 지역 변수를 선언합니다: var restored=new CManualInspectionWorkspace(); |
| 118 | variable-initializer | 변수의 초기값을 지정합니다: restored=new CManualInspectionWorkspace() |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewMeasurementReplacement([b.Key]).Keys.Count==0) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReplacement([b.Key]) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],13,-1) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.PreviewMeasurementReferenceCopy(a.Key,[b.Key])) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReferenceCopy(a.Key,[b.Key]) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(a.Key,Measurement(2,1,raw:"FRESH-REPRESENTATIVE")) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(2,1,raw:"FRESH-REPRESENTATIVE") |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReferenceCopy(a.Key,[b.Key]) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmMeasurementReferenceCopy(copy,[b.Key],"fresh measurement copy") |
| 121 | local-declaration | 지역 변수를 선언합니다: var copy=w.PreviewMeasurementReferenceCopy(a.Key,[b.Key]); |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: copy=w.PreviewMeasurementReferenceCopy(a.Key,[b.Key]) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewMeasurementReplacement([b.Key]).Keys.SequenceEqual([b.Key])) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReplacement([b.Key]).Keys.SequenceEqual([b.Key]) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReplacement([b.Key]) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([b.Key]) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Commit(w,"NEW-COPY",true) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],15,0) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("pending_legacy_same_final_without_applied_transition_remains_a_valid_measurement_stage",()=> { var a=Point(1,3,1);var b=Point(2);var w=Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(13,-1)}); var copy=w.Prev… |
| 126 | assignment | 값을 대상에 대입합니다: [a.Key]=new(10,-2) |
| 126 | assignment | 값을 대상에 대입합니다: [b.Key]=new(13,-1) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(13,-1)}) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(10,-2),[b.Key]=new(13,-1)} |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10,-2) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(13,-1) |
| 126 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,3,1); |
| 126 | local-declaration | 지역 변수를 선언합니다: var b=Point(2); |
| 126 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(13,-1)}); |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,3,1) |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2) |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(13,-1)}) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(a.Key,[b.Key]) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(copy,[b.Key],"pending same old F") |
| 127 | local-declaration | 지역 변수를 선언합니다: var copy=w.PreviewReferenceCopy(a.Key,[b.Key]); |
| 127 | variable-initializer | 변수의 초기값을 지정합니다: copy=w.PreviewReferenceCopy(a.Key,[b.Key]) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewMeasurementReplacement([b.Key]).Keys.SequenceEqual([b.Key])) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReplacement([b.Key]).Keys.SequenceEqual([b.Key]) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReplacement([b.Key]) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunReplacementWorkflowChecks"]
 N0["L19 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Commit` · L7–8

[tests/ManualInspection/ReplacementWorkflowCases.cs:7–8](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/ReplacementWorkflowCases.cs#L7-L8)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Commit(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, string, bool) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/ReplacementWorkflowCases.cs:50:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| w | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace | None | False /  |
| id | string | None | False /  |
| manual | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 8 | True | candidate | OverloadResolutionFailure |
| 8 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 8 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 8 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(manual).Ok) |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(manual) |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(manual) |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(snapshot,id,"synthetic Manual replacement") |
| 8 | local-declaration | 지역 변수를 선언합니다: var snapshot=w.CreateApplySnapshot(manual); |
| 8 | variable-initializer | 변수의 초기값을 지정합니다: snapshot=w.CreateApplySnapshot(manual) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/tests/ManualInspection/ReplacementWorkflowCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
