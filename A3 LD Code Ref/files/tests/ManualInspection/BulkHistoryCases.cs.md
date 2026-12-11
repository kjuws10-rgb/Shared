# tests/ManualInspection/BulkHistoryCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | ebf4a40510fa1fd7b263acb4d7183620a8893c716fd1a9058195f9927c78b8ab |
| 파일 분류 | code |
| 원본 크기/행 | 18,628 bytes / 214 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BulkHistoryCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../diagrams/files/cd6f759f8f57efea3901.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 4–214 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunBulkHistoryChecks | MethodDeclaration | L6–213 | void Program.RunBulkHistoryChecks() |
| FreshApply | LocalFunctionStatement | L8–12 | void FreshApply(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, int, double, double) |
| Undo | LocalFunctionStatement | L13–14 | void Undo(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, string) |
| Redo | LocalFunctionStatement | L15–16 | void Redo(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, string) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunBulkHistoryChecks` · L6–213

[tests/ManualInspection/BulkHistoryCases.cs:6–213](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BulkHistoryCases.cs#L6-L213)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunBulkHistoryChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BulkHistoryCases.cs:75:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 18 | Check | candidate | OverloadResolutionFailure |
| 20 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 21 | True | candidate | OverloadResolutionFailure |
| 21 | preview.Keys.ToHashSet().SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 21 | preview.Keys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 22 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 22 | True | candidate | OverloadResolutionFailure |
| 22 | c.Rows.Select(r=>r.Key).ToHashSet().SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 22 | c.Rows.Select(r=>r.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 22 | c.Rows.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, string>) |
| 23 | True | candidate | OverloadResolutionFailure |
| 23 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 23 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Check | candidate | OverloadResolutionFailure |
| 27 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 29 | True | candidate | OverloadResolutionFailure |
| 29 | p.Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 30 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 30 | True | candidate | OverloadResolutionFailure |
| 30 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 30 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | True | candidate | OverloadResolutionFailure |
| 31 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 31 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 31 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Check | candidate | OverloadResolutionFailure |
| 35 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | True | candidate | OverloadResolutionFailure |
| 36 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 36 | Throws | candidate | OverloadResolutionFailure |
| 36 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 36 | True | candidate | OverloadResolutionFailure |
| 38 | Check | candidate | OverloadResolutionFailure |
| 40 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | True | candidate | OverloadResolutionFailure |
| 41 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 41 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 41 | Throws | candidate | OverloadResolutionFailure |
| 41 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 42 | True | candidate | OverloadResolutionFailure |
| 44 | Check | candidate | OverloadResolutionFailure |
| 46 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 46 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 46 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 47 | True | candidate | OverloadResolutionFailure |
| 47 | p.Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 48 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 48 | True | candidate | OverloadResolutionFailure |
| 48 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 48 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | True | candidate | OverloadResolutionFailure |
| 49 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 49 | Throws | candidate | OverloadResolutionFailure |
| 49 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 51 | Check | candidate | OverloadResolutionFailure |
| 53 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | True | candidate | OverloadResolutionFailure |
| 55 | w.PreviewBulkCorrection().Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 55 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 55 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 55 | True | candidate | OverloadResolutionFailure |
| 55 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 57 | Check | candidate | OverloadResolutionFailure |
| 59 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 59 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 60 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 61 | True | candidate | OverloadResolutionFailure |
| 61 | p.Keys.ToHashSet().SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 61 | p.Keys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 61 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 61 | True | candidate | OverloadResolutionFailure |
| 61 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 61 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 63 | Check | candidate | OverloadResolutionFailure |
| 65 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 66 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 66 | True | candidate | OverloadResolutionFailure |
| 66 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 66 | Throws | candidate | OverloadResolutionFailure |
| 66 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 67 | True | candidate | OverloadResolutionFailure |
| 67 | w.ActiveOffsets.Values.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, bool>) |
| 69 | Check | candidate | OverloadResolutionFailure |
| 71 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 71 | True | candidate | OverloadResolutionFailure |
| 71 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 71 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | True | candidate | OverloadResolutionFailure |
| 74 | Check | candidate | OverloadResolutionFailure |
| 76 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 77 | w.Load | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.Load(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:79 |
| 77 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 77 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 78 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 78 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 79 | True | candidate | OverloadResolutionFailure |
| 79 | w.PreviewBulkCorrection().Keys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 79 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 79 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 79 | True | candidate | OverloadResolutionFailure |
| 79 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 79 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 79 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 80 | True | candidate | OverloadResolutionFailure |
| 80 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 80 | w.ActiveInitializedOffsetKeys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 80 | Undo | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | True | candidate | OverloadResolutionFailure |
| 81 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 81 | Redo | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | True | candidate | OverloadResolutionFailure |
| 81 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 81 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | Check | candidate | OverloadResolutionFailure |
| 85 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 86 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 86 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 87 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 87 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 88 | True | candidate | OverloadResolutionFailure |
| 88 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 88 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 89 | restored.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 89 | True | candidate | OverloadResolutionFailure |
| 89 | restored.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 91 | Check | candidate | OverloadResolutionFailure |
| 93 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 94 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 95 | True | candidate | OverloadResolutionFailure |
| 95 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 95 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 96 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 96 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 96 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 97 | True | candidate | OverloadResolutionFailure |
| 97 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 97 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 98 | restored.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 98 | True | candidate | OverloadResolutionFailure |
| 98 | restored.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 100 | Check | candidate | OverloadResolutionFailure |
| 102 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | FreshApply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | True | candidate | OverloadResolutionFailure |
| 103 | Undo | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | Undo | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | True | candidate | OverloadResolutionFailure |
| 104 | Redo | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Redo | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | True | candidate | OverloadResolutionFailure |
| 107 | Check | candidate | OverloadResolutionFailure |
| 109 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | FreshApply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | True | candidate | OverloadResolutionFailure |
| 110 | Undo | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | True | candidate | OverloadResolutionFailure |
| 112 | Throws | candidate | OverloadResolutionFailure |
| 112 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 112 | Redo | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | True | candidate | OverloadResolutionFailure |
| 113 | Throws | candidate | OverloadResolutionFailure |
| 113 | w.CreateRestoreNextSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestoreNextSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1227 |
| 115 | Check | candidate | OverloadResolutionFailure |
| 117 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | FreshApply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | FreshApply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 118 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 118 | True | candidate | OverloadResolutionFailure |
| 118 | w.AbortRestore | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortRestore(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1298 |
| 118 | True | candidate | OverloadResolutionFailure |
| 118 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 119 | Undo | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 119 | w.CreateRestoreNextSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestoreNextSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1227 |
| 119 | w.AbortRestore | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortRestore(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1298 |
| 119 | True | candidate | OverloadResolutionFailure |
| 119 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 119 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | Check | candidate | OverloadResolutionFailure |
| 123 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 123 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 123 | FreshApply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 123 | Undo | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 123 | Undo | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | FreshApply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | True | candidate | OverloadResolutionFailure |
| 124 | Throws | candidate | OverloadResolutionFailure |
| 124 | w.CreateRestoreNextSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestoreNextSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1227 |
| 125 | Undo | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | Redo | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 127 | Check | candidate | OverloadResolutionFailure |
| 129 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 129 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 129 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 129 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 129 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 129 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 129 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 129 | Undo | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 130 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 130 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 130 | True | candidate | OverloadResolutionFailure |
| 130 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 130 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 130 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 130 | True | candidate | OverloadResolutionFailure |
| 130 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 132 | Check | candidate | OverloadResolutionFailure |
| 134 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 134 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 134 | FreshApply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 134 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 134 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 134 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 135 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 135 | True | candidate | OverloadResolutionFailure |
| 135 | u.ConsumedMeasurements.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.ContainsKey(string) |
| 135 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 135 | w.CommitRestored | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitRestored(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1261 |
| 136 | True | candidate | OverloadResolutionFailure |
| 136 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 136 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 136 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 136 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 136 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 137 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 137 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 137 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 137 | True | candidate | OverloadResolutionFailure |
| 137 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 139 | Check | candidate | OverloadResolutionFailure |
| 141 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 141 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 141 | FreshApply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 141 | Undo | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 142 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION>(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, System.Text.Json.JsonSerializerOptions?) |
| 142 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 142 | JsonSerializer.Deserialize<ST_MANUAL_SESSION> | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION? System.Text.Json.JsonSerializer.Deserialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION>(string, System.Text.Json.JsonSerializerOptions?) |
| 142 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 143 | copy.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 143 | True | candidate | OverloadResolutionFailure |
| 143 | Redo | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 145 | Check | candidate | OverloadResolutionFailure |
| 147 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 147 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 147 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 147 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 147 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 148 | True | candidate | OverloadResolutionFailure |
| 148 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 148 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 148 | FreshApply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 148 | True | candidate | OverloadResolutionFailure |
| 148 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 148 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 149 | Undo | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 149 | True | candidate | OverloadResolutionFailure |
| 149 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 149 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 149 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 149 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 149 | Redo | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | True | candidate | OverloadResolutionFailure |
| 150 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 150 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 152 | Check | candidate | OverloadResolutionFailure |
| 154 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 154 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 154 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 154 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 154 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 154 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 155 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 155 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 155 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 156 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 156 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 156 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 156 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 157 | True | candidate | OverloadResolutionFailure |
| 157 | undo.InitializedOffsetKeys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 157 | undo.InitializationOffsetKeys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 157 | undo.ConsumedMeasurements.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.ContainsKey(string) |
| 158 | w.CommitRestored | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitRestored(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1261 |
| 159 | True | candidate | OverloadResolutionFailure |
| 159 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 159 | w.PreviewBulkCorrection().Keys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 159 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 161 | Check | candidate | OverloadResolutionFailure |
| 163 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 163 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 163 | FreshApply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 163 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 164 | w.Load | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.Load(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:79 |
| 165 | True | candidate | OverloadResolutionFailure |
| 165 | Throws | candidate | OverloadResolutionFailure |
| 165 | w.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 165 | True | candidate | OverloadResolutionFailure |
| 167 | Check | candidate | OverloadResolutionFailure |
| 169 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 169 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 169 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 170 | w.Load | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.Load(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:79 |
| 170 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 171 | True | candidate | OverloadResolutionFailure |
| 171 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 171 | w.ActiveInitializedOffsetKeys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 172 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 172 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 172 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 172 | Undo | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 173 | True | candidate | OverloadResolutionFailure |
| 173 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 173 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 173 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 175 | Check | candidate | OverloadResolutionFailure |
| 177 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 177 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 177 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 177 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 178 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 178 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 178 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 178 | Undo | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 179 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 180 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 180 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 180 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 181 | True | candidate | OverloadResolutionFailure |
| 181 | Redo | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 181 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 183 | Check | candidate | OverloadResolutionFailure |
| 185 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 185 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 185 | FreshApply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 185 | FreshApply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 185 | Undo | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 186 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 186 | w.UpdateContext | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.UpdateContext(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:229 |
| 187 | True | candidate | OverloadResolutionFailure |
| 187 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 187 | Throws | candidate | OverloadResolutionFailure |
| 187 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 187 | Throws | candidate | OverloadResolutionFailure |
| 187 | w.CreateRestoreNextSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestoreNextSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1227 |
| 189 | Check | candidate | OverloadResolutionFailure |
| 191 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 191 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 191 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 191 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION>(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, System.Text.Json.JsonSerializerOptions?) |
| 192 | Throws | candidate | OverloadResolutionFailure |
| 192 | w.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 192 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 192 | w.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 193 | True | candidate | OverloadResolutionFailure |
| 193 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION>(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, System.Text.Json.JsonSerializerOptions?) |
| 193 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 195 | Check | candidate | OverloadResolutionFailure |
| 197 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 197 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 197 | FreshApply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 197 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 198 | Throws | candidate | OverloadResolutionFailure |
| 198 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 198 | Throws | candidate | OverloadResolutionFailure |
| 198 | w.CreateRestoreNextSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestoreNextSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1227 |
| 198 | Throws | candidate | OverloadResolutionFailure |
| 198 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 198 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 198 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 199 | w.AbortRestore | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortRestore(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1298 |
| 199 | True | candidate | OverloadResolutionFailure |
| 201 | Check | candidate | OverloadResolutionFailure |
| 203 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 203 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 203 | FreshApply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 203 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 203 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION>(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, System.Text.Json.JsonSerializerOptions?) |
| 206 | System.Text.Json.Nodes.JsonNode.Parse(text)!.AsObject | resolved | System.Text.Json.Nodes.JsonObject System.Text.Json.Nodes.JsonNode.AsObject() |
| 206 | System.Text.Json.Nodes.JsonNode.Parse | resolved | System.Text.Json.Nodes.JsonNode? System.Text.Json.Nodes.JsonNode.Parse(string, System.Text.Json.Nodes.JsonNodeOptions?, System.Text.Json.JsonDocumentOptions) |
| 206 | System.Text.Json.Nodes.JsonNode.Parse | resolved | System.Text.Json.Nodes.JsonNode? System.Text.Json.Nodes.JsonNode.Parse(string, System.Text.Json.Nodes.JsonNodeOptions?, System.Text.Json.JsonDocumentOptions) |
| 207 | JsonSerializer.Deserialize<ST_MANUAL_SESSION> | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION? System.Text.Json.JsonSerializer.Deserialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION>(string, System.Text.Json.JsonSerializerOptions?) |
| 207 | node.ToJsonString | resolved | string System.Text.Json.Nodes.JsonNode.ToJsonString(System.Text.Json.JsonSerializerOptions?) |
| 207 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION>(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, System.Text.Json.JsonSerializerOptions?) |
| 207 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 208 | Throws | candidate | OverloadResolutionFailure |
| 208 | w.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 208 | True | candidate | OverloadResolutionFailure |
| 208 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION>(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, System.Text.Json.JsonSerializerOptions?) |
| 208 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 210 | System.Text.Json.Nodes.JsonNode.Parse(text)!.AsObject | resolved | System.Text.Json.Nodes.JsonObject System.Text.Json.Nodes.JsonNode.AsObject() |
| 210 | System.Text.Json.Nodes.JsonNode.Parse | resolved | System.Text.Json.Nodes.JsonNode? System.Text.Json.Nodes.JsonNode.Parse(string, System.Text.Json.Nodes.JsonNodeOptions?, System.Text.Json.JsonDocumentOptions) |
| 211 | Throws | candidate | OverloadResolutionFailure |
| 211 | w.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 211 | JsonSerializer.Deserialize<ST_MANUAL_SESSION> | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION? System.Text.Json.JsonSerializer.Deserialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION>(string, System.Text.Json.JsonSerializerOptions?) |
| 211 | root.ToJsonString | resolved | string System.Text.Json.Nodes.JsonNode.ToJsonString(System.Text.Json.JsonSerializerOptions?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_whole_model_collects_valid_points_from_all_cells_and_heads",()=> { var a=Point(1,x:1,y:2);var b=Point(2,x:-1,y:3,cell:2,head:8);var w=Workspace([a,b]); var preview=w.PreviewBulkCorrection();True(preview.Total… |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,x:1,y:2) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,x:-1,y:3,cell:2,head:8) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b]) |
| 20 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,x:1,y:2); |
| 20 | local-declaration | 지역 변수를 선언합니다: var b=Point(2,x:-1,y:3,cell:2,head:8); |
| 20 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b]); |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,x:1,y:2) |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2,x:-1,y:3,cell:2,head:8) |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b]) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(preview.Total==2&&preview.Keys.ToHashSet().SetEquals([a.Key,b.Key])) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.Keys.ToHashSet().SetEquals([a.Key,b.Key]) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.Keys.ToHashSet() |
| 21 | local-declaration | 지역 변수를 선언합니다: var preview=w.PreviewBulkCorrection(); |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: preview=w.PreviewBulkCorrection() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Rows.Select(r=>r.Key).ToHashSet().SetEquals([a.Key,b.Key])) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Rows.Select(r=>r.Key).ToHashSet().SetEquals([a.Key,b.Key]) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Rows.Select(r=>r.Key).ToHashSet() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Rows.Select(r=>r.Key) |
| 22 | local-declaration | 지역 변수를 선언합니다: var c=w.BuildBulkCandidate(); |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: c=w.BuildBulkCandidate() |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"ALL-CELLS") |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],1,2) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],-1,3) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_excludes_ng_masked_unmeasured_but_keeps_real_measured_zero",()=> { var zero=Point(1,0,0);var ng=Point(2,1,1,"NG");var masked=Point(3) with{Masked=true};var empty=Point(4,judge:"UNMEASURED"); var w=Workspace([… |
| 27 | assignment | 값을 대상에 대입합니다: Masked=true |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,0,0) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,1,1,"NG") |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(4,judge:"UNMEASURED") |
| 27 | local-declaration | 지역 변수를 선언합니다: var zero=Point(1,0,0); |
| 27 | local-declaration | 지역 변수를 선언합니다: var ng=Point(2,1,1,"NG"); |
| 27 | local-declaration | 지역 변수를 선언합니다: var masked=Point(3) with{Masked=true}; |
| 27 | local-declaration | 지역 변수를 선언합니다: var empty=Point(4,judge:"UNMEASURED"); |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: zero=Point(1,0,0) |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: ng=Point(2,1,1,"NG") |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: masked=Point(3) with{Masked=true} |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: empty=Point(4,judge:"UNMEASURED") |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([zero,ng,masked,empty]) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 28 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([zero,ng,masked,empty]); |
| 28 | local-declaration | 지역 변수를 선언합니다: var p=w.PreviewBulkCorrection(); |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([zero,ng,masked,empty]) |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: p=w.PreviewBulkCorrection() |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(p.Keys.SequenceEqual([zero.Key])&&p.ExcludedNg==1&&p.ExcludedMasked==1&&p.ExcludedUnmeasured==1) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.Keys.SequenceEqual([zero.Key]) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"ZERO-REAL") |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.GetPoint(zero.Key).IsMeasurementOffsetInitialized&&w.GetPoint(zero.Key).Judge=="OK") |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(zero.Key) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(zero.Key) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[ng.Key],0,0) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_excludes_initialization_even_with_preserved_historic_raw",()=> { var p=Point(1) with{IsMeasurementOffsetInitialized=true,Judge="UNMEASURED",ErrorXUm=null,ErrorYUm=null};var w=Workspace([p]); True(w.PreviewBul… |
| 35 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 35 | assignment | 값을 대상에 대입합니다: Judge="UNMEASURED" |
| 35 | assignment | 값을 대상에 대입합니다: ErrorXUm=null |
| 35 | assignment | 값을 대상에 대입합니다: ErrorYUm=null |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([p]) |
| 35 | local-declaration | 지역 변수를 선언합니다: var p=Point(1) with{IsMeasurementOffsetInitialized=true,Judge="UNMEASURED",ErrorXUm=null,ErrorYUm=null}; |
| 35 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([p]); |
| 35 | variable-initializer | 변수의 초기값을 지정합니다: p=Point(1) with{IsMeasurementOffsetInitialized=true,Judge="UNMEASURED",ErrorXUm=null,ErrorYUm=null} |
| 35 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([p]) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewBulkCorrection().Keys.Count==0) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.BuildBulkCandidate()) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Candidate is null) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_has_no_fake_targets_for_fresh_unmeasured_model",()=> { var w=Workspace([Point(1,judge:"UNMEASURED"),Point(2,judge:"UNMEASURED")]); True(w.PreviewBulkCorrection().Keys.Count==0&&w.PreviewBulkCorrection().Exclu… |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1,judge:"UNMEASURED"),Point(2,judge:"UNMEASURED")]) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"UNMEASURED") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,judge:"UNMEASURED") |
| 40 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Point(1,judge:"UNMEASURED"),Point(2,judge:"UNMEASURED")]); |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Point(1,judge:"UNMEASURED"),Point(2,judge:"UNMEASURED")]) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewBulkCorrection().Keys.Count==0&&w.PreviewBulkCorrection().ExcludedUnmeasured==2) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.BuildBulkCandidate()) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Revisions.Count==1&&w.UndoCount==0&&!w.IsBusy) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_never_readds_consumed_raw_and_preserves_applied_baseline",()=> { var a=Point(1,1,0);var b=Point(2,2,0);var w=Workspace([a,b]);w.BuildDirectCandidate([a.Key]);w.ValidateCandidate(false);Apply(w,"A-ONLY"); var … |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,1,0) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,2,0) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b]) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([a.Key]) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"A-ONLY") |
| 46 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,1,0); |
| 46 | local-declaration | 지역 변수를 선언합니다: var b=Point(2,2,0); |
| 46 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b]); |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,1,0) |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2,2,0) |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b]) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(p.Keys.SequenceEqual([b.Key])&&p.ExcludedConsumed>=1) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.Keys.SequenceEqual([b.Key]) |
| 47 | local-declaration | 지역 변수를 선언합니다: var p=w.PreviewBulkCorrection(); |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: p=w.PreviewBulkCorrection() |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate() |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"B-ONLY") |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],1,0) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key],2,0) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewBulkCorrection().Keys.Count==0) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.BuildBulkCandidate()) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate() |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_adopted_file_measurement_is_eligible_but_unproven_import_is_not",()=> { var a=Point(1) with{Source="IMPORTED",OriginalMeasurement=null,AdoptedFileMeasurement=Measurement(2,1,raw:"FILE-ADOPTED")}; var b=Point(… |
| 53 | assignment | 값을 대상에 대입합니다: Source="IMPORTED" |
| 53 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 53 | assignment | 값을 대상에 대입합니다: AdoptedFileMeasurement=Measurement(2,1,raw:"FILE-ADOPTED") |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(2,1,raw:"FILE-ADOPTED") |
| 53 | local-declaration | 지역 변수를 선언합니다: var a=Point(1) with{Source="IMPORTED",OriginalMeasurement=null,AdoptedFileMeasurement=Measurement(2,1,raw:"FILE-ADOPTED")}; |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1) with{Source="IMPORTED",OriginalMeasurement=null,AdoptedFileMeasurement=Measurement(2,1,raw:"FILE-ADOPTED")} |
| 54 | assignment | 값을 대상에 대입합니다: Source="IMPORTED" |
| 54 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 54 | assignment | 값을 대상에 대입합니다: ErrorXUm=2 |
| 54 | assignment | 값을 대상에 대입합니다: ErrorYUm=1 |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a with{ErrorXUm=2,ErrorYUm=1},b]) |
| 54 | local-declaration | 지역 변수를 선언합니다: var b=Point(2) with{Source="IMPORTED",OriginalMeasurement=null}; |
| 54 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a with{ErrorXUm=2,ErrorYUm=1},b]); |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2) with{Source="IMPORTED",OriginalMeasurement=null} |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a with{ErrorXUm=2,ErrorYUm=1},b]) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewBulkCorrection().Keys.SequenceEqual([a.Key])) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection().Keys.SequenceEqual([a.Key]) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_includes_explicit_representative_copy_with_original_judge_and_manual_gate",()=> { var w=Workspace([Point(1,2,-1),Point(2,judge:"ERROR")]);var copy=w.PreviewReferenceCopy(Key(1),[Key(2)]); w.ConfirmReferenceCo… |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1,2,-1),Point(2,judge:"ERROR")]) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,2,-1) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,judge:"ERROR") |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1),[Key(2)]) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 59 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Point(1,2,-1),Point(2,judge:"ERROR")]); |
| 59 | local-declaration | 지역 변수를 선언합니다: var copy=w.PreviewReferenceCopy(Key(1),[Key(2)]); |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Point(1,2,-1),Point(2,judge:"ERROR")]) |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: copy=w.PreviewReferenceCopy(Key(1),[Key(2)]) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(copy,[Key(2)],"synthetic explicit representative") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 60 | local-declaration | 지역 변수를 선언합니다: var p=w.PreviewBulkCorrection(); |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: p=w.PreviewBulkCorrection() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(p.Keys.ToHashSet().SetEquals([Key(1),Key(2)])&&p.ManualCount==1) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.Keys.ToHashSet().SetEquals([Key(1),Key(2)]) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.Keys.ToHashSet() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok&&w.ValidateCandidate(true).Ok) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_conflicting_fresh_beams_at_one_shot_block_atomic_save",()=> { var a=Point(1,1,0);var b=Point(1,2,0,beam:1);var w=Workspace([a,b]);var before=w.CaptureSession(); w.BuildBulkCandidate();True(!w.ValidateCandidat… |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,1,0) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,2,0,beam:1) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b]) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 65 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,1,0); |
| 65 | local-declaration | 지역 변수를 선언합니다: var b=Point(1,2,0,beam:1); |
| 65 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b]); |
| 65 | local-declaration | 지역 변수를 선언합니다: var before=w.CaptureSession(); |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,1,0) |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(1,2,0,beam:1) |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b]) |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: before=w.CaptureSession() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(true).Ok) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.CreateApplySnapshot(true)) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(true) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Context==before.Context&&w.ActiveOffsets.Values.All(v=>v==ST_MANUAL_OFFSET.Zero)&&w.UndoCount==0) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ActiveOffsets.Values.All(v=>v==ST_MANUAL_OFFSET.Zero) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_consistent_beams_share_one_written_offset",()=> { var a=Point(1,1,0);var b=Point(1,1,0,beam:1);var w=Workspace([a,b]);w.BuildBulkCandidate();True(w.ValidateCandidate(false).Ok);Apply(w,"SIBLINGS"); Offset(w.A… |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,1,0) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,1,0,beam:1) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b]) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate() |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"SIBLINGS") |
| 71 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,1,0); |
| 71 | local-declaration | 지역 변수를 선언합니다: var b=Point(1,1,0,beam:1); |
| 71 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b]); |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,1,0) |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(1,1,0,beam:1) |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b]) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],1,0) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ActiveOffsets[a.Key]==w.ActiveOffsets[b.Key]&&w.UndoCount==1) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_real_zero_proxy_marks_previously_empty_target_measured_and_undo_redo_restore_state",()=> { var reference=Point(1,0,0);var target=Point(2,judge:"UNMEASURED") with{OriginalMeasurement=null,IsMeasurementOffsetIn… |
| 76 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 76 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,0,0) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,judge:"UNMEASURED") |
| 76 | local-declaration | 지역 변수를 선언합니다: var reference=Point(1,0,0); |
| 76 | local-declaration | 지역 변수를 선언합니다: var target=Point(2,judge:"UNMEASURED") with{OriginalMeasurement=null,IsMeasurementOffsetInitialized=true}; |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: reference=Point(1,0,0) |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: target=Point(2,judge:"UNMEASURED") with{OriginalMeasurement=null,IsMeasurementOffsetInitialized=true} |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Load(Initial,[reference,target],new Dictionary<string,ST_MANUAL_OFFSET>(),DefaultLimits,InsideField,new HashSet<string>{target.OffsetKey}) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>{target.OffsetKey} |
| 77 | local-declaration | 지역 변수를 선언합니다: var w=new CManualInspectionWorkspace(); |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: w=new CManualInspectionWorkspace() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(reference.Key,[target.Key]) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(copy,[target.Key],"explicit measured zero representative") |
| 78 | local-declaration | 지역 변수를 선언합니다: var copy=w.PreviewReferenceCopy(reference.Key,[target.Key]); |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: copy=w.PreviewReferenceCopy(reference.Key,[target.Key]) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewBulkCorrection().Keys.Contains(target.Key)) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection().Keys.Contains(target.Key) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(true).Ok) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(true) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(write,"ZERO-PROXY-APPLY","save copied real zero") |
| 79 | local-declaration | 지역 변수를 선언합니다: var write=w.CreateApplySnapshot(true); |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: write=w.CreateApplySnapshot(true) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.GetPoint(target.Key).IsMeasurementOffsetInitialized&&!w.ActiveInitializedOffsetKeys.Contains(target.OffsetKey)) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(target.Key) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ActiveInitializedOffsetKeys.Contains(target.OffsetKey) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Undo(w,"ZERO-PROXY-UNDO") |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(target.Key).IsMeasurementOffsetInitialized) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(target.Key) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Redo(w,"ZERO-PROXY-REDO") |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.GetPoint(target.Key).IsMeasurementOffsetInitialized) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(target.Key) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[target.Key],0,0) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_proxy_to_never_measured_target_keeps_valid_lineage_through_session_restore",()=> { var reference=Point(1,1,0);var target=Point(2,judge:"UNMEASURED") with{OriginalMeasurement=null};var w=Workspace([reference,t… |
| 85 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,1,0) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,judge:"UNMEASURED") |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([reference,target]) |
| 85 | local-declaration | 지역 변수를 선언합니다: var reference=Point(1,1,0); |
| 85 | local-declaration | 지역 변수를 선언합니다: var target=Point(2,judge:"UNMEASURED") with{OriginalMeasurement=null}; |
| 85 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([reference,target]); |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: reference=Point(1,1,0) |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: target=Point(2,judge:"UNMEASURED") with{OriginalMeasurement=null} |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([reference,target]) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(reference.Key,[target.Key]) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(copy,[target.Key],"explicit proxy with no target raw") |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 86 | local-declaration | 지역 변수를 선언합니다: var copy=w.PreviewReferenceCopy(reference.Key,[target.Key]); |
| 86 | local-declaration | 지역 변수를 선언합니다: var saved=w.CaptureSession(); |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: copy=w.PreviewReferenceCopy(reference.Key,[target.Key]) |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: saved=w.CaptureSession() |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(saved,w.Context!,w.Points,w.ActiveOffsets,InsideField) |
| 87 | local-declaration | 지역 변수를 선언합니다: var restored=new CManualInspectionWorkspace(); |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: restored=new CManualInspectionWorkspace() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.Context!.LineageValid&&restored.GetPoint(target.Key).ProxySource is not null&&restored.GetPoint(target.Key).OriginalMeasurement is null) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(target.Key) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(target.Key) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.BuildBulkCandidate() |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.ValidateCandidate(true).Ok) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.ValidateCandidate(true) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("bulk_proxy_over_edited_import_without_original_raw_does_not_fabricate_raw_or_lose_lineage_on_restore",()=> { var reference=Point(1,1,0);var target=Point(2,2,1) with{Source="IMPORTED",OriginalMeasurement=null,Adopt… |
| 93 | assignment | 값을 대상에 대입합니다: Source="IMPORTED" |
| 93 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 93 | assignment | 값을 대상에 대입합니다: AdoptedFileMeasurement=null |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,1,0) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,2,1) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([reference,target]) |
| 93 | local-declaration | 지역 변수를 선언합니다: var reference=Point(1,1,0); |
| 93 | local-declaration | 지역 변수를 선언합니다: var target=Point(2,2,1) with{Source="IMPORTED",OriginalMeasurement=null,AdoptedFileMeasurement=null}; |
| 93 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([reference,target]); |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: reference=Point(1,1,0) |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: target=Point(2,2,1) with{Source="IMPORTED",OriginalMeasurement=null,AdoptedFileMeasurement=null} |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([reference,target]) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(reference.Key,[target.Key]) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(copy,[target.Key],"replace edited legacy value with explicit representative") |
| 94 | local-declaration | 지역 변수를 선언합니다: var copy=w.PreviewReferenceCopy(reference.Key,[target.Key]); |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: copy=w.PreviewReferenceCopy(reference.Key,[target.Key]) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(target.Key).OriginalMeasurement is null&&w.GetPoint(target.Key).ProxySource?.OriginalSource=="IMPORTED") |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(target.Key) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(target.Key) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(w.CaptureSession(),w.Context!,w.Points,w.ActiveOffsets,InsideField) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 96 | local-declaration | 지역 변수를 선언합니다: var restored=new CManualInspectionWorkspace(); |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: restored=new CManualInspectionWorkspace() |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.Context!.LineageValid&&restored.GetPoint(target.Key).OriginalMeasurement is null&&restored.GetPoint(target.Key).ProxySource is not null) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(target.Key) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(target.Key) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.BuildBulkCandidate() |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.ValidateCandidate(true).Ok) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.ValidateCandidate(true) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("history_undo_twice_redo_returns_exact_saved_states",()=> { var w=Workspace([Point(1,judge:"UNMEASURED")]);for(var n=1;n<=3;n++)FreshApply(w,n); True(w.UndoCount==3&&w.RedoCount==0);Undo(w,"U1");Offset(w.ActiveOffs… |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1,judge:"UNMEASURED")]) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"UNMEASURED") |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FreshApply(w,n) |
| 102 | for | 초기화·조건·증감이 있는 반복입니다: for (var n=1; n<=3; n++) |
| 102 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Point(1,judge:"UNMEASURED")]); |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Point(1,judge:"UNMEASURED")]) |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: n=1 |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.UndoCount==3&&w.RedoCount==0) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Undo(w,"U1") |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],2,0) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Undo(w,"U2") |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],1,0) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.UndoCount==1&&w.RedoCount==2) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Redo(w,"R1") |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],2,0) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Redo(w,"R2") |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],3,0) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.UndoCount==3&&w.RedoCount==0) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("history_retains_exactly_ten_preceding_applied_states",()=> { var w=Workspace([Point(1,judge:"UNMEASURED")]);for(var n=1;n<=14;n++)FreshApply(w,n); True(w.UndoCount==10&&w.RedoCount==0);for(var n=1;n<=10;n++)Undo(w… |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1,judge:"UNMEASURED")]) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"UNMEASURED") |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FreshApply(w,n) |
| 109 | for | 초기화·조건·증감이 있는 반복입니다: for (var n=1; n<=14; n++) |
| 109 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Point(1,judge:"UNMEASURED")]); |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Point(1,judge:"UNMEASURED")]) |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: n=1 |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.UndoCount==10&&w.RedoCount==0) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Undo(w,"CAP-U"+n) |
| 110 | for | 초기화·조건·증감이 있는 반복입니다: for (var n=1; n<=10; n++) |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: n=1 |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],4,0) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.CanUndoOffsets&&w.RedoCount==10) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.CreateRestorePreviousSnapshot()) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Redo(w,"CAP-R"+n) |
| 112 | for | 초기화·조건·증감이 있는 반복입니다: for (var n=1; n<=10; n++) |
| 112 | variable-initializer | 변수의 초기값을 지정합니다: n=1 |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],14,0) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.UndoCount==10&&!w.CanRedoOffsets) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.CreateRestoreNextSnapshot()) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestoreNextSnapshot() |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("history_aborted_undo_and_redo_do_not_move_cursor_or_change_values",()=> { var w=Workspace([Point(1,judge:"UNMEASURED")]);FreshApply(w,1);FreshApply(w,2);var before=w.ActiveOffsets[Key(1)]; var u=w.CreateRestorePre… |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1,judge:"UNMEASURED")]) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"UNMEASURED") |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FreshApply(w,1) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FreshApply(w,2) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 117 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Point(1,judge:"UNMEASURED")]); |
| 117 | local-declaration | 지역 변수를 선언합니다: var before=w.ActiveOffsets[Key(1)]; |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Point(1,judge:"UNMEASURED")]) |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: before=w.ActiveOffsets[Key(1)] |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.IsBusy) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.AbortRestore(u) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.IsBusy&&w.UndoCount==2&&w.RedoCount==0&&w.ActiveOffsets[Key(1)]==before) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 118 | local-declaration | 지역 변수를 선언합니다: var u=w.CreateRestorePreviousSnapshot(); |
| 118 | variable-initializer | 변수의 초기값을 지정합니다: u=w.CreateRestorePreviousSnapshot() |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Undo(w,"ABORT-U") |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestoreNextSnapshot() |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.AbortRestore(r) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.UndoCount==1&&w.RedoCount==1) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],1,0) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 119 | local-declaration | 지역 변수를 선언합니다: var r=w.CreateRestoreNextSnapshot(); |
| 119 | variable-initializer | 변수의 초기값을 지정합니다: r=w.CreateRestoreNextSnapshot() |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("history_new_apply_after_undo_discards_only_redo_branch",()=> { var w=Workspace([Point(1,judge:"UNMEASURED")]);for(var n=1;n<=3;n++)FreshApply(w,n);Undo(w,"FORK-U1");Undo(w,"FORK-U2"); FreshApply(w,9,4,0);Offset(w.… |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1,judge:"UNMEASURED")]) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"UNMEASURED") |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FreshApply(w,n) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Undo(w,"FORK-U1") |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Undo(w,"FORK-U2") |
| 123 | for | 초기화·조건·증감이 있는 반복입니다: for (var n=1; n<=3; n++) |
| 123 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Point(1,judge:"UNMEASURED")]); |
| 123 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Point(1,judge:"UNMEASURED")]) |
| 123 | variable-initializer | 변수의 초기값을 지정합니다: n=1 |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FreshApply(w,9,4,0) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],5,0) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.UndoCount==2&&w.RedoCount==0) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.CreateRestoreNextSnapshot()) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestoreNextSnapshot() |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Undo(w,"FORK-U3") |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],1,0) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Redo(w,"FORK-R1") |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],5,0) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("history_undo_does_not_authorize_same_measurement_again",()=> { var w=Workspace([Point(1,1,0)]);var old=w.GetPoint(Key(1)).OriginalMeasurement!;w.BuildBulkCandidate();w.ValidateCandidate(false);Apply(w,"RAW-APPLIED… |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1,1,0)]) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,1,0) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate() |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"RAW-APPLIED") |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Undo(w,"RAW-UNDO") |
| 129 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Point(1,1,0)]); |
| 129 | local-declaration | 지역 변수를 선언합니다: var old=w.GetPoint(Key(1)).OriginalMeasurement!; |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Point(1,1,0)]) |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: old=w.GetPoint(Key(1)).OriginalMeasurement! |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1),old) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewBulkCorrection().Keys.Count==0) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("history_changed_basis_clears_unsaved_residual_and_reserves_its_consumption",()=> { var w=Workspace([Point(1,judge:"UNMEASURED")]);FreshApply(w,1);w.RecordMeasurement(Key(1),Measurement(4,0,raw:"UNSAVED-OLD-BASIS")… |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1,judge:"UNMEASURED")]) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"UNMEASURED") |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FreshApply(w,1) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1),Measurement(4,0,raw:"UNSAVED-OLD-BASIS")) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(4,0,raw:"UNSAVED-OLD-BASIS") |
| 134 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Point(1,judge:"UNMEASURED")]); |
| 134 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Point(1,judge:"UNMEASURED")]) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(u.ConsumedMeasurements.ContainsKey(Key(1))) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: u.ConsumedMeasurements.ContainsKey(Key(1)) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitRestored(u,"BASIS-U","test residual basis") |
| 135 | local-declaration | 지역 변수를 선언합니다: var u=w.CreateRestorePreviousSnapshot(); |
| 135 | variable-initializer | 변수의 초기값을 지정합니다: u=w.CreateRestorePreviousSnapshot() |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.GetPoint(Key(1)).HasFiniteError&&w.PreviewBulkCorrection().Keys.Count==0&&w.GetPoint(Key(1)).OriginalMeasurement?.RawToken=="UNSAVED-OLD-BASIS") |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1),Measurement(4,0,raw:"UNSAVED-OLD-BASIS")) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(4,0,raw:"UNSAVED-OLD-BASIS") |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.PreviewBulkCorrection().Keys.Count==0) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("history_roundtrip_session_preserves_undone_cursor_and_redo_target",()=> { var w=Workspace([Point(1,judge:"UNMEASURED")]);for(var n=1;n<=3;n++)FreshApply(w,n);Undo(w,"SESSION-U"); var json=JsonSerializer.Serialize(… |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1,judge:"UNMEASURED")]) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"UNMEASURED") |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FreshApply(w,n) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Undo(w,"SESSION-U") |
| 141 | for | 초기화·조건·증감이 있는 반복입니다: for (var n=1; n<=3; n++) |
| 141 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Point(1,judge:"UNMEASURED")]); |
| 141 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Point(1,judge:"UNMEASURED")]) |
| 141 | variable-initializer | 변수의 초기값을 지정합니다: n=1 |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(w.CaptureSession()) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Deserialize<ST_MANUAL_SESSION>(json) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 142 | local-declaration | 지역 변수를 선언합니다: var json=JsonSerializer.Serialize(w.CaptureSession()); |
| 142 | local-declaration | 지역 변수를 선언합니다: var saved=JsonSerializer.Deserialize<ST_MANUAL_SESSION>(json)!; |
| 142 | local-declaration | 지역 변수를 선언합니다: var copy=new CManualInspectionWorkspace(); |
| 142 | variable-initializer | 변수의 초기값을 지정합니다: json=JsonSerializer.Serialize(w.CaptureSession()) |
| 142 | variable-initializer | 변수의 초기값을 지정합니다: saved=JsonSerializer.Deserialize<ST_MANUAL_SESSION>(json)! |
| 142 | variable-initializer | 변수의 초기값을 지정합니다: copy=new CManualInspectionWorkspace() |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: copy.RestoreSession(saved,w.Context!,w.Points,w.ActiveOffsets,InsideField) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(copy.UndoCount==2&&copy.RedoCount==1) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Redo(copy,"SESSION-R") |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(copy.ActiveOffsets[Key(1)],3,0) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("history_init_zero_and_real_zero_remain_distinct_during_undo_redo",()=> { var w=Workspace([Point(1,1,0)]);w.InitializeMeasurementOffsets();w.ValidateCandidate(false);Apply(w,"INIT-SAVE"); True(w.GetPoint(Key(1)).Is… |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1,1,0)]) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,1,0) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets() |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"INIT-SAVE") |
| 147 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Point(1,1,0)]); |
| 147 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Point(1,1,0)]) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(1)).IsMeasurementOffsetInitialized) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FreshApply(w,2,0,0) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.GetPoint(Key(1)).IsMeasurementOffsetInitialized) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Undo(w,"INIT-U") |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(1)).IsMeasurementOffsetInitialized&&!w.GetPoint(Key(1)).HasFiniteError) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Redo(w,"INIT-R") |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.GetPoint(Key(1)).IsMeasurementOffsetInitialized) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],0,0) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("history_unrelated_undo_keeps_fresh_measurement_and_reset_time_boundary_of_unchanged_init_shot",()=> { var a=Point(1);var b=Point(2);var w=Workspace([a,b]);w.InitializeMeasurementOffsets([a.Key]);w.ValidateCandidat… |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,b]) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets([a.Key]) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"UNCHANGED-INIT") |
| 154 | local-declaration | 지역 변수를 선언합니다: var a=Point(1); |
| 154 | local-declaration | 지역 변수를 선언합니다: var b=Point(2); |
| 154 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,b]); |
| 154 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1) |
| 154 | variable-initializer | 변수의 초기값을 지정합니다: b=Point(2) |
| 154 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,b]) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(a.Key,Measurement(1,0,raw:"FRESH-UNCHANGED-SHOT")) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1,0,raw:"FRESH-UNCHANGED-SHOT") |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 155 | local-declaration | 지역 변수를 선언합니다: var fresh=w.GetPoint(a.Key); |
| 155 | variable-initializer | 변수의 초기값을 지정합니다: fresh=w.GetPoint(a.Key) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([b.Key]) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"OTHER-SHOT-APPLIED") |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 156 | local-declaration | 지역 변수를 선언합니다: var undo=w.CreateRestorePreviousSnapshot(); |
| 156 | variable-initializer | 변수의 초기값을 지정합니다: undo=w.CreateRestorePreviousSnapshot() |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(undo.InitializedOffsetKeys.Contains(a.OffsetKey)&&!undo.InitializationOffsetKeys.Contains(a.OffsetKey)&&!undo.ConsumedMeasurements.ContainsKey(a.Key)) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: undo.InitializedOffsetKeys.Contains(a.OffsetKey) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: undo.InitializationOffsetKeys.Contains(a.OffsetKey) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: undo.ConsumedMeasurements.ContainsKey(a.Key) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitRestored(undo,"OTHER-SHOT-UNDO","keep unrelated raw and original reset boundary") |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(a.Key)==fresh&&w.PreviewBulkCorrection().Keys.Contains(a.Key)) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection().Keys.Contains(a.Key) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("history_external_revision_load_cannot_reuse_old_timeline",()=> { var w=Workspace([Point(1,judge:"UNMEASURED")]);FreshApply(w,1);var old=w.CaptureSession();var values=w.ActiveOffsets; var external=w.Context! with{R… |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1,judge:"UNMEASURED")]) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"UNMEASURED") |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FreshApply(w,1) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 163 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Point(1,judge:"UNMEASURED")]); |
| 163 | local-declaration | 지역 변수를 선언합니다: var old=w.CaptureSession(); |
| 163 | local-declaration | 지역 변수를 선언합니다: var values=w.ActiveOffsets; |
| 163 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Point(1,judge:"UNMEASURED")]) |
| 163 | variable-initializer | 변수의 초기값을 지정합니다: old=w.CaptureSession() |
| 163 | variable-initializer | 변수의 초기값을 지정합니다: values=w.ActiveOffsets |
| 164 | assignment | 값을 대상에 대입합니다: RevisionId="EXTERNAL-REV" |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Load(external,w.Points,values,DefaultLimits,InsideField) |
| 164 | local-declaration | 지역 변수를 선언합니다: var external=w.Context! with{RevisionId="EXTERNAL-REV"}; |
| 164 | variable-initializer | 변수의 초기값을 지정합니다: external=w.Context! with{RevisionId="EXTERNAL-REV"} |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.UndoCount==0&&w.RedoCount==0) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.RestoreSession(old,external,w.Points,values,InsideField)) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RestoreSession(old,external,w.Points,values,InsideField) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Context==external) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("history_missing_native_offset_baseline_stays_absent_after_first_bulk_and_undo",()=> { var point=Point(1,1,0);var w=new CManualInspectionWorkspace();var zero=new Dictionary<string,ST_MANUAL_OFFSET>{{point.Key,ST_MA… |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,1,0) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>{{point.Key,ST_MANUAL_OFFSET.Zero}} |
| 169 | local-declaration | 지역 변수를 선언합니다: var point=Point(1,1,0); |
| 169 | local-declaration | 지역 변수를 선언합니다: var w=new CManualInspectionWorkspace(); |
| 169 | local-declaration | 지역 변수를 선언합니다: var zero=new Dictionary<string,ST_MANUAL_OFFSET>{{point.Key,ST_MANUAL_OFFSET.Zero}}; |
| 169 | variable-initializer | 변수의 초기값을 지정합니다: point=Point(1,1,0) |
| 169 | variable-initializer | 변수의 초기값을 지정합니다: w=new CManualInspectionWorkspace() |
| 169 | variable-initializer | 변수의 초기값을 지정합니다: zero=new Dictionary<string,ST_MANUAL_OFFSET>{{point.Key,ST_MANUAL_OFFSET.Zero}} |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Load(Initial,[point],zero,DefaultLimits,InsideField,new HashSet<string>{point.OffsetKey}) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>{point.OffsetKey} |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.GetPoint(point.Key).IsMeasurementOffsetInitialized&&w.ActiveInitializedOffsetKeys.Contains(point.OffsetKey)) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(point.Key) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ActiveInitializedOffsetKeys.Contains(point.OffsetKey) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate() |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"FIRST-NATIVE-BULK") |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Undo(w,"FIRST-NATIVE-UNDO") |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(point.Key).IsMeasurementOffsetInitialized&&!w.GetPoint(point.Key).HasFiniteError) |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(point.Key) |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(point.Key) |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[point.Key],0,0) |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("history_undo_quantized_legacy_baseline_roundtrips_and_redoes",()=> { var a=Point(1,1,0);var w=Workspace([a],new(){{a.Key,new(.1234567,-.7654321)}}); w.BuildBulkCandidate();w.ValidateCandidate(false);Apply(w,"PRECI… |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,1,0) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a],new(){{a.Key,new(.1234567,-.7654321)}}) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){{a.Key,new(.1234567,-.7654321)}} |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(.1234567,-.7654321) |
| 177 | local-declaration | 지역 변수를 선언합니다: var a=Point(1,1,0); |
| 177 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a],new(){{a.Key,new(.1234567,-.7654321)}}); |
| 177 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1,1,0) |
| 177 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a],new(){{a.Key,new(.1234567,-.7654321)}}) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate() |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"PRECISION-APPLY") |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Undo(w,"PRECISION-UNDO") |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(actual,.123,-.765) |
| 179 | local-declaration | 지역 변수를 선언합니다: var actual=w.ActiveOffsets[a.Key]; |
| 179 | variable-initializer | 변수의 초기값을 지정합니다: actual=w.ActiveOffsets[a.Key] |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(w.CaptureSession(),w.Context!,w.Points,w.ActiveOffsets,InsideField) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 180 | local-declaration | 지역 변수를 선언합니다: var restored=new CManualInspectionWorkspace(); |
| 180 | variable-initializer | 변수의 초기값을 지정합니다: restored=new CManualInspectionWorkspace() |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.RedoCount==1) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Redo(restored,"PRECISION-REDO") |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(restored.ActiveOffsets[a.Key],1.123,-.765) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("history_coordinate_frame_change_resets_undo_and_redo_baseline",()=> { var w=Workspace([Point(1,judge:"UNMEASURED")]);FreshApply(w,1);FreshApply(w,2);Undo(w,"FRAME-U"); var value=w.ActiveOffsets[Key(1)];w.UpdateCon… |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1,judge:"UNMEASURED")]) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"UNMEASURED") |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FreshApply(w,1) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FreshApply(w,2) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Undo(w,"FRAME-U") |
| 185 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Point(1,judge:"UNMEASURED")]); |
| 185 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Point(1,judge:"UNMEASURED")]) |
| 186 | assignment | 값을 대상에 대입합니다: CoordinateSignature="NEW-PHYSICAL-FRAME" |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.UpdateContext(w.Context! with{CoordinateSignature="NEW-PHYSICAL-FRAME"}) |
| 186 | local-declaration | 지역 변수를 선언합니다: var value=w.ActiveOffsets[Key(1)]; |
| 186 | variable-initializer | 변수의 초기값을 지정합니다: value=w.ActiveOffsets[Key(1)] |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.UndoCount==0&&w.RedoCount==0&&w.ActiveOffsets[Key(1)]==value) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.CreateRestorePreviousSnapshot()) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.CreateRestoreNextSnapshot()) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestoreNextSnapshot() |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("history_restore_rejects_saved_state_missing_authoritative_native_init_keys",()=> { var w=Workspace([Point(1,0,0)]);var saved=w.CaptureSession();var before=JsonSerializer.Serialize(saved); Throws(()=>w.RestoreSessi… |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1,0,0)]) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,0,0) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(saved) |
| 191 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Point(1,0,0)]); |
| 191 | local-declaration | 지역 변수를 선언합니다: var saved=w.CaptureSession(); |
| 191 | local-declaration | 지역 변수를 선언합니다: var before=JsonSerializer.Serialize(saved); |
| 191 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Point(1,0,0)]) |
| 191 | variable-initializer | 변수의 초기값을 지정합니다: saved=w.CaptureSession() |
| 191 | variable-initializer | 변수의 초기값을 지정합니다: before=JsonSerializer.Serialize(saved) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.RestoreSession(saved,Initial,w.Points,w.ActiveOffsets,InsideField,new HashSet<string>{w.Points.First().OffsetKey})) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RestoreSession(saved,Initial,w.Points,w.ActiveOffsets,InsideField,new HashSet<string>{w.Points.First().OffsetKey}) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>{w.Points.First().OffsetKey} |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.First() |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(JsonSerializer.Serialize(w.CaptureSession())==before) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(w.CaptureSession()) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("history_reserved_write_blocks_other_undo_redo_or_measurement",()=> { var w=Workspace([Point(1,judge:"UNMEASURED")]);FreshApply(w,1);var u=w.CreateRestorePreviousSnapshot(); Throws(()=>w.CreateRestorePreviousSnapsh… |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1,judge:"UNMEASURED")]) |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"UNMEASURED") |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FreshApply(w,1) |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 197 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Point(1,judge:"UNMEASURED")]); |
| 197 | local-declaration | 지역 변수를 선언합니다: var u=w.CreateRestorePreviousSnapshot(); |
| 197 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Point(1,judge:"UNMEASURED")]) |
| 197 | variable-initializer | 변수의 초기값을 지정합니다: u=w.CreateRestorePreviousSnapshot() |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.CreateRestorePreviousSnapshot()) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.CreateRestoreNextSnapshot()) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestoreNextSnapshot() |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.RecordMeasurement(Key(1),Measurement(1,0,raw:"DURING-WRITE"))) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1),Measurement(1,0,raw:"DURING-WRITE")) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1,0,raw:"DURING-WRITE") |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.AbortRestore(u) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.IsBusy&&w.UndoCount==1) |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("history_session_foreign_duplicate_and_out_of_range_timeline_rejected_atomically",()=> { var w=Workspace([Point(1,judge:"UNMEASURED")]);FreshApply(w,1);var good=w.CaptureSession();var text=JsonSerializer.Serialize(… |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1,judge:"UNMEASURED")]) |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,judge:"UNMEASURED") |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FreshApply(w,1) |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(good) |
| 203 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Point(1,judge:"UNMEASURED")]); |
| 203 | local-declaration | 지역 변수를 선언합니다: var good=w.CaptureSession(); |
| 203 | local-declaration | 지역 변수를 선언합니다: var text=JsonSerializer.Serialize(good); |
| 203 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Point(1,judge:"UNMEASURED")]) |
| 203 | variable-initializer | 변수의 초기값을 지정합니다: good=w.CaptureSession() |
| 203 | variable-initializer | 변수의 초기값을 지정합니다: text=JsonSerializer.Serialize(good) |
| 204 | foreach | 컬렉션 요소를 순회합니다: foreach (var replacement in new[]{"[\"FOREIGN\"]","[\"HISTORY-REV-1\",\"HISTORY-REV-1\"]","null"}) |
| 206 | assignment | 값을 대상에 대입합니다: node["OffsetTimelineRevisionIds"]=System.Text.Json.Nodes.JsonNode.Parse(replacement) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Text.Json.Nodes.JsonNode.Parse(text)!.AsObject() |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Text.Json.Nodes.JsonNode.Parse(text) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Text.Json.Nodes.JsonNode.Parse(replacement) |
| 206 | local-declaration | 지역 변수를 선언합니다: var node=System.Text.Json.Nodes.JsonNode.Parse(text)!.AsObject(); |
| 206 | variable-initializer | 변수의 초기값을 지정합니다: node=System.Text.Json.Nodes.JsonNode.Parse(text)!.AsObject() |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Deserialize<ST_MANUAL_SESSION>(node.ToJsonString()) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: node.ToJsonString() |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(w.CaptureSession()) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 207 | local-declaration | 지역 변수를 선언합니다: var bad=JsonSerializer.Deserialize<ST_MANUAL_SESSION>(node.ToJsonString())!; |
| 207 | local-declaration | 지역 변수를 선언합니다: var before=JsonSerializer.Serialize(w.CaptureSession()); |
| 207 | variable-initializer | 변수의 초기값을 지정합니다: bad=JsonSerializer.Deserialize<ST_MANUAL_SESSION>(node.ToJsonString())! |
| 207 | variable-initializer | 변수의 초기값을 지정합니다: before=JsonSerializer.Serialize(w.CaptureSession()) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.RestoreSession(bad,w.Context!,w.Points,w.ActiveOffsets,InsideField)) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RestoreSession(bad,w.Context!,w.Points,w.ActiveOffsets,InsideField) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(JsonSerializer.Serialize(w.CaptureSession())==before) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(w.CaptureSession()) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 210 | assignment | 값을 대상에 대입합니다: root["OffsetHistoryCursor"]=99 |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Text.Json.Nodes.JsonNode.Parse(text)!.AsObject() |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Text.Json.Nodes.JsonNode.Parse(text) |
| 210 | local-declaration | 지역 변수를 선언합니다: var root=System.Text.Json.Nodes.JsonNode.Parse(text)!.AsObject(); |
| 210 | variable-initializer | 변수의 초기값을 지정합니다: root=System.Text.Json.Nodes.JsonNode.Parse(text)!.AsObject() |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.RestoreSession(JsonSerializer.Deserialize<ST_MANUAL_SESSION>(root.ToJsonString())!,w.Context!,w.Points,w.ActiveOffsets,InsideField)) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RestoreSession(JsonSerializer.Deserialize<ST_MANUAL_SESSION>(root.ToJsonString())!,w.Context!,w.Points,w.ActiveOffsets,InsideField) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Deserialize<ST_MANUAL_SESSION>(root.ToJsonString()) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: root.ToJsonString() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunBulkHistoryChecks"]
 N0["L102 for"]
 M -->|포함| N0
 N1["L109 for"]
 M -->|포함| N1
 N2["L110 for"]
 M -->|포함| N2
 N3["L112 for"]
 M -->|포함| N3
 N4["L123 for"]
 M -->|포함| N4
 N5["L141 for"]
 M -->|포함| N5
 N6["L204 foreach"]
 M -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `FreshApply` · L8–12

[tests/ManualInspection/BulkHistoryCases.cs:8–12](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BulkHistoryCases.cs#L8-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void FreshApply(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, int, double, double) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BulkHistoryCases.cs:75:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| w | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace | None | False /  |
| n | int | None | False /  |
| x | double | None | True / 1 |
| y | double | None | True / 0 |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 10 | w.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 10 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 10 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 11 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 11 | True | candidate | OverloadResolutionFailure |
| 11 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 11 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 11 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.First() |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(p.Key,Measurement(x,y,raw:"HISTORY-"+n)) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(x,y,raw:"HISTORY-"+n) |
| 10 | local-declaration | 지역 변수를 선언합니다: var p=w.Points.First(); |
| 10 | variable-initializer | 변수의 초기값을 지정합니다: p=w.Points.First() |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate() |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(true).Ok) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(true) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(s,"HISTORY-REV-"+n,"synthetic bulk save") |
| 11 | local-declaration | 지역 변수를 선언합니다: var s=w.CreateApplySnapshot(true); |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: s=w.CreateApplySnapshot(true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Undo` · L13–14

[tests/ManualInspection/BulkHistoryCases.cs:13–14](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BulkHistoryCases.cs#L13-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Undo(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, string) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BulkHistoryCases.cs:75:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| w | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace | None | False /  |
| id | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 14 | w.CommitRestored | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitRestored(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1261 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitRestored(s,id,"synthetic undo") |
| 14 | local-declaration | 지역 변수를 선언합니다: var s=w.CreateRestorePreviousSnapshot(); |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: s=w.CreateRestorePreviousSnapshot() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Redo` · L15–16

[tests/ManualInspection/BulkHistoryCases.cs:15–16](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BulkHistoryCases.cs#L15-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Redo(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, string) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BulkHistoryCases.cs:75:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| w | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace | None | False /  |
| id | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | w.CreateRestoreNextSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestoreNextSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1227 |
| 16 | w.CommitRestored | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitRestored(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1261 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestoreNextSnapshot() |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitRestored(s,id,"synthetic redo") |
| 16 | local-declaration | 지역 변수를 선언합니다: var s=w.CreateRestoreNextSnapshot(); |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: s=w.CreateRestoreNextSnapshot() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/tests/ManualInspection/BulkHistoryCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
