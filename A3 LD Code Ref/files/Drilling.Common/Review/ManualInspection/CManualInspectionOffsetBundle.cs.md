# Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 1ae1e0ec14397888be6f3d084c575f7c210c34af |
| 원본 SHA256 | 8d5080ed5b55f6541ee5488e43cb416aee4d3a5da1c62aebb4318ef8fd6933b2 |
| 파일 분류 | code |
| 원본 크기/행 | 12,350 bytes / 189 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs) |

## 파일의 역할과 읽는 순서

리뷰 계획·측정·결과 해석 계층입니다. 물리 이동 좌표와 Vision 식별 패킷, 측정 저장의 역할을 별도로 확인합니다.

![파일 관계도](../../../../diagrams/files/4d67c898190750c72b72.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| ST_MANUAL_OFFSET_BUNDLE | RecordDeclaration | 15–36 | ST_MANUAL_OFFSET_BUNDLE |
| ST_MANUAL_OFFSET_BUNDLE_POINT | RecordDeclaration | 38–39 | ST_MANUAL_OFFSET_BUNDLE_POINT |
| ST_MANUAL_OFFSET_BUNDLE_ROW | RecordDeclaration | 42–47 | ST_MANUAL_OFFSET_BUNDLE_ROW |
| ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW | RecordDeclaration | 50–55 | ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW |
| ST_MANUAL_OFFSET_BUNDLE_SHOT | RecordDeclaration | 62–72 | ST_MANUAL_OFFSET_BUNDLE_SHOT |
| CManualInspectionOffsetBundle | ClassDeclaration | 74–189 | CManualInspectionOffsetBundle |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| SchemaVersion | PropertyDeclaration | L17–17 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.SchemaVersion |
| get_SchemaVersion | GetAccessorDeclaration | L17–17 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.SchemaVersion.get |
| set_SchemaVersion | InitAccessorDeclaration | L17–17 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.SchemaVersion.init |
| ProgramVersion | PropertyDeclaration | L18–18 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ProgramVersion |
| get_ProgramVersion | GetAccessorDeclaration | L18–18 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ProgramVersion.get |
| set_ProgramVersion | InitAccessorDeclaration | L18–18 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ProgramVersion.init |
| RecipeId | PropertyDeclaration | L19–19 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.RecipeId |
| get_RecipeId | GetAccessorDeclaration | L19–19 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.RecipeId.get |
| set_RecipeId | InitAccessorDeclaration | L19–19 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.RecipeId.init |
| CoordinateSignature | PropertyDeclaration | L20–20 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.CoordinateSignature |
| get_CoordinateSignature | GetAccessorDeclaration | L20–20 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.CoordinateSignature.get |
| set_CoordinateSignature | InitAccessorDeclaration | L20–20 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.CoordinateSignature.init |
| ActiveOffsetFileName | PropertyDeclaration | L21–21 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ActiveOffsetFileName |
| get_ActiveOffsetFileName | GetAccessorDeclaration | L21–21 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ActiveOffsetFileName.get |
| set_ActiveOffsetFileName | InitAccessorDeclaration | L21–21 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ActiveOffsetFileName.init |
| ActiveOffsetContentSha256 | PropertyDeclaration | L22–22 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ActiveOffsetContentSha256 |
| get_ActiveOffsetContentSha256 | GetAccessorDeclaration | L22–22 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ActiveOffsetContentSha256.get |
| set_ActiveOffsetContentSha256 | InitAccessorDeclaration | L22–22 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ActiveOffsetContentSha256.init |
| ExportedAt | PropertyDeclaration | L23–23 | System.DateTimeOffset Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ExportedAt |
| get_ExportedAt | GetAccessorDeclaration | L23–23 | System.DateTimeOffset Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ExportedAt.get |
| set_ExportedAt | InitAccessorDeclaration | L23–23 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ExportedAt.init |
| IsDraft | PropertyDeclaration | L24–24 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.IsDraft |
| get_IsDraft | GetAccessorDeclaration | L24–24 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.IsDraft.get |
| set_IsDraft | InitAccessorDeclaration | L24–24 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.IsDraft.init |
| InitializeAllReviewRows | PropertyDeclaration | L25–25 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.InitializeAllReviewRows |
| get_InitializeAllReviewRows | GetAccessorDeclaration | L25–25 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.InitializeAllReviewRows.get |
| set_InitializeAllReviewRows | InitAccessorDeclaration | L25–25 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.InitializeAllReviewRows.init |
| ReviewCoordinateSpace | PropertyDeclaration | L26–26 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ReviewCoordinateSpace |
| get_ReviewCoordinateSpace | GetAccessorDeclaration | L26–26 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ReviewCoordinateSpace.get |
| set_ReviewCoordinateSpace | InitAccessorDeclaration | L26–26 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ReviewCoordinateSpace.init |
| ReviewUnit | PropertyDeclaration | L27–27 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ReviewUnit |
| get_ReviewUnit | GetAccessorDeclaration | L27–27 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ReviewUnit.get |
| set_ReviewUnit | InitAccessorDeclaration | L27–27 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ReviewUnit.init |
| FinalCoordinateSpace | PropertyDeclaration | L28–28 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.FinalCoordinateSpace |
| get_FinalCoordinateSpace | GetAccessorDeclaration | L28–28 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.FinalCoordinateSpace.get |
| set_FinalCoordinateSpace | InitAccessorDeclaration | L28–28 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.FinalCoordinateSpace.init |
| FinalCoordinateUnit | PropertyDeclaration | L29–29 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.FinalCoordinateUnit |
| get_FinalCoordinateUnit | GetAccessorDeclaration | L29–29 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.FinalCoordinateUnit.get |
| set_FinalCoordinateUnit | InitAccessorDeclaration | L29–29 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.FinalCoordinateUnit.init |
| ProtectedSnapshotPolicy | PropertyDeclaration | L30–30 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ProtectedSnapshotPolicy |
| get_ProtectedSnapshotPolicy | GetAccessorDeclaration | L30–30 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ProtectedSnapshotPolicy.get |
| set_ProtectedSnapshotPolicy | InitAccessorDeclaration | L30–30 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ProtectedSnapshotPolicy.init |
| Points | PropertyDeclaration | L31–31 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT> Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.Points |
| get_Points | GetAccessorDeclaration | L31–31 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT> Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.Points.get |
| set_Points | InitAccessorDeclaration | L31–31 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.Points.init |
| ReviewRows | PropertyDeclaration | L32–32 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW> Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ReviewRows |
| get_ReviewRows | GetAccessorDeclaration | L32–32 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW> Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ReviewRows.get |
| set_ReviewRows | InitAccessorDeclaration | L32–32 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ReviewRows.init |
| RetainedHistoricalRows | PropertyDeclaration | L33–33 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW> Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.RetainedHistoricalRows |
| get_RetainedHistoricalRows | GetAccessorDeclaration | L33–33 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW> Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.RetainedHistoricalRows.get |
| set_RetainedHistoricalRows | InitAccessorDeclaration | L33–33 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.RetainedHistoricalRows.init |
| ProtectedParameters | PropertyDeclaration | L34–34 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ProtectedParameters |
| get_ProtectedParameters | GetAccessorDeclaration | L34–34 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ProtectedParameters.get |
| set_ProtectedParameters | InitAccessorDeclaration | L34–34 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ProtectedParameters.init |
| FinalCoordinates | PropertyDeclaration | L35–35 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT> Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.FinalCoordinates |
| get_FinalCoordinates | GetAccessorDeclaration | L35–35 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT> Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.FinalCoordinates.get |
| set_FinalCoordinates | InitAccessorDeclaration | L35–35 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.FinalCoordinates.init |
| IsMeasurementOffsetInitialized | PropertyDeclaration | L45–45 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW.IsMeasurementOffsetInitialized |
| get_IsMeasurementOffsetInitialized | GetAccessorDeclaration | L45–45 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW.IsMeasurementOffsetInitialized.get |
| set_IsMeasurementOffsetInitialized | InitAccessorDeclaration | L45–45 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW.IsMeasurementOffsetInitialized.init |
| MeasurementInitializedAt | PropertyDeclaration | L46–46 | System.DateTimeOffset? Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW.MeasurementInitializedAt |
| get_MeasurementInitializedAt | GetAccessorDeclaration | L46–46 | System.DateTimeOffset? Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW.MeasurementInitializedAt.get |
| set_MeasurementInitializedAt | InitAccessorDeclaration | L46–46 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW.MeasurementInitializedAt.init |
| IsMeasurementOffsetInitialized | PropertyDeclaration | L53–53 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW.IsMeasurementOffsetInitialized |
| get_IsMeasurementOffsetInitialized | GetAccessorDeclaration | L53–53 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW.IsMeasurementOffsetInitialized.get |
| set_IsMeasurementOffsetInitialized | InitAccessorDeclaration | L53–53 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW.IsMeasurementOffsetInitialized.init |
| MeasurementInitializedAt | PropertyDeclaration | L54–54 | System.DateTimeOffset? Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW.MeasurementInitializedAt |
| get_MeasurementInitializedAt | GetAccessorDeclaration | L54–54 | System.DateTimeOffset? Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW.MeasurementInitializedAt.get |
| set_MeasurementInitializedAt | InitAccessorDeclaration | L54–54 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW.MeasurementInitializedAt.init |
| Schema | FieldDeclaration | L76–76 | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Schema |
| LegacySchema | FieldDeclaration | L77–77 | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.LegacySchema |
| ProgramVersion | FieldDeclaration | L78–78 | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.ProgramVersion |
| ReferenceOnly | FieldDeclaration | L79–79 | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.ReferenceOnly |
| JsonOptions | FieldDeclaration | L80–84 | System.Text.Json.JsonSerializerOptions Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.JsonOptions |
| ProtectedGlobalKeys | FieldDeclaration | L85–92 | System.Collections.Generic.HashSet<string> Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.ProtectedGlobalKeys |
| IsProtectedParameter | MethodDeclaration | L93–100 | bool Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.IsProtectedParameter(string) |
| Serialize | MethodDeclaration | L102–106 | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Serialize(Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE) |
| Deserialize | MethodDeclaration | L108–116 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Deserialize(string) |
| Validate | MethodDeclaration | L118–170 | void Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Validate(Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE) |
| RowKey | MethodDeclaration | L172–172 | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.RowKey(int, string) |
| ValidShot | MethodDeclaration | L173–174 | bool Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.ValidShot(string?) |
| Finite | MethodDeclaration | L175–175 | bool Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Finite(params double[]) |
| CheckUniqueProperties | MethodDeclaration | L176–188 | void Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.CheckUniqueProperties(System.Text.Json.JsonElement) |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `SchemaVersion` · L17–17

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.SchemaVersion |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SchemaVersion` · L17–17

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.SchemaVersion.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_SchemaVersion` · L17–17

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.SchemaVersion.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ProgramVersion` · L18–18

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ProgramVersion |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ProgramVersion` · L18–18

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ProgramVersion.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ProgramVersion` · L18–18

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ProgramVersion.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RecipeId` · L19–19

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.RecipeId |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RecipeId` · L19–19

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.RecipeId.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_RecipeId` · L19–19

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.RecipeId.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CoordinateSignature` · L20–20

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.CoordinateSignature |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CoordinateSignature` · L20–20

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.CoordinateSignature.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CoordinateSignature` · L20–20

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.CoordinateSignature.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ActiveOffsetFileName` · L21–21

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ActiveOffsetFileName |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ActiveOffsetFileName` · L21–21

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ActiveOffsetFileName.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ActiveOffsetFileName` · L21–21

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ActiveOffsetFileName.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ActiveOffsetContentSha256` · L22–22

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ActiveOffsetContentSha256 |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ActiveOffsetContentSha256` · L22–22

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ActiveOffsetContentSha256.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ActiveOffsetContentSha256` · L22–22

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ActiveOffsetContentSha256.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ExportedAt` · L23–23

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ExportedAt |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.DateTimeOffset |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ExportedAt` · L23–23

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ExportedAt.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.DateTimeOffset |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ExportedAt` · L23–23

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ExportedAt.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.DateTimeOffset | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsDraft` · L24–24

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.IsDraft |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsDraft` · L24–24

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.IsDraft.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsDraft` · L24–24

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.IsDraft.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `InitializeAllReviewRows` · L25–25

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.InitializeAllReviewRows |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_InitializeAllReviewRows` · L25–25

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.InitializeAllReviewRows.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_InitializeAllReviewRows` · L25–25

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.InitializeAllReviewRows.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReviewCoordinateSpace` · L26–26

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ReviewCoordinateSpace |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReviewCoordinateSpace` · L26–26

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ReviewCoordinateSpace.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReviewCoordinateSpace` · L26–26

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ReviewCoordinateSpace.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReviewUnit` · L27–27

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ReviewUnit |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReviewUnit` · L27–27

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ReviewUnit.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReviewUnit` · L27–27

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ReviewUnit.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FinalCoordinateSpace` · L28–28

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.FinalCoordinateSpace |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FinalCoordinateSpace` · L28–28

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.FinalCoordinateSpace.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FinalCoordinateSpace` · L28–28

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.FinalCoordinateSpace.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FinalCoordinateUnit` · L29–29

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L29-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.FinalCoordinateUnit |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FinalCoordinateUnit` · L29–29

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L29-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.FinalCoordinateUnit.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FinalCoordinateUnit` · L29–29

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L29-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.FinalCoordinateUnit.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ProtectedSnapshotPolicy` · L30–30

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L30-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ProtectedSnapshotPolicy |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ProtectedSnapshotPolicy` · L30–30

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L30-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ProtectedSnapshotPolicy.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ProtectedSnapshotPolicy` · L30–30

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L30-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ProtectedSnapshotPolicy.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Points` · L31–31

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L31-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT> Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.Points |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Points` · L31–31

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L31-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT> Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.Points.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Points` · L31–31

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L31-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.Points.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReviewRows` · L32–32

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L32-L32)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW> Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ReviewRows |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReviewRows` · L32–32

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L32-L32)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW> Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ReviewRows.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReviewRows` · L32–32

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L32-L32)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ReviewRows.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RetainedHistoricalRows` · L33–33

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L33-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW> Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.RetainedHistoricalRows |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RetainedHistoricalRows` · L33–33

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L33-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW> Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.RetainedHistoricalRows.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_RetainedHistoricalRows` · L33–33

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L33-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.RetainedHistoricalRows.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ProtectedParameters` · L34–34

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ProtectedParameters |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, string> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 34 | new Dictionary<string,string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,string>() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ProtectedParameters` · L34–34

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ProtectedParameters.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, string> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ProtectedParameters` · L34–34

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.ProtectedParameters.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FinalCoordinates` · L35–35

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L35-L35)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT> Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.FinalCoordinates |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FinalCoordinates` · L35–35

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L35-L35)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT> Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.FinalCoordinates.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FinalCoordinates` · L35–35

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L35-L35)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE.FinalCoordinates.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:638:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsMeasurementOffsetInitialized` · L45–45

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L45-L45)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW.IsMeasurementOffsetInitialized |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:2259:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>True only for an explicit measurement-offset reset; a measured zero remains false.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsMeasurementOffsetInitialized` · L45–45

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L45-L45)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW.IsMeasurementOffsetInitialized.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:2259:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsMeasurementOffsetInitialized` · L45–45

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L45-L45)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW.IsMeasurementOffsetInitialized.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:2259:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MeasurementInitializedAt` · L46–46

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L46-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset? Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW.MeasurementInitializedAt |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.DateTimeOffset? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:2259:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MeasurementInitializedAt` · L46–46

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L46-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset? Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW.MeasurementInitializedAt.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.DateTimeOffset? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:2259:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_MeasurementInitializedAt` · L46–46

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L46-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW.MeasurementInitializedAt.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:2259:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.DateTimeOffset? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsMeasurementOffsetInitialized` · L53–53

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L53-L53)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW.IsMeasurementOffsetInitialized |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:2725:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsMeasurementOffsetInitialized` · L53–53

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L53-L53)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW.IsMeasurementOffsetInitialized.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:2725:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsMeasurementOffsetInitialized` · L53–53

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L53-L53)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW.IsMeasurementOffsetInitialized.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:2725:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MeasurementInitializedAt` · L54–54

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L54-L54)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset? Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW.MeasurementInitializedAt |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.DateTimeOffset? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:2725:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MeasurementInitializedAt` · L54–54

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L54-L54)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset? Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW.MeasurementInitializedAt.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.DateTimeOffset? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:2725:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_MeasurementInitializedAt` · L54–54

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L54-L54)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW.MeasurementInitializedAt.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:2725:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.DateTimeOffset? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Schema` · L76–76

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L76-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Schema |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:4189:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: Schema = "a3-manual-inspection-offsets/2" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `LegacySchema` · L77–77

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L77-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.LegacySchema |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:4189:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: LegacySchema = "a3-manual-inspection-offsets/1" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ProgramVersion` · L78–78

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.ProgramVersion |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:4189:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: ProgramVersion = "11.26.0" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ReferenceOnly` · L79–79

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L79-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.ReferenceOnly |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:4189:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: ReferenceOnly = "REFERENCE_ONLY_NEVER_APPLY_PROTECTED_SETTINGS" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `JsonOptions` · L80–84

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:80–84](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L80-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Text.Json.JsonSerializerOptions Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.JsonOptions |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Text.Json.JsonSerializerOptions |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:4189:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 80 | new | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { PropertyNamingPolicy = JsonNamingPolicy.CamelCase, WriteIndented = true, UnmappedMemberHandling = JsonUnmappedMemberHandling.Disallow } |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: JsonOptions = new() { PropertyNamingPolicy = JsonNamingPolicy.CamelCase, WriteIndented = true, UnmappedMemberHandling = JsonUnmappedMemberHandling.Disallow } |
| 82 | assignment | 값을 대상에 대입합니다: PropertyNamingPolicy = JsonNamingPolicy.CamelCase |
| 82 | assignment | 값을 대상에 대입합니다: WriteIndented = true |
| 83 | assignment | 값을 대상에 대입합니다: UnmappedMemberHandling = JsonUnmappedMemberHandling.Disallow |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ProtectedGlobalKeys` · L85–92

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:85–92](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L85-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.HashSet<string> Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.ProtectedGlobalKeys |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Generic.HashSet<string> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:4189:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 85 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.OrdinalIgnoreCase) { "HeadGapX", "HeadGapY", "REVIEW_TO_HEAD1_GAP_Y", "SCAN_ENCODER_SCALE", "STAGE_SCAN_DIRECTION_Y", "ESC_EDGE_TO_GLASS_EDGE", "ESC_EDGE_TO_GLASS_EDGE_X", "GLASS_CENTER_TO_SCANNER_CENT… |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: ProtectedGlobalKeys = new(StringComparer.OrdinalIgnoreCase) { "HeadGapX", "HeadGapY", "REVIEW_TO_HEAD1_GAP_Y", "SCAN_ENCODER_SCALE", "STAGE_SCAN_DIRECTION_Y", "ESC_EDGE_TO_GLASS_EDGE", "ESC_EDGE_TO_GLASS_EDGE_X", "GLASS_CENTER_TO_ |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsProtectedParameter` · L93–100

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:93–100](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L93-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.IsProtectedParameter(string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:4189:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L156-L156) | IsProtectedParameter | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1210–1210](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1210-L1210) | CManualInspectionOffsetBundle.IsProtectedParameter | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 95 | key.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 95 | key.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 96 | key.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 97 | ProtectedGlobalKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 98 | Regex.IsMatch | resolved | bool System.Text.RegularExpressions.Regex.IsMatch(string, string, System.Text.RegularExpressions.RegexOptions) |
| 99 | Regex.IsMatch | resolved | bool System.Text.RegularExpressions.Regex.IsMatch(string, string, System.Text.RegularExpressions.RegexOptions) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.Contains("PASSWORD",StringComparison.OrdinalIgnoreCase) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.Contains("SECRET",StringComparison.OrdinalIgnoreCase) |
| 95 | if | 조건에 따라 분기합니다: if (key.Contains("PASSWORD",StringComparison.OrdinalIgnoreCase) &#124;&#124; key.Contains("SECRET",StringComparison.OrdinalIgnoreCase) &#124;&#124; key.Contains("TOKEN",StringComparison.OrdinalIgnoreCase)) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.Contains("TOKEN",StringComparison.OrdinalIgnoreCase) |
| 96 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ProtectedGlobalKeys.Contains(key) |
| 97 | return | 호출자에게 값 또는 제어를 반환합니다: return ProtectedGlobalKeys.Contains(key) &#124;&#124; Regex.IsMatch(key, @"^H0[1-8]_(DEFAULT_OFFSET_[XY]&#124;FIRST_BEAM_OFFSET_[XY]&#124;AK_POSITION_[XY]&#124;ENCODER_SCALE&#124;SCANNER_(XY_FLIP&#124;X_FLIP&#124;Y_FLIP))$",RegexOptions.IgnoreCase&#124;RegexOptions.CultureIn |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Regex.IsMatch(key, @"^H0[1-8]_(DEFAULT_OFFSET_[XY]&#124;FIRST_BEAM_OFFSET_[XY]&#124;AK_POSITION_[XY]&#124;ENCODER_SCALE&#124;SCANNER_(XY_FLIP&#124;X_FLIP&#124;Y_FLIP))$",RegexOptions.IgnoreCase&#124;RegexOptions.CultureInvariant) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Regex.IsMatch(key, @"^CELL[1-9][0-9]*_.+_(ALIGN&#124;RECIPE)_OFFSET_[XY]$",RegexOptions.IgnoreCase&#124;RegexOptions.CultureInvariant) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsProtectedParameter"]
 N0["L95 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Serialize` · L102–106

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:102–106](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L102-L106)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Serialize(Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:4189:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1219–1219](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1219-L1219) | CManualInspectionOffsetBundle.Serialize | False |
| [tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs#L85-L85) | CManualInspectionOffsetBundle.Serialize | False |
| [tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs#L62-L62) | CManualInspectionOffsetBundle.Serialize | False |
| [tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs#L78-L78) | CManualInspectionOffsetBundle.Serialize | False |
| [tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs#L90-L90) | CManualInspectionOffsetBundle.Serialize | False |
| [tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs#L110-L110) | CManualInspectionOffsetBundle.Serialize | False |
| [tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs#L115-L115) | CManualInspectionOffsetBundle.Serialize | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 104 | Validate | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Validate(Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:118 |
| 105 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE>(Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE, System.Text.Json.JsonSerializerOptions?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Validate(value) |
| 105 | assignment | 값을 대상에 대입합니다: SchemaVersion = Schema |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(value with { SchemaVersion = Schema },JsonOptions) |
| 105 | return | 호출자에게 값 또는 제어를 반환합니다: return JsonSerializer.Serialize(value with { SchemaVersion = Schema },JsonOptions)+"\n"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Deserialize` · L108–116

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:108–116](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L108-L116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Deserialize(string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:4189:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| json | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1237–1237](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1237-L1237) | CManualInspectionOffsetBundle.Deserialize | False |
| [tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/BulkHistoryCases.cs#L70-L70) | CManualInspectionOffsetBundle.Deserialize | False |
| [tests/ManualInspection/BackendReadHarness/FinalOffsetSnapshotCases.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/FinalOffsetSnapshotCases.cs#L54-L54) | CManualInspectionOffsetBundle.Deserialize | False |
| [tests/ManualInspection/BackendReadHarness/FinalOffsetSnapshotCases.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/FinalOffsetSnapshotCases.cs#L65-L65) | CManualInspectionOffsetBundle.Deserialize | False |
| [tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs#L23-L23) | CManualInspectionOffsetBundle.Deserialize | False |
| [tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs#L87-L87) | CManualInspectionOffsetBundle.Deserialize | False |
| [tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs#L96-L96) | CManualInspectionOffsetBundle.Deserialize | False |
| [tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs#L111-L111) | CManualInspectionOffsetBundle.Deserialize | False |
| [tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs#L24-L24) | CManualInspectionOffsetBundle.Deserialize | False |
| [tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs#L30-L30) | CManualInspectionOffsetBundle.Deserialize | False |
| [tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs#L44-L44) | CManualInspectionOffsetBundle.Deserialize | False |
| [tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs#L80-L80) | CManualInspectionOffsetBundle.Deserialize | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 110 | JsonDocument.Parse | resolved | System.Text.Json.JsonDocument System.Text.Json.JsonDocument.Parse(string, System.Text.Json.JsonDocumentOptions) |
| 111 | CheckUniqueProperties | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.CheckUniqueProperties(System.Text.Json.JsonElement) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:176 |
| 112 | parsed.RootElement.Deserialize<ST_MANUAL_OFFSET_BUNDLE> | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE? System.Text.Json.JsonElement.Deserialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE>(System.Text.Json.JsonSerializerOptions?) |
| 113 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 114 | Validate | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Validate(Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:118 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonDocument.Parse(json) |
| 110 | using-declaration | 정리할 자원을 선언합니다: using var parsed = JsonDocument.Parse(json); |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: parsed = JsonDocument.Parse(json) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckUniqueProperties(parsed.RootElement) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parsed.RootElement.Deserialize<ST_MANUAL_OFFSET_BUNDLE>(JsonOptions) |
| 112 | local-declaration | 지역 변수를 선언합니다: var value = parsed.RootElement.Deserialize<ST_MANUAL_OFFSET_BUNDLE>(JsonOptions) ?? throw new InvalidDataException("통합 Offset 파일이 비어 있습니다."); |
| 112 | variable-initializer | 변수의 초기값을 지정합니다: value = parsed.RootElement.Deserialize<ST_MANUAL_OFFSET_BUNDLE>(JsonOptions) ?? throw new InvalidDataException("통합 Offset 파일이 비어 있습니다.") |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("통합 Offset 파일이 비어 있습니다.") |
| 113 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("통합 Offset 파일이 비어 있습니다.") |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Validate(value) |
| 115 | return | 호출자에게 값 또는 제어를 반환합니다: return value; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Validate` · L118–170

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:118–170](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L118-L170)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Validate(Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:4189:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L104-L104) | Validate | False |
| [Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L114-L114) | Validate | False |
| [tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs#L92-L92) | CManualInspectionOffsetBundle.Validate | False |
| [tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs#L74-L74) | CManualInspectionOffsetBundle.Validate | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 120 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 121 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 122 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 122 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 126 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 129 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 130 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 131 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 133 | ValidShot | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.ValidShot(string?) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:173 |
| 133 | Finite | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Finite(params double[]) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:175 |
| 136 | rowKeys.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 136 | RowKey | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.RowKey(int, string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:172 |
| 137 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 138 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 141 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 141 | pointKeys.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 142 | Finite | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Finite(params double[]) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:175 |
| 142 | ValidShot | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.ValidShot(string?) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:173 |
| 143 | rowKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 143 | RowKey | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.RowKey(int, string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:172 |
| 144 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 145 | usedRows.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 145 | RowKey | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.RowKey(int, string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:172 |
| 147 | usedRows.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 147 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 148 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 150 | ValidShot | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.ValidShot(string?) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:173 |
| 150 | Finite | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Finite(params double[]) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:175 |
| 153 | rowKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 153 | RowKey | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.RowKey(int, string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:172 |
| 153 | historicalKeys.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 153 | RowKey | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.RowKey(int, string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:172 |
| 154 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 156 | IsProtectedParameter | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.IsProtectedParameter(string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:93 |
| 156 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 157 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 158 | new HashSet<(int,int)> | resolved | System.Collections.Generic.HashSet<(int, int)>.HashSet() |
| 161 | coordinateKeys.Add | resolved | bool System.Collections.Generic.HashSet<(int, int)>.Add((int, int)) |
| 162 | Finite | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Finite(params double[]) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:175 |
| 168 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(value) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value.RecipeId) |
| 121 | if | 조건에 따라 분기합니다: if (value.SchemaVersion is not (Schema or LegacySchema) &#124;&#124; string.IsNullOrWhiteSpace(value.RecipeId) &#124;&#124; string.IsNullOrWhiteSpace(value.CoordinateSignature) &#124;&#124; string.IsNullOrWhiteSpace(value.ProgramVersion) &#124;&#124; value.Exporte…) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value.CoordinateSignature) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value.ProgramVersion) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("통합 Offset 형식·Recipe·좌표계·단위·보호 설정 정책을 확인하세요.") |
| 126 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("통합 Offset 형식·Recipe·좌표계·단위·보호 설정 정책을 확인하세요."); |
| 127 | if | 조건에 따라 분기합니다: if (value.Points is null &#124;&#124; value.ReviewRows is null &#124;&#124; value.RetainedHistoricalRows is null &#124;&#124; value.ProtectedParameters is null &#124;&#124; value.FinalCoordinates is null) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("통합 Offset의 필수 목록이 없습니다.") |
| 129 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("통합 Offset의 필수 목록이 없습니다."); |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 130 | local-declaration | 지역 변수를 선언합니다: var pointKeys = new HashSet<string>(StringComparer.Ordinal); |
| 130 | variable-initializer | 변수의 초기값을 지정합니다: pointKeys = new HashSet<string>(StringComparer.Ordinal) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 131 | local-declaration | 지역 변수를 선언합니다: var rowKeys = new HashSet<string>(StringComparer.Ordinal); |
| 131 | variable-initializer | 변수의 초기값을 지정합니다: rowKeys = new HashSet<string>(StringComparer.Ordinal) |
| 132 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in value.ReviewRows) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidShot(row.ShotId) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Finite(row.XMm,row.YMm) |
| 133 | if | 조건에 따라 분기합니다: if (row is null &#124;&#124; row.CellNo<=0 &#124;&#124; !ValidShot(row.ShotId) &#124;&#124; !Finite(row.XMm,row.YMm) &#124;&#124; row.IsMeasurementOffsetInitialized && (row.XMm!=0 &#124;&#124; row.YMm!=0 &#124;&#124; value.SchemaVersion==LegacySchema) &#124;&#124; !row.IsMeasurementOffsetIniti…) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowKeys.Add(RowKey(row.CellNo,row.ShotId)) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RowKey(row.CellNo,row.ShotId) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("통합 Review Offset에 잘못된 값 또는 중복 Cell/Shot이 있습니다.") |
| 137 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("통합 Review Offset에 잘못된 값 또는 중복 Cell/Shot이 있습니다."); |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 138 | local-declaration | 지역 변수를 선언합니다: var usedRows = new HashSet<string>(StringComparer.Ordinal); |
| 138 | variable-initializer | 변수의 초기값을 지정합니다: usedRows = new HashSet<string>(StringComparer.Ordinal) |
| 139 | foreach | 컬렉션 요소를 순회합니다: foreach (var p in value.Points) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(p.Key) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pointKeys.Add(p.Key) |
| 141 | if | 조건에 따라 분기합니다: if (p is null &#124;&#124; string.IsNullOrWhiteSpace(p.Key) &#124;&#124; !pointKeys.Add(p.Key) &#124;&#124; p.CellNo<=0 &#124;&#124; p.HeadNo is <0 or >8 &#124;&#124; p.ShotNo<=0 &#124;&#124; p.BeamNo<=0 &#124;&#124; !Finite(p.XMm,p.YMm) &#124;&#124; !ValidShot(p.ShotId) &#124;&#124; !rowKeys.Contains(RowKey(p.Ce…) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Finite(p.XMm,p.YMm) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidShot(p.ShotId) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowKeys.Contains(RowKey(p.CellNo,p.ShotId)) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RowKey(p.CellNo,p.ShotId) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("통합 Offset의 위치 또는 전체 Review 맵이 올바르지 않습니다.") |
| 144 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("통합 Offset의 위치 또는 전체 Review 맵이 올바르지 않습니다."); |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: usedRows.Add(RowKey(p.CellNo,p.ShotId)) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RowKey(p.CellNo,p.ShotId) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: usedRows.SetEquals(rowKeys) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("현재 위치에 없는 Review 행은 이력 영역으로 분리해야 합니다.") |
| 147 | if | 조건에 따라 분기합니다: if (!usedRows.SetEquals(rowKeys)) |
| 147 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("현재 위치에 없는 Review 행은 이력 영역으로 분리해야 합니다."); |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 148 | local-declaration | 지역 변수를 선언합니다: var historicalKeys = new HashSet<string>(StringComparer.Ordinal); |
| 148 | variable-initializer | 변수의 초기값을 지정합니다: historicalKeys = new HashSet<string>(StringComparer.Ordinal) |
| 149 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in value.RetainedHistoricalRows) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidShot(row.ShotId) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Finite(row.XMm,row.YMm) |
| 150 | if | 조건에 따라 분기합니다: if (row is null &#124;&#124; row.CellNo<=0 &#124;&#124; !ValidShot(row.ShotId) &#124;&#124; !Finite(row.XMm,row.YMm) &#124;&#124; row.IsMeasurementOffsetInitialized && (row.XMm!=0 &#124;&#124; row.YMm!=0 &#124;&#124; value.SchemaVersion==LegacySchema) &#124;&#124; !row.IsMeasurementOffsetIniti…) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowKeys.Contains(RowKey(row.CellNo,row.ShotId)) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RowKey(row.CellNo,row.ShotId) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: historicalKeys.Add(RowKey(row.CellNo,row.ShotId)) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RowKey(row.CellNo,row.ShotId) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("참고용 이전 Offset 행이 유효하지 않거나 현재 맵과 중복됩니다.") |
| 154 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("참고용 이전 Offset 행이 유효하지 않거나 현재 맵과 중복됩니다."); |
| 155 | foreach | 컬렉션 요소를 순회합니다: foreach (var pair in value.ProtectedParameters) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsProtectedParameter(pair.Key) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(pair.Value) |
| 156 | if | 조건에 따라 분기합니다: if (!IsProtectedParameter(pair.Key) &#124;&#124; string.IsNullOrWhiteSpace(pair.Value)) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("통합 Offset 보호 설정에 허용되지 않은 항목이 있습니다.") |
| 157 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("통합 Offset 보호 설정에 허용되지 않은 항목이 있습니다."); |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<(int,int)>() |
| 158 | local-declaration | 지역 변수를 선언합니다: var coordinateKeys = new HashSet<(int,int)>(); |
| 158 | variable-initializer | 변수의 초기값을 지정합니다: coordinateKeys = new HashSet<(int,int)>() |
| 159 | foreach | 컬렉션 요소를 순회합니다: foreach (var shot in value.FinalCoordinates) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: coordinateKeys.Add((shot.CellNo,shot.ShotNo)) |
| 161 | if | 조건에 따라 분기합니다: if (shot is null &#124;&#124; shot.CellNo<=0 &#124;&#124; shot.HeadNo is <1 or >8 &#124;&#124; shot.ShotNo<=0 &#124;&#124; !coordinateKeys.Add((shot.CellNo,shot.ShotNo)) &#124;&#124; !Finite(shot.DesignXmm,shot.DesignYmm,shot.ScannerGxMm,shot.ScannerGyMm,shot.StageXmm,shot.…) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Finite(shot.DesignXmm,shot.DesignYmm,shot.ScannerGxMm,shot.ScannerGyMm,shot.StageXmm,shot.StageYmm, shot.RecipeScannerOffsetXmm,shot.RecipeScannerOffsetYmm,shot.DefaultRecipeOffsetXmm,shot.DefaultRecipeOffsetYmm, shot.Fi… |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("참고용 최종 좌표에 잘못된 수치 또는 중복 Shot이 있습니다.") |
| 168 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("참고용 최종 좌표에 잘못된 수치 또는 중복 Shot이 있습니다."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Validate"]
 N0["L121 if"]
 M -->|포함| N0
 N1["L127 if"]
 M -->|포함| N1
 N2["L132 foreach"]
 M -->|포함| N2
 N3["L133 if"]
 N2 -->|포함| N3
 N4["L139 foreach"]
 M -->|포함| N4
 N5["L141 if"]
 N4 -->|포함| N5
 N6["L147 if"]
 M -->|포함| N6
 N7["L149 foreach"]
 M -->|포함| N7
 N8["L150 if"]
 N7 -->|포함| N8
 N9["L155 foreach"]
 M -->|포함| N9
 N10["L156 if"]
 N9 -->|포함| N10
 N11["L159 foreach"]
 M -->|포함| N11
 N12["L161 if"]
 N11 -->|포함| N12
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RowKey` · L172–172

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:172–172](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L172-L172)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.RowKey(int, string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:4189:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cell | int | None | False /  |
| shot | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:136–136](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L136-L136) | RowKey | False |
| [Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:143–143](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L143-L143) | RowKey | False |
| [Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:145–145](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L145-L145) | RowKey | False |
| [Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:153–153](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L153-L153) | RowKey | False |
| [Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:153–153](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L153-L153) | RowKey | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1241–1241](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1241-L1241) | CManualInspectionOffsetBundle.RowKey | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1242–1243](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1242-L1243) | CManualInspectionOffsetBundle.RowKey | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1273–1273](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1273-L1273) | CManualInspectionOffsetBundle.RowKey | False |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1280–1281](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1280-L1281) | CManualInspectionOffsetBundle.RowKey | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 172 | cell.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 172 | shot.ToUpperInvariant | resolved | string string.ToUpperInvariant() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.ToString(CultureInfo.InvariantCulture) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shot.ToUpperInvariant() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidShot` · L173–174

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:173–174](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L173-L174)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.ValidShot(string?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:4189:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:133–133](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L133-L133) | ValidShot | False |
| [Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:142–142](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L142-L142) | ValidShot | False |
| [Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:150–150](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L150-L150) | ValidShot | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 173 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 174 | value.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 174 | value.Trim | resolved | string string.Trim() |
| 174 | value.All | resolved | bool System.Collections.Generic.IEnumerable<char>.All<char>(System.Func<char, bool>) |
| 174 | char.IsAsciiLetterOrDigit | resolved | bool char.IsAsciiLetterOrDigit(char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant() |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.All(c=>char.IsAsciiLetterOrDigit(c)&#124;&#124;c=='_') |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsAsciiLetterOrDigit(c) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Finite` · L175–175

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:175–175](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L175-L175)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Finite(params double[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:4189:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| values | double[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:133–133](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L133-L133) | Finite | False |
| [Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:142–142](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L142-L142) | Finite | False |
| [Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:150–150](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L150-L150) | Finite | False |
| [Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:162–167](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L162-L167) | Finite | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 175 | values.All | resolved | bool System.Collections.Generic.IEnumerable<double>.All<double>(System.Func<double, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.All(double.IsFinite) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CheckUniqueProperties` · L176–188

[Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:176–188](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L176-L188)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.CheckUniqueProperties(System.Text.Json.JsonElement) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:4189:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Text.Json.JsonElement | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L111-L111) | CheckUniqueProperties | False |
| [Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:184–184](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L184-L184) | CheckUniqueProperties | False |
| [Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:187–187](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs#L187-L187) | CheckUniqueProperties | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 180 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 181 | value.EnumerateObject | resolved | System.Text.Json.JsonElement.ObjectEnumerator System.Text.Json.JsonElement.EnumerateObject() |
| 183 | names.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 183 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 184 | CheckUniqueProperties | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.CheckUniqueProperties(System.Text.Json.JsonElement) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:176 |
| 187 | value.EnumerateArray | resolved | System.Text.Json.JsonElement.ArrayEnumerator System.Text.Json.JsonElement.EnumerateArray() |
| 187 | CheckUniqueProperties | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.CheckUniqueProperties(System.Text.Json.JsonElement) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:176 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 178 | if | 조건에 따라 분기합니다: if (value.ValueKind==JsonValueKind.Object) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.Ordinal) |
| 180 | local-declaration | 지역 변수를 선언합니다: var names=new HashSet<string>(StringComparer.Ordinal); |
| 180 | variable-initializer | 변수의 초기값을 지정합니다: names=new HashSet<string>(StringComparer.Ordinal) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.EnumerateObject() |
| 181 | foreach | 컬렉션 요소를 순회합니다: foreach (var p in value.EnumerateObject()) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: names.Add(p.Name) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("통합 Offset JSON에 중복 항목이 있습니다.") |
| 183 | if | 조건에 따라 분기합니다: if (!names.Add(p.Name)) |
| 183 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("통합 Offset JSON에 중복 항목이 있습니다."); |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckUniqueProperties(p.Value) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.EnumerateArray() |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckUniqueProperties(p) |
| 187 | else | 앞 조건이 거짓인 경로입니다: else |
| 187 | foreach | 컬렉션 요소를 순회합니다: foreach (var p in value.EnumerateArray()) |
| 187 | if | 조건에 따라 분기합니다: if (value.ValueKind==JsonValueKind.Array) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CheckUniqueProperties"]
 N0["L178 if"]
 M -->|포함| N0
 N1["L181 foreach"]
 N0 -->|포함| N1
 N2["L183 if"]
 N1 -->|포함| N2
 N3["L187 else"]
 N0 -->|포함| N3
 N4["L187 foreach"]
 N0 -->|포함| N4
 N5["L187 if"]
 N0 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
