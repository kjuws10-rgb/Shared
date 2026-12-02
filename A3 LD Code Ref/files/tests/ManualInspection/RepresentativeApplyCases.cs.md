# tests/ManualInspection/RepresentativeApplyCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | 8691f1f8146b4debe431edcd0ba38178104f03d61531ddf232062689e212af8b |
| 파일 분류 | code |
| 원본 크기/행 | 11,438 bytes / 104 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/RepresentativeApplyCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../diagrams/files/d239abe0bcf454d08a6f.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 3–104 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunRepresentativeApplyChecks | MethodDeclaration | L5–103 | void Program.RunRepresentativeApplyChecks() |
| ManualSave | LocalFunctionStatement | L7–8 | void ManualSave(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, string) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunRepresentativeApplyChecks` · L5–103

[tests/ManualInspection/RepresentativeApplyCases.cs:5–103](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/RepresentativeApplyCases.cs#L5-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunRepresentativeApplyChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/RepresentativeApplyCases.cs:50:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 9 | Check | candidate | OverloadResolutionFailure |
| 11 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 11 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 12 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 12 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 12 | True | candidate | OverloadResolutionFailure |
| 13 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 13 | True | candidate | OverloadResolutionFailure |
| 13 | w.PreviewBulkCorrection([target.Key]).Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 13 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 14 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 14 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 14 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 14 | True | candidate | OverloadResolutionFailure |
| 15 | ManualSave | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | True | candidate | OverloadResolutionFailure |
| 15 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 15 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 15 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 17 | Check | candidate | OverloadResolutionFailure |
| 21 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 21 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 22 | True | candidate | OverloadResolutionFailure |
| 22 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 22 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | True | candidate | OverloadResolutionFailure |
| 24 | a.ResolveReferenceValue | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REFERENCE_VALUE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveReferenceValue(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:693 |
| 26 | Check | candidate | OverloadResolutionFailure |
| 28 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 28 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 28 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 28 | True | candidate | OverloadResolutionFailure |
| 28 | p.Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 29 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 29 | True | candidate | OverloadResolutionFailure |
| 29 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 29 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |
| 30 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 30 | True | candidate | OverloadResolutionFailure |
| 30 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 32 | Check | candidate | OverloadResolutionFailure |
| 34 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 34 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 34 | w.RecordOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:271 |
| 34 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 35 | True | candidate | OverloadResolutionFailure |
| 35 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 36 | ManualSave | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | True | candidate | OverloadResolutionFailure |
| 36 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 36 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 38 | Check | candidate | OverloadResolutionFailure |
| 40 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Throws | candidate | OverloadResolutionFailure |
| 40 | w.RecordOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:271 |
| 40 | Throws | candidate | OverloadResolutionFailure |
| 40 | w.RecordOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:271 |
| 41 | Throws | candidate | OverloadResolutionFailure |
| 41 | w.RecordOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:271 |
| 41 | True | candidate | OverloadResolutionFailure |
| 41 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 42 | w.RecordOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:271 |
| 42 | True | candidate | OverloadResolutionFailure |
| 42 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 42 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 42 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 43 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 43 | ManualSave | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | True | candidate | OverloadResolutionFailure |
| 43 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 43 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 45 | Check | candidate | OverloadResolutionFailure |
| 47 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | Throws | candidate | OverloadResolutionFailure |
| 47 | w.RecordOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:271 |
| 47 | True | candidate | OverloadResolutionFailure |
| 47 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 48 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Throws | candidate | OverloadResolutionFailure |
| 48 | w.RecordOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:271 |
| 50 | Check | candidate | OverloadResolutionFailure |
| 52 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 52 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 53 | True | candidate | OverloadResolutionFailure |
| 53 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 53 | Throws | candidate | OverloadResolutionFailure |
| 53 | w.ResolveReferenceValue | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REFERENCE_VALUE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveReferenceValue(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:693 |
| 53 | w.RecordOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:271 |
| 53 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 54 | True | candidate | OverloadResolutionFailure |
| 54 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 54 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 55 | f.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 55 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 55 | True | candidate | OverloadResolutionFailure |
| 55 | f.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 55 | ManualSave | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | Check | candidate | OverloadResolutionFailure |
| 59 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 59 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 59 | w.RecordOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:271 |
| 60 | True | candidate | OverloadResolutionFailure |
| 60 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 60 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 60 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 60 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 60 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 61 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 61 | f.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 61 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 61 | True | candidate | OverloadResolutionFailure |
| 63 | Check | candidate | OverloadResolutionFailure |
| 65 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 65 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | True | candidate | OverloadResolutionFailure |
| 65 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 65 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | w.RecordOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:271 |
| 65 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 65 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | True | candidate | OverloadResolutionFailure |
| 65 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 66 | w.RecordOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:271 |
| 66 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 66 | ManualSave | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | w.RecordOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:271 |
| 66 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | True | candidate | OverloadResolutionFailure |
| 66 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 66 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 66 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Check | candidate | OverloadResolutionFailure |
| 70 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | w.RecordOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:271 |
| 70 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 70 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 70 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | True | candidate | OverloadResolutionFailure |
| 70 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 70 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 70 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | w.History.Last | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY>.Last<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY>() |
| 71 | w.RecordOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:271 |
| 71 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 71 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | True | candidate | OverloadResolutionFailure |
| 71 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 71 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | True | candidate | OverloadResolutionFailure |
| 71 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 71 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 71 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | Check | candidate | OverloadResolutionFailure |
| 75 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | w.RecordOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:271 |
| 75 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 75 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 75 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | True | candidate | OverloadResolutionFailure |
| 75 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 75 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 76 | session.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 76 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | session.Points.Select(x=>x.Key==p.Key?p with{OperatorResult=p.OperatorResult! with{FinalOffset=new(99,1)}}:x).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 76 | session.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 76 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 77 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 77 | f.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 77 | True | candidate | OverloadResolutionFailure |
| 77 | Throws | candidate | OverloadResolutionFailure |
| 77 | f.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 79 | Check | candidate | OverloadResolutionFailure |
| 81 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | w.RecordOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:271 |
| 81 | w.RecordOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:271 |
| 81 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 81 | True | candidate | OverloadResolutionFailure |
| 81 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 81 | Throws | candidate | OverloadResolutionFailure |
| 81 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 83 | Check | candidate | OverloadResolutionFailure |
| 85 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 85 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 85 | w.RecordOperatorResults | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordOperatorResults(System.Collections.Generic.IEnumerable<string>, double?, double?, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:271 |
| 85 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 85 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 85 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | session.Points.Select(p=>p.Key==Key(2)?p with{Judge="OK",Source="OPERATOR",ErrorXUm=2,ErrorYUm=0,OperatorResult=source.OperatorResult}:p).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 86 | session.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 86 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 87 | f.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 87 | True | candidate | OverloadResolutionFailure |
| 87 | Throws | candidate | OverloadResolutionFailure |
| 87 | f.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 89 | Check | candidate | OverloadResolutionFailure |
| 91 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 92 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 92 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 92 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 93 | True | candidate | OverloadResolutionFailure |
| 93 | preview.Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 93 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 93 | True | candidate | OverloadResolutionFailure |
| 93 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 95 | Check | candidate | OverloadResolutionFailure |
| 97 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | w.ConfirmReferenceStateCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceStateCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:903 |
| 99 | w.PreviewReferenceStateCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceStateCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:884 |
| 100 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 100 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 100 | True | candidate | OverloadResolutionFailure |
| 100 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 101 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 101 | f.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 101 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 101 | True | candidate | OverloadResolutionFailure |
| 101 | f.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 101 | ManualSave | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("representative_saved_known_offset_copies_final_without_residual_and_remains_session_eligible",()=> { var source=Point(1,judge:"UNMEASURED") with{OriginalMeasurement=null,HasAppliedOffsetEvidence=true};var target=P… |
| 11 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 11 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=true |
| 11 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"UNMEASURED") |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,judge:"UNMEASURED") |
| 11 | local-declaration | 지역 변수를 선언합니다: var source=Point(1,judge:"UNMEASURED") with{OriginalMeasurement=null,HasAppliedOffsetEvidence=true}; |
| 11 | local-declaration | 지역 변수를 선언합니다: var target=Point(2,judge:"UNMEASURED") with{OriginalMeasurement=null}; |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: source=Point(1,judge:"UNMEASURED") with{OriginalMeasurement=null,HasAppliedOffsetEvidence=true} |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: target=Point(2,judge:"UNMEASURED") with{OriginalMeasurement=null} |
| 12 | assignment | 값을 대상에 대입합니다: [source.Key]=new(7,-3) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([source,target],new(){[source.Key]=new(7,-3)}) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[source.Key]=new(7,-3)} |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(7,-3) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(source.Key,[target.Key]) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(p.Judge=="OK"&&p.ErrorXUm is null&&p.ReferenceValueKind=="APPLIED_OFFSET") |
| 12 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([source,target],new(){[source.Key]=new(7,-3)}); |
| 12 | local-declaration | 지역 변수를 선언합니다: var p=w.PreviewReferenceCopy(source.Key,[target.Key]); |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([source,target],new(){[source.Key]=new(7,-3)}) |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: p=w.PreviewReferenceCopy(source.Key,[target.Key]) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(p,[target.Key],"known saved F") |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewBulkCorrection([target.Key]).Keys.SequenceEqual([target.Key])) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection([target.Key]).Keys.SequenceEqual([target.Key]) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection([target.Key]) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(w.CaptureSession(),Initial,w.Points,w.ActiveOffsets,InsideField) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.Context!.LineageValid) |
| 14 | local-declaration | 지역 변수를 선언합니다: var restored=new CManualInspectionWorkspace(); |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: restored=new CManualInspectionWorkspace() |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ManualSave(w,"STORED-F") |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[target.Key],7,-3) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(target.Key).OriginalMeasurement is null&&!w.GetPoint(target.Key).HasFiniteError&&w.PreviewBulkCorrection([target.Key]).Keys.Count==0) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(target.Key) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(target.Key) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection([target.Key]) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("representative_saved_known_but_ng_error_init_or_unassigned_never_auto_ok",()=> { foreach(var judge in new[]{"NG","ERROR"}) { var p=Point(1,judge:judge) with{Source="KEPT",HasAppliedOffsetEvidence=true};var w=Works… |
| 19 | foreach | 컬렉션 요소를 순회합니다: foreach (var judge in new[]{"NG","ERROR"}) |
| 21 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 21 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=true |
| 21 | assignment | 값을 대상에 대입합니다: [p.Key]=new(7,0) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:judge) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([p,Point(2)],new(){[p.Key]=new(7,0)}) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[p.Key]=new(7,0)} |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(7,0) |
| 21 | local-declaration | 지역 변수를 선언합니다: var p=Point(1,judge:judge) with{Source="KEPT",HasAppliedOffsetEvidence=true}; |
| 21 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([p,Point(2)],new(){[p.Key]=new(7,0)}); |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: p=Point(1,judge:judge) with{Source="KEPT",HasAppliedOffsetEvidence=true} |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([p,Point(2)],new(){[p.Key]=new(7,0)}) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewReferenceCopy(p.Key,[Key(2)]).Judge==judge) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(p.Key,[Key(2)]) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 24 | assignment | 값을 대상에 대입합니다: HeadNo=0 |
| 24 | assignment | 값을 대상에 대입합니다: Masked=true |
| 24 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=true |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"UNMEASURED") |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([head0,Point(2)]) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(a.ResolveReferenceValue(head0.Key).Judge=="UNMEASURED") |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: a.ResolveReferenceValue(head0.Key) |
| 24 | local-declaration | 지역 변수를 선언합니다: var head0=Point(1,judge:"UNMEASURED") with{HeadNo=0,Masked=true,HasAppliedOffsetEvidence=true}; |
| 24 | local-declaration | 지역 변수를 선언합니다: var a=Workspace([head0,Point(2)]); |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: head0=Point(1,judge:"UNMEASURED") with{HeadNo=0,Masked=true,HasAppliedOffsetEvidence=true} |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: a=Workspace([head0,Point(2)]) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("representative_numeric_exclusion_is_per_point_and_does_not_remove_field_or_shot_validation",()=> { var a=Point(1,1,0);var b=Point(2,31,0);var c=Point(3,1,0);var w=Workspace([a,b,c],new(){[c.Key]=new(200,0)});var p… |
| 28 | assignment | 값을 대상에 대입합니다: [c.Key]=new(200,0) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,1,0) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,31,0) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,1,0) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b,c],new(){[c.Key]=new(200,0)}) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[c.Key]=new(200,0)} |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(200,0) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(p.Keys.SequenceEqual([a.Key])&&p.ExcludedNumeric==2) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.Keys.SequenceEqual([a.Key]) |
| 28 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,1,0); |
| 28 | local-declaration | 지역 변수를 선언합니다: var b=Point(2,31,0); |
| 28 | local-declaration | 지역 변수를 선언합니다: var c=Point(3,1,0); |
| 28 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b,c],new(){[c.Key]=new(200,0)}); |
| 28 | local-declaration | 지역 변수를 선언합니다: var p=w.PreviewBulkCorrection(); |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,1,0) |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2,31,0) |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: c=Point(3,1,0) |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b,c],new(){[c.Key]=new(200,0)}) |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: p=w.PreviewBulkCorrection() |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate() |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"NUMERIC-SUBSET") |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],0,0) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[c.Key],200,0) |
| 30 | assignment | 값을 대상에 대입합니다: w=Workspace([a],evaluator:(_,_,_)=>new(false,"field protected")) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a],evaluator:(_,_,_)=>new(false,"field protected")) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(false,"field protected") |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("operator_ng_completion_preserves_raw_and_creates_separate_current_manual_result",()=> { var p=Point(1,4,-2,"NG");var w=Workspace([p],new(){[p.Key]=new(5,1)});var raw=p.OriginalMeasurement;w.RecordOperatorResults([… |
| 34 | assignment | 값을 대상에 대입합니다: [p.Key]=new(5,1) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,4,-2,"NG") |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([p],new(){[p.Key]=new(5,1)}) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[p.Key]=new(5,1)} |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(5,1) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordOperatorResults([p.Key],null,null,"operator verified surface") |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(p.Key) |
| 34 | local-declaration | 지역 변수를 선언합니다: var p=Point(1,4,-2,"NG"); |
| 34 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([p],new(){[p.Key]=new(5,1)}); |
| 34 | local-declaration | 지역 변수를 선언합니다: var raw=p.OriginalMeasurement; |
| 34 | local-declaration | 지역 변수를 선언합니다: var after=w.GetPoint(p.Key); |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: p=Point(1,4,-2,"NG") |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([p],new(){[p.Key]=new(5,1)}) |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: raw=p.OriginalMeasurement |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: after=w.GetPoint(p.Key) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(after.Judge=="OK"&&after.Source=="OPERATOR"&&after.OperatorResult is not null&&after.OriginalMeasurement==raw&&raw!.Judge=="NG"&&!after.IsDirectMeasurement) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(after.OperatorResult!.FinalOffset,9,-1) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ManualSave(w,"FORCED-NG") |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[p.Key],9,-1) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(p.Key).OriginalMeasurement==raw&&w.PreviewBulkCorrection().Keys.Count==0) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(p.Key) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("operator_missing_numbers_require_explicit_pair_and_real_manual_zero_does_not_create_camera_raw",()=> { var p=Point(1,judge:"UNMEASURED") with{OriginalMeasurement=null,IsMeasurementOffsetInitialized=true};var w=Wor… |
| 40 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 40 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"UNMEASURED") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([p]) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.RecordOperatorResults([p.Key],null,null,"missing")) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordOperatorResults([p.Key],null,null,"missing") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.RecordOperatorResults([p.Key],0,null,"partial")) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordOperatorResults([p.Key],0,null,"partial") |
| 40 | local-declaration | 지역 변수를 선언합니다: var p=Point(1,judge:"UNMEASURED") with{OriginalMeasurement=null,IsMeasurementOffsetInitialized=true}; |
| 40 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([p]); |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: p=Point(1,judge:"UNMEASURED") with{OriginalMeasurement=null,IsMeasurementOffsetInitialized=true} |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([p]) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.RecordOperatorResults([p.Key],double.NaN,0,"nan")) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordOperatorResults([p.Key],double.NaN,0,"nan") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(p.Key)==p) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(p.Key) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordOperatorResults([p.Key],0,0,"explicit zero") |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(p.Key).Judge=="OK"&&!w.GetPoint(p.Key).IsMeasurementOffsetInitialized&&w.GetPoint(p.Key).OriginalMeasurement is null) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(p.Key) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(p.Key) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(p.Key) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ManualSave(w,"MANUAL-ZERO") |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(p.Key).HasAppliedOffsetEvidence&&!w.GetPoint(p.Key).IsDirectMeasurement) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(p.Key) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(p.Key) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("operator_multiple_targets_preflight_is_atomic_and_masked_targets_are_rejected",()=> { var a=Point(1);var missing=Point(2,judge:"UNMEASURED") with{OriginalMeasurement=null};var w=Workspace([a,missing]);Throws(()=>w… |
| 47 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,judge:"UNMEASURED") |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,missing]) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.RecordOperatorResults([a.Key,missing.Key],null,null,"not partial")) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordOperatorResults([a.Key,missing.Key],null,null,"not partial") |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(a.Key)==a&&w.History.Count==0) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 47 | local-declaration | 지역 변수를 선언합니다: var a=Point(1); |
| 47 | local-declaration | 지역 변수를 선언합니다: var missing=Point(2,judge:"UNMEASURED") with{OriginalMeasurement=null}; |
| 47 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,missing]); |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1) |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: missing=Point(2,judge:"UNMEASURED") with{OriginalMeasurement=null} |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,missing]) |
| 48 | assignment | 값을 대상에 대입합니다: w=Workspace([a with{Masked=true}]) |
| 48 | assignment | 값을 대상에 대입합니다: Masked=true |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a with{Masked=true}]) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.RecordOperatorResults([a.Key],1,2,"masked")) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordOperatorResults([a.Key],1,2,"masked") |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("operator_unadopted_foreign_import_requires_explicit_operator_action_and_preserves_origin",()=> { var raw=Measurement(2,-1) with{RunId="OLD-RUN",CoordinateSignature="OLD-FRAME"};var p=Point(1,2,-1) with{Source="IMP… |
| 52 | assignment | 값을 대상에 대입합니다: RunId="OLD-RUN" |
| 52 | assignment | 값을 대상에 대입합니다: CoordinateSignature="OLD-FRAME" |
| 52 | assignment | 값을 대상에 대입합니다: Source="IMPORTED" |
| 52 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=raw |
| 52 | assignment | 값을 대상에 대입합니다: [p.Key]=new(5,0) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(2,-1) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,2,-1) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([p],new(){[p.Key]=new(5,0)}) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[p.Key]=new(5,0)} |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(5,0) |
| 52 | local-declaration | 지역 변수를 선언합니다: var raw=Measurement(2,-1) with{RunId="OLD-RUN",CoordinateSignature="OLD-FRAME"}; |
| 52 | local-declaration | 지역 변수를 선언합니다: var p=Point(1,2,-1) with{Source="IMPORTED",OriginalMeasurement=raw}; |
| 52 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([p],new(){[p.Key]=new(5,0)}); |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: raw=Measurement(2,-1) with{RunId="OLD-RUN",CoordinateSignature="OLD-FRAME"} |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: p=Point(1,2,-1) with{Source="IMPORTED",OriginalMeasurement=raw} |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([p],new(){[p.Key]=new(5,0)}) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewBulkCorrection().Keys.Count==0) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.ResolveReferenceValue(p.Key)) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ResolveReferenceValue(p.Key) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordOperatorResults([p.Key],null,null,"operator accepts displayed imported numbers") |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(p.Key) |
| 53 | local-declaration | 지역 변수를 선언합니다: var op=w.GetPoint(p.Key).OperatorResult!; |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: op=w.GetPoint(p.Key).OperatorResult! |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(op.RunId==Initial.RunId&&op.ObservedCoordinateSignature=="OLD-FRAME"&&op.OriginalSource=="IMPORTED"&&w.GetPoint(p.Key).OriginalMeasurement==raw) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(p.Key) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(op.FinalOffset,7,-1) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.RestoreSession(w.CaptureSession(),Initial,w.Points,w.ActiveOffsets,InsideField) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Context!.LineageValid) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.BuildBulkCandidate() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ManualSave(f,"IMPORTED-OPERATOR") |
| 55 | local-declaration | 지역 변수를 선언합니다: var f=new CManualInspectionWorkspace(); |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: f=new CManualInspectionWorkspace() |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("operator_saved_absolute_base_can_be_acknowledged_without_fabricating_residual",()=> { var p=Point(1,judge:"UNMEASURED") with{HasAppliedOffsetEvidence=true,OriginalMeasurement=null};var w=Workspace([p],new(){[p.Key… |
| 59 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=true |
| 59 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 59 | assignment | 값을 대상에 대입합니다: [p.Key]=new(7,-3) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"UNMEASURED") |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([p],new(){[p.Key]=new(7,-3)}) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[p.Key]=new(7,-3)} |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(7,-3) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordOperatorResults([p.Key],null,null,"known B approved") |
| 59 | local-declaration | 지역 변수를 선언합니다: var p=Point(1,judge:"UNMEASURED") with{HasAppliedOffsetEvidence=true,OriginalMeasurement=null}; |
| 59 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([p],new(){[p.Key]=new(7,-3)}); |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: p=Point(1,judge:"UNMEASURED") with{HasAppliedOffsetEvidence=true,OriginalMeasurement=null} |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([p],new(){[p.Key]=new(7,-3)}) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(p.Key).Judge=="OK"&&!w.GetPoint(p.Key).HasFiniteError&&w.GetPoint(p.Key).OperatorResult?.FinalOffset==new ST_MANUAL_OFFSET(7,-3)&&w.PreviewBulkCorrection().Keys.Count==0) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(p.Key) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(p.Key) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(p.Key) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(7,-3) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.RestoreSession(w.CaptureSession(),Initial,w.Points,w.ActiveOffsets,InsideField) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Context!.LineageValid) |
| 61 | local-declaration | 지역 변수를 선언합니다: var f=new CManualInspectionWorkspace(); |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: f=new CManualInspectionWorkspace() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("operator_consumed_raw_and_repeated_explicit_input_never_readds_old_residual",()=> { var w=Workspace([Point(1,3,0)]);w.BuildDirectCandidate([Key(1)]);True(w.ValidateCandidate(false).Ok);Apply(w,"RAW-SAVED");w.Recor… |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1,3,0)]) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,3,0) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"RAW-SAVED") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordOperatorResults([Key(1)],null,null,"ack old consumed raw") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.GetPoint(Key(1)).OperatorResult!.FinalOffset,3,0) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewBulkCorrection().Keys.Count==0) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 65 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Point(1,3,0)]); |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Point(1,3,0)]) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordOperatorResults([Key(1)],2,0,"new manual deviation") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ManualSave(w,"MANUAL-NEW") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],5,0) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordOperatorResults([Key(1)],2,0,"same typed values repeated") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewBulkCorrection().Keys.Count==0) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.GetPoint(Key(1)).OperatorResult!.FinalOffset,5,0) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("operator_result_new_measurement_and_init_clear_manual_metadata_but_keep_original_history",()=> { var w=Workspace();w.RecordOperatorResults([Key(1)],2,1,"manual");var op=w.GetPoint(Key(1)).OperatorResult;var raw=Me… |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordOperatorResults([Key(1)],2,1,"manual") |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1,1,raw:"NEW-ACTUAL") |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1),raw) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(1)).OperatorResult is null&&w.GetPoint(Key(1)).OriginalMeasurement==raw&&w.History.Last().Before.OperatorResult==op) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.History.Last() |
| 70 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 70 | local-declaration | 지역 변수를 선언합니다: var op=w.GetPoint(Key(1)).OperatorResult; |
| 70 | local-declaration | 지역 변수를 선언합니다: var raw=Measurement(1,1,raw:"NEW-ACTUAL"); |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: op=w.GetPoint(Key(1)).OperatorResult |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: raw=Measurement(1,1,raw:"NEW-ACTUAL") |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordOperatorResults([Key(1)],2,1,"manual again") |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([Key(1)]) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"INIT-AFTER-OPERATOR") |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(1)).OperatorResult is null&&w.GetPoint(Key(1)).OriginalMeasurement==raw) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("operator_result_is_copyable_frozen_and_cannot_be_laundered_after_session_tamper",()=> { var w=Workspace();w.RecordOperatorResults([Key(1)],2,1,"manual");var copy=w.PreviewReferenceCopy(Key(1),[Key(2)]);w.ConfirmRe… |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordOperatorResults([Key(1)],2,1,"manual") |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1),[Key(2)]) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(copy,[Key(2)],"copy operator final") |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(2)).ProxySource!.ReferenceValueKind=="OPERATOR") |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 75 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 75 | local-declaration | 지역 변수를 선언합니다: var copy=w.PreviewReferenceCopy(Key(1),[Key(2)]); |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: copy=w.PreviewReferenceCopy(Key(1),[Key(2)]) |
| 76 | assignment | 값을 대상에 대입합니다: Points=session.Points.Select(x=>x.Key==p.Key?p with{OperatorResult=p.OperatorResult! with{FinalOffset=new(99,1)}}:x).ToArray() |
| 76 | assignment | 값을 대상에 대입합니다: OperatorResult=p.OperatorResult! with{FinalOffset=new(99,1)} |
| 76 | assignment | 값을 대상에 대입합니다: FinalOffset=new(99,1) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Points.Single(p=>p.Key==Key(1)) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Points.Select(x=>x.Key==p.Key?p with{OperatorResult=p.OperatorResult! with{FinalOffset=new(99,1)}}:x).ToArray() |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Points.Select(x=>x.Key==p.Key?p with{OperatorResult=p.OperatorResult! with{FinalOffset=new(99,1)}}:x) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(99,1) |
| 76 | conditional-expression | 조건에 따라 결과식을 선택합니다: x.Key==p.Key?p with{OperatorResult=p.OperatorResult! with{FinalOffset=new(99,1)}}:x |
| 76 | local-declaration | 지역 변수를 선언합니다: var session=w.CaptureSession(); |
| 76 | local-declaration | 지역 변수를 선언합니다: var p=session.Points.Single(p=>p.Key==Key(1)); |
| 76 | local-declaration | 지역 변수를 선언합니다: var bad=session with{Points=session.Points.Select(x=>x.Key==p.Key?p with{OperatorResult=p.OperatorResult! with{FinalOffset=new(99,1)}}:x).ToArray()}; |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: session=w.CaptureSession() |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: p=session.Points.Single(p=>p.Key==Key(1)) |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: bad=session with{Points=session.Points.Select(x=>x.Key==p.Key?p with{OperatorResult=p.OperatorResult! with{FinalOffset=new(99,1)}}:x).ToArray()} |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.RestoreSession(bad,Initial,w.Points,w.ActiveOffsets,InsideField) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!f.Context!.LineageValid) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>f.BuildBulkCandidate()) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.BuildBulkCandidate() |
| 77 | local-declaration | 지역 변수를 선언합니다: var f=new CManualInspectionWorkspace(); |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: f=new CManualInspectionWorkspace() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("operator_shared_shot_conflict_remains_atomic_and_no_field_guard_is_bypassed",()=> { var a=Point(1);var b=Point(1,beam:12);var w=Workspace([a,b]);w.RecordOperatorResults([a.Key],1,0,"one");w.RecordOperatorResults([… |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,beam:12) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b]) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordOperatorResults([a.Key],1,0,"one") |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordOperatorResults([b.Key],2,0,"other") |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate() |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(true).Ok) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.CreateApplySnapshot(true)) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(true) |
| 81 | local-declaration | 지역 변수를 선언합니다: var a=Point(1); |
| 81 | local-declaration | 지역 변수를 선언합니다: var b=Point(1,beam:12); |
| 81 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b]); |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1) |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(1,beam:12) |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b]) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("operator_session_value_evidence_is_bound_to_the_exact_subject_point",()=> { var w=Workspace(values:new(){[Key(1)]=new(20,0)});w.RecordOperatorResults([Key(1)],2,0,"subject one");var session=w.CaptureSession();var … |
| 85 | assignment | 값을 대상에 대입합니다: [Key(1)]=new(20,0) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace(values:new(){[Key(1)]=new(20,0)}) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[Key(1)]=new(20,0)} |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(20,0) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordOperatorResults([Key(1)],2,0,"subject one") |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 85 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(values:new(){[Key(1)]=new(20,0)}); |
| 85 | local-declaration | 지역 변수를 선언합니다: var session=w.CaptureSession(); |
| 85 | local-declaration | 지역 변수를 선언합니다: var source=w.GetPoint(Key(1)); |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace(values:new(){[Key(1)]=new(20,0)}) |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: session=w.CaptureSession() |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: source=w.GetPoint(Key(1)) |
| 86 | assignment | 값을 대상에 대입합니다: Points=session.Points.Select(p=>p.Key==Key(2)?p with{Judge="OK",Source="OPERATOR",ErrorXUm=2,ErrorYUm=0,OperatorResult=source.OperatorResult}:p).ToArray() |
| 86 | assignment | 값을 대상에 대입합니다: Judge="OK" |
| 86 | assignment | 값을 대상에 대입합니다: Source="OPERATOR" |
| 86 | assignment | 값을 대상에 대입합니다: ErrorXUm=2 |
| 86 | assignment | 값을 대상에 대입합니다: ErrorYUm=0 |
| 86 | assignment | 값을 대상에 대입합니다: OperatorResult=source.OperatorResult |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Points.Select(p=>p.Key==Key(2)?p with{Judge="OK",Source="OPERATOR",ErrorXUm=2,ErrorYUm=0,OperatorResult=source.OperatorResult}:p).ToArray() |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Points.Select(p=>p.Key==Key(2)?p with{Judge="OK",Source="OPERATOR",ErrorXUm=2,ErrorYUm=0,OperatorResult=source.OperatorResult}:p) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 86 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key==Key(2)?p with{Judge="OK",Source="OPERATOR",ErrorXUm=2,ErrorYUm=0,OperatorResult=source.OperatorResult}:p |
| 86 | local-declaration | 지역 변수를 선언합니다: var moved=session with{Points=session.Points.Select(p=>p.Key==Key(2)?p with{Judge="OK",Source="OPERATOR",ErrorXUm=2,ErrorYUm=0,OperatorResult=source.OperatorResult}:p).ToArray()}; |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: moved=session with{Points=session.Points.Select(p=>p.Key==Key(2)?p with{Judge="OK",Source="OPERATOR",ErrorXUm=2,ErrorYUm=0,OperatorResult=source.OperatorResult}:p).ToArray()} |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.RestoreSession(moved,Initial,w.Points,w.ActiveOffsets,InsideField) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!f.Context!.LineageValid) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>f.BuildBulkCandidate()) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.BuildBulkCandidate() |
| 87 | local-declaration | 지역 변수를 선언합니다: var f=new CManualInspectionWorkspace(); |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: f=new CManualInspectionWorkspace() |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("representative_numeric_exclusion_checks_both_original_and_file_rounded_limits",()=> { var a=Point(1,30.0004,0);var b=Point(2,30,0);var c=Point(3,1,0);var d=Point(4,1,0); var w=Workspace([a,b,c,d],new(){[b.Key]=new… |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,30.0004,0) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,30,0) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,1,0) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(4,1,0) |
| 91 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,30.0004,0); |
| 91 | local-declaration | 지역 변수를 선언합니다: var b=Point(2,30,0); |
| 91 | local-declaration | 지역 변수를 선언합니다: var c=Point(3,1,0); |
| 91 | local-declaration | 지역 변수를 선언합니다: var d=Point(4,1,0); |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,30.0004,0) |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2,30,0) |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: c=Point(3,1,0) |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: d=Point(4,1,0) |
| 92 | assignment | 값을 대상에 대입합니다: [b.Key]=new(-.0004,0) |
| 92 | assignment | 값을 대상에 대입합니다: [c.Key]=new(199.0004,0) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b,c,d],new(){[b.Key]=new(-.0004,0),[c.Key]=new(199.0004,0)}) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[b.Key]=new(-.0004,0),[c.Key]=new(199.0004,0)} |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(-.0004,0) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(199.0004,0) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 92 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b,c,d],new(){[b.Key]=new(-.0004,0),[c.Key]=new(199.0004,0)}); |
| 92 | local-declaration | 지역 변수를 선언합니다: var preview=w.PreviewBulkCorrection(); |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b,c,d],new(){[b.Key]=new(-.0004,0),[c.Key]=new(199.0004,0)}) |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: preview=w.PreviewBulkCorrection() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(preview.ExcludedNumeric==3&&preview.Keys.SequenceEqual([d.Key])) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.Keys.SequenceEqual([d.Key]) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("representative_finite_copy_after_empty_copy_preserves_foreign_original_provenance",()=> { var raw=Measurement(1,2) with{RunId="FOREIGN-RUN",CoordinateSignature="FOREIGN-FRAME"}; var empty=Point(1,judge:"UNMEASURED… |
| 97 | assignment | 값을 대상에 대입합니다: RunId="FOREIGN-RUN" |
| 97 | assignment | 값을 대상에 대입합니다: CoordinateSignature="FOREIGN-FRAME" |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1,2) |
| 97 | local-declaration | 지역 변수를 선언합니다: var raw=Measurement(1,2) with{RunId="FOREIGN-RUN",CoordinateSignature="FOREIGN-FRAME"}; |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: raw=Measurement(1,2) with{RunId="FOREIGN-RUN",CoordinateSignature="FOREIGN-FRAME"} |
| 98 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 98 | assignment | 값을 대상에 대입합니다: Source="IMPORTED" |
| 98 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=raw |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"UNMEASURED") |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,1,2) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3) |
| 98 | local-declaration | 지역 변수를 선언합니다: var empty=Point(1,judge:"UNMEASURED") with{OriginalMeasurement=null}; |
| 98 | local-declaration | 지역 변수를 선언합니다: var target=Point(2,1,2) with{Source="IMPORTED",OriginalMeasurement=raw}; |
| 98 | local-declaration | 지역 변수를 선언합니다: var source=Point(3); |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: empty=Point(1,judge:"UNMEASURED") with{OriginalMeasurement=null} |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: target=Point(2,1,2) with{Source="IMPORTED",OriginalMeasurement=raw} |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: source=Point(3) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([empty,target,source]) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceStateCopy(w.PreviewReferenceStateCopy(empty.Key,[target.Key]),[target.Key],"clear state") |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceStateCopy(empty.Key,[target.Key]) |
| 99 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([empty,target,source]); |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([empty,target,source]) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(w.PreviewReferenceCopy(source.Key,[target.Key]),[target.Key],"new finite representative") |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(source.Key,[target.Key]) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(target.Key).ProxySource!.OriginalSource=="IMPORTED") |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(target.Key) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.RestoreSession(w.CaptureSession(),Initial,w.Points,w.ActiveOffsets,InsideField) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Context!.LineageValid&&f.GetPoint(target.Key).OriginalMeasurement==raw) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.GetPoint(target.Key) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ManualSave(f,"COPY-AFTER-STATE") |
| 101 | local-declaration | 지역 변수를 선언합니다: var f=new CManualInspectionWorkspace(); |
| 101 | variable-initializer | 변수의 초기값을 지정합니다: f=new CManualInspectionWorkspace() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunRepresentativeApplyChecks"]
 N0["L19 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ManualSave` · L7–8

[tests/ManualInspection/RepresentativeApplyCases.cs:7–8](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/RepresentativeApplyCases.cs#L7-L8)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void ManualSave(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, string) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/RepresentativeApplyCases.cs:50:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| w | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace | None | False /  |
| revision | string | None | False /  |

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
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(true).Ok) |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(true) |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(s,revision,"synthetic operator/proxy save") |
| 8 | local-declaration | 지역 변수를 선언합니다: var s=w.CreateApplySnapshot(true); |
| 8 | variable-initializer | 변수의 초기값을 지정합니다: s=w.CreateApplySnapshot(true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/tests/ManualInspection/RepresentativeApplyCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
