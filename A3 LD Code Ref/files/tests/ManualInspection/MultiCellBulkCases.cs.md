# tests/ManualInspection/MultiCellBulkCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 52fc9d313dd68ed224578c1738b355b8c4266eda0a4b04af8df89315c34f708d |
| 파일 분류 | code |
| 원본 크기/행 | 7,596 bytes / 82 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/MultiCellBulkCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../diagrams/files/1d034a13eea0c7a1d5cf.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 3–82 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunMultiCellBulkChecks | MethodDeclaration | L5–81 | void Program.RunMultiCellBulkChecks() |
| Preview | LocalFunctionStatement | L7–8 | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Preview(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, params int[]) |
| Save | LocalFunctionStatement | L9–13 | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Save(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, string, bool) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunMultiCellBulkChecks` · L5–81

[tests/ManualInspection/MultiCellBulkCases.cs:5–81](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/MultiCellBulkCases.cs#L5-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunMultiCellBulkChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/MultiCellBulkCases.cs:50:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | Check | candidate | OverloadResolutionFailure |
| 16 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 17 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 17 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 17 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 18 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 19 | Preview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | True | candidate | OverloadResolutionFailure |
| 19 | preview.Keys.ToHashSet().SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 19 | preview.Keys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 20 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 20 | True | candidate | OverloadResolutionFailure |
| 21 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | True | candidate | OverloadResolutionFailure |
| 22 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | True | candidate | OverloadResolutionFailure |
| 23 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 24 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 24 | w.CommitRestored | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitRestored(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1261 |
| 25 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | w.CreateRestoreNextSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestoreNextSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1227 |
| 26 | w.CommitRestored | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitRestored(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1261 |
| 27 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | True | candidate | OverloadResolutionFailure |
| 27 | Preview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | Check | candidate | OverloadResolutionFailure |
| 31 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Preview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | True | candidate | OverloadResolutionFailure |
| 34 | preview.Keys.ToHashSet().SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 34 | preview.Keys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 35 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 35 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | True | candidate | OverloadResolutionFailure |
| 36 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 37 | True | candidate | OverloadResolutionFailure |
| 37 | Preview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Preview(w,3).Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 37 | Preview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | Check | candidate | OverloadResolutionFailure |
| 41 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | w.SeedConsumedMeasurements | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SeedConsumedMeasurements(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1450 |
| 44 | new | resolved | System.Collections.Generic.KeyValuePair<string, string>.KeyValuePair(string, string) |
| 44 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 45 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 45 | Preview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | True | candidate | OverloadResolutionFailure |
| 46 | w.ActiveInitializedOffsetKeys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 46 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 47 | True | candidate | OverloadResolutionFailure |
| 47 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 47 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 47 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 48 | True | candidate | OverloadResolutionFailure |
| 48 | w.WasConsumed | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.WasConsumed(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1442 |
| 48 | w.CaptureSession().ConsumedMeasurementHistory.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT>.Count<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT, bool>) |
| 48 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 49 | True | candidate | OverloadResolutionFailure |
| 49 | Preview(w,4).Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 49 | Preview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Check | candidate | OverloadResolutionFailure |
| 55 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |
| 57 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 58 | Preview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | True | candidate | OverloadResolutionFailure |
| 58 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 58 | Throws | candidate | OverloadResolutionFailure |
| 58 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 59 | True | candidate | OverloadResolutionFailure |
| 59 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 60 | True | candidate | OverloadResolutionFailure |
| 63 | Check | candidate | OverloadResolutionFailure |
| 65 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 65 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 65 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 66 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 66 | Preview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | True | candidate | OverloadResolutionFailure |
| 66 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 66 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 67 | True | candidate | OverloadResolutionFailure |
| 67 | w.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1217 |
| 67 | True | candidate | OverloadResolutionFailure |
| 67 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 68 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Throws | candidate | OverloadResolutionFailure |
| 68 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 69 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | True | candidate | OverloadResolutionFailure |
| 69 | Preview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | Check | candidate | OverloadResolutionFailure |
| 73 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 74 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 74 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 74 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 74 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 75 | w.PreviewMeasurementReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:772 |
| 75 | w.ConfirmMeasurementReferenceCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmMeasurementReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:847 |
| 76 | w.BuildMeasurementReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildMeasurementReplacementCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:491 |
| 76 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | True | candidate | OverloadResolutionFailure |
| 78 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 78 | Preview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Throws | candidate | OverloadResolutionFailure |
| 79 | w.PreviewMeasurementReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:772 |
| 79 | Throws | candidate | OverloadResolutionFailure |
| 79 | w.PreviewMeasurementReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:772 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("multiple_selected_cells_commit_once_and_undo_redo_together_without_changing_other_cells",()=> { var a=Point(1,3,1,cell:1);var b=Point(1,-2,4,cell:3);var outside=Point(1,7,2,cell:2); var w=Workspace([a,b,outside],n… |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1,cell:1) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,-2,4,cell:3) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,7,2,cell:2) |
| 16 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,3,1,cell:1); |
| 16 | local-declaration | 지역 변수를 선언합니다: var b=Point(1,-2,4,cell:3); |
| 16 | local-declaration | 지역 변수를 선언합니다: var outside=Point(1,7,2,cell:2); |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,3,1,cell:1) |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(1,-2,4,cell:3) |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: outside=Point(1,7,2,cell:2) |
| 17 | assignment | 값을 대상에 대입합니다: [a.Key]=new(10,5) |
| 17 | assignment | 값을 대상에 대입합니다: [b.Key]=new(20,-5) |
| 17 | assignment | 값을 대상에 대입합니다: [outside.Key]=new(222,-7) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b,outside],new(){[a.Key]=new(10,5),[b.Key]=new(20,-5),[outside.Key]=new(222,-7)}) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(10,5),[b.Key]=new(20,-5),[outside.Key]=new(222,-7)} |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10,5) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,-5) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(222,-7) |
| 17 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b,outside],new(){[a.Key]=new(10,5),[b.Key]=new(20,-5),[outside.Key]=new(222,-7)}); |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b,outside],new(){[a.Key]=new(10,5),[b.Key]=new(20,-5),[outside.Key]=new(222,-7)}) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(outside.Key) |
| 18 | local-declaration | 지역 변수를 선언합니다: var outsideBefore=w.GetPoint(outside.Key); |
| 18 | local-declaration | 지역 변수를 선언합니다: var revisions=w.Revisions.Count; |
| 18 | local-declaration | 지역 변수를 선언합니다: var undo=w.UndoCount; |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: outsideBefore=w.GetPoint(outside.Key) |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: revisions=w.Revisions.Count |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: undo=w.UndoCount |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Preview(w,1,3) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(preview.Keys.ToHashSet().SetEquals([a.Key,b.Key])) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.Keys.ToHashSet().SetEquals([a.Key,b.Key]) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.Keys.ToHashSet() |
| 19 | local-declaration | 지역 변수를 선언합니다: var preview=Preview(w,1,3); |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: preview=Preview(w,1,3) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate(preview.Keys) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(candidate.Rows.Count==2&&candidate.ReplacementCellNo is null) |
| 20 | local-declaration | 지역 변수를 선언합니다: var candidate=w.BuildMeasurementReplacementCandidate(preview.Keys); |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: candidate=w.BuildMeasurementReplacementCandidate(preview.Keys) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"MULTI-CELL") |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(snapshot.ValuesByPointKey.Count==3&&snapshot.Rows.Count==2) |
| 21 | local-declaration | 지역 변수를 선언합니다: var snapshot=Save(w,"MULTI-CELL"); |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: snapshot=Save(w,"MULTI-CELL") |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],13,6) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],18,-1) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[outside.Key],222,-7) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(outside.Key)==outsideBefore&&w.Revisions.Count==revisions+1&&w.UndoCount==undo+1) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(outside.Key) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitRestored(previous,"MULTI-UNDO","one undo restores both Cells") |
| 24 | local-declaration | 지역 변수를 선언합니다: var previous=w.CreateRestorePreviousSnapshot(); |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: previous=w.CreateRestorePreviousSnapshot() |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],10,5) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],20,-5) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[outside.Key],222,-7) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestoreNextSnapshot() |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitRestored(next,"MULTI-REDO","one redo restores both Cells") |
| 26 | local-declaration | 지역 변수를 선언합니다: var next=w.CreateRestoreNextSnapshot(); |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: next=w.CreateRestoreNextSnapshot() |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],13,6) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],18,-1) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Preview(w,1,3).Keys.Count==0) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Preview(w,1,3) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("multi_cell_population_excludes_ng_empty_masked_and_numeric_rows_without_expanding_to_other_cells",()=> { var a=Point(1,3,1,cell:1);var b=Point(1,2,-1,cell:2);var ng=Point(2,9,9,"NG",cell:1); var empty=Point(2,judg… |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1,cell:1) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,2,-1,cell:2) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,9,9,"NG",cell:1) |
| 31 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,3,1,cell:1); |
| 31 | local-declaration | 지역 변수를 선언합니다: var b=Point(1,2,-1,cell:2); |
| 31 | local-declaration | 지역 변수를 선언합니다: var ng=Point(2,9,9,"NG",cell:1); |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,3,1,cell:1) |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(1,2,-1,cell:2) |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: ng=Point(2,9,9,"NG",cell:1) |
| 32 | assignment | 값을 대상에 대입합니다: Masked=true |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,judge:"UNMEASURED",cell:2) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,31,0,cell:2) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,cell:1) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,5,5,cell:3) |
| 32 | local-declaration | 지역 변수를 선언합니다: var empty=Point(2,judge:"UNMEASURED",cell:2); |
| 32 | local-declaration | 지역 변수를 선언합니다: var numeric=Point(3,31,0,cell:2); |
| 32 | local-declaration | 지역 변수를 선언합니다: var masked=Point(3,cell:1) with{Masked=true}; |
| 32 | local-declaration | 지역 변수를 선언합니다: var outside=Point(1,5,5,cell:3); |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: empty=Point(2,judge:"UNMEASURED",cell:2) |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: numeric=Point(3,31,0,cell:2) |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: masked=Point(3,cell:1) with{Masked=true} |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: outside=Point(1,5,5,cell:3) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b,ng,empty,numeric,masked,outside]) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Preview(w,1,2) |
| 33 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b,ng,empty,numeric,masked,outside]); |
| 33 | local-declaration | 지역 변수를 선언합니다: var preview=Preview(w,1,2); |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b,ng,empty,numeric,masked,outside]) |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: preview=Preview(w,1,2) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(preview.Total==6&&preview.Keys.ToHashSet().SetEquals([a.Key,b.Key])&&preview.ExcludedNg==1&&preview.ExcludedUnmeasured==1&&preview.ExcludedNumeric==1&&preview.ExcludedMasked==1) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.Keys.ToHashSet().SetEquals([a.Key,b.Key]) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.Keys.ToHashSet() |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate(preview.Keys) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"MULTI-ELIGIBLE") |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[point.Key],0,0) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(point.Key)==point) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(point.Key) |
| 36 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in new[]{ng,empty,numeric,masked,outside}) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Preview(w,1,2).Keys.Count==0&&Preview(w,3).Keys.SequenceEqual([outside.Key])) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Preview(w,1,2) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Preview(w,3).Keys.SequenceEqual([outside.Key]) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Preview(w,3) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("multi_cell_commit_preserves_unselected_initialized_and_real_zero_states_raw_and_consumed_ledger",()=> { var a=Point(1,3,0,cell:1);var b=Point(1,2,0,cell:2); var initialized=Point(1,judge:"UNMEASURED",cell:3) with{… |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,0,cell:1) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,2,0,cell:2) |
| 41 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,3,0,cell:1); |
| 41 | local-declaration | 지역 변수를 선언합니다: var b=Point(1,2,0,cell:2); |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,3,0,cell:1) |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(1,2,0,cell:2) |
| 42 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 42 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"UNMEASURED",cell:3) |
| 42 | local-declaration | 지역 변수를 선언합니다: var initialized=Point(1,judge:"UNMEASURED",cell:3) with{OriginalMeasurement=null,IsMeasurementOffsetInitialized=true}; |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: initialized=Point(1,judge:"UNMEASURED",cell:3) with{OriginalMeasurement=null,IsMeasurementOffsetInitialized=true} |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,0,0,cell:4) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b,initialized,realZero]) |
| 43 | local-declaration | 지역 변수를 선언합니다: var realZero=Point(1,0,0,cell:4); |
| 43 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b,initialized,realZero]); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: realZero=Point(1,0,0,cell:4) |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b,initialized,realZero]) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.SeedConsumedMeasurements([new(realZero.Key,"PREVIOUS-DURABLE-ZERO")]) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(realZero.Key,"PREVIOUS-DURABLE-ZERO") |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(realZero.Key) |
| 44 | local-declaration | 지역 변수를 선언합니다: var original=w.GetPoint(realZero.Key).OriginalMeasurement; |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: original=w.GetPoint(realZero.Key).OriginalMeasurement |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate(Preview(w,1,2).Keys) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Preview(w,1,2) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"MULTI-PRESERVE") |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ActiveInitializedOffsetKeys.Contains(initialized.OffsetKey)&&w.GetPoint(initialized.Key)==initialized) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ActiveInitializedOffsetKeys.Contains(initialized.OffsetKey) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(initialized.Key) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(realZero.Key)==realZero&&w.GetPoint(realZero.Key).OriginalMeasurement==original&&!w.GetPoint(realZero.Key).IsMeasurementOffsetInitialized) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(realZero.Key) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(realZero.Key) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(realZero.Key) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.WasConsumed(realZero.Key,"PREVIOUS-DURABLE-ZERO")&&w.CaptureSession().ConsumedMeasurementHistory.Count(x=>x.Key==realZero.Key)==1) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.WasConsumed(realZero.Key,"PREVIOUS-DURABLE-ZERO") |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession().ConsumedMeasurementHistory.Count(x=>x.Key==realZero.Key) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Preview(w,4).Keys.SequenceEqual([realZero.Key])) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Preview(w,4).Keys.SequenceEqual([realZero.Key]) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Preview(w,4) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[realZero.Key],0,0) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("multi_cell_shared_shot_conflict_or_field_error_rejects_the_whole_candidate_before_write",()=> { foreach(var fieldFailure in new[]{false,true}) { var a=Point(1,3,0,cell:1);var sibling=Point(1,fieldFailure?3:4,0,cel… |
| 53 | foreach | 컬렉션 요소를 순회합니다: foreach (var fieldFailure in new[]{false,true}) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,0,cell:1) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,fieldFailure?3:4,0,cell:1,beam:12) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,2,0,cell:2) |
| 55 | conditional-expression | 조건에 따라 결과식을 선택합니다: fieldFailure?3:4 |
| 55 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,3,0,cell:1); |
| 55 | local-declaration | 지역 변수를 선언합니다: var sibling=Point(1,fieldFailure?3:4,0,cell:1,beam:12); |
| 55 | local-declaration | 지역 변수를 선언합니다: var b=Point(1,2,0,cell:2); |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,3,0,cell:1) |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: sibling=Point(1,fieldFailure?3:4,0,cell:1,beam:12) |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(1,2,0,cell:2) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(!fieldFailure&#124;&#124;p.CellNo!=2,"synthetic Cell2 field failure") |
| 56 | local-declaration | 지역 변수를 선언합니다: ManualInspectionFieldEvaluator field=(p,_,_)=>new(!fieldFailure&#124;&#124;p.CellNo!=2,"synthetic Cell2 field failure"); |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: field=(p,_,_)=>new(!fieldFailure&#124;&#124;p.CellNo!=2,"synthetic Cell2 field failure") |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,sibling,b],evaluator:field) |
| 57 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,sibling,b],evaluator:field); |
| 57 | local-declaration | 지역 변수를 선언합니다: var active=w.ActiveOffsets; |
| 57 | local-declaration | 지역 변수를 선언합니다: var revisions=w.Revisions.Count; |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,sibling,b],evaluator:field) |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: active=w.ActiveOffsets |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: revisions=w.Revisions.Count |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate(Preview(w,1,2).Keys) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Preview(w,1,2) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.CreateApplySnapshot(false)) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.IsBusy&&w.Revisions.Count==revisions&&w.UndoCount==0&&w.CaptureSession().ConsumedMeasurementHistory.Count==0) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ActiveOffsets[pair.Key]==pair.Value) |
| 60 | foreach | 컬렉션 요소를 순회합니다: foreach (var pair in active) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("multi_cell_aborted_writer_keeps_both_cells_and_consumption_unchanged_until_one_successful_retry",()=> { var a=Point(1,3,1,cell:1);var b=Point(1,2,-1,cell:2);var w=Workspace([a,b],new(){[a.Key]=new(10,0),[b.Key]=ne… |
| 65 | assignment | 값을 대상에 대입합니다: [a.Key]=new(10,0) |
| 65 | assignment | 값을 대상에 대입합니다: [b.Key]=new(20,0) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1,cell:1) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,2,-1,cell:2) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b],new(){[a.Key]=new(10,0),[b.Key]=new(20,0)}) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[a.Key]=new(10,0),[b.Key]=new(20,0)} |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10,0) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,0) |
| 65 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,3,1,cell:1); |
| 65 | local-declaration | 지역 변수를 선언합니다: var b=Point(1,2,-1,cell:2); |
| 65 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b],new(){[a.Key]=new(10,0),[b.Key]=new(20,0)}); |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,3,1,cell:1) |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(1,2,-1,cell:2) |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b],new(){[a.Key]=new(10,0),[b.Key]=new(20,0)}) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate(Preview(w,1,2).Keys) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Preview(w,1,2) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 66 | local-declaration | 지역 변수를 선언합니다: var failed=w.CreateApplySnapshot(false); |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: failed=w.CreateApplySnapshot(false) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.IsBusy&&failed.Rows.Count==2) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.AbortApply(failed) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.IsBusy&&w.UndoCount==0&&w.CaptureSession().ConsumedMeasurementHistory.Count==0) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],10,0) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],20,0) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.CommitApplied(failed,"INVALID-LATE-COMMIT","aborted token")) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(failed,"INVALID-LATE-COMMIT","aborted token") |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"MULTI-RETRY") |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],13,1) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],22,-1) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.UndoCount==1&&Preview(w,1,2).ExcludedConsumed==2) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Preview(w,1,2) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("copied_residuals_across_selected_cells_are_added_once_and_share_duplicate_guards_with_sibling_beams",()=> { var source=Point(1,3,1,cell:3);var a=Point(1,9,2,"NG",cell:1);var sibling=Point(1,cell:1,beam:12);var b=P… |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,1,cell:3) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,9,2,"NG",cell:1) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,cell:1,beam:12) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,cell:2) |
| 73 | local-declaration | 지역 변수를 선언합니다: var source=Point(1,3,1,cell:3); |
| 73 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,9,2,"NG",cell:1); |
| 73 | local-declaration | 지역 변수를 선언합니다: var sibling=Point(1,cell:1,beam:12); |
| 73 | local-declaration | 지역 변수를 선언합니다: var b=Point(1,cell:2); |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: source=Point(1,3,1,cell:3) |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,9,2,"NG",cell:1) |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: sibling=Point(1,cell:1,beam:12) |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(1,cell:2) |
| 74 | assignment | 값을 대상에 대입합니다: [source.Key]=new(10,0) |
| 74 | assignment | 값을 대상에 대입합니다: [a.Key]=new(20,5) |
| 74 | assignment | 값을 대상에 대입합니다: [sibling.Key]=new(20,5) |
| 74 | assignment | 값을 대상에 대입합니다: [b.Key]=new(30,-5) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([source,a,sibling,b],new(){[source.Key]=new(10,0),[a.Key]=new(20,5),[sibling.Key]=new(20,5),[b.Key]=new(30,-5)}) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[source.Key]=new(10,0),[a.Key]=new(20,5),[sibling.Key]=new(20,5),[b.Key]=new(30,-5)} |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10,0) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,5) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,5) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(30,-5) |
| 74 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([source,a,sibling,b],new(){[source.Key]=new(10,0),[a.Key]=new(20,5),[sibling.Key]=new(20,5),[b.Key]=new(30,-5)}); |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([source,a,sibling,b],new(){[source.Key]=new(10,0),[a.Key]=new(20,5),[sibling.Key]=new(20,5),[b.Key]=new(30,-5)}) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReferenceCopy(source.Key,[a.Key,b.Key]) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmMeasurementReferenceCopy(copy,[a.Key,b.Key],"same residual for selected Cells") |
| 75 | local-declaration | 지역 변수를 선언합니다: var raw=a.OriginalMeasurement; |
| 75 | local-declaration | 지역 변수를 선언합니다: var copy=w.PreviewMeasurementReferenceCopy(source.Key,[a.Key,b.Key]); |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: raw=a.OriginalMeasurement |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: copy=w.PreviewMeasurementReferenceCopy(source.Key,[a.Key,b.Key]) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildMeasurementReplacementCandidate([a.Key,b.Key]) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"MULTI-COPY",true) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[source.Key],10,0) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],23,6) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[sibling.Key],23,6) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],33,-4) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(a.Key).OriginalMeasurement==raw&&raw!.Judge=="NG"&&Preview(w,1,2).Keys.Count==0) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Preview(w,1,2) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.PreviewMeasurementReferenceCopy(source.Key,[a.Key,b.Key])) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReferenceCopy(source.Key,[a.Key,b.Key]) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.PreviewMeasurementReferenceCopy(source.Key,[sibling.Key])) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReferenceCopy(source.Key,[sibling.Key]) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunMultiCellBulkChecks"]
 N0["L36 foreach"]
 M -->|포함| N0
 N1["L53 foreach"]
 M -->|포함| N1
 N2["L60 foreach"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Preview` · L7–8

[tests/ManualInspection/MultiCellBulkCases.cs:7–8](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/MultiCellBulkCases.cs#L7-L8)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Preview(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, params int[]) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW |
| 소속 타입 | source:tests/ManualInspection/MultiCellBulkCases.cs:50:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| w | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace | None | False /  |
| cells | int[] | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 8 | w.PreviewMeasurementReplacement | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewMeasurementReplacement(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:368 |
| 8 | w.Points.Where(p=>cells.Contains(p.CellNo)).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 8 | w.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 8 | cells.Contains | resolved | bool System.ReadOnlySpan<int>.Contains<int>(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewMeasurementReplacement(w.Points.Where(p=>cells.Contains(p.CellNo)).Select(p=>p.Key)) |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.Where(p=>cells.Contains(p.CellNo)).Select(p=>p.Key) |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.Where(p=>cells.Contains(p.CellNo)) |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Contains(p.CellNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Save` · L9–13

[tests/ManualInspection/MultiCellBulkCases.cs:9–13](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/MultiCellBulkCases.cs#L9-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Save(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, string, bool) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT |
| 소속 타입 | source:tests/ManualInspection/MultiCellBulkCases.cs:50:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| w | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace | None | False /  |
| revision | string | None | False /  |
| manual | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 11 | True | candidate | OverloadResolutionFailure |
| 11 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 11 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 12 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(manual).Ok) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(manual) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(manual) |
| 11 | local-declaration | 지역 변수를 선언합니다: var snapshot=w.CreateApplySnapshot(manual); |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: snapshot=w.CreateApplySnapshot(manual) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(snapshot,revision,"one synthetic writer transaction for selected Cells") |
| 12 | return | 호출자에게 값 또는 제어를 반환합니다: return snapshot; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/tests/ManualInspection/MultiCellBulkCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
