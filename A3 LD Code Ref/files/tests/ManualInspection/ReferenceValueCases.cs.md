# tests/ManualInspection/ReferenceValueCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 1ae1e0ec14397888be6f3d084c575f7c210c34af |
| 원본 SHA256 | 53508c9d5d1963d994f883f9f026e4696b5a07ebf98cd3d5ab5d4aad73356062 |
| 파일 분류 | code |
| 원본 크기/행 | 12,617 bytes / 151 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/ReferenceValueCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../diagrams/files/18d32ca1c27269fbe2bf.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 3–151 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunReferenceValueChecks | MethodDeclaration | L5–150 | void Program.RunReferenceValueChecks() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunReferenceValueChecks` · L5–150

[tests/ManualInspection/ReferenceValueCases.cs:5–150](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/ReferenceValueCases.cs#L5-L150)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunReferenceValueChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/ReferenceValueCases.cs:50:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 7 | Check | candidate | OverloadResolutionFailure |
| 9 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 10 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 10 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 10 | Throws | candidate | OverloadResolutionFailure |
| 10 | w.ResolveReferenceFinal | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveReferenceFinal(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:689 |
| 11 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | Throws | candidate | OverloadResolutionFailure |
| 12 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 12 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | Check | candidate | OverloadResolutionFailure |
| 16 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 17 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 17 | Throws | candidate | OverloadResolutionFailure |
| 17 | w.ResolveReferenceFinal | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveReferenceFinal(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:689 |
| 18 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 18 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 19 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 19 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | True | candidate | OverloadResolutionFailure |
| 20 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 22 | Check | candidate | OverloadResolutionFailure |
| 24 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 26 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 27 | True | candidate | OverloadResolutionFailure |
| 27 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 27 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 28 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 28 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 29 | True | candidate | OverloadResolutionFailure |
| 29 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 29 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | w.Candidate!.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 30 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 30 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 30 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 31 | True | candidate | OverloadResolutionFailure |
| 31 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 31 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 33 | Check | candidate | OverloadResolutionFailure |
| 35 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 35 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | True | candidate | OverloadResolutionFailure |
| 35 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 36 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 36 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | True | candidate | OverloadResolutionFailure |
| 36 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 38 | Check | candidate | OverloadResolutionFailure |
| 40 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Throws | candidate | OverloadResolutionFailure |
| 44 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 44 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | True | candidate | OverloadResolutionFailure |
| 45 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 45 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Check | candidate | OverloadResolutionFailure |
| 50 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 51 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Throws | candidate | OverloadResolutionFailure |
| 52 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 53 | Throws | candidate | OverloadResolutionFailure |
| 53 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 53 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Check | candidate | OverloadResolutionFailure |
| 57 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Throws | candidate | OverloadResolutionFailure |
| 58 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 58 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 59 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 60 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 60 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | True | candidate | OverloadResolutionFailure |
| 61 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 61 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | True | candidate | OverloadResolutionFailure |
| 62 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 64 | Check | candidate | OverloadResolutionFailure |
| 66 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 66 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 66 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 67 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 67 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 68 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 68 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 69 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | True | candidate | OverloadResolutionFailure |
| 70 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | Check | candidate | OverloadResolutionFailure |
| 75 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 76 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 76 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 77 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 77 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | True | candidate | OverloadResolutionFailure |
| 78 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 78 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 78 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 78 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | True | candidate | OverloadResolutionFailure |
| 79 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 81 | Check | candidate | OverloadResolutionFailure |
| 83 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 83 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 83 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 84 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Throws | candidate | OverloadResolutionFailure |
| 85 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 85 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Throws | candidate | OverloadResolutionFailure |
| 85 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 85 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | True | candidate | OverloadResolutionFailure |
| 86 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 86 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | Check | candidate | OverloadResolutionFailure |
| 90 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 90 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 90 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 91 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 91 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 91 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 92 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 92 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 93 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | True | candidate | OverloadResolutionFailure |
| 94 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | w.UndoReferenceCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.UndoReferenceCopy() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:855 |
| 95 | True | candidate | OverloadResolutionFailure |
| 95 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 95 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | Check | candidate | OverloadResolutionFailure |
| 99 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 99 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 99 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 100 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 100 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 101 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 101 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 102 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 102 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 103 | True | candidate | OverloadResolutionFailure |
| 103 | restored.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 103 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | True | candidate | OverloadResolutionFailure |
| 103 | restored.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 104 | restored.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 104 | restored.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 105 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | True | candidate | OverloadResolutionFailure |
| 105 | restored.PreviewBulkCorrection().Keys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 105 | restored.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 105 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | Check | candidate | OverloadResolutionFailure |
| 109 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 109 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 109 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 110 | saved.Points.Select(p=>p.Key==Key(2)?p with { ProxySource=p.ProxySource! with { FinalOffset=new(80,90) } }:p).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 110 | saved.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 110 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 111 | saved.Candidate.Rows.Select(r=>r.Key==Key(2)?r with { Final=new(80,90),Delta=new(80,90) }:r).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 111 | saved.Candidate.Rows.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>) |
| 111 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 111 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 112 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 112 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 113 | True | candidate | OverloadResolutionFailure |
| 113 | Throws | candidate | OverloadResolutionFailure |
| 113 | restored.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 113 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | Check | candidate | OverloadResolutionFailure |
| 117 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 117 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 117 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 118 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | saved.Points.Select(p=>p.Key==Key(2)?p with { ProxySource=change(p.ProxySource!) }:p).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 120 | saved.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 120 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | change | resolved · 동적 구현 선택 가능 | Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY, Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY>.Invoke(Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY) |
| 121 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 121 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 121 | True | candidate | OverloadResolutionFailure |
| 124 | Check | candidate | OverloadResolutionFailure |
| 126 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 127 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 127 | w.Points.Select(p=>p with { HasAppliedOffsetEvidence=true }).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 127 | w.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 128 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 128 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 129 | True | candidate | OverloadResolutionFailure |
| 129 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 129 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 129 | Throws | candidate | OverloadResolutionFailure |
| 129 | restored.ResolveReferenceFinal | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveReferenceFinal(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:689 |
| 129 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 130 | points.Select(p=>p with { HasAppliedOffsetEvidence=true }).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 130 | points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 131 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 131 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 131 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | restored.ResolveReferenceFinal | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveReferenceFinal(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:689 |
| 131 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 133 | Check | candidate | OverloadResolutionFailure |
| 135 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 135 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 135 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 135 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 135 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 135 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 135 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 136 | saved.Points.Select(p=>p.ProxySource is null?p:p with { ProxySource=p.ProxySource with { CopiedFromKey="",ReferenceValueKind="",ReferenceValueSource="",BasisRevisionId="",ReferenceValueProof="" } }).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 136 | saved.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 138 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 138 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 139 | True | candidate | OverloadResolutionFailure |
| 139 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 139 | restored.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 139 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 139 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 140 | restored.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 140 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 140 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 140 | Throws | candidate | OverloadResolutionFailure |
| 140 | restored.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 140 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 140 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 142 | Check | candidate | OverloadResolutionFailure |
| 144 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 145 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 145 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 145 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 145 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 145 | True | candidate | OverloadResolutionFailure |
| 145 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 145 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 146 | True | candidate | OverloadResolutionFailure |
| 146 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 146 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 146 | w.CommitRestored | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitRestored(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1261 |
| 147 | True | candidate | OverloadResolutionFailure |
| 147 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 147 | w.CreateRestoreNextSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestoreNextSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1227 |
| 147 | w.CommitRestored | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitRestored(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1261 |
| 148 | True | candidate | OverloadResolutionFailure |
| 148 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 148 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 7 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("reference_missing_zero_and_initialized_historic_raw_have_no_copy_value",()=> { var missing=Point(1,judge:"UNMEASURED") with { OriginalMeasurement=null }; var w=Workspace([missing,Point(2)]);Throws(()=>w.ResolveRef… |
| 9 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"UNMEASURED") |
| 9 | local-declaration | 지역 변수를 선언합니다: var missing=Point(1,judge:"UNMEASURED") with { OriginalMeasurement=null }; |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: missing=Point(1,judge:"UNMEASURED") with { OriginalMeasurement=null } |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([missing,Point(2)]) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.ResolveReferenceFinal(missing.Key)) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ResolveReferenceFinal(missing.Key) |
| 10 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([missing,Point(2)]); |
| 10 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([missing,Point(2)]) |
| 11 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 11 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=true |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 11 | local-declaration | 지역 변수를 선언합니다: var initialized=Point(1) with { IsMeasurementOffsetInitialized=true,HasAppliedOffsetEvidence=true }; |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: initialized=Point(1) with { IsMeasurementOffsetInitialized=true,HasAppliedOffsetEvidence=true } |
| 12 | assignment | 값을 대상에 대입합니다: w=Workspace([initialized,Point(2)]) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([initialized,Point(2)]) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.PreviewReferenceCopy(initialized.Key,[Key(2)])) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(initialized.Key,[Key(2)]) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("reference_numeric_base_requires_authoritative_stored_row_evidence",()=> { var source=Point(1,judge:"UNMEASURED") with { OriginalMeasurement=null }; var w=Workspace([source,Point(2)],new(){[source.Key]=new(7,-2)});… |
| 16 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"UNMEASURED") |
| 16 | local-declaration | 지역 변수를 선언합니다: var source=Point(1,judge:"UNMEASURED") with { OriginalMeasurement=null }; |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: source=Point(1,judge:"UNMEASURED") with { OriginalMeasurement=null } |
| 17 | assignment | 값을 대상에 대입합니다: [source.Key]=new(7,-2) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([source,Point(2)],new(){[source.Key]=new(7,-2)}) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[source.Key]=new(7,-2)} |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(7,-2) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.ResolveReferenceFinal(source.Key)) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ResolveReferenceFinal(source.Key) |
| 17 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([source,Point(2)],new(){[source.Key]=new(7,-2)}); |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([source,Point(2)],new(){[source.Key]=new(7,-2)}) |
| 18 | assignment | 값을 대상에 대입합니다: w=Workspace([source with { HasAppliedOffsetEvidence=true },Point(2)],new(){[source.Key]=new(7,-2)}) |
| 18 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=true |
| 18 | assignment | 값을 대상에 대입합니다: [source.Key]=new(7,-2) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([source with { HasAppliedOffsetEvidence=true },Point(2)],new(){[source.Key]=new(7,-2)}) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[source.Key]=new(7,-2)} |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(7,-2) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(source.Key,[Key(2)]) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(preview.Final,7,-2) |
| 19 | local-declaration | 지역 변수를 선언합니다: var preview=w.PreviewReferenceCopy(source.Key,[Key(2)]); |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: preview=w.PreviewReferenceCopy(source.Key,[Key(2)]) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(preview.Judge=="OK"&&preview.ErrorXUm is null&&preview.ReferenceValueKind=="APPLIED_OFFSET"&&w.GetPoint(source.Key).Judge=="UNMEASURED") |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(source.Key) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("reference_stored_zero_is_correction_known_without_inventing_camera_raw_or_zero_precision",()=> { var source=Point(1,judge:"UNMEASURED") with { OriginalMeasurement=null,HasAppliedOffsetEvidence=true }; var target=P… |
| 24 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 24 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=true |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"UNMEASURED") |
| 24 | local-declaration | 지역 변수를 선언합니다: var source=Point(1,judge:"UNMEASURED") with { OriginalMeasurement=null,HasAppliedOffsetEvidence=true }; |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: source=Point(1,judge:"UNMEASURED") with { OriginalMeasurement=null,HasAppliedOffsetEvidence=true } |
| 25 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,judge:"UNMEASURED") |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([source,target]) |
| 25 | local-declaration | 지역 변수를 선언합니다: var target=Point(2,judge:"UNMEASURED") with { OriginalMeasurement=null }; |
| 25 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([source,target]); |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: target=Point(2,judge:"UNMEASURED") with { OriginalMeasurement=null } |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([source,target]) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(source.Key,[target.Key]) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(preview,[target.Key],"stored zero snapshot") |
| 26 | local-declaration | 지역 변수를 선언합니다: var preview=w.PreviewReferenceCopy(source.Key,[target.Key]); |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: preview=w.PreviewReferenceCopy(source.Key,[target.Key]) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(target.Key) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(target.Key) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(target.Key).Judge=="OK"&&w.GetPoint(target.Key).ErrorXUm is null &&w.GetPoint(target.Key).OriginalMeasurement is null&&w.GetPoint(target.Key).ProxySource?.ReferenceValueKind=="APPLIED_OFFSET") |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(target.Key) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(target.Key) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(true).Ok) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.Candidate!.Rows.Single().Final,0,0) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Candidate!.Rows.Single() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(w.CaptureSession(),Initial,w.Points,w.ActiveOffsets,InsideField) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 30 | local-declaration | 지역 변수를 선언합니다: var restored=new CManualInspectionWorkspace(); |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: restored=new CManualInspectionWorkspace() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.Context!.LineageValid&&restored.GetPoint(target.Key).Judge=="OK"&&restored.GetPoint(target.Key).OriginalMeasurement is null) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(target.Key) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(target.Key) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("reference_invalid_candidate_validation_does_not_disqualify_valid_raw_value",()=> { var w=Workspace([Point(1,35,0),Point(2)]);w.BuildDirectCandidate([Key(1)]);True(!w.ValidateCandidate(false).Ok); Offset(w.PreviewR… |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1,35,0),Point(2)]) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,35,0) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 35 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Point(1,35,0),Point(2)]); |
| 35 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Point(1,35,0),Point(2)]) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.PreviewReferenceCopy(Key(1),[Key(2)]).Final,35,0) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1),[Key(2)]) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("reference_unadopted_import_mode_or_frame_never_becomes_manual_ok_anchor",()=> { foreach(var imported in new[]{Point(1) with { Source="IMPORTED",AdoptedFileMeasurement=null }, Point(1) with { Source="IMPORTED",Orig… |
| 40 | assignment | 값을 대상에 대입합니다: Source="IMPORTED" |
| 40 | assignment | 값을 대상에 대입합니다: AdoptedFileMeasurement=null |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 40 | foreach | 컬렉션 요소를 순회합니다: foreach (var imported in new[]{Point(1) with { Source="IMPORTED",AdoptedFileMeasurement=null }, Point(1) with { Source="IMPORTED",OriginalMeasurement=null }, Point(1) with { OriginalMeasurement=Point(1).OriginalMeasurement! with { |
| 41 | assignment | 값을 대상에 대입합니다: Source="IMPORTED" |
| 41 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 42 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=Point(1).OriginalMeasurement! with { CoordinateSignature="OTHER-FRAME" } |
| 42 | assignment | 값을 대상에 대입합니다: CoordinateSignature="OTHER-FRAME" |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([imported,Point(2)]) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.PreviewReferenceCopy(imported.Key,[Key(2)])) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(imported.Key,[Key(2)]) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 44 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([imported,Point(2)]); |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([imported,Point(2)]) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(2)).Source=="MEASURED"&&w.Candidate is null) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("reference_masked_point_can_supply_valid_value_but_cannot_be_a_device_target",()=> { var masked=Point(1) with { Masked=true };var w=Workspace([masked,Point(2)]); Offset(w.PreviewReferenceCopy(masked.Key,[Key(2)]).F… |
| 50 | assignment | 값을 대상에 대입합니다: Masked=true |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([masked,Point(2)]) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 50 | local-declaration | 지역 변수를 선언합니다: var masked=Point(1) with { Masked=true }; |
| 50 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([masked,Point(2)]); |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: masked=Point(1) with { Masked=true } |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([masked,Point(2)]) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.PreviewReferenceCopy(masked.Key,[Key(2)]).Final,3,-2) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(masked.Key,[Key(2)]) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[masked.Key])) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[masked.Key]) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.RecordMeasurement(masked.Key,Measurement(1,1))) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(masked.Key,Measurement(1,1)) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1,1) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("unassigned_head_has_no_camera_reference_but_explicit_design_base_remains_unknown",()=> { var unassigned=Point(1) with { HeadNo=0,Masked=true };var w=Workspace([unassigned,Point(2)]); Throws(()=>w.PreviewReferenceC… |
| 57 | assignment | 값을 대상에 대입합니다: HeadNo=0 |
| 57 | assignment | 값을 대상에 대입합니다: Masked=true |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([unassigned,Point(2)]) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 57 | local-declaration | 지역 변수를 선언합니다: var unassigned=Point(1) with { HeadNo=0,Masked=true }; |
| 57 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([unassigned,Point(2)]); |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: unassigned=Point(1) with { HeadNo=0,Masked=true } |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([unassigned,Point(2)]) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.PreviewReferenceCopy(unassigned.Key,[Key(2)])) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(unassigned.Key,[Key(2)]) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 59 | assignment | 값을 대상에 대입합니다: w=Workspace([unassigned with { HasAppliedOffsetEvidence=true },Point(2)],new(){[unassigned.Key]=new(7,-2)}) |
| 59 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=true |
| 59 | assignment | 값을 대상에 대입합니다: [unassigned.Key]=new(7,-2) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([unassigned with { HasAppliedOffsetEvidence=true },Point(2)],new(){[unassigned.Key]=new(7,-2)}) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[unassigned.Key]=new(7,-2)} |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(7,-2) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(unassigned.Key,[Key(2)]) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(preview.Final,7,-2) |
| 60 | local-declaration | 지역 변수를 선언합니다: var preview=w.PreviewReferenceCopy(unassigned.Key,[Key(2)]); |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: preview=w.PreviewReferenceCopy(unassigned.Key,[Key(2)]) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(preview.Judge=="UNMEASURED"&&preview.ErrorXUm is null) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(preview,[Key(2)],"known design base only") |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(true).Ok) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("proxy_reference_is_flattened_and_keeps_frozen_final_after_root_remeasurement",()=> { var w=Workspace();w.ConfirmReferenceCopy(w.PreviewReferenceCopy(Key(1),[Key(2)]),[Key(2)],"first copy"); var captured=w.GetPoint… |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(w.PreviewReferenceCopy(Key(1),[Key(2)]),[Key(2)],"first copy") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1),[Key(2)]) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 66 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1),Measurement(9,7,raw:"ROOT-NEW")) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(9,7,raw:"ROOT-NEW") |
| 67 | local-declaration | 지역 변수를 선언합니다: var captured=w.GetPoint(Key(2)).ProxySource!; |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: captured=w.GetPoint(Key(2)).ProxySource! |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(2),[Key(3)]) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(second,[Key(3)],"copy snapshot again") |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 68 | local-declaration | 지역 변수를 선언합니다: var second=w.PreviewReferenceCopy(Key(2),[Key(3)]); |
| 68 | variable-initializer | 변수의 초기값을 지정합니다: second=w.PreviewReferenceCopy(Key(2),[Key(3)]) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(3)) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 69 | local-declaration | 지역 변수를 선언합니다: var copied=w.GetPoint(Key(3)).ProxySource!; |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: copied=w.GetPoint(Key(3)).ProxySource! |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(copied.FinalOffset,3,-2) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(copied.ReferenceKey==Key(1)&&copied.CopiedFromKey==Key(2) &&copied.ReferenceMeasurementToken==captured.ReferenceMeasurementToken&&copied.ReferenceValueProof.Length>0) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("proxy_reference_ng_state_and_nullable_target_original_are_preserved",()=> { var w=Workspace([Point(1,2,-3,"NG"),Point(2),Point(3,judge:"UNMEASURED") with { OriginalMeasurement=null }]); w.ConfirmReferenceCopy(w.Pr… |
| 75 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1,2,-3,"NG"),Point(2),Point(3,judge:"UNMEASURED") with { OriginalMeasurement=null }]) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,2,-3,"NG") |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,judge:"UNMEASURED") |
| 75 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Point(1,2,-3,"NG"),Point(2),Point(3,judge:"UNMEASURED") with { OriginalMeasurement=null }]); |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Point(1,2,-3,"NG"),Point(2),Point(3,judge:"UNMEASURED") with { OriginalMeasurement=null }]) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(w.PreviewReferenceCopy(Key(1),[Key(2)]),[Key(2)],"NG copy") |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1),[Key(2)]) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(w.PreviewReferenceCopy(Key(2),[Key(3)]),[Key(3)],"NG snapshot copy") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(2),[Key(3)]) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(3)).Judge=="NG"&&w.GetPoint(Key(3)).ErrorXUm==2&&w.GetPoint(Key(3)).OriginalMeasurement is null) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(3)) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(3)) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(3)) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(true).Ok) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("proxy_root_target_or_self_rejects_before_any_other_target_is_changed",()=> { var w=Workspace();w.ConfirmReferenceCopy(w.PreviewReferenceCopy(Key(1),[Key(2)]),[Key(2)],"first copy"); var before=w.GetPoint(Key(3));v… |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(w.PreviewReferenceCopy(Key(1),[Key(2)]),[Key(2)],"first copy") |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1),[Key(2)]) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 83 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(3)) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 84 | local-declaration | 지역 변수를 선언합니다: var before=w.GetPoint(Key(3)); |
| 84 | local-declaration | 지역 변수를 선언합니다: var candidate=w.Candidate; |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: before=w.GetPoint(Key(3)) |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: candidate=w.Candidate |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.PreviewReferenceCopy(Key(2),[Key(1),Key(3)])) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(2),[Key(1),Key(3)]) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.PreviewReferenceCopy(Key(2),[Key(2)])) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(2),[Key(2)]) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(3))==before&&w.Candidate==candidate) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(3)) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("proxy_reverse_historical_copy_is_allowed_and_undo_restores_frozen_metadata",()=> { var w=Workspace();w.ConfirmReferenceCopy(w.PreviewReferenceCopy(Key(1),[Key(2)]),[Key(2)],"A to B"); w.ConfirmReferenceCopy(w.Prev… |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(w.PreviewReferenceCopy(Key(1),[Key(2)]),[Key(2)],"A to B") |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1),[Key(2)]) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 90 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(w.PreviewReferenceCopy(Key(2),[Key(3)]),[Key(3)],"B to C") |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(2),[Key(3)]) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 91 | local-declaration | 지역 변수를 선언합니다: var before=w.GetPoint(Key(2)); |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: before=w.GetPoint(Key(2)) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(w.PreviewReferenceCopy(Key(3),[Key(2)]),[Key(2)],"C back to B snapshot") |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(3),[Key(2)]) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(after.ProxySource!.FinalOffset,3,-2) |
| 93 | local-declaration | 지역 변수를 선언합니다: var after=w.GetPoint(Key(2)); |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: after=w.GetPoint(Key(2)) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(after.ProxySource.ReferenceKey==Key(1)&&after.ProxySource.CopiedFromKey==Key(3)) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.UndoReferenceCopy() |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(2))==before) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("proxy_reverse_copy_session_and_apply_do_not_add_frozen_final_twice",()=> { var w=Workspace();w.ConfirmReferenceCopy(w.PreviewReferenceCopy(Key(1),[Key(2)]),[Key(2)],"A B"); w.ConfirmReferenceCopy(w.PreviewReferenc… |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(w.PreviewReferenceCopy(Key(1),[Key(2)]),[Key(2)],"A B") |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1),[Key(2)]) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 99 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(w.PreviewReferenceCopy(Key(2),[Key(3)]),[Key(3)],"B C") |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(2),[Key(3)]) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(w.PreviewReferenceCopy(Key(3),[Key(2)]),[Key(2)],"C B") |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(3),[Key(2)]) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(w.CaptureSession(),Initial,w.Points,w.ActiveOffsets,InsideField) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 102 | local-declaration | 지역 변수를 선언합니다: var restored=new CManualInspectionWorkspace(); |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: restored=new CManualInspectionWorkspace() |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.Context!.LineageValid) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.BuildDirectCandidate([Key(2)]) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.ValidateCandidate(true).Ok) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.ValidateCandidate(true) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.CreateApplySnapshot(true) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.CommitApplied(snapshot,"REF-APPLY","apply frozen F") |
| 104 | local-declaration | 지역 변수를 선언합니다: var snapshot=restored.CreateApplySnapshot(true); |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: snapshot=restored.CreateApplySnapshot(true) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(restored.ActiveOffsets[Key(2)],3,-2) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!restored.PreviewBulkCorrection().Keys.Contains(Key(2))) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.PreviewBulkCorrection().Keys.Contains(Key(2)) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.PreviewBulkCorrection() |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("proxy_session_final_tampering_cannot_be_laundered_as_a_new_reference",()=> { var w=Workspace();w.ConfirmReferenceCopy(w.PreviewReferenceCopy(Key(1),[Key(2)]),[Key(2)],"copy");var saved=w.CaptureSession(); saved=sa… |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(w.PreviewReferenceCopy(Key(1),[Key(2)]),[Key(2)],"copy") |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1),[Key(2)]) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 109 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 109 | local-declaration | 지역 변수를 선언합니다: var saved=w.CaptureSession(); |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: saved=w.CaptureSession() |
| 110 | assignment | 값을 대상에 대입합니다: Points=saved.Points.Select(p=>p.Key==Key(2)?p with { ProxySource=p.ProxySource! with { FinalOffset=new(80,90) } }:p).ToArray() |
| 110 | assignment | 값을 대상에 대입합니다: ProxySource=p.ProxySource! with { FinalOffset=new(80,90) } |
| 110 | assignment | 값을 대상에 대입합니다: FinalOffset=new(80,90) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Points.Select(p=>p.Key==Key(2)?p with { ProxySource=p.ProxySource! with { FinalOffset=new(80,90) } }:p).ToArray() |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Points.Select(p=>p.Key==Key(2)?p with { ProxySource=p.ProxySource! with { FinalOffset=new(80,90) } }:p) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(80,90) |
| 110 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key==Key(2)?p with { ProxySource=p.ProxySource! with { FinalOffset=new(80,90) } }:p |
| 110 | assignment | 값을 대상에 대입합니다: saved=saved with { Points=saved.Points.Select(p=>p.Key==Key(2)?p with { ProxySource=p.ProxySource! with { FinalOffset=new(80,90) } }:p).ToArray(), Candidate=saved.Candidate! with { Rows=saved.Candidate.Rows.Select(r=>r.Key==Key(2) |
| 111 | assignment | 값을 대상에 대입합니다: Candidate=saved.Candidate! with { Rows=saved.Candidate.Rows.Select(r=>r.Key==Key(2)?r with { Final=new(80,90),Delta=new(80,90) }:r).ToArray() } |
| 111 | assignment | 값을 대상에 대입합니다: Rows=saved.Candidate.Rows.Select(r=>r.Key==Key(2)?r with { Final=new(80,90),Delta=new(80,90) }:r).ToArray() |
| 111 | assignment | 값을 대상에 대입합니다: Final=new(80,90) |
| 111 | assignment | 값을 대상에 대입합니다: Delta=new(80,90) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Candidate.Rows.Select(r=>r.Key==Key(2)?r with { Final=new(80,90),Delta=new(80,90) }:r).ToArray() |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Candidate.Rows.Select(r=>r.Key==Key(2)?r with { Final=new(80,90),Delta=new(80,90) }:r) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(80,90) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(80,90) |
| 111 | conditional-expression | 조건에 따라 결과식을 선택합니다: r.Key==Key(2)?r with { Final=new(80,90),Delta=new(80,90) }:r |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(saved,Initial,w.Points,w.ActiveOffsets,InsideField) |
| 112 | local-declaration | 지역 변수를 선언합니다: var restored=new CManualInspectionWorkspace(); |
| 112 | variable-initializer | 변수의 초기값을 지정합니다: restored=new CManualInspectionWorkspace() |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!restored.Context!.LineageValid) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>restored.PreviewReferenceCopy(Key(2),[Key(3)])) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.PreviewReferenceCopy(Key(2),[Key(3)]) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("proxy_session_unknown_value_kind_or_root_cycle_invalidates_lineage",()=> { var w=Workspace();w.ConfirmReferenceCopy(w.PreviewReferenceCopy(Key(1),[Key(2)]),[Key(2)],"copy");var saved=w.CaptureSession(); foreach(va… |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(w.PreviewReferenceCopy(Key(1),[Key(2)]),[Key(2)],"copy") |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1),[Key(2)]) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 117 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 117 | local-declaration | 지역 변수를 선언합니다: var saved=w.CaptureSession(); |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: saved=w.CaptureSession() |
| 118 | assignment | 값을 대상에 대입합니다: ReferenceValueKind="UNPROVEN" |
| 118 | assignment | 값을 대상에 대입합니다: ReferenceKey=Key(2) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 118 | foreach | 컬렉션 요소를 순회합니다: foreach (var change in new Func<ST_MANUAL_PROXY,ST_MANUAL_PROXY>[] {p=>p with { ReferenceValueKind="UNPROVEN" },p=>p with { ReferenceKey=Key(2) }}) |
| 120 | assignment | 값을 대상에 대입합니다: Points=saved.Points.Select(p=>p.Key==Key(2)?p with { ProxySource=change(p.ProxySource!) }:p).ToArray() |
| 120 | assignment | 값을 대상에 대입합니다: ProxySource=change(p.ProxySource!) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Points.Select(p=>p.Key==Key(2)?p with { ProxySource=change(p.ProxySource!) }:p).ToArray() |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Points.Select(p=>p.Key==Key(2)?p with { ProxySource=change(p.ProxySource!) }:p) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: change(p.ProxySource!) |
| 120 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key==Key(2)?p with { ProxySource=change(p.ProxySource!) }:p |
| 120 | local-declaration | 지역 변수를 선언합니다: var tampered=saved with { Points=saved.Points.Select(p=>p.Key==Key(2)?p with { ProxySource=change(p.ProxySource!) }:p).ToArray() }; |
| 120 | variable-initializer | 변수의 초기값을 지정합니다: tampered=saved with { Points=saved.Points.Select(p=>p.Key==Key(2)?p with { ProxySource=change(p.ProxySource!) }:p).ToArray() } |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(tampered,Initial,w.Points,w.ActiveOffsets,InsideField) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!restored.Context!.LineageValid) |
| 121 | local-declaration | 지역 변수를 선언합니다: var restored=new CManualInspectionWorkspace(); |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: restored=new CManualInspectionWorkspace() |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("session_claimed_base_evidence_is_replaced_by_the_real_expected_source",()=> { var points=new[]{Point(1,judge:"UNMEASURED") with { OriginalMeasurement=null },Point(2)};var w=Workspace(points); var saved=w.CaptureSe… |
| 126 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"UNMEASURED") |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace(points) |
| 126 | local-declaration | 지역 변수를 선언합니다: var points=new[]{Point(1,judge:"UNMEASURED") with { OriginalMeasurement=null },Point(2)}; |
| 126 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(points); |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: points=new[]{Point(1,judge:"UNMEASURED") with { OriginalMeasurement=null },Point(2)} |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace(points) |
| 127 | assignment | 값을 대상에 대입합니다: Points=w.Points.Select(p=>p with { HasAppliedOffsetEvidence=true }).ToArray() |
| 127 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=true |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.Select(p=>p with { HasAppliedOffsetEvidence=true }).ToArray() |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.Select(p=>p with { HasAppliedOffsetEvidence=true }) |
| 127 | local-declaration | 지역 변수를 선언합니다: var saved=w.CaptureSession() with { Points=w.Points.Select(p=>p with { HasAppliedOffsetEvidence=true }).ToArray() }; |
| 127 | variable-initializer | 변수의 초기값을 지정합니다: saved=w.CaptureSession() with { Points=w.Points.Select(p=>p with { HasAppliedOffsetEvidence=true }).ToArray() } |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(saved,Initial,points,w.ActiveOffsets,InsideField) |
| 128 | local-declaration | 지역 변수를 선언합니다: var restored=new CManualInspectionWorkspace(); |
| 128 | variable-initializer | 변수의 초기값을 지정합니다: restored=new CManualInspectionWorkspace() |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!restored.GetPoint(Key(1)).HasAppliedOffsetEvidence) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(Key(1)) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>restored.ResolveReferenceFinal(Key(1))) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.ResolveReferenceFinal(Key(1)) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 130 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=true |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(p=>p with { HasAppliedOffsetEvidence=true }).ToArray() |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(p=>p with { HasAppliedOffsetEvidence=true }) |
| 130 | local-declaration | 지역 변수를 선언합니다: var actual=points.Select(p=>p with { HasAppliedOffsetEvidence=true }).ToArray(); |
| 130 | variable-initializer | 변수의 초기값을 지정합니다: actual=points.Select(p=>p with { HasAppliedOffsetEvidence=true }).ToArray() |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(w.CaptureSession(),Initial,actual,w.ActiveOffsets,InsideField) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(restored.ResolveReferenceFinal(Key(1)),0,0) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.ResolveReferenceFinal(Key(1)) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("legacy_proxy_metadata_can_be_referenced_only_with_matching_root_or_real_stored_base",()=> { var w=Workspace();w.ConfirmReferenceCopy(w.PreviewReferenceCopy(Key(1),[Key(2)]),[Key(2)],"old format");var saved=w.Captu… |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(w.PreviewReferenceCopy(Key(1),[Key(2)]),[Key(2)],"old format") |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1),[Key(2)]) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 135 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 135 | local-declaration | 지역 변수를 선언합니다: var saved=w.CaptureSession(); |
| 135 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 135 | variable-initializer | 변수의 초기값을 지정합니다: saved=w.CaptureSession() |
| 136 | assignment | 값을 대상에 대입합니다: saved=saved with { Points=saved.Points.Select(p=>p.ProxySource is null?p:p with { ProxySource=p.ProxySource with { CopiedFromKey="",ReferenceValueKind="",ReferenceValueSource="",BasisRevisionId="",ReferenceValueProof="" } }).ToArr |
| 136 | assignment | 값을 대상에 대입합니다: Points=saved.Points.Select(p=>p.ProxySource is null?p:p with { ProxySource=p.ProxySource with { CopiedFromKey="",ReferenceValueKind="",ReferenceValueSource="",BasisRevisionId="",ReferenceValueProof="" } }).ToArray() |
| 136 | assignment | 값을 대상에 대입합니다: ProxySource=p.ProxySource with { CopiedFromKey="",ReferenceValueKind="",ReferenceValueSource="",BasisRevisionId="",ReferenceValueProof="" } |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Points.Select(p=>p.ProxySource is null?p:p with { ProxySource=p.ProxySource with { CopiedFromKey="",ReferenceValueKind="",ReferenceValueSource="",BasisRevisionId="",ReferenceValueProof="" } }).ToArray() |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Points.Select(p=>p.ProxySource is null?p:p with { ProxySource=p.ProxySource with { CopiedFromKey="",ReferenceValueKind="",ReferenceValueSource="",BasisRevisionId="",ReferenceValueProof="" } }) |
| 136 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.ProxySource is null?p:p with { ProxySource=p.ProxySource with { CopiedFromKey="",ReferenceValueKind="",ReferenceValueSource="",BasisRevisionId="",ReferenceValueProof="" } } |
| 137 | assignment | 값을 대상에 대입합니다: CopiedFromKey="" |
| 137 | assignment | 값을 대상에 대입합니다: ReferenceValueKind="" |
| 137 | assignment | 값을 대상에 대입합니다: ReferenceValueSource="" |
| 137 | assignment | 값을 대상에 대입합니다: BasisRevisionId="" |
| 137 | assignment | 값을 대상에 대입합니다: ReferenceValueProof="" |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(saved,Initial,w.Points,w.ActiveOffsets,InsideField) |
| 138 | local-declaration | 지역 변수를 선언합니다: var restored=new CManualInspectionWorkspace(); |
| 138 | variable-initializer | 변수의 초기값을 지정합니다: restored=new CManualInspectionWorkspace() |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.Context!.LineageValid) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(restored.PreviewReferenceCopy(Key(2),[Key(3)]).Final,3,-2) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.PreviewReferenceCopy(Key(2),[Key(3)]) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RecordMeasurement(Key(1),Measurement(12,9,raw:"CHANGED")) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(12,9,raw:"CHANGED") |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>restored.PreviewReferenceCopy(Key(2),[Key(3)])) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.PreviewReferenceCopy(Key(2),[Key(3)]) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("saved_measurement_init_undo_redo_keep_authoritative_base_evidence_separate",()=> { var point=Point(1) with { IsMeasurementOffsetInitialized=true,Judge="UNMEASURED",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=n… |
| 144 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 144 | assignment | 값을 대상에 대입합니다: Judge="UNMEASURED" |
| 144 | assignment | 값을 대상에 대입합니다: ErrorXUm=null |
| 144 | assignment | 값을 대상에 대입합니다: ErrorYUm=null |
| 144 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 144 | local-declaration | 지역 변수를 선언합니다: var point=Point(1) with { IsMeasurementOffsetInitialized=true,Judge="UNMEASURED",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null }; |
| 144 | variable-initializer | 변수의 초기값을 지정합니다: point=Point(1) with { IsMeasurementOffsetInitialized=true,Judge="UNMEASURED",ErrorXUm=null,ErrorYUm=null,OriginalMeasurement=null } |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([point]) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(point.Key,Measurement(0,0,raw:"TRUE-ZERO")) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(0,0,raw:"TRUE-ZERO") |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([point.Key]) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"REF-ZERO") |
| 145 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([point]); |
| 145 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([point]) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(point.Key).HasAppliedOffsetEvidence) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(point.Key) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitRestored(undo,"REF-UNDO","restore empty") |
| 146 | local-declaration | 지역 변수를 선언합니다: var undo=w.CreateRestorePreviousSnapshot(); |
| 146 | variable-initializer | 변수의 초기값을 지정합니다: undo=w.CreateRestorePreviousSnapshot() |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.GetPoint(point.Key).HasAppliedOffsetEvidence) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(point.Key) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestoreNextSnapshot() |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitRestored(redo,"REF-REDO","restore real zero") |
| 147 | local-declaration | 지역 변수를 선언합니다: var redo=w.CreateRestoreNextSnapshot(); |
| 147 | variable-initializer | 변수의 초기값을 지정합니다: redo=w.CreateRestoreNextSnapshot() |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(point.Key).HasAppliedOffsetEvidence&&!w.GetPoint(point.Key).IsMeasurementOffsetInitialized) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(point.Key) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(point.Key) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunReferenceValueChecks"]
 N0["L40 foreach"]
 M -->|포함| N0
 N1["L118 foreach"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/tests/ManualInspection/ReferenceValueCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
