# tests/ManualInspection/OffsetAccumulationCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | 5f6b15ce01a41dd8a7a8e785aaa18f6d56a22b68861f2449b2b2dff00ba4d987 |
| 파일 분류 | code |
| 원본 크기/행 | 10,678 bytes / 104 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/OffsetAccumulationCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../diagrams/files/79248221bad3f58fc822.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 3–104 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunOffsetAccumulationChecks | MethodDeclaration | L5–103 | void Program.RunOffsetAccumulationChecks() |
| Save | LocalFunctionStatement | L7–8 | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Save(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, string, bool) |
| Copy | LocalFunctionStatement | L9–10 | void Copy(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, string, params string[]) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunOffsetAccumulationChecks` · L5–103

[tests/ManualInspection/OffsetAccumulationCases.cs:5–103](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/OffsetAccumulationCases.cs#L5-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunOffsetAccumulationChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/OffsetAccumulationCases.cs:50:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 11 | Check | candidate | OverloadResolutionFailure |
| 13 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 13 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 13 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 13 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 13 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 13 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 14 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | True | candidate | OverloadResolutionFailure |
| 14 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 14 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 15 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 15 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | True | candidate | OverloadResolutionFailure |
| 16 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 16 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 18 | Check | candidate | OverloadResolutionFailure |
| 20 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 20 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 20 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 20 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 21 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 21 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 22 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | Check | candidate | OverloadResolutionFailure |
| 26 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 26 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 26 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 27 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 27 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 28 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | Check | candidate | OverloadResolutionFailure |
| 32 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 32 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 32 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 33 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | True | candidate | OverloadResolutionFailure |
| 33 | w.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |
| 34 | w.ExportSessionJson | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ExportSessionJson(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1465 |
| 34 | Throws | candidate | OverloadResolutionFailure |
| 34 | w.PreviewMeasurementReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:772 |
| 34 | True | candidate | OverloadResolutionFailure |
| 34 | w.ExportSessionJson | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ExportSessionJson(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1465 |
| 36 | Check | candidate | OverloadResolutionFailure |
| 38 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 38 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 38 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 39 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | s.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 39 | True | candidate | OverloadResolutionFailure |
| 40 | w.CaptureSession().ConsumedMeasurementHistory.Where(x=>x.Key==b.Key).Select(x=>x.Token).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 40 | w.CaptureSession().ConsumedMeasurementHistory.Where(x=>x.Key==b.Key).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT, string>) |
| 40 | w.CaptureSession().ConsumedMeasurementHistory.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT, bool>) |
| 40 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 40 | True | candidate | OverloadResolutionFailure |
| 40 | history.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 40 | history.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 41 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 41 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 41 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 42 | True | candidate | OverloadResolutionFailure |
| 42 | restored.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |
| 42 | Throws | candidate | OverloadResolutionFailure |
| 42 | restored.PreviewMeasurementReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:772 |
| 43 | restored.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 43 | True | candidate | OverloadResolutionFailure |
| 43 | restored.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |
| 45 | Check | candidate | OverloadResolutionFailure |
| 47 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 47 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 47 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 47 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 48 | w.CommitRestored | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitRestored(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1261 |
| 48 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Throws | candidate | OverloadResolutionFailure |
| 48 | w.PreviewMeasurementReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:772 |
| 49 | w.CreateRestoreNextSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestoreNextSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1227 |
| 49 | w.CommitRestored | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitRestored(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1261 |
| 49 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | True | candidate | OverloadResolutionFailure |
| 49 | w.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |
| 51 | Check | candidate | OverloadResolutionFailure |
| 53 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 53 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 53 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 53 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 54 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 54 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | Check | candidate | OverloadResolutionFailure |
| 58 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 58 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 58 | w.RecordMeasurementOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurementOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:331 |
| 58 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 59 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 59 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | w.RecordMeasurementOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurementOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:331 |
| 60 | True | candidate | OverloadResolutionFailure |
| 60 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 60 | w.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |
| 61 | w.RecordMeasurementOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurementOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:331 |
| 61 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 61 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | Check | candidate | OverloadResolutionFailure |
| 65 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 65 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 65 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 65 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 66 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 66 | True | candidate | OverloadResolutionFailure |
| 66 | w.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |
| 66 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Check | candidate | OverloadResolutionFailure |
| 70 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 70 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 70 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 70 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 70 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | Check | candidate | OverloadResolutionFailure |
| 74 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 74 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 74 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | True | candidate | OverloadResolutionFailure |
| 74 | w.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |
| 75 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 75 | True | candidate | OverloadResolutionFailure |
| 75 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 75 | Throws | candidate | OverloadResolutionFailure |
| 75 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 75 | True | candidate | OverloadResolutionFailure |
| 77 | Check | candidate | OverloadResolutionFailure |
| 79 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 79 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 79 | session.Candidate.Rows.Select(r=>r with{MeasurementToken="FORGED"}).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 79 | session.Candidate.Rows.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>) |
| 80 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 80 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 80 | True | candidate | OverloadResolutionFailure |
| 80 | fresh.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 82 | Check | candidate | OverloadResolutionFailure |
| 84 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 84 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 84 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 84 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 84 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 85 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | c.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 85 | True | candidate | OverloadResolutionFailure |
| 85 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 87 | Check | candidate | OverloadResolutionFailure |
| 89 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 89 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 90 | Throws | candidate | OverloadResolutionFailure |
| 90 | w.RecordMeasurementOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurementOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:331 |
| 90 | Throws | candidate | OverloadResolutionFailure |
| 90 | w.RecordMeasurementOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurementOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:331 |
| 90 | True | candidate | OverloadResolutionFailure |
| 90 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 91 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 91 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 92 | Throws | candidate | OverloadResolutionFailure |
| 92 | w.RecordMeasurementOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurementOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:331 |
| 92 | Throws | candidate | OverloadResolutionFailure |
| 92 | w.RecordMeasurementOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurementOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:331 |
| 92 | True | candidate | OverloadResolutionFailure |
| 92 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 93 | w.RecordMeasurementOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurementOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:331 |
| 93 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 93 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | Check | candidate | OverloadResolutionFailure |
| 97 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 97 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 97 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 98 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 98 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | Throws | candidate | OverloadResolutionFailure |
| 99 | w.PreviewMeasurementReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:772 |
| 100 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 100 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 100 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 101 | Throws | candidate | OverloadResolutionFailure |
| 101 | restored.PreviewMeasurementReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:772 |
| 101 | True | candidate | OverloadResolutionFailure |
| 101 | restored.CaptureSession().ConsumedMeasurementHistory.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT, bool>) |
| 101 | restored.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 101 | w.CaptureSession().ConsumedMeasurementHistory.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT, bool>) |
| 101 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("both_paths_source_base10_error3_target_base20_copy_applies23_not13_or33",()=> { var a=Point(1,3,1);var b=Point(2,9,2,"NG");var w=Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)});var raw=b.OriginalMeasu… |
| 13 | assignment | 값을 대상에 대입합니다: [a.Key]=new(10,-2) |
| 13 | assignment | 값을 대상에 대입합니다: [b.Key]=new(20,5) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,9,2,"NG") |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)} |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10,-2) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,5) |
| 13 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,3,1); |
| 13 | local-declaration | 지역 변수를 선언합니다: var b=Point(2,9,2,"NG"); |
| 13 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}); |
| 13 | local-declaration | 지역 변수를 선언합니다: var raw=b.OriginalMeasurement; |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,3,1) |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2,9,2,"NG") |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}) |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: raw=b.OriginalMeasurement |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,a.Key,b.Key) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Candidate is null&&w.GetPoint(b.Key).OriginalMeasurement==raw) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(b.Key) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.GetPoint(b.Key).ProxySource!.FinalOffset,3,1) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(b.Key) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([a.Key,b.Key]) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"BOTH",true) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],13,-1) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],23,6) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(b.Key).OriginalMeasurement==raw&&w.GetPoint(b.Key).OriginalMeasurement!.Judge=="NG") |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(b.Key) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(b.Key) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("copy_to_different_bases_and_cells_adds_same_residual_without_touching_source",()=> { var a=Point(1,3,1);var b=Point(2);var c=Point(1,cell:2);var w=Workspace([a,b,c],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5),[c.Ke… |
| 20 | assignment | 값을 대상에 대입합니다: [a.Key]=new(10,-2) |
| 20 | assignment | 값을 대상에 대입합니다: [b.Key]=new(20,5) |
| 20 | assignment | 값을 대상에 대입합니다: [c.Key]=new(-7,2) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,cell:2) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b,c],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5),[c.Key]=new(-7,2)}) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(10,-2),[b.Key]=new(20,5),[c.Key]=new(-7,2)} |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10,-2) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,5) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(-7,2) |
| 20 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,3,1); |
| 20 | local-declaration | 지역 변수를 선언합니다: var b=Point(2); |
| 20 | local-declaration | 지역 변수를 선언합니다: var c=Point(1,cell:2); |
| 20 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b,c],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5),[c.Key]=new(-7,2)}); |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,3,1) |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2) |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: c=Point(1,cell:2) |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b,c],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5),[c.Key]=new(-7,2)}) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,a.Key,b.Key,c.Key) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([b.Key]) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"CELL1",true) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],23,6) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[c.Key],-7,2) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],10,-2) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([c.Key]) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"CELL2",true) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[c.Key],-4,3) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("consumed_source_raw_still_supplies_residual_to_a_new_target_not_its_saved_final",()=> { var a=Point(1,3,1);var b=Point(2);var w=Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}); w.BuildMeasurementRepla… |
| 26 | assignment | 값을 대상에 대입합니다: [a.Key]=new(10,-2) |
| 26 | assignment | 값을 대상에 대입합니다: [b.Key]=new(20,5) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)} |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10,-2) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,5) |
| 26 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,3,1); |
| 26 | local-declaration | 지역 변수를 선언합니다: var b=Point(2); |
| 26 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}); |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,3,1) |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2) |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([a.Key]) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"SOURCE") |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],13,-1) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,a.Key,b.Key) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([b.Key]) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"TARGET",true) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],23,6) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("repeated_stage_and_same_representative_after_commit_never_readd_copied_residual",()=> { var a=Point(1,3,1);var b=Point(2);var w=Workspace([a,b],new(){[b.Key]=new(20,5)});Copy(w,a.Key,b.Key);Copy(w,a.Key,b.Key); w.… |
| 32 | assignment | 값을 대상에 대입합니다: [b.Key]=new(20,5) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b],new(){[b.Key]=new(20,5)}) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[b.Key]=new(20,5)} |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,5) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,a.Key,b.Key) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,a.Key,b.Key) |
| 32 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,3,1); |
| 32 | local-declaration | 지역 변수를 선언합니다: var b=Point(2); |
| 32 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b],new(){[b.Key]=new(20,5)}); |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,3,1) |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2) |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b],new(){[b.Key]=new(20,5)}) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([b.Key]) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"ONCE",true) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],23,6) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewMeasurementReplacement([b.Key]).Keys.Count==0) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReplacement([b.Key]) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ExportSessionJson() |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.PreviewMeasurementReferenceCopy(a.Key,[b.Key])) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReferenceCopy(a.Key,[b.Key]) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ExportSessionJson()==before) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ExportSessionJson() |
| 34 | local-declaration | 지역 변수를 선언합니다: var before=w.ExportSessionJson(); |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: before=w.ExportSessionJson() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("copy_driving_and_original_target_camera_tokens_both_survive_commit_and_restore",()=> { var a=Point(1,3,1);var b=Point(2,9,2);var w=Workspace([a,b],new(){[b.Key]=new(20,5)});Copy(w,a.Key,b.Key);w.BuildMeasurementRe… |
| 38 | assignment | 값을 대상에 대입합니다: [b.Key]=new(20,5) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,9,2) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b],new(){[b.Key]=new(20,5)}) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[b.Key]=new(20,5)} |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,5) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,a.Key,b.Key) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([b.Key]) |
| 38 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,3,1); |
| 38 | local-declaration | 지역 변수를 선언합니다: var b=Point(2,9,2); |
| 38 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b],new(){[b.Key]=new(20,5)}); |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,3,1) |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2,9,2) |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b],new(){[b.Key]=new(20,5)}) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"TWO-TOKENS",true) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Rows.Single() |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(driving.Length>0&&driving!=original) |
| 39 | local-declaration | 지역 변수를 선언합니다: var s=Save(w,"TWO-TOKENS",true); |
| 39 | local-declaration | 지역 변수를 선언합니다: var driving=s.Rows.Single().MeasurementToken; |
| 39 | local-declaration | 지역 변수를 선언합니다: var original=s.ConsumedMeasurements[b.Key]; |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: s=Save(w,"TWO-TOKENS",true) |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: driving=s.Rows.Single().MeasurementToken |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: original=s.ConsumedMeasurements[b.Key] |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession().ConsumedMeasurementHistory.Where(x=>x.Key==b.Key).Select(x=>x.Token).ToHashSet() |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession().ConsumedMeasurementHistory.Where(x=>x.Key==b.Key).Select(x=>x.Token) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession().ConsumedMeasurementHistory.Where(x=>x.Key==b.Key) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(history.Contains(driving)&&history.Contains(original)) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: history.Contains(driving) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: history.Contains(original) |
| 40 | local-declaration | 지역 변수를 선언합니다: var history=w.CaptureSession().ConsumedMeasurementHistory.Where(x=>x.Key==b.Key).Select(x=>x.Token).ToHashSet(); |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: history=w.CaptureSession().ConsumedMeasurementHistory.Where(x=>x.Key==b.Key).Select(x=>x.Token).ToHashSet() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(w.CaptureSession(),w.Context!,w.Points,w.ActiveOffsets,InsideField) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 41 | local-declaration | 지역 변수를 선언합니다: var restored=new CManualInspectionWorkspace(); |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: restored=new CManualInspectionWorkspace() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.PreviewMeasurementReplacement([b.Key]).Keys.Count==0) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.PreviewMeasurementReplacement([b.Key]) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>restored.PreviewMeasurementReferenceCopy(a.Key,[b.Key])) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.PreviewMeasurementReferenceCopy(a.Key,[b.Key]) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RecordMeasurement(b.Key,b.OriginalMeasurement!) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.PreviewMeasurementReplacement([b.Key]).ExcludedConsumed==1) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.PreviewMeasurementReplacement([b.Key]) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("undo_redo_preserves_consumed_copy_and_never_turns_undo_into_new_apply_permission",()=> { var a=Point(1,3,1);var b=Point(2);var w=Workspace([a,b],new(){[b.Key]=new(20,5)});Copy(w,a.Key,b.Key);w.BuildMeasurementRepl… |
| 47 | assignment | 값을 대상에 대입합니다: [b.Key]=new(20,5) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b],new(){[b.Key]=new(20,5)}) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[b.Key]=new(20,5)} |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,5) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,a.Key,b.Key) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([b.Key]) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"COPY",true) |
| 47 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,3,1); |
| 47 | local-declaration | 지역 변수를 선언합니다: var b=Point(2); |
| 47 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b],new(){[b.Key]=new(20,5)}); |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,3,1) |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2) |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b],new(){[b.Key]=new(20,5)}) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitRestored(undo,"UNDO","undo") |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],20,5) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.PreviewMeasurementReferenceCopy(a.Key,[b.Key])) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReferenceCopy(a.Key,[b.Key]) |
| 48 | local-declaration | 지역 변수를 선언합니다: var undo=w.CreateRestorePreviousSnapshot(); |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: undo=w.CreateRestorePreviousSnapshot() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestoreNextSnapshot() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitRestored(redo,"REDO","redo") |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],23,6) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewMeasurementReplacement([b.Key]).Keys.Count==0) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReplacement([b.Key]) |
| 49 | local-declaration | 지역 변수를 선언합니다: var redo=w.CreateRestoreNextSnapshot(); |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: redo=w.CreateRestoreNextSnapshot() |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("fresh_representative_raw_allows_one_new_increment_after_old_copy_was_consumed",()=> { var a=Point(1,3,1);var b=Point(2);var w=Workspace([a,b],new(){[b.Key]=new(20,5)});Copy(w,a.Key,b.Key);w.BuildMeasurementReplace… |
| 53 | assignment | 값을 대상에 대입합니다: [b.Key]=new(20,5) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b],new(){[b.Key]=new(20,5)}) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[b.Key]=new(20,5)} |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,5) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,a.Key,b.Key) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([b.Key]) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"FIRST",true) |
| 53 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,3,1); |
| 53 | local-declaration | 지역 변수를 선언합니다: var b=Point(2); |
| 53 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b],new(){[b.Key]=new(20,5)}); |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,3,1) |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2) |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b],new(){[b.Key]=new(20,5)}) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(a.Key,Measurement(2,-1,raw:"NEW_REPRESENTATIVE")) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(2,-1,raw:"NEW_REPRESENTATIVE") |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,a.Key,b.Key) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([b.Key]) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"SECOND",true) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],25,5) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("keypad_same_input_is_not_new_permission_but_changed_input_is_a_new_increment",()=> { var a=Point(1);var w=Workspace([a],new(){[a.Key]=new(10,0)});w.RecordMeasurementOperatorResults([a.Key],2,0,"manual two");var id… |
| 58 | assignment | 값을 대상에 대입합니다: [a.Key]=new(10,0) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a],new(){[a.Key]=new(10,0)}) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(10,0)} |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10,0) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurementOperatorResults([a.Key],2,0,"manual two") |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 58 | local-declaration | 지역 변수를 선언합니다: var a=Point(1); |
| 58 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a],new(){[a.Key]=new(10,0)}); |
| 58 | local-declaration | 지역 변수를 선언합니다: var id=w.GetPoint(a.Key).OperatorResult!.OperatorId; |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1) |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a],new(){[a.Key]=new(10,0)}) |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: id=w.GetPoint(a.Key).OperatorResult!.OperatorId |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([a.Key]) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"TWO",true) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],12,0) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurementOperatorResults([a.Key],2,0,"same two") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(a.Key).OperatorResult!.OperatorId==id&&w.PreviewMeasurementReplacement().Keys.Count==0) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReplacement() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurementOperatorResults([a.Key],input,0,"changed input") |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([a.Key]) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,revision,true) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],final,0) |
| 61 | foreach | 컬렉션 요소를 순회합니다: foreach(var (input,final,revision) in new[]{(1d,13d,"ONE"),(2d,15d,"NEW-TWO")}){w.RecordMeasurementOperatorResults([a.Key],input,0,"changed input");w.BuildMeasurementReplacementCandidate([a.Key]);Save(w,revision,true);Offset(w.Act |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("raw_increment_and_total_limits_use_new_final_and_preserve_large_legacy_values_when_excluded",()=> { var a=Point(1,30,0);var w=Workspace([a],new(){[a.Key]=new(100,0)});w.BuildMeasurementReplacementCandidate([a.Key]… |
| 65 | assignment | 값을 대상에 대입합니다: [a.Key]=new(100,0) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,30,0) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a],new(){[a.Key]=new(100,0)}) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(100,0)} |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(100,0) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([a.Key]) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"LIMIT30") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],130,0) |
| 65 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,30,0); |
| 65 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a],new(){[a.Key]=new(100,0)}); |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,30,0) |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a],new(){[a.Key]=new(100,0)}) |
| 66 | assignment | 값을 대상에 대입합니다: w=Workspace([Point(1,error,0)],new(){[Key(1)]=new(baseX,0)}) |
| 66 | assignment | 값을 대상에 대입합니다: [Key(1)]=new(baseX,0) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1,error,0)],new(){[Key(1)]=new(baseX,0)}) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,error,0) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[Key(1)]=new(baseX,0)} |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(baseX,0) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewMeasurementReplacement().ExcludedNumeric==1) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReplacement() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],baseX,0) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 66 | foreach | 컬렉션 요소를 순회합니다: foreach(var (baseX,error) in new[]{(100d,30.0006),(199d,2d),(500d,-5d)}){w=Workspace([Point(1,error,0)],new(){[Key(1)]=new(baseX,0)});True(w.PreviewMeasurementReplacement().ExcludedNumeric==1);Offset(w.ActiveOffsets[Key(1)],baseX, |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("copy_residual_limit_is_not_source_final_or_target_absolute_replacement_difference",()=> { var a=Point(1,3,0);var b=Point(2);var w=Workspace([a,b],new(){[a.Key]=new(100,0),[b.Key]=new(150,0)});Copy(w,a.Key,b.Key);w… |
| 70 | assignment | 값을 대상에 대입합니다: [a.Key]=new(100,0) |
| 70 | assignment | 값을 대상에 대입합니다: [b.Key]=new(150,0) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,0) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b],new(){[a.Key]=new(100,0),[b.Key]=new(150,0)}) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(100,0),[b.Key]=new(150,0)} |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(100,0) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(150,0) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,a.Key,b.Key) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([b.Key]) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"153",true) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],153,0) |
| 70 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,3,0); |
| 70 | local-declaration | 지역 변수를 선언합니다: var b=Point(2); |
| 70 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b],new(){[a.Key]=new(100,0),[b.Key]=new(150,0)}); |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,3,0) |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2) |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b],new(){[a.Key]=new(100,0),[b.Key]=new(150,0)}) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("manual_copy_rounding_rechecks_increment_limit_before_reserving_file_write",()=> { var a=Point(1,30,0);var b=Point(2);var w=Workspace([a,b],new(){[b.Key]=new(-.0004,0)});Copy(w,a.Key,b.Key);True(w.PreviewMeasuremen… |
| 74 | assignment | 값을 대상에 대입합니다: [b.Key]=new(-.0004,0) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,30,0) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b],new(){[b.Key]=new(-.0004,0)}) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[b.Key]=new(-.0004,0)} |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(-.0004,0) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,a.Key,b.Key) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewMeasurementReplacement([b.Key]).ExcludedNumeric==1) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReplacement([b.Key]) |
| 74 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,30,0); |
| 74 | local-declaration | 지역 변수를 선언합니다: var b=Point(2); |
| 74 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b],new(){[b.Key]=new(-.0004,0)}); |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,30,0) |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2) |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b],new(){[b.Key]=new(-.0004,0)}) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([b.Key]) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(true).Ok) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.CreateApplySnapshot(true)) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(true) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.IsBusy) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("manual_driving_token_tamper_cannot_pass_candidate_validation",()=> { var w=Workspace();Copy(w,Key(1),Key(2));w.BuildMeasurementReplacementCandidate([Key(2)]);var session=w.CaptureSession();var modified=session wit… |
| 79 | assignment | 값을 대상에 대입합니다: Candidate=session.Candidate! with{Rows=session.Candidate.Rows.Select(r=>r with{MeasurementToken="FORGED"}).ToArray()} |
| 79 | assignment | 값을 대상에 대입합니다: Rows=session.Candidate.Rows.Select(r=>r with{MeasurementToken="FORGED"}).ToArray() |
| 79 | assignment | 값을 대상에 대입합니다: MeasurementToken="FORGED" |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,Key(1),Key(2)) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([Key(2)]) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Candidate.Rows.Select(r=>r with{MeasurementToken="FORGED"}).ToArray() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Candidate.Rows.Select(r=>r with{MeasurementToken="FORGED"}) |
| 79 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 79 | local-declaration | 지역 변수를 선언합니다: var session=w.CaptureSession(); |
| 79 | local-declaration | 지역 변수를 선언합니다: var modified=session with{Candidate=session.Candidate! with{Rows=session.Candidate.Rows.Select(r=>r with{MeasurementToken="FORGED"}).ToArray()}}; |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: session=w.CaptureSession() |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: modified=session with{Candidate=session.Candidate! with{Rows=session.Candidate.Rows.Select(r=>r with{MeasurementToken="FORGED"}).ToArray()}} |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(modified,Initial,w.Points,w.ActiveOffsets,InsideField) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!fresh.ValidateCandidate(true).Ok) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.ValidateCandidate(true) |
| 80 | local-declaration | 지역 변수를 선언합니다: var fresh=new CManualInspectionWorkspace(); |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: fresh=new CManualInspectionWorkspace() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("legacy_generic_absolute_copy_and_manual_target_addition_remain_separate",()=> { var a=Point(1,3,1);var b=Point(2);var w=Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)});var generic=w.PreviewReferenceCo… |
| 84 | assignment | 값을 대상에 대입합니다: [a.Key]=new(10,-2) |
| 84 | assignment | 값을 대상에 대입합니다: [b.Key]=new(20,5) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)} |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10,-2) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,5) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(a.Key,[b.Key]) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(generic.Final,13,-1) |
| 84 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,3,1); |
| 84 | local-declaration | 지역 변수를 선언합니다: var b=Point(2); |
| 84 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}); |
| 84 | local-declaration | 지역 변수를 선언합니다: var generic=w.PreviewReferenceCopy(a.Key,[b.Key]); |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,3,1) |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2) |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b],new(){[a.Key]=new(10,-2),[b.Key]=new(20,5)}) |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: generic=w.PreviewReferenceCopy(a.Key,[b.Key]) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(generic,[b.Key],"unchanged generic absolute API") |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(c.Rows.Single().Final,13,-1) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Rows.Single() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(true).Ok) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 85 | local-declaration | 지역 변수를 선언합니다: var c=w.ConfirmReferenceCopy(generic,[b.Key],"unchanged generic absolute API"); |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: c=w.ConfirmReferenceCopy(generic,[b.Key],"unchanged generic absolute API") |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("manual_acknowledgement_cannot_reauthorize_the_same_consumed_direct_or_copied_observation",()=> { var a=Point(1,3,1);var b=Point(2);var w=Workspace([a,b]);w.BuildMeasurementReplacementCandidate([a.Key]);Save(w,"RAW… |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b]) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([a.Key]) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"RAW") |
| 89 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,3,1); |
| 89 | local-declaration | 지역 변수를 선언합니다: var b=Point(2); |
| 89 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b]); |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,3,1) |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2) |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b]) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.RecordMeasurementOperatorResults([a.Key],null,null,"same measured result")) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurementOperatorResults([a.Key],null,null,"same measured result") |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.RecordMeasurementOperatorResults([a.Key],3,1,"same typed result")) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurementOperatorResults([a.Key],3,1,"same typed result") |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(a.Key)==before) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 90 | local-declaration | 지역 변수를 선언합니다: var before=w.GetPoint(a.Key); |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: before=w.GetPoint(a.Key) |
| 91 | assignment | 값을 대상에 대입합니다: before=w.GetPoint(b.Key) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,a.Key,b.Key) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([b.Key]) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"COPY",true) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(b.Key) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.RecordMeasurementOperatorResults([b.Key],null,null,"same copied result")) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurementOperatorResults([b.Key],null,null,"same copied result") |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.RecordMeasurementOperatorResults([b.Key],3,1,"same copied typed result")) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurementOperatorResults([b.Key],3,1,"same copied typed result") |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(b.Key)==before) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(b.Key) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurementOperatorResults([a.Key],2,1,"different operator input") |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([a.Key]) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"CHANGED",true) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],5,2) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("same_representative_residual_cannot_be_reapplied_through_another_beam_of_shared_shot",()=> { var a=Point(1,3,1);var b=Point(2);var sibling=Point(2,beam:12);var w=Workspace([a,b,sibling],new(){[b.Key]=new(20,5),[si… |
| 97 | assignment | 값을 대상에 대입합니다: [b.Key]=new(20,5) |
| 97 | assignment | 값을 대상에 대입합니다: [sibling.Key]=new(20,5) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,beam:12) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b,sibling],new(){[b.Key]=new(20,5),[sibling.Key]=new(20,5)}) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[b.Key]=new(20,5),[sibling.Key]=new(20,5)} |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,5) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,5) |
| 97 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,3,1); |
| 97 | local-declaration | 지역 변수를 선언합니다: var b=Point(2); |
| 97 | local-declaration | 지역 변수를 선언합니다: var sibling=Point(2,beam:12); |
| 97 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b,sibling],new(){[b.Key]=new(20,5),[sibling.Key]=new(20,5)}); |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,3,1) |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2) |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: sibling=Point(2,beam:12) |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b,sibling],new(){[b.Key]=new(20,5),[sibling.Key]=new(20,5)}) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,a.Key,b.Key) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([b.Key]) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"FIRST-BEAM",true) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[sibling.Key],23,6) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.PreviewMeasurementReferenceCopy(a.Key,[sibling.Key])) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReferenceCopy(a.Key,[sibling.Key]) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(w.CaptureSession(),w.Context!,w.Points,w.ActiveOffsets,InsideField) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 100 | local-declaration | 지역 변수를 선언합니다: var restored=new CManualInspectionWorkspace(); |
| 100 | variable-initializer | 변수의 초기값을 지정합니다: restored=new CManualInspectionWorkspace() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>restored.PreviewMeasurementReferenceCopy(a.Key,[sibling.Key])) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.PreviewMeasurementReferenceCopy(a.Key,[sibling.Key]) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.CaptureSession().ConsumedMeasurementHistory.Any(x=>x.Key==sibling.Key&&w.CaptureSession().ConsumedMeasurementHistory.Any(y=>y.Key==b.Key&&y.Token==x.Token))) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.CaptureSession().ConsumedMeasurementHistory.Any(x=>x.Key==sibling.Key&&w.CaptureSession().ConsumedMeasurementHistory.Any(y=>y.Key==b.Key&&y.Token==x.Token)) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.CaptureSession() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession().ConsumedMeasurementHistory.Any(y=>y.Key==b.Key&&y.Token==x.Token) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunOffsetAccumulationChecks"]
 N0["L61 foreach"]
 M -->|포함| N0
 N1["L66 foreach"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Save` · L7–8

[tests/ManualInspection/OffsetAccumulationCases.cs:7–8](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/OffsetAccumulationCases.cs#L7-L8)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Save(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, string, bool) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT |
| 소속 타입 | source:tests/ManualInspection/OffsetAccumulationCases.cs:50:ClassDeclaration |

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
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(s,id,"synthetic current-B residual application") |
| 8 | local-declaration | 지역 변수를 선언합니다: var s=w.CreateApplySnapshot(manual); |
| 8 | return | 호출자에게 값 또는 제어를 반환합니다: return s; |
| 8 | variable-initializer | 변수의 초기값을 지정합니다: s=w.CreateApplySnapshot(manual) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Copy` · L9–10

[tests/ManualInspection/OffsetAccumulationCases.cs:9–10](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/OffsetAccumulationCases.cs#L9-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Copy(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, string, params string[]) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/OffsetAccumulationCases.cs:50:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| w | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace | None | False /  |
| source | string | None | False /  |
| targets | string[] | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 10 | w.PreviewMeasurementReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:772 |
| 10 | w.ConfirmMeasurementReferenceCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmMeasurementReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:847 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReferenceCopy(source,targets) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmMeasurementReferenceCopy(p,targets,"copy residual, not source final") |
| 10 | local-declaration | 지역 변수를 선언합니다: var p=w.PreviewMeasurementReferenceCopy(source,targets); |
| 10 | variable-initializer | 변수의 초기값을 지정합니다: p=w.PreviewMeasurementReferenceCopy(source,targets) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/tests/ManualInspection/OffsetAccumulationCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
