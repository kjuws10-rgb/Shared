# tests/ManualInspection/FirstLoadStateCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 1ae1e0ec14397888be6f3d084c575f7c210c34af |
| 원본 SHA256 | 50d255a86cc7f8ffd9dc0c33ea4bf39da089fed1fb964c1a3e62b00137e9bf2a |
| 파일 분류 | code |
| 원본 크기/행 | 13,314 bytes / 128 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/FirstLoadStateCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../diagrams/files/2a7804177fa7c28cc2cd.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 4–128 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunFirstLoadStateChecks | MethodDeclaration | L6–127 | void Program.RunFirstLoadStateChecks() |
| Blank | LocalFunctionStatement | L8–8 | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Blank(int, bool) |
| Copy | LocalFunctionStatement | L9–9 | void Copy(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, string, string) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunFirstLoadStateChecks` · L6–127

[tests/ManualInspection/FirstLoadStateCases.cs:6–127](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/FirstLoadStateCases.cs#L6-L127)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunFirstLoadStateChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/FirstLoadStateCases.cs:75:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 10 | Check | candidate | OverloadResolutionFailure |
| 12 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | Blank | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | Blank | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 12 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 13 | True | candidate | OverloadResolutionFailure |
| 14 | True | candidate | OverloadResolutionFailure |
| 14 | w.CanCopyReferenceState | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CanCopyReferenceState(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:870 |
| 14 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 14 | Throws | candidate | OverloadResolutionFailure |
| 14 | w.ResolveReferenceValue | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REFERENCE_VALUE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveReferenceValue(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:693 |
| 14 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | Throws | candidate | OverloadResolutionFailure |
| 14 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 14 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | Check | candidate | OverloadResolutionFailure |
| 18 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | Blank | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 18 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 19 | w.SeedConsumedMeasurements | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SeedConsumedMeasurements(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1450 |
| 19 | new | resolved | System.Collections.Generic.KeyValuePair<string, string>.KeyValuePair(string, string) |
| 19 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 19 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 19 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | True | candidate | OverloadResolutionFailure |
| 20 | w.WasConsumed | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.WasConsumed(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1442 |
| 20 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | True | candidate | OverloadResolutionFailure |
| 21 | w.PreviewBulkCorrection().Keys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 21 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 21 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | w.UndoReferenceCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.UndoReferenceCopy() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:855 |
| 21 | True | candidate | OverloadResolutionFailure |
| 21 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 21 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | w.WasConsumed | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.WasConsumed(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1442 |
| 21 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | Check | candidate | OverloadResolutionFailure |
| 25 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Blank | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 25 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | True | candidate | OverloadResolutionFailure |
| 26 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | w.UndoReferenceCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.UndoReferenceCopy() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:855 |
| 27 | True | candidate | OverloadResolutionFailure |
| 27 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 27 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | Check | candidate | OverloadResolutionFailure |
| 31 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Blank | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Blank | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Blank | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | w.PreviewReferenceStateCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceStateCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:884 |
| 31 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | True | candidate | OverloadResolutionFailure |
| 32 | preview.Targets.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 32 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | preview.ExcludedMaskedKeys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 32 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | w.ConfirmReferenceStateCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceStateCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:903 |
| 32 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | True | candidate | OverloadResolutionFailure |
| 33 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 33 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 33 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 33 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Throws | candidate | OverloadResolutionFailure |
| 33 | w.BuildBulkCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildBulkCandidate() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:441 |
| 35 | Check | candidate | OverloadResolutionFailure |
| 37 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Blank | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 37 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 37 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | True | candidate | OverloadResolutionFailure |
| 38 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 38 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | w.CanCopyReferenceState | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CanCopyReferenceState(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:870 |
| 38 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | w.PreviewBulkCorrection().Keys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 38 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 38 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Check | candidate | OverloadResolutionFailure |
| 42 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Blank | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | w.PreviewReferenceStateCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceStateCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:884 |
| 42 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 42 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Throws | candidate | OverloadResolutionFailure |
| 43 | w.ConfirmReferenceStateCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceStateCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:903 |
| 43 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | True | candidate | OverloadResolutionFailure |
| 43 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 43 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 44 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Throws | candidate | OverloadResolutionFailure |
| 44 | w.ConfirmReferenceStateCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceStateCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:903 |
| 44 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | True | candidate | OverloadResolutionFailure |
| 44 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 44 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Check | candidate | OverloadResolutionFailure |
| 48 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Blank | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 48 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 48 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | JsonSerializer.Deserialize<ST_MANUAL_SESSION> | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION? System.Text.Json.JsonSerializer.Deserialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION>(string, System.Text.Json.JsonSerializerOptions?) |
| 48 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION>(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, System.Text.Json.JsonSerializerOptions?) |
| 48 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 49 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 49 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 49 | Blank | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | True | candidate | OverloadResolutionFailure |
| 50 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 50 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 50 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 50 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 50 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 50 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Throws | candidate | OverloadResolutionFailure |
| 51 | restored.ResolveReferenceValue | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REFERENCE_VALUE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveReferenceValue(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:693 |
| 51 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Check | candidate | OverloadResolutionFailure |
| 55 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Blank | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 55 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 55 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | saved.Points.Select(value=>value.Key==p.Key?bad:value).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 58 | saved.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 58 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 59 | Throws | candidate | OverloadResolutionFailure |
| 59 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 59 | Blank | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | Check | candidate | OverloadResolutionFailure |
| 64 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Blank | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 64 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | at.AddTicks | resolved | System.DateTimeOffset System.DateTimeOffset.AddTicks(long) |
| 65 | True | candidate | OverloadResolutionFailure |
| 65 | w.MergeImportedObservations | resolved | int Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MergeImportedObservations(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, System.DateTimeOffset>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:180 |
| 65 | new Dictionary<string,DateTimeOffset> | resolved | System.Collections.Generic.Dictionary<string, System.DateTimeOffset>.Dictionary() |
| 65 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | True | candidate | OverloadResolutionFailure |
| 66 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 66 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | True | candidate | OverloadResolutionFailure |
| 66 | w.MergeImportedObservations | resolved | int Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MergeImportedObservations(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, System.DateTimeOffset>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:180 |
| 66 | new Dictionary<string,DateTimeOffset> | resolved | System.Collections.Generic.Dictionary<string, System.DateTimeOffset>.Dictionary() |
| 66 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | at.AddTicks | resolved | System.DateTimeOffset System.DateTimeOffset.AddTicks(long) |
| 67 | True | candidate | OverloadResolutionFailure |
| 67 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 67 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 67 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 67 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | Check | candidate | OverloadResolutionFailure |
| 71 | DateTimeOffset.UtcNow.AddDays | resolved | System.DateTimeOffset System.DateTimeOffset.AddDays(double) |
| 71 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | Blank | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 71 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | True | candidate | OverloadResolutionFailure |
| 72 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 72 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | DateTimeOffset.UtcNow.AddDays | resolved | System.DateTimeOffset System.DateTimeOffset.AddDays(double) |
| 72 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 72 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | True | candidate | OverloadResolutionFailure |
| 74 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | True | candidate | OverloadResolutionFailure |
| 74 | w.MergeImportedObservations | resolved | int Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MergeImportedObservations(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, System.DateTimeOffset>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:180 |
| 74 | new Dictionary<string,DateTimeOffset> | resolved | System.Collections.Generic.Dictionary<string, System.DateTimeOffset>.Dictionary() |
| 74 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | True | candidate | OverloadResolutionFailure |
| 74 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 74 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | Check | candidate | OverloadResolutionFailure |
| 78 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | Blank | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 78 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 78 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | True | candidate | OverloadResolutionFailure |
| 79 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 79 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 79 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 79 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 80 | True | candidate | OverloadResolutionFailure |
| 80 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 80 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | True | candidate | OverloadResolutionFailure |
| 81 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 81 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 81 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 81 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | Check | candidate | OverloadResolutionFailure |
| 85 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Blank | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | w.Points.ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 86 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 86 | restored.Load | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.Load(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:79 |
| 86 | restored.ConfirmEditableMeasurementContext | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmEditableMeasurementContext(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:151 |
| 87 | True | candidate | OverloadResolutionFailure |
| 87 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 87 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 87 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 87 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | restored.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 88 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 88 | other.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 88 | True | candidate | OverloadResolutionFailure |
| 88 | other.CanCopyReferenceState | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CanCopyReferenceState(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:870 |
| 88 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Check | candidate | OverloadResolutionFailure |
| 94 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | Blank | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 94 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 94 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 94 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 95 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 95 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 96 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 96 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 96 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | w.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1351 |
| 96 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 96 | w.ReleaseIncompleteOperation | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ReleaseIncompleteOperation(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:928 |
| 97 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 97 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | True | candidate | OverloadResolutionFailure |
| 98 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | True | candidate | OverloadResolutionFailure |
| 98 | w.CanCopyReferenceState | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CanCopyReferenceState(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:870 |
| 98 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | Throws | candidate | OverloadResolutionFailure |
| 98 | w.ResolveReferenceValue | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REFERENCE_VALUE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveReferenceValue(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:693 |
| 98 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | True | candidate | OverloadResolutionFailure |
| 98 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 98 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | Check | candidate | OverloadResolutionFailure |
| 105 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | Blank | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 106 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 106 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | w.InitializeMeasurementOffsets | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.InitializeMeasurementOffsets(System.Collections.Generic.IEnumerable<string>?, System.Collections.Generic.IReadOnlyList<int>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:651 |
| 107 | w.BuildOffsetReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildOffsetReplacementCandidate(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, bool, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:597 |
| 107 | w.ActiveOffsets.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 107 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 108 | True | candidate | OverloadResolutionFailure |
| 108 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 108 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 109 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 109 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 109 | Blank | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | True | candidate | OverloadResolutionFailure |
| 110 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 110 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 110 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 111 | w.CommitRestored | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitRestored(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1261 |
| 112 | new | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 112 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 112 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 112 | Blank | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 112 | True | candidate | OverloadResolutionFailure |
| 112 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 112 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | Check | candidate | OverloadResolutionFailure |
| 119 | Blank | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY.ST_MANUAL_STATE_COPY(string, string, string, string, string, System.DateTimeOffset) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:53 |
| 120 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | Blank | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 121 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 122 | True | candidate | OverloadResolutionFailure |
| 122 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 122 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 123 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 123 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 123 | True | candidate | OverloadResolutionFailure |
| 124 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 124 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 124 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 124 | True | candidate | OverloadResolutionFailure |
| 124 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("state_copy_initial_absence_never_creates_numeric_zero_ok_raw_or_candidate",()=> { var w=Workspace([Blank(1,true),Blank(2,true)]);Copy(w,Key(1),Key(2));var p=w.GetPoint(Key(2)); True(p.IsMeasurementStateCleared&&p.… |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Blank(1,true),Blank(2,true)]) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Blank(1,true) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Blank(2,true) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,Key(1),Key(2)) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 12 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Blank(1,true),Blank(2,true)]); |
| 12 | local-declaration | 지역 변수를 선언합니다: var p=w.GetPoint(Key(2)); |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Blank(1,true),Blank(2,true)]) |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: p=w.GetPoint(Key(2)) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(p.IsMeasurementStateCleared&&p.IsMeasurementOffsetInitialized&&p.Judge=="UNMEASURED"&&p.ErrorXUm is null&&p.ErrorYUm is null&&p.OriginalMeasurement is null&&p.ProxySource is null&&w.Candidate is null) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.CanCopyReferenceState(Key(2))&&w.PreviewBulkCorrection().Keys.Count==0) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CanCopyReferenceState(Key(2)) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.ResolveReferenceValue(Key(2))) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ResolveReferenceValue(Key(2)) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.BuildDirectCandidate([Key(2)])) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(2)]) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("state_copy_preserves_nonzero_active_base_and_ng_original_and_ledger_then_undo",()=> { var target=Point(2,8,-4,"NG") with { HasAppliedOffsetEvidence=true };var w=Workspace([Blank(1),target],new(){[Key(2)]=new(17,-9… |
| 18 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=true |
| 18 | assignment | 값을 대상에 대입합니다: [Key(2)]=new(17,-9) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,8,-4,"NG") |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Blank(1),target],new(){[Key(2)]=new(17,-9)}) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Blank(1) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[Key(2)]=new(17,-9)} |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(17,-9) |
| 18 | local-declaration | 지역 변수를 선언합니다: var target=Point(2,8,-4,"NG") with { HasAppliedOffsetEvidence=true }; |
| 18 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Blank(1),target],new(){[Key(2)]=new(17,-9)}); |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: target=Point(2,8,-4,"NG") with { HasAppliedOffsetEvidence=true } |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Blank(1),target],new(){[Key(2)]=new(17,-9)}) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.SeedConsumedMeasurements([new(Key(2),"OLD-CONSUMED")]) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(Key(2),"OLD-CONSUMED") |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,Key(1),Key(2)) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 19 | local-declaration | 지역 변수를 선언합니다: var before=w.GetPoint(Key(2)); |
| 19 | local-declaration | 지역 변수를 선언합니다: var p=w.GetPoint(Key(2)); |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: before=w.GetPoint(Key(2)) |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: p=w.GetPoint(Key(2)) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(2)],17,-9) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!p.IsMeasurementOffsetInitialized&&p.IsMeasurementStateCleared&&p.OriginalMeasurement==before.OriginalMeasurement&&p.HasAppliedOffsetEvidence&&w.WasConsumed(Key(2),"OLD-CONSUMED")) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.WasConsumed(Key(2),"OLD-CONSUMED") |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.PreviewBulkCorrection().Keys.Contains(Key(2))) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection().Keys.Contains(Key(2)) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.UndoReferenceCopy() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(2))==before&&w.WasConsumed(Key(2),"OLD-CONSUMED")) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.WasConsumed(Key(2),"OLD-CONSUMED") |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("state_copy_only_removes_affected_numeric_candidates_and_keeps_other_rows",()=> { var w=Workspace([Blank(1),Point(2),Point(3)]);var old=w.BuildDirectCandidate([Key(2),Key(3)]);Copy(w,Key(1),Key(2)); True(w.Candidat… |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Blank(1),Point(2),Point(3)]) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Blank(1) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(2),Key(3)]) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,Key(1),Key(2)) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 25 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Blank(1),Point(2),Point(3)]); |
| 25 | local-declaration | 지역 변수를 선언합니다: var old=w.BuildDirectCandidate([Key(2),Key(3)]); |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Blank(1),Point(2),Point(3)]) |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: old=w.BuildDirectCandidate([Key(2),Key(3)]) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Candidate!.Rows.Count==1&&w.Candidate.Rows[0].Key==Key(3)&&w.Candidate.Rows[0].Final==old.Rows[1].Final) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.UndoReferenceCopy() |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Candidate==old&&!w.GetPoint(Key(2)).IsMeasurementStateCleared) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("state_copy_error_status_and_masked_source_preserve_no_correction_eligibility",()=> { var w=Workspace([Blank(1) with {Judge="ERROR",Masked=true},Blank(2),Blank(3) with{Masked=true}]);var preview=w.PreviewReferenceS… |
| 31 | assignment | 값을 대상에 대입합니다: Judge="ERROR" |
| 31 | assignment | 값을 대상에 대입합니다: Masked=true |
| 31 | assignment | 값을 대상에 대입합니다: Masked=true |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Blank(1) with {Judge="ERROR",Masked=true},Blank(2),Blank(3) with{Masked=true}]) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Blank(1) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Blank(2) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Blank(3) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceStateCopy(Key(1),[Key(2),Key(3)]) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 31 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Blank(1) with {Judge="ERROR",Masked=true},Blank(2),Blank(3) with{Masked=true}]); |
| 31 | local-declaration | 지역 변수를 선언합니다: var preview=w.PreviewReferenceStateCopy(Key(1),[Key(2),Key(3)]); |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Blank(1) with {Judge="ERROR",Masked=true},Blank(2),Blank(3) with{Masked=true}]) |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: preview=w.PreviewReferenceStateCopy(Key(1),[Key(2),Key(3)]) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(preview.Targets.SequenceEqual([Key(2)])&&preview.ExcludedMaskedKeys.SequenceEqual([Key(3)])) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.Targets.SequenceEqual([Key(2)]) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.ExcludedMaskedKeys.SequenceEqual([Key(3)]) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceStateCopy(preview,[Key(2),Key(3)],"copy error state") |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(2)).Judge=="ERROR"&&w.GetPoint(Key(2)).ErrorXUm is null&&!w.GetPoint(Key(3)).IsMeasurementStateCleared) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(3)) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.BuildBulkCandidate()) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildBulkCandidate() |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("state_copy_is_captured_and_reference_later_measurement_does_not_resurrect_target",()=> { var w=Workspace([Blank(1),Point(2)]);Copy(w,Key(1),Key(2));var captured=w.GetPoint(Key(2));w.RecordMeasurement(Key(1),Measur… |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Blank(1),Point(2)]) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Blank(1) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,Key(1),Key(2)) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1),Measurement(4,5,raw:"FRESH-REFERENCE")) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(4,5,raw:"FRESH-REFERENCE") |
| 37 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Blank(1),Point(2)]); |
| 37 | local-declaration | 지역 변수를 선언합니다: var captured=w.GetPoint(Key(2)); |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Blank(1),Point(2)]) |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: captured=w.GetPoint(Key(2)) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(2))==captured&&w.CanCopyReferenceState(Key(2))&&!w.PreviewBulkCorrection().Keys.Contains(Key(2))) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CanCopyReferenceState(Key(2)) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection().Keys.Contains(Key(2)) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("state_copy_stale_preview_and_blank_reason_are_non_mutating",()=> { var w=Workspace([Blank(1),Point(2)]);var preview=w.PreviewReferenceStateCopy(Key(1),[Key(2)]);var target=w.GetPoint(Key(2)); Throws(()=>w.ConfirmR… |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Blank(1),Point(2)]) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Blank(1) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceStateCopy(Key(1),[Key(2)]) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 42 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Blank(1),Point(2)]); |
| 42 | local-declaration | 지역 변수를 선언합니다: var preview=w.PreviewReferenceStateCopy(Key(1),[Key(2)]); |
| 42 | local-declaration | 지역 변수를 선언합니다: var target=w.GetPoint(Key(2)); |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Blank(1),Point(2)]) |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: preview=w.PreviewReferenceStateCopy(Key(1),[Key(2)]) |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: target=w.GetPoint(Key(2)) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.ConfirmReferenceStateCopy(preview,[Key(2)]," ")) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceStateCopy(preview,[Key(2)]," ") |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(2))==target) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1),Measurement(1,1)) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1,1) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.ConfirmReferenceStateCopy(preview,[Key(2)],"stale")) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceStateCopy(preview,[Key(2)],"stale") |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(2))==target) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("state_copy_session_roundtrip_keeps_nonzero_base_and_empty_metadata_without_fake_raw",()=> { var w=Workspace([Blank(1),Point(2)],new(){[Key(2)]=new(17,-9)});Copy(w,Key(1),Key(2));var session=JsonSerializer.Deserial… |
| 48 | assignment | 값을 대상에 대입합니다: [Key(2)]=new(17,-9) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Blank(1),Point(2)],new(){[Key(2)]=new(17,-9)}) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Blank(1) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[Key(2)]=new(17,-9)} |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(17,-9) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,Key(1),Key(2)) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Deserialize<ST_MANUAL_SESSION>(JsonSerializer.Serialize(w.CaptureSession())) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(w.CaptureSession()) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 48 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Blank(1),Point(2)],new(){[Key(2)]=new(17,-9)}); |
| 48 | local-declaration | 지역 변수를 선언합니다: var session=JsonSerializer.Deserialize<ST_MANUAL_SESSION>(JsonSerializer.Serialize(w.CaptureSession()))!; |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Blank(1),Point(2)],new(){[Key(2)]=new(17,-9)}) |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: session=JsonSerializer.Deserialize<ST_MANUAL_SESSION>(JsonSerializer.Serialize(w.CaptureSession()))! |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(session,Initial,[Blank(1),Point(2)],w.ActiveOffsets,InsideField) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Blank(1) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 49 | local-declaration | 지역 변수를 선언합니다: var restored=new CManualInspectionWorkspace(); |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: restored=new CManualInspectionWorkspace() |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.GetPoint(Key(2)).IsMeasurementStateCleared&&restored.GetPoint(Key(2)).StateCopySource==w.GetPoint(Key(2)).StateCopySource&&restored.GetPoint(Key(2)).OriginalMeasurement==w.GetPoint(Key(2)).OriginalMeasureme… |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(Key(2)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(Key(2)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(Key(2)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(restored.ActiveOffsets[Key(2)],17,-9) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>restored.ResolveReferenceValue(Key(2))) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.ResolveReferenceValue(Key(2)) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("state_copy_tampered_ok_self_missing_reference_and_foreign_frame_are_rejected",()=> { var w=Workspace([Blank(1),Point(2)]);Copy(w,Key(1),Key(2));var saved=w.CaptureSession();var p=w.GetPoint(Key(2)); foreach(var ba… |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Blank(1),Point(2)]) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Blank(1) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,Key(1),Key(2)) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 55 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Blank(1),Point(2)]); |
| 55 | local-declaration | 지역 변수를 선언합니다: var saved=w.CaptureSession(); |
| 55 | local-declaration | 지역 변수를 선언합니다: var p=w.GetPoint(Key(2)); |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Blank(1),Point(2)]) |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: saved=w.CaptureSession() |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: p=w.GetPoint(Key(2)) |
| 56 | assignment | 값을 대상에 대입합니다: Judge="OK" |
| 56 | assignment | 값을 대상에 대입합니다: StateCopySource=p.StateCopySource! with{Judge="OK"} |
| 56 | assignment | 값을 대상에 대입합니다: Judge="OK" |
| 56 | assignment | 값을 대상에 대입합니다: StateCopySource=p.StateCopySource! with{ReferenceKey=p.Key} |
| 56 | assignment | 값을 대상에 대입합니다: ReferenceKey=p.Key |
| 56 | assignment | 값을 대상에 대입합니다: StateCopySource=p.StateCopySource! with{ReferenceKey="MISSING"} |
| 56 | assignment | 값을 대상에 대입합니다: ReferenceKey="MISSING" |
| 56 | assignment | 값을 대상에 대입합니다: StateCopySource=p.StateCopySource! with{CoordinateSignature="OTHER"} |
| 56 | assignment | 값을 대상에 대입합니다: CoordinateSignature="OTHER" |
| 56 | assignment | 값을 대상에 대입합니다: StateCopySource=p.StateCopySource! with{RecipeId="OTHER"} |
| 56 | assignment | 값을 대상에 대입합니다: RecipeId="OTHER" |
| 56 | foreach | 컬렉션 요소를 순회합니다: foreach (var bad in new[]{p with{Judge="OK",StateCopySource=p.StateCopySource! with{Judge="OK"}},p with{StateCopySource=p.StateCopySource! with{ReferenceKey=p.Key}},p with{StateCopySource=p.StateCopySource! with{ReferenceKey="MISS |
| 58 | assignment | 값을 대상에 대입합니다: Points=saved.Points.Select(value=>value.Key==p.Key?bad:value).ToArray() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Points.Select(value=>value.Key==p.Key?bad:value).ToArray() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Points.Select(value=>value.Key==p.Key?bad:value) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 58 | conditional-expression | 조건에 따라 결과식을 선택합니다: value.Key==p.Key?bad:value |
| 58 | local-declaration | 지역 변수를 선언합니다: var session=saved with{Points=saved.Points.Select(value=>value.Key==p.Key?bad:value).ToArray()}; |
| 58 | local-declaration | 지역 변수를 선언합니다: var restored=new CManualInspectionWorkspace(); |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: session=saved with{Points=saved.Points.Select(value=>value.Key==p.Key?bad:value).ToArray()} |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: restored=new CManualInspectionWorkspace() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>restored.RestoreSession(session,Initial,[Blank(1),Point(2)],w.ActiveOffsets,InsideField)) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(session,Initial,[Blank(1),Point(2)],w.ActiveOffsets,InsideField) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Blank(1) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("state_copy_old_and_equal_time_external_sync_cannot_resurrect_cleared_result",()=> { var w=Workspace([Blank(1),Point(2)]);Copy(w,Key(1),Key(2));var p=w.GetPoint(Key(2));var at=p.StateCopySource!.CopiedAt; var incom… |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Blank(1),Point(2)]) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Blank(1) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,Key(1),Key(2)) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 64 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Blank(1),Point(2)]); |
| 64 | local-declaration | 지역 변수를 선언합니다: var p=w.GetPoint(Key(2)); |
| 64 | local-declaration | 지역 변수를 선언합니다: var at=p.StateCopySource!.CopiedAt; |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Blank(1),Point(2)]) |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: p=w.GetPoint(Key(2)) |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: at=p.StateCopySource!.CopiedAt |
| 65 | assignment | 값을 대상에 대입합니다: Source="IMPORTED" |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,9,9) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: at.AddTicks(-1) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.MergeImportedObservations([incoming],new Dictionary<string,DateTimeOffset>{{Key(2),t}})==0) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.MergeImportedObservations([incoming],new Dictionary<string,DateTimeOffset>{{Key(2),t}}) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,DateTimeOffset>{{Key(2),t}} |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 65 | foreach | 컬렉션 요소를 순회합니다: foreach (var t in new[]{at.AddTicks(-1),at}) |
| 65 | local-declaration | 지역 변수를 선언합니다: var incoming=Point(2,9,9) with{Source="IMPORTED"}; |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: incoming=Point(2,9,9) with{Source="IMPORTED"} |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(2))==p) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.MergeImportedObservations([incoming],new Dictionary<string,DateTimeOffset>{{Key(2),at.AddTicks(1)}})==1) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.MergeImportedObservations([incoming],new Dictionary<string,DateTimeOffset>{{Key(2),at.AddTicks(1)}}) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,DateTimeOffset>{{Key(2),at.AddTicks(1)}} |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: at.AddTicks(1) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.GetPoint(Key(2)).IsMeasurementStateCleared&&w.GetPoint(Key(2)).StateCopySource is null&&w.GetPoint(Key(2)).Source=="IMPORTED") |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("state_copy_clock_rollback_and_real_new_zero_measurement_clear_only_working_state",()=> { var future=DateTimeOffset.UtcNow.AddDays(1);var w=Workspace([Blank(1),Point(2) with{ExternalObservedAt=future}]);Copy(w,Key(… |
| 71 | assignment | 값을 대상에 대입합니다: ExternalObservedAt=future |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddDays(1) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Blank(1),Point(2) with{ExternalObservedAt=future}]) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Blank(1) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,Key(1),Key(2)) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(copied>future) |
| 71 | local-declaration | 지역 변수를 선언합니다: var future=DateTimeOffset.UtcNow.AddDays(1); |
| 71 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Blank(1),Point(2) with{ExternalObservedAt=future}]); |
| 71 | local-declaration | 지역 변수를 선언합니다: var copied=w.GetPoint(Key(2)).StateCopySource!.CopiedAt; |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: future=DateTimeOffset.UtcNow.AddDays(1) |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Blank(1),Point(2) with{ExternalObservedAt=future}]) |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: copied=w.GetPoint(Key(2)).StateCopySource!.CopiedAt |
| 72 | assignment | 값을 대상에 대입합니다: MeasuredAt=DateTimeOffset.UtcNow.AddDays(-2) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(2),Measurement(0,0,raw:"ACTUAL-ZERO") with{MeasuredAt=DateTimeOffset.UtcNow.AddDays(-2)}) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(0,0,raw:"ACTUAL-ZERO") |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddDays(-2) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 72 | local-declaration | 지역 변수를 선언합니다: var p=w.GetPoint(Key(2)); |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: p=w.GetPoint(Key(2)) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!p.IsMeasurementStateCleared&&p.StateCopySource is null&&p.IsDirectMeasurement&&p.Judge=="OK"&&p.HasFiniteError&&p.MeasurementStateChangedAt>copied) |
| 74 | assignment | 값을 대상에 대입합니다: Source="IMPORTED" |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,5,5) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.MergeImportedObservations([old],new Dictionary<string,DateTimeOffset>{{Key(2),copied}})==0) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.MergeImportedObservations([old],new Dictionary<string,DateTimeOffset>{{Key(2),copied}}) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,DateTimeOffset>{{Key(2),copied}} |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(2)).ErrorXUm==0) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 74 | local-declaration | 지역 변수를 선언합니다: var old=Point(2,5,5) with{Source="IMPORTED"}; |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: old=Point(2,5,5) with{Source="IMPORTED"} |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("state_copy_numeric_copy_and_saved_offset_init_clear_logical_metadata",()=> { var w=Workspace([Blank(1),Point(2),Point(3)]);Copy(w,Key(1),Key(2));w.ConfirmReferenceCopy(w.PreviewReferenceCopy(Key(3),[Key(2)]),[Key(… |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Blank(1),Point(2),Point(3)]) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Blank(1) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,Key(1),Key(2)) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(w.PreviewReferenceCopy(Key(3),[Key(2)]),[Key(2)],"replace absence with finite proof") |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(3),[Key(2)]) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 78 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Blank(1),Point(2),Point(3)]); |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Blank(1),Point(2),Point(3)]) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.GetPoint(Key(2)).IsMeasurementStateCleared&&w.GetPoint(Key(2)).StateCopySource is null&&w.GetPoint(Key(2)).ProxySource is not null) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,Key(1),Key(2)) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets() |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"INIT-AFTER-STATE") |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(2)).IsMeasurementOffsetInitialized&&!w.GetPoint(Key(2)).IsMeasurementStateCleared&&w.GetPoint(Key(2)).StateCopySource is null) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("state_copy_reconnect_does_not_invalidate_captured_metadata_or_promote_raw",()=> { var w=Workspace([Blank(1),Point(2)]);Copy(w,Key(1),Key(2));var points=w.Points.ToArray();var uncertain=Initial with{LineageValid=fa… |
| 85 | assignment | 값을 대상에 대입합니다: LineageValid=false |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Blank(1),Point(2)]) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Blank(1) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,Key(1),Key(2)) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.ToArray() |
| 85 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Blank(1),Point(2)]); |
| 85 | local-declaration | 지역 변수를 선언합니다: var points=w.Points.ToArray(); |
| 85 | local-declaration | 지역 변수를 선언합니다: var uncertain=Initial with{LineageValid=false}; |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Blank(1),Point(2)]) |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: points=w.Points.ToArray() |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: uncertain=Initial with{LineageValid=false} |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.Load(uncertain,points,w.ActiveOffsets,DefaultLimits,InsideField) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.ConfirmEditableMeasurementContext(Initial) |
| 86 | local-declaration | 지역 변수를 선언합니다: var restored=new CManualInspectionWorkspace(); |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: restored=new CManualInspectionWorkspace() |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.GetPoint(Key(2)).Source=="MANUAL_STATE"&&restored.GetPoint(Key(2)).IsMeasurementStateCleared&&!restored.GetPoint(Key(2)).IsDirectMeasurement) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(Key(2)) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(Key(2)) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(Key(2)) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.CaptureSession() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: other.RestoreSession(session,Initial,points,w.ActiveOffsets,InsideField) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(other.CanCopyReferenceState(Key(2))) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: other.CanCopyReferenceState(Key(2)) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 88 | local-declaration | 지역 변수를 선언합니다: var session=restored.CaptureSession(); |
| 88 | local-declaration | 지역 변수를 선언합니다: var other=new CManualInspectionWorkspace(); |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: session=restored.CaptureSession() |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: other=new CManualInspectionWorkspace() |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("state_copy_failed_measurement_retirement_never_revives_prior_applied_base_or_raw",()=> { foreach(var nextOperation in new[]{false,true}) { var w=Workspace([Blank(1),Point(2) with{HasAppliedOffsetEvidence=true},Poi… |
| 92 | foreach | 컬렉션 요소를 순회합니다: foreach (var nextOperation in new[]{false,true}) |
| 94 | assignment | 값을 대상에 대입합니다: HasAppliedOffsetEvidence=true |
| 94 | assignment | 값을 대상에 대입합니다: [Key(2)]=new(13,-8) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Blank(1),Point(2) with{HasAppliedOffsetEvidence=true},Point(3)],new(){[Key(2)]=new(13,-8)}) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Blank(1) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[Key(2)]=new(13,-8)} |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(13,-8) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,Key(1),Key(2)) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 94 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Blank(1),Point(2) with{HasAppliedOffsetEvidence=true},Point(3)],new(){[Key(2)]=new(13,-8)}); |
| 94 | local-declaration | 지역 변수를 선언합니다: var captured=w.GetPoint(Key(2)); |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Blank(1),Point(2) with{HasAppliedOffsetEvidence=true},Point(3)],new(){[Key(2)]=new(13,-8)}) |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: captured=w.GetPoint(Key(2)) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(2)])) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(2)]) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(op.Id,EN_MANUAL_OPERATION_STATE.Error,"no camera response") |
| 95 | local-declaration | 지역 변수를 선언합니다: var op=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(2)])); |
| 95 | variable-initializer | 변수의 초기값을 지정합니다: op=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(2)])) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Move,[Key(3)])) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Move,[Key(3)]) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.MarkOperationPointCompleted(next.Id,Key(3)) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(next.Id) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ReleaseIncompleteOperation("explicit idle recovery") |
| 96 | else | 앞 조건이 거짓인 경로입니다: else |
| 96 | if | 조건에 따라 분기합니다: if (nextOperation) |
| 96 | local-declaration | 지역 변수를 선언합니다: var next=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Move,[Key(3)])); |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: next=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Move,[Key(3)])) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(p.IsMeasurementStateCleared&&p.StateCopySource==captured.StateCopySource&&p.Judge=="UNMEASURED"&&p.OriginalMeasurement==captured.OriginalMeasurement&&p.MeasurementStateChangedAt>captured.MeasurementStateChangedAt) |
| 97 | local-declaration | 지역 변수를 선언합니다: var p=w.GetPoint(Key(2)); |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: p=w.GetPoint(Key(2)) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(2)],13,-8) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.CanCopyReferenceState(Key(2))) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CanCopyReferenceState(Key(2)) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.ResolveReferenceValue(Key(2))) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ResolveReferenceValue(Key(2)) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,Key(2),Key(3)) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(3)).IsMeasurementStateCleared) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(3)) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("state_copy_foreign_import_original_provenance_survives_init_absolute_save_and_undo",()=> { foreach(var initialize in new[]{false,true}) { var foreign=Point(2) with{Source="IMPORTED",AdoptedFileMeasurement=null,Ori… |
| 103 | foreach | 컬렉션 요소를 순회합니다: foreach (var initialize in new[]{false,true}) |
| 105 | assignment | 값을 대상에 대입합니다: Source="IMPORTED" |
| 105 | assignment | 값을 대상에 대입합니다: AdoptedFileMeasurement=null |
| 105 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=Measurement(5,6) with{RunId="FOREIGN",CoordinateSignature="FOREIGN"} |
| 105 | assignment | 값을 대상에 대입합니다: RunId="FOREIGN" |
| 105 | assignment | 값을 대상에 대입합니다: CoordinateSignature="FOREIGN" |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(5,6) |
| 105 | local-declaration | 지역 변수를 선언합니다: var foreign=Point(2) with{Source="IMPORTED",AdoptedFileMeasurement=null,OriginalMeasurement=Measurement(5,6) with{RunId="FOREIGN",CoordinateSignature="FOREIGN"}}; |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: foreign=Point(2) with{Source="IMPORTED",AdoptedFileMeasurement=null,OriginalMeasurement=Measurement(5,6) with{RunId="FOREIGN",CoordinateSignature="FOREIGN"}} |
| 106 | assignment | 값을 대상에 대입합니다: [Key(2)]=new(13,-8) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Blank(1),foreign],new(){[Key(2)]=new(13,-8)}) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Blank(1) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){[Key(2)]=new(13,-8)} |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(13,-8) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,Key(1),Key(2)) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 106 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([Blank(1),foreign],new(){[Key(2)]=new(13,-8)}); |
| 106 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([Blank(1),foreign],new(){[Key(2)]=new(13,-8)}) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.InitializeMeasurementOffsets() |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildOffsetReplacementCandidate(w.ActiveOffsets.ToDictionary(pair=>pair.Key,_=>new ST_MANUAL_OFFSET(4,5)),"synthetic absolute baseline",false) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ActiveOffsets.ToDictionary(pair=>pair.Key,_=>new ST_MANUAL_OFFSET(4,5)) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(4,5) |
| 107 | else | 앞 조건이 거짓인 경로입니다: else |
| 107 | if | 조건에 따라 분기합니다: if (initialize) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"STATE-REPLACED") |
| 108 | local-declaration | 지역 변수를 선언합니다: var current=w.Context!; |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: current=w.Context! |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(w.CaptureSession(),current,[Blank(1),foreign],w.ActiveOffsets,InsideField) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Blank(1) |
| 109 | local-declaration | 지역 변수를 선언합니다: var restored=new CManualInspectionWorkspace(); |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: restored=new CManualInspectionWorkspace() |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.Context!.LineageValid&&restored.GetPoint(Key(2)).Source=="IMPORTED"&&restored.GetPoint(Key(2)).OriginalMeasurement==foreign.OriginalMeasurement) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(Key(2)) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(Key(2)) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitRestored(undo,"STATE-UNDO","restore original baseline") |
| 111 | local-declaration | 지역 변수를 선언합니다: var undo=w.CreateRestorePreviousSnapshot(); |
| 111 | variable-initializer | 변수의 초기값을 지정합니다: undo=w.CreateRestorePreviousSnapshot() |
| 112 | assignment | 값을 대상에 대입합니다: restored=new() |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(w.CaptureSession(),w.Context!,[Blank(1),foreign],w.ActiveOffsets,InsideField) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Blank(1) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.Context!.LineageValid&&restored.GetPoint(Key(2)).Source=="IMPORTED") |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(Key(2)) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("state_copy_absence_shared_shot_save_preserves_captured_state_and_actual_ng_raw",()=> { foreach(var judge in new[]{"UNMEASURED","ERROR","NG"}) { var source=Blank(1) with{Judge=judge,Source="MANUAL_STATE",IsMeasurem… |
| 117 | foreach | 컬렉션 요소를 순회합니다: foreach (var judge in new[]{"UNMEASURED","ERROR","NG"}) |
| 119 | assignment | 값을 대상에 대입합니다: Judge=judge |
| 119 | assignment | 값을 대상에 대입합니다: Source="MANUAL_STATE" |
| 119 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared=true |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Blank(1) |
| 119 | local-declaration | 지역 변수를 선언합니다: var source=Blank(1) with{Judge=judge,Source="MANUAL_STATE",IsMeasurementStateCleared=true, StateCopySource=new(Key(3),judge,"captured status fixture",Initial.RunId,Initial.CoordinateSignature,DateTimeOffset.UtcNow){RecipeId=Initia |
| 119 | variable-initializer | 변수의 초기값을 지정합니다: source=Blank(1) with{Judge=judge,Source="MANUAL_STATE",IsMeasurementStateCleared=true, StateCopySource=new(Key(3),judge,"captured status fixture",Initial.RunId,Initial.CoordinateSignature,DateTimeOffset.UtcNow){RecipeId=Initial.Re |
| 120 | assignment | 값을 대상에 대입합니다: StateCopySource=new(Key(3),judge,"captured status fixture",Initial.RunId,Initial.CoordinateSignature,DateTimeOffset.UtcNow){RecipeId=Initial.RecipeId} |
| 120 | assignment | 값을 대상에 대입합니다: RecipeId=Initial.RecipeId |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(Key(3),judge,"captured status fixture",Initial.RunId,Initial.CoordinateSignature,DateTimeOffset.UtcNow){RecipeId=Initial.RecipeId} |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,8,9,"NG") |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2,2,3,beam:12) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Blank(3) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([source,target,sibling,origin]) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy(w,Key(1),Key(2)) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 121 | local-declaration | 지역 변수를 선언합니다: var target=Point(2,8,9,"NG"); |
| 121 | local-declaration | 지역 변수를 선언합니다: var sibling=Point(2,2,3,beam:12); |
| 121 | local-declaration | 지역 변수를 선언합니다: var origin=Blank(3); |
| 121 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([source,target,sibling,origin]); |
| 121 | local-declaration | 지역 변수를 선언합니다: var captured=w.GetPoint(Key(2)); |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: target=Point(2,8,9,"NG") |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: sibling=Point(2,2,3,beam:12) |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: origin=Blank(3) |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([source,target,sibling,origin]) |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: captured=w.GetPoint(Key(2)) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([sibling.Key]) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"SHARED-SHOT-STATE") |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(p.IsMeasurementStateCleared&&p.StateCopySource==captured.StateCopySource&&p.Judge==judge&&p.Source=="MANUAL_STATE"&&p.HasAppliedOffsetEvidence&&p.OriginalMeasurement==target.OriginalMeasurement) |
| 123 | local-declaration | 지역 변수를 선언합니다: var p=w.GetPoint(Key(2)); |
| 123 | variable-initializer | 변수의 초기값을 지정합니다: p=w.GetPoint(Key(2)) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[p.Key],2,3) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(w.CaptureSession(),w.Context!,[source,target,sibling,origin],w.ActiveOffsets,InsideField) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.Context!.LineageValid&&restored.GetPoint(p.Key).IsMeasurementStateCleared) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(p.Key) |
| 124 | local-declaration | 지역 변수를 선언합니다: var restored=new CManualInspectionWorkspace(); |
| 124 | variable-initializer | 변수의 초기값을 지정합니다: restored=new CManualInspectionWorkspace() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunFirstLoadStateChecks"]
 N0["L56 foreach"]
 M -->|포함| N0
 N1["L65 foreach"]
 M -->|포함| N1
 N2["L92 foreach"]
 M -->|포함| N2
 N3["L96 else"]
 N2 -->|포함| N3
 N4["L96 if"]
 N2 -->|포함| N4
 N5["L103 foreach"]
 M -->|포함| N5
 N6["L107 else"]
 N5 -->|포함| N6
 N7["L107 if"]
 N5 -->|포함| N7
 N8["L117 foreach"]
 M -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Blank` · L8–8

[tests/ManualInspection/FirstLoadStateCases.cs:8–8](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/FirstLoadStateCases.cs#L8-L8)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Blank(int, bool) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT |
| 소속 타입 | source:tests/ManualInspection/FirstLoadStateCases.cs:75:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shot | int | None | False /  |
| init | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 8 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 8 | assignment | 값을 대상에 대입합니다: Judge="UNMEASURED" |
| 8 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 8 | assignment | 값을 대상에 대입합니다: ErrorXUm=null |
| 8 | assignment | 값을 대상에 대입합니다: ErrorYUm=null |
| 8 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=null |
| 8 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=init |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(shot) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Copy` · L9–9

[tests/ManualInspection/FirstLoadStateCases.cs:9–9](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/FirstLoadStateCases.cs#L9-L9)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Copy(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, string, string) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/FirstLoadStateCases.cs:75:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| w | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace | None | False /  |
| source | string | None | False /  |
| target | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 9 | w.ConfirmReferenceStateCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceStateCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:903 |
| 9 | w.PreviewReferenceStateCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceStateCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:884 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceStateCopy(w.PreviewReferenceStateCopy(source,[target]),[target],"synthetic captured absence") |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceStateCopy(source,[target]) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/tests/ManualInspection/FirstLoadStateCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
