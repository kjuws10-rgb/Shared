# Review Offset: 누적 보정·좌표계 태그·중복 방지·원복

레시피가 바뀌면 이전 컨트롤러의 읽기를 취소합니다. 늦은 결과는 레시피, 실행 ID와 좌표 서명까지 대조한 후에만 표시합니다. [최종값 읽기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L288-L332) · [화면 전환과 저장 후 확인](../architecture/12-18-monitor.md)

수동 MOTION의 [보조축 0 설정](../architecture/12-17-aux-zero.md)은 기판 위 검사점, 마스킹 판정, Review Offset 초기화와 별개입니다. [Monitor의 MELSEC 현재값](../architecture/12-17-monitor.md)은 장치 맵의 수신값입니다.

> 최신 원본 기준: **2026-12-19 · master Ver12.18.0 · `f5126ea4caf51660a4c20e40aceaacddb32e705d`**. 아래 수동 소스 추적과 자동 구문 설명을 구분합니다.

## 12.16.0 · 저장 전 SHA 검사와 가공 직전 대조의 차이

표시 화면은 경로와 파일 속성이 같으면 이전 값을 보여줄 수 있습니다. 실제 적용용 읽기는 활성 파일의 SHA를 확인하고 경로·레시피·시각·SHA가 맞을 때 파싱 결과를 다시 씁니다. 보정행은 Cell 번호와 Shot 키로 조회합니다. MAIN START에서 준비 이후 다시 대조하는 값은 경로와 저장 시각입니다. **무효화 통지 없이 같은 경로와 저장 시각으로 파일 내용만 바꾸면 가공 직전 대조를 통과할 가능성이 있습니다.**

[실제 파일 읽기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L943-L989) · [행 색인](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L7-L65) · [준비](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L1554-L1569) · [직전 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L1585-L1606) · [측정·저장·가공 흐름도](12-16-review.md)

## 12.11.1 변경 이력 · 자동 계산과 적용 분리

Native/live 계산은 표시 사본이고 갱신/누적 미리보기의 별도 확인/적용을 해야 CSV가 바뀝니다. F=Δ 또는 B+Δ·계산 대상 밖 행 보존·expected basis 확인은 유지됩니다. Rough/Fine 1:1 우회는 현재 제거됐습니다. 진행창은 닫기를 제한하지만 취소/전체 timeout을 보장하지 않습니다. [계산 사본·취소·게시 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L9-L101) [B 읽기·F 구성·저장 위임](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L20-L83) [미리보기 선택·실제 적용](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L132-L202) [UI await·진행창 닫기 제한](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs#L7-L52)

B 외부 변경·중복 확인·계산 실패/취소·commit후표시 실패·재시작/DoReady를 나눠 검증합니다. [08장 현행 상세](08_ManualInspection_최종보정_연결.md)를 우선합니다.

---


> **이전 2026-12-08 확인 기록 · 문서12.08.0:** master `c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9` · 프로그램 Ver12.7.0 · 비교 `1ae1e0ec14397888be6f3d084c575f7c210c34af` 한 Commit. 12/08 도입 절과 당시 시험 기록은 연혁이며, 맨 위 12.16.0 절이 이번 변경을 설명합니다. 현재 Git에는 Config/Data가 추적되지 않습니다. CSV/JSON 설명은 코드의 외부파일 계약이며 실제 운영 파일 존재·복구·실기 정상 동작의 증거가 아닙니다. 당시 순수 수치 회귀20건은 이번에 재실행하지 않았으며 새 PASS에 합산하지 않습니다. 본 담당의 이번 설비 정식 빌드·장비 실행은0입니다.

## 12/08 도입 · 현재 유지 계약: 논리 열과 범위 밖 끝값 고정, 저장 정책은 분리합니다

![Fine 입력·논리 열·끝값 경계](diagrams/review-10.svg)

| 항목 | 현재 실제 동작 | 남은 경계 |
|---|---|---|
| 열 식별 | MatrixColumn 있으면 Cell+논리열, 없으면 Cell+Round(global X,6) | HeadNo는 키에 없음. 별도 Workspace 직접호출은 X fallback |
| 보간축 | global DesignY로 정렬·정규화 | 로컬 row 거리로 바꾸지 않음.90° 논리열의 Y 중복은 거부 가능 |
| 유효 anchor1개 | 모든 대상에 같은 값 |0 anchor열은 새 값을 만들지 않고 skip |
| 내부 다점 | 전체 anchor Lagrange |3개는 일반적으로2차. 내부 overshoot를 막는 새 상한은 없음 |
| 범위 밖 | 첫/마지막 유효 anchor 값 고정 | 이전 외삽 설명을 현재 정책으로 쓰지 않음 |
| 수치 보호 | round6 동일Y, 비유한 좌표·편차 거부 | 품질 판정·Field·원측정 계보는 호출자 책임 |

근거: [현재 보간 함수 전체](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs#L18-L89), [적격성·논리열 주입](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CReviewManager.cs#L3672-L3699), [별도 코어 입력](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L549-L582)

활성 Sample의 계산 Δ→갱신 F=Δ/누적 F=B+Δ→완료 결과·운전 가드→기준 B path/SHA 조건부 공통 저장은 이번 diff에서 바뀌지 않았습니다. 끝값 고정은 **보간 Δ**에 적용되며 최종 F를 같은 상수로 덮어쓰는 기능이 아닙니다. 표시 캐시는 계속 실제 저장 기준 읽기와 구분합니다. [Sample 기준 읽기·저장](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L20-L83)

별도 검증 clone의 실제 source 두 파일만 컴파일한 합성 회귀20/20를 수행했습니다.3점(0,10,0)의Y25=7.5, 범위 밖 첫/끝값, 논리열 X 흔들림, null fallback,90° globalY 중복 거부를 확인했습니다. 제한을 기대한 검사도 PASS에 포함되므로20건이 기능 전반 합격이나 회전 완전 지원이라는 뜻은 아닙니다. 설비 정식 빌드·장비·실측 실행은 하지 않았습니다.

CSV·적용이력의 형식/쓰기 코드는 남아 있지만 현재 소스 트리에는 Config/Data 실파일이 없습니다. Offset 폴더/활성 파일이 없으면 Empty를 반환하며, 이는 공장 교정값이 복구됐거나 자동0으로 승인됐다는 뜻이 아닙니다. [Offset 없음 처리](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L127-L151), [저장 스키마](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L14-L23)


> **이전 2026-12-04 확인 기록:** master `1ae1e0ec14397888be6f3d084c575f7c210c34af` · 원본 UI Version `2026.12.3.0` · 비교 `20f78e62955134bfb69f97bca39bf93ccfaaa30f`. 표시 캐시와 실제 적용 읽기는 [04장](04_ReviewOffset_적용과_롤백.md), Sample 표시 범위는 [08장](08_ManualInspection_최종보정_연결.md)을 따릅니다. 이전 날짜의 설명은 검토 연혁으로 보존합니다.

## 12/04 추가: 표시 캐시와 실제 적용용 원본 읽기를 분리

![표시 캐시와 실제 적용용 읽기](diagrams/review-09.svg)

이번 변경은 같은 최종 CSV를 매번 파싱하던 **표시 비용을 줄이는 것**입니다. 새 보정 수식·CSV 형식·저장 정책을 만든 변경이 아닙니다. 표시에서 받은 snapshot을 방금 원본 파일까지 재검증한 결과로 해석하면 안 됩니다.

### 호출자별 보장 범위

| 경로 | 현행 읽기 | 의미 |
|---|---|---|
| Monitor Coordinate Viewer의 주기 확인·전체 구성 | LoadLatestForDisplay | 변경 없는 파일은 표시 snapshot 재사용 |
| Recipe 미리보기·저장 Offset overlay 갱신 | LoadLatestForDisplay | 편집 중 Recipe를 고치지 않고 복사본에 표시 |
| 활성 Sample 갱신/누적 미리보기의 B | LoadLatest | 실제 저장 기준을 새로 읽음 |
| 별도 Manual Backend의 로드·저장 확인 | LoadLatest | 이번에 표시 캐시로 전환되지 않음 |
| AUTO Fine의 기존 B | LoadLatest | 원본을 기준으로 새 잔차 누적 |
| Station DoReady·준비파일 일치 확인 | LoadLatest | 표시 캐시를 실제 가공 기준으로 사용하지 않음 |

근거: [Monitor 표시 읽기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L1128-L1148), [Monitor Plan 재사용](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3416-L3464), [Recipe 미리보기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L604-L614), [Recipe overlay](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L734-L774), [Sample 기준 B](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L30-L53), [Manual Backend](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L647-L650), [AUTO Fine](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L123-L153), [Station](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L1545-L1606).

새 base API는 기본적으로 LoadLatest를 호출합니다. 캐시는 CReviewOffsetFile override에만 구현되므로 다른 저장소 구현/fake가 같은 API 이름을 지원한다는 이유로 캐시한다고 단정하지 않습니다. [공통 API](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CReviewManager.cs#L4446-L4454).

### 캐시의 정확한 조건

CReviewOffsetFile 인스턴스에는 표시 캐시 한 개가 있습니다. 같은 저장 루트의 메모리 semaphore를 얻고 최신 활성 파일명을 찾은 뒤 다음 metadata를 비교합니다.

```text
Recipe ID + 최신 파일 경로 + 길이 + LastWriteTimeUtc + CreationTimeUtc
모두 같음: 이전 ST_REVIEW_OFFSET_FILE_DATA 반환
다름/첫 읽기: 프로세스간 lease → 최신 경로 재선택 → Load SHA 확인 후 필요 시 파싱 → 캐시 교체
파일 없음: cache 비우고 Empty
```

hit는 CSV 본문 파싱·파일 SHA 재계산·프로세스간 lease를 생략합니다. 메모리 semaphore는 사용하지만 다른 프로세스의 commit까지 기다리는 강한 최신성 보장은 아닙니다. miss에서는 lease 후 최신 경로를 다시 선택하고 Load가 파일을 읽는 동안 핸들을 유지하고 SHA를 확인한 뒤 필요할 때만 다시 파싱합니다. [캐시 상태와 잠금](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L50-L108), [원본 Load](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L944-L989).

CReviewOffsetDisplaySnapshot revision에 포함되는 ContentSha256는 **그 snapshot이 만들어졌을 때의 SHA**입니다. hit 때 방금 다시 계산한 SHA가 아닙니다. ApplyToCopy는 Recipe/Setting 원본을 고치지 않고 임시 Parameter map을 만듭니다. Monitor는 source Parameter 값과 표시 Offset revision이 같으면 그 map과 Plan도 재사용합니다. [표시 snapshot](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CReviewOffsetDisplaySnapshot.cs#L26-L53), [계획 캐시 키](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3422-L3464).

### 정상 저장과 외부 수정의 차이

정상 앱 저장은 새 timestamp CSV이므로 최신 path가 바뀌고 다음 표시 읽기는 miss가 됩니다. rollback·삭제도 최신 path나 유무가 바뀌어 다시 읽습니다. 반면 외부 도구가 **같은 경로·길이·수정시각·생성시각을 모두 유지한 채 본문만 바꾸면** 표시 캐시가 검출하지 못할 수 있습니다. hit 시 hash 재검사나 시간제 TTL은 없습니다. 이는 표시 stale 가능성이며 정상 신규 파일 저장까지 실패한다는 뜻은 아닙니다. [표시 비교](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L78-L108), [신규 파일 저장](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L391-L450).

실제 적용의 LoadLatest는 lease 안에서 최신 파일의 SHA를 확인하고 조건이 같으면 이전 파싱 결과를 사용합니다. VerifyExpectedBasis는 실제 활성 파일의 경로와 SHA를 기대 기준과 비교합니다. stale 표시 snapshot만으로 쓰기 검증까지 통과한다고 해석하면 안 됩니다. 또한 SHA 최신성 검증과 수치/Field 검증은 다른 책임이므로 이전 Sample 한계 검증 공백이 이번 변경으로 해소된 것은 아닙니다. [실제 읽기](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L111-L151), [기준 검증](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L364-L388).

### 취소·오류·검증 범위

Monitor/Recipe는 백그라운드 읽기 뒤 현재 Recipe/preview epoch와 취소를 확인한 다음 결과를 게시합니다. 캐시 hit는 측정·이동·보정 성공이 아닙니다. 이번 정적 검토는 실제 UI 응답시간 개선률을 측정하지 않았습니다. [Monitor 게시](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L1128-L1161), [Recipe 게시](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L746-L779).

검증할 항목은 동일 파일 반복 읽기, 정상 SaveNew 뒤 새 snapshot, Recipe 전환, 삭제/rollback, 같은 metadata의 외부 본문 변경, 잠금 대기 중 취소, 모델 전환 중 늦게 끝난 표시 읽기입니다. 외부 수정 사례에서는 표시 stale 가능성과 LoadLatest/저장 SHA 보호를 따로 관찰해야 합니다.

## 현행 화면 진입점 확인: Sample 화면과 Controller 코어를 구분

**1ae에서 확인했고 현행도 유지되는 상위 메뉴의 실제 INSPECTION(index2)은 `CManualInspectionSampleView`입니다.** SIMPLE(index0), BEAM INSPECTION(index1)의 `CReviewView`와도 구별합니다. `CManualInspectionController`/`CManualInspectionWorkspace`의 API가 소스에 있다는 사실만으로 이 상위 메뉴의 모든 버튼이 그 API를 호출한다고 설명하면 안 됩니다. 별도 `CManualInspectionView`의 풍부한 Controller 경로는 아래에서 **별도 코어/API**로 표기합니다. [CCorrectionView.xaml:268–278](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CCorrectionView.xaml#L268-L278)

현재 Sample 화면의 실제 저장 흐름은 다음과 같습니다.

```mermaid
flowchart LR
 S[검사 결과의 Native 방식 확인] --> D[보정 편차 계산]
 D --> M[갱신 또는 누적 미리보기 선택]
 M --> R[갱신 F=Δ / 누적 F=B+Δ]
 R --> C[적용 확인창]
 C --> W[Correction 공통 저장]
 W --> N[새 Review Offset CSV와 이력]
```

- **갱신(Replace)**: 기존 B를 사용하지 않고 계산 Δ를 F로 저장합니다.
- **누적(Accumulate)**: INITIALIZED가 아닌 최신 B를 DESIGN µm로 변환하여 Δ를 더합니다. B가 없거나 Init이면0에서 시작합니다.
- 계산만 하면 적용 mode 미리보기가 비워집니다. 사용자가 갱신/누적 미리보기를 고르기 전에는 적용 버튼이 활성화되지 않습니다. 따라서 특정 모드가 자동 기본값이라고 단정하지 않습니다.
- 적용 확인창 후 `SaveSampleOffsetApplyPreviewAsync` → `SaveSampleOffsetFromResultAsync` → Correction의 `SaveNewFromSourceIfUnchanged` 공통 writer를 호출합니다. 이 활성 경로는 source 파일 기준 중복 확인/사용자 재적용 확인 정책을 사용하며, 별도 Controller의 raw-token ledger가 모두 적용되는 것으로 단정하지 않습니다.

[CManualInspectionSampleView.OffsetPreview.cs:34–40](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L34-L40) [CManualInspectionSampleView.OffsetPreview.cs:126–185](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L126-L185) [CMenuReview.SampleOffsetApply.cs:20–83](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L20-L83) [CMenuCorrection.cs:2497–2538](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L2497-L2538)

현행 Sample의 OFFSET INIT는 **모델 전체** 저장행과 현재 Plan Shot을 합쳐0+INITIALIZED 새 파일을 만듭니다. Controller 코어의 선택 Cell/Head Init와 다릅니다. Sample 원복도 기존 Offset 이력 경로에 연결되므로 코어의 최대10회 Undo/Redo가 상위 메뉴에서 제공된다고 설명하지 않습니다. [CMenuCorrection.SampleOffsetHistory.cs:8–43](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.SampleOffsetHistory.cs#L8-L43) [CMenuReview.SampleOffsetApply.cs:86–91](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L86-L91)


> 이전 2026-12-02 원본: master `20f78e62955134bfb69f97bca39bf93ccfaaa30f`. 당시 정적 분석과 시험 기록을 보존합니다. 현재 변경 설명은 맨 위 12.16.0 절을 우선합니다.

### 현행 Sample 경로의 추가 검증 갭

30µm 증감·200µm 총량·Scanner Field 검증은 별도 Controller/Workspace 코어에서 확인한 보호입니다. 현행 Sample의 계산→미리보기→공통 writer 경로는 finite·Recipe/대상·기준 Offset path/SHA를 확인하지만 이 수치/Field 검증기에 연결되지 않습니다. 또한 Sample Init는 진입 시 운전 blocker를 확인하나 CSV 저장 뒤 Station 준비무효화를 호출하므로 조건부 상태변화 때 저장 성공과 후속 경고가 갈릴 수 있습니다. 실제 연결 근거·실패 순서·추가 시험은 [08장 R-06/R-07](08_ManualInspection_최종보정_연결.md)을 따릅니다.

## 20f 현행 정정: 하나의 최종값, 별개의 측정편차, 저장 성공 경계

최신 원본은 **master `20f78e62955134bfb69f97bca39bf93ccfaaa30f`**(2026-12-02 확인)입니다. 비교 기준 `0219666f9053b907d96d7e0aa7d0c6c1be3a73d4`에서 Manual Inspection 코어·좌표 bridge·저장 보호가 추가됐습니다. 이 절이 아래 누적 기록의 변경 전 설명보다 우선합니다.

### 1. 별도 Controller 코어에서 B + Δ = F의 의미

- **B**: Recipe의 최신 활성 Review Offset 파일에서 읽은 현재 누적 보정값입니다.
- **Δ**: 지금 새로 측정하거나 대표점에서 복사한 측정편차입니다.
- **F**: 이번에 CSV에 확정할 `B+Δ`입니다. 편차 화면의 Δ와 Monitor의 Review 기여분은 같은 값일 필요가 없습니다.
- 별도 Controller 코어의 일괄 보정은 `BuildMeasurementReplacementCandidate`를 호출합니다. 함수명에 Replacement가 있으나 실제 구현은 직접·대표·수동입력 편차를 B에 **한 번 더하는** 경로입니다. 일반 `BuildDirectCandidate`의 proxy 절대 F 경로와 혼동하지 않습니다. [CManualInspectionController.cs:1319–1351](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1319-L1351) [CManualInspectionWorkspace.cs:492–508](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L492-L508)

대표 복사는 즉시 최종 파일을 고치는 동작이 아닙니다. `ConfirmMeasurementReferenceCopy`는 편차/판정/출처를 작업판에 복사하고 후보를 제거합니다. 그 뒤 일괄 보정이 대상마다 `B_target+Δ_reference`를 저장합니다. NG/미측정은 보정 후보에서 제외됩니다. [CManualInspectionWorkspace.cs:777–805](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L777-L805) [CManualInspectionWorkspace.cs:849–854](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L849-L854) [CManualInspectionWorkspace.cs:399–440](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L399-L440)

### 2. final 파일은 별도 이름이 아니라 최신 활성 snapshot

경로는 `Config/RECIPE/<RecipeId>_reviewoffset/`입니다. 바로 아래의 `*_reviewoffset.csv`를 파일명 내림차순으로 읽습니다. 저장은 `yyyyMMdd_HHmmss_fff_reviewoffset.csv` 새 파일이며, 시계가 뒤로 가더라도 기존 최신명보다1ms 뒤로 밀어 새 버전 순서를 유지합니다. `Rollback`, `_apply_history`, `_committed` 안의 자료는 활성 선택 대상이 아닙니다. [CReviewOffsetFile.cs:127–151](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L127-L151) [CReviewOffsetFile.cs:391–450](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L391-L450) [CReviewOffsetFile.cs:595–599](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L595-L599) [CReviewOffsetFile.cs:996–999](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L996-L999)

| CSV 열 | 의미 |
|---|---|
| CELLID / SHOTID | Cell별 Shot 한 값. Beam별 서로 다른 F는 저장할 수 없음 |
| REVIEWOFFSETX/Y | mm, 저장 소수6자리(0.001µm 단위) |
| COORDINATE_SPACE | DESIGN 또는 SCANNER; Legacy 공란은 SCANNER |
| MEASUREMENT_STATE | MEASURED / INITIALIZED; 실제 측정된0과 초기화0을 구별 |
| MEASUREMENT_INITIALIZED_AT | 초기화 경계시각; INITIALIZED일 때만 허용 |

새 포맷 파서는 비유한 수치·중복행·알 수 없는 SPACE/STATE·초기화인데0이 아닌 행을 거부합니다. 이전 파일에 초기화 시각이 없으면 파일 저장시각을 한 번 고정하여 이후 무관한 저장 때문에 초기화 경계가 이동하지 않게 합니다. [CReviewOffsetFile.cs:944–989](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L944-L989) [CReviewOffsetFile.cs:1012–1062](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1012-L1062)

### 3. 저장은 예약 → 검증 → 새 파일 → 확정

```mermaid
flowchart TD
 B[현재 B와 측정/출처] --> C[후보 F 계산]
 C --> V[OK·동일 Shot·한계·Field 검증]
 V --> S[불변 ApplySnapshot 예약]
 S --> R[현재 Recipe/Run/파일 기준 재검사]
 R --> L[프로세스 내부 잠금 + 파일 lease]
 L --> H[활성 경로 + SHA 비교]
 H --> W[임시 CSV를 새 활성명으로 이동]
 W --> A[적용 이력 원자적 기록]
 A --> K[실제 저장값으로 작업판 확정]
 K --> P[공유 좌표 재계산 및 갱신]
```

별도 Workspace의 `CreateApplySnapshot`는 값·초기화 상태·측정 소비 토큰을 고정하고 Applying으로 만듭니다. 이후 저장 성공 전에 활성 B를 바꾸지 않습니다. 서버 writer는 동일 경로 파일의 내용이 달라져도 SHA로 거부합니다. 저장 성공 반환 후 실제 파일의6소수 mm 표현을 `CommitApplied`에서 검증한 뒤 활성값·Revision을 바꿉니다. [CManualInspectionWorkspace.cs:1094–1154](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L1094-L1154) [CReviewOffsetFile.cs:313–359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L313-L359) [CManualInspectionBackend.cs:1060–1097](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1060-L1097)

일반 예외/취소로 적용 이력 기록이 실패하면 신규 CSV를 삭제해 이전 활성 파일을 유지하려 합니다. 삭제까지 실패하면 AggregateException으로 보고합니다. 단, CSV rename과 이력 rename은 서로 다른 파일 작업이므로 그 사이 강제종료/전원상실까지 완전 원자적이라고 주장할 수 없습니다. [08장 R-03](08_ManualInspection_최종보정_연결.md) 참조. [CReviewOffsetFile.cs:339–356](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L339-L356)

### 4. 별도 Controller 코어의 Init·Undo/Redo

- Init는 선택 Cell/Head의 **현재 최종 Review F도0으로 저장**하고 INITIALIZED로 표시합니다. 화면에는 잔차 X/Y를 비우고 UNMEASURED로 바꿉니다. Default/FirstBeam/Align·Distortion 등 다른 보정 소스는 수정하지 않습니다. 전체 Init는 화면에 안 보이는 Legacy/unassigned 저장행까지 처리하는 backend 분기가 있습니다. [CManualInspectionWorkspace.cs:653–671](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L653-L671) [CManualInspectionWorkspace.cs:1186–1203](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L1186-L1203) [CManualInspectionBackend.cs:1101–1117](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1101-L1117)
- 선택 범위 밖의 예전 B가 제한을 넘더라도, 그 값을 유지하는 `OFFSET_KEEP`를 새 보정으로 재판정하지 않도록 분기했습니다. Init가 예전 총량200µm 때문에 막히는 문제를 완화하는 코드 경계입니다. 변경 대상의 숫자·Field 검증은 남습니다. [CManualInspectionWorkspace.cs:1050–1084](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L1050-L1084)
- Manual Undo/Redo는 과거 값/STATE를 **새 snapshot으로 저장**합니다. 최대10회 이전, 중간에서 새 적용하면 그 이후 redo 경로 제거입니다. 같은 raw를 소비한 기록은 되돌리기 이후에도 유지합니다. [CManualInspectionWorkspace.cs:1232–1312](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L1232-L1312)
- 기존 `RollbackLatest`는 최신 활성본을 Rollback 폴더로 옮기는 별도 기능입니다. 활성 적용 이력에서는 제거하되 `_committed`에 성공 증거를 보존하여 Manual의 같은 raw 재누적 차단에 사용합니다. [CReviewOffsetFile.cs:453–518](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L453-L518) [CReviewOffsetFile.cs:292–308](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L292-L308)

### 5. Fine와 Rough는 다른 보정 레이어가 아니다

검사 방식별 측정 결과는 별도로 남아도 최종 Review 파일은 같은 Cell/Shot map입니다. AUTO Fine은 최신 B를 DESIGN으로 바꾸고 Stage 잔차를 DESIGN으로 변환한 뒤 더합니다. 따라서 Rough의 저장값을 B로 읽은 뒤 Fine Δ를 더할 수 있습니다. 다만 측정 자체는 재가공 후 현재 잔차여야 합니다. **같은 구멍을 재측정한 Δ를 자동으로 새로운 가공 결과라고 볼 수는 없습니다.** [CAutoFineReviewCoordinator.cs:123–153](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L123-L153) [CMenuCorrection.ReviewData.Offset.cs:325–337](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L325-L337)

20f에서 공통화한 CFineOffsetInterpolator는 현재12/08에서 논리열 선택 지원과 범위 밖 끝값 고정으로 보완됐습니다. MatrixColumn이 없을 때만 Cell+설계X round6 fallback이고 Head는 키가 아닙니다. 내부는 Lagrange,1개 기준점은 상수, 없는 열은 유지, 중복Y는 실패입니다. 내부 overshoot와90° globalY 중복은 별도 검증 대상입니다. [CReviewManager.cs:3672–3699](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CReviewManager.cs#L3672-L3699) [CFineOffsetInterpolator.cs:18–89](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs#L18-L89)

### 6. 검증 시나리오(이번 분석에서 장비 실행 미실시)

1. B=(10,-4)µm, 새 Δ=(2,3)µm → F=(12,-1)µm, 동일 raw 재적용 거부.
2. 대상 B가 서로 다른 두 점에 같은 대표 Δ 복사 → 각 B에 같은 Δ를 더함.
3. Init 후 CSV는0+INITIALIZED, 화면 편차 공란. 실측0 저장은 MEASURED 유지.
4. 다른 프로세스가 새 snapshot을 만든 뒤 저장 → expected path 불일치로 거부.
5. 같은 이름 CSV를 내용만 바꿈 → SHA 불일치로 거부.
6. 이력 쓰기 오류·CSV 정리 오류·강제종료를 각각 주입하여 실제 활성본과 재시작 복구 확인.
7. Undo/Redo 후 같은 raw는 재누적 차단, 새 관측은 허용 여부 확인.


---

## 이전 누적 검토 기록(수기 기록 보존)

다음은 과거 검토 기록을 보존한 본문입니다. 변경 전 동작·미확인 사항을 포함하므로 현행 판단은 위 20f 절을 우선합니다. 예전 인용 링크는 최신 Commit의 대응 줄로 이동했으며, 삭제/분리된 구현은 위 현행 절의 신규 함수 근거를 따릅니다. 이전 기록의 날짜·버전·판단 이력은 소급 수정하지 않았습니다.


> 이전 누적 검토의 기준: **2026-11-25 · master Ver11.23.0 · `0219666f9053b907d96d7e0aa7d0c6c1be3a73d4`**. 이전 버전의 변경 설명은 연혁으로 보존하며, 이번 Stage Glass Data·Product 필드 변경은 [Stage Glass 상세장](../architecture/10-stage-glass-data-and-product-fields.md)에서 다룹니다.

![오프라인 흐름 그림](diagrams/review-04.svg)


원본: `kjuws10-rgb/A3Drilling` · `master` · `0219666f9053b907d96d7e0aa7d0c6c1be3a73d4`

이전 정적 검토 기록: **11.19.0 / 2026-11-20**, 비교 기준 11.17.0(`96e22cd027c84bf302b23f2949b98985d7f301bb`). 11.18/11.19 두 Commit의 변경과 이전부터 남아 있는 경계를 함께 확인했습니다. 아래 변경 항목과 기존 잔건을 구분합니다. 파일·함수·호출 경계의 정적 확인이며 장비 실행 시험 결과가 아닙니다.

이 장의 **코드 확인**은 해당 Commit의 실제 함수 본문을 정적으로 추적한 사실입니다. **해설**은 그 구조를 이해하기 위한 설명이며, **검증 과제**는 앞으로 실행할 시험입니다. 실장비의 부호·광학 상태·통신 타이밍·정밀도가 검증되었다는 뜻은 아닙니다. 예시 숫자는 설명용 가상값입니다.

## 1. 측정 결과와 적용된 Offset을 분리해서 이해하기

Review 측정 결과는 “지금 어떤 오차가 관찰되었는가”이고, Review Offset은 “다음 가공 좌표에 어떤 값을 더할 것인가”입니다. AUTO Fine은 측정·검증·저장을 별도 단계로 실행합니다. 저장 성공 시 outcome에도 **다음 Glass에 적용**한다고 남깁니다. 결과 CSV를 열었다고 보정값이 자동으로 적용된 것은 아닙니다. [CAutoFineReviewCoordinator.cs:29–76](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L29-L76) [CAutoFineReviewCoordinator.cs:167–170](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L167-L170)

```mermaid
flowchart TD
 R[완료된 측정 결과] --> V[Recipe와 검사점 식별자 검증]
 V --> G[전점 OK 확인]
 G --> I[같은 Cell과 X열의 Y방향 보간]
 I --> C[기존 Offset을 DESIGN으로 환산]
 C --> A[기존값과 이번 delta 합산]
 A --> N[새 Offset CSV와 적용이력 저장]
 N --> P[다음 가공 준비에서 최신값 병합]
 N --> B[Rollback으로 최신본 보관 이동]
 B --> O[이전 활성본 복원]
```

## 2. AUTO 저장은 어디서 차단되는가

`Save`는 semaphore를 얻은 뒤 `_saved`를 다시 확인합니다. 이는 동시에 들어온 저장 호출 중 먼저 기다리던 호출이 중복 파일을 만들지 못하게 하는 경계입니다. `SaveCore`는 Prepared/Result 존재, Completed 상태, 결과 파일 저장 성공, 점 식별자 정합성, 전체 OK를 다시 검사합니다. 측정 완료 때 한 번 검사했다는 이유로 저장 검증을 생략하지 않습니다. [CAutoFineReviewCoordinator.cs:79–122](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L79-L122)

ZeroLine Follow-up은 검사 이력만 남기고 현재 Review Offset을 load하지도 않는 분기가 있습니다. 따라서 “모든 Review 완료는 Offset을 갱신한다”는 설명은 틀립니다. 일반 AUTO Fine과 진단용 후속 검사는 목적이 다릅니다. [CAutoFineReviewCoordinator.cs:103–121](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L103-L121)

## 3. FINE 보간의 실제 차원

`CalculateFineOffsets`는 측정점이 비어 있거나 NG, 미완료, 중복 ShotKey, 비유한 좌표를 포함하면 전체 적용을 거부합니다. 유효한 ShotNo/PixelCountX가 있으면 Cell+논리 MatrixColumn으로 묶고, 없으면 Cell+Round(DesignX,6)로 묶습니다. 각 열에서는 global DesignY 순으로 anchor를 만듭니다. 대상과 측정에 같은 키를 쓰며 HeadNo는 여전히 그룹 키가 아닙니다. X방향 표면 보간이나 local row 축으로의 변환은 아닙니다. [CReviewManager.cs:3672–3699](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CReviewManager.cs#L3672-L3699)

| 경우 | 코드 동작 | 의미 |
|---|---|---|
| 한 열에 anchor 1개 | 해당 값을 반환 | 그 열 전체에 동일 delta를 준다. |
| anchor 여러 개 | Y를 정규화하고 Lagrange basis 계산 | 최대 7개 anchor라는 주석이 있다. |
| 대상 Y가 anchor Y와 사실상 같음 | 해당 anchor 값을 직접 반환 | 불필요한 수치 오차를 줄인다. |
| 같은 열에 같은 Y anchor 중복 | 예외 | 보간 분모가 0이 되는 모호한 입력을 차단한다. |
| 제외 때문에 anchor가 없는 열 | 그 열을 건너뜀 | 기존 저장값을 보존하려는 주석이 있다. |

현재 helper는 anchor 바깥Y에서 첫/마지막 값을 반환합니다. 내부 구간에는 모든 anchor의 Lagrange를 사용하므로 내부 overshoot·모델 적합성과 물리적인 새 가공 잔차는 별도 검증이 필요합니다. [CReviewManager.cs:3672–3699](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CReviewManager.cs#L3672-L3699)

## 4. 보정 방향과 누적식

현행20f AUTO는 raw 측정 오차를 Plan의 VisionFlip으로 Stage delta로 바꾸고 StageToDesign으로 DESIGN delta를 구합니다. 이전021에는 이 Stage 방향 해제 경계가 없었습니다. 기존 파일의 각 Shot 값을 `CReviewOffsetData.ToDesign`으로 변환한 뒤 **기존 design 값 + 이번 delta**를 계산하고 `IsDesignCoordinate=true`로 저장합니다. 기존값을 이번 delta로 단순 대체하지 않으며, Legacy scanner 좌표를 design이라고 가정하지 않습니다. [CAutoFineReviewCoordinator.cs:123–153](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L123-L153)

```text
currentDesign = ToDesign(parameters, HeadNo, oldX, oldY, old.IsDesignCoordinate)
designDelta   = StageToDesign(parameters, delta.X, delta.Y)
finalDesignX  = Round(currentDesign.X + designDelta.X)
finalDesignY  = Round(currentDesign.Y + designDelta.Y)
savedSpace    = DESIGN
```

UI 수동 적용도 `Current / Delta / Final`을 구성하고 같은 누적식을 사용합니다. 적용 대상은 현재 Recipe에서 Head가 배정되어 있고 `Use`인 Shot입니다. ALL_SHOT/ONE_SHOT, ROUGH, FINE/AUTO는 각각 별도 delta builder를 사용합니다. FINE/AUTO 결과에 NG가 있으면 전체 적용을 거부합니다. [CMenuCorrection.ReviewData.Offset.cs:264–355](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L264-L355) [CMenuCorrection.ReviewData.Offset.cs:451–476](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L451-L476)

**해설:** “오차가 +X이므로 Offset에도 무조건 −X를 입력한다”는 구두 규칙으로 이 함수를 바꾸면 안 됩니다. raw 오차가 Target−Hole인지, VisionFlip이 어느 방향으로 변환하는지, 저장 좌표가 DESIGN인지 SCANNER인지, 최종 Scanner builder가 어떻게 적용하는지까지 연결해 시험해야 합니다. [CReviewManager.cs:2430–2441](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CReviewManager.cs#L2430-L2441) [CReviewManager.cs:3703–3731](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CReviewManager.cs#L3703-L3731) [CShotCoordinatePlanBuilder.cs:206–224](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L206-L224)

## 5. CSV 저장 구조와 Legacy 호환

| 열 | 자료 의미 | 파서 검증 |
|---|---|---|
| `CELLID` | 1 이상 Cell 식별자 | 정수, 유효 범위 |
| `SHOTID` | Cell 내 Shot 이름 | trim·대문자 및 구분자 정규화, 중복 금지 |
| `REVIEWOFFSETX` | 보정 X | 유한 double |
| `REVIEWOFFSETY` | 보정 Y | 유한 double |
| `COORDINATE_SPACE` | DESIGN 또는 SCANNER | 빈 값은 Legacy SCANNER, 그 외 알 수 없는 값은 오류 |
| `MEASUREMENT_STATE` |20f 추가 MEASURED/INITIALIZED | 초기화0과 실측0 구별 |
| `MEASUREMENT_INITIALIZED_AT` |20f 추가 초기화시각 | INITIALIZED일 때만 허용 |

저장 파일은 Recipe별 `recipeId_reviewoffset` 폴더 아래 timestamp `_reviewoffset.csv`로 만들어집니다. 현재 loader는 required header와 실제 CSV 행 번호를 포함해 오류를 보고합니다. 새 값을 적용하기 전 **전체 행을 먼저 검증**한 다음 기존 parameter key를 제거합니다. 입력 중 한 행이 잘못되었다고 정상 기존값을 먼저 지우지 않도록 한 순서입니다. [CReviewOffsetFile.cs:931–1063](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L931-L1063) [CShotCoordinatePlanBuilder.cs:1213–1314](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1213-L1314)

현행 Parameter 병합 시에는 `CELL{cell}_{shot}_REVIEW_OFFSET_X/Y/SPACE/STATE`로 저장됩니다. 이전021은 STATE가 없었습니다. 과거 공통 `REVIEW_OFFSET_X/Y`도 제거합니다. DESIGN이면 최종 Scanner 좌표를 만드는 시점에 Head와 Stage 방향으로 변환하고, SCANNER면 이미 변환된 값으로 취급합니다. [CShotCoordinatePlanBuilder.cs:1186–1211](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1186-L1211) [CShotCoordinatePlanBuilder.cs:1268–1314](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1268-L1314)

## 6. 새 파일과 적용 이력을 함께 남기는 순서

`SaveNewCore`는 검증된 행을 임시 파일에 쓴 후 고유 timestamp 파일명으로 이동합니다. 파일명이 겹치면 millisecond를 증가시킵니다. 기존 활성 파일을 덮어쓰는 저장 방식이 아닙니다. 임시 파일은 finally에서 정리합니다. [CReviewOffsetFile.cs:391–450](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L391-L450)

`SaveNewFromSource`는 source result 파일의 identity를 만들고 해당 시점의 history에서 기존 적용을 찾습니다. duplicate가 있고 allowDuplicate가 false면 예외입니다. 새 Offset을 만든 뒤 history 전체를 임시파일로 기록·교체하는 단계가 실패하면 방금 만든 Offset 파일을 제거하려고 합니다. 이 제거마저 실패하면 원래 오류와 cleanup 오류를 함께 올립니다. 파일 생성만 성공한 상태를 조용히 정상 처리하지 않으려는 보상 동작입니다. [CReviewOffsetFile.cs:204–288](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L204-L288)

### 중복 방지의 범위를 과장하지 않기

이 history 경로는 `appliedAt.ToLocalTime()`의 년/월/일 하위 파일입니다. source identity는 application root 내부라면 상대 경로, 외부라면 full path를 `/` 구분자로 정규화한 값입니다. **content hash 기반의 영구 전역 중복 제거가 아닙니다.** 현재는 Recipe의 모든 날짜별 이력을 검색하므로 같은 경로를 다음 날 다시 적용해도 차단합니다. 같은 내용을 다른 경로로 복사한 경우는 별도 identity라 허용될 수 있습니다. [CReviewOffsetFile.cs:860–904](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L860-L904)

| 보호 수단 | 막는 문제 | 단독으로 입증할 수 없는 것 |
|---|---|---|
| coordinator `_saved`와 gate | 같은 coordinator 저장의 동시·반복 실행 | 앱 재시작 이후 모든 중복 |
| source application history | Recipe 전체 날짜의 같은 source identity | 다른 경로·내용 복제의 완전 차단 |
| Recipe ID 검사 | 다른 Recipe Offset과 합산 | Recipe 내용 revision 전체 동일성 |
| UI 최신 파일 재확인 | dialog를 연 사이 최신 Offset이 바뀜 | 다른 프로세스와 모든 filesystem race 해소 |

UI는 확인 대화상자 후 latest 파일을 다시 읽고 `SameOffsetSource`를 비교한 뒤 저장합니다. 사용자에게 보인 Current와 실제 저장 대상이 달라지는 것을 막으려는 경계입니다. [CMenuCorrection.ReviewData.Offset.cs:84–124](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L84-L124)

## 7. Rollback은 무엇을 원복하는가

`RollbackLatest`는 현재 활성 파일 목록을 읽고 `expectedLatestFilePath`가 최신 파일과 다르면 중단합니다. 그 후 최신 파일을 `Rollback` 하위 보관 경로로 이동하고 이전 활성 파일을 현재값으로 삼습니다. 제거한 Offset 파일에 해당하는 적용 history도 조정합니다. 이 동작은 **최신 활성 snapshot 한 단계 원복**이며 임의 날짜의 모든 Recipe/Setting/측정 결과를 함께 되돌리는 전체 프로젝트 복원은 아닙니다. [CReviewOffsetFile.cs:453–552](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L453-L552)

원복 중 history 쓰기나 현재값 확인이 실패하면 이동한 파일과 history를 되살리는 cleanup 경로가 있습니다. 실제 실패 주입 테스트에서는 파일 이동 실패, history 쓰기 실패, 원복 cleanup 실패를 따로 검증해야 합니다. source 코드에 복구 분기가 있다는 사실만으로 파일시스템 장애에 대한 원복 성공을 보장하지 않습니다. [CReviewOffsetFile.cs:502–580](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L502-L580)

## 8. 다음 가공에서 값이 사용되는 경계

`CStationProcess.MergeLatestReviewOffsets`는 가공 준비 parameter를 구성하면서 해당 Recipe의 latest Offset을 load하고 파일 경로·저장 시각을 준비 상태에 보관한 뒤 Cell·Shot 색인을 통해 보정값을 참조하게 합니다. 최종 `CShotCoordinatePlanBuilder`는 이 값을 `ToScanner`로 옮겨 다른 offset 성분과 합칩니다. 따라서 지금 저장한 Offset이 이미 진행 중인 Glass의 명령을 소급 변경한다고 설명해서는 안 됩니다. [CStationProcess.cs:1545–1569](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L1545-L1569) [CShotCoordinatePlanBuilder.cs:206–224](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L206-L224)

## 9. 개발자용 검증 과제

| 시험 | 준비 | 기대 결과 |
|---|---|---|
| 전체 NG 차단 | 한 anchor만 NG | 새 Offset 파일 없음, 기존 활성값 유지 |
| 한 anchor | 같은 Cell/X 열 여러 Y 대상 | 같은 delta를 받음 |
| 없는 anchor 열 | 해당 열 측정점 전부 제외 | 기존값 보존, 임의 0 보간 금지 |
| Legacy 변환 | SCANNER 이전 파일 + 비정상 Head flip 조합 | design으로 역변환 후 누적·재변환이 일관됨 |
| CSV 한 행 NaN | 나머지 행 정상 | 전체 적용 거부, 기존 parameter 제거 전 실패 |
| 동시 Save | 동일 coordinator 두 호출 | 정상 snapshot 한 번만 저장 |
| 날짜/경로 중복 | 같은 source를 다음 날짜 또는 다른 경로로 지정 | 현재 정책의 한계를 정확히 확인·명세화 |
| rollback stale UI | dialog 후 다른 snapshot 추가 | expectedLatest 불일치로 중단 |
| history failure | append 쓰기만 실패 주입 | 새 Offset cleanup 및 오류 확인 |
| rollback 후 재적용 | 최신본 보관 이동 뒤 같은 source 지정 | history 변경과 duplicate 정책이 일관됨 |

위 항목은 권장 자동시험이며 본 문서 작성 시 실행한 장비 시험 결과가 아닙니다.

## 10. 결과 COPY, 보정값 복사, 보정율을 구별한다

11.13.0의 COPY MODE가 직접 복제하는 것은 **Review 결과 X/Y 또는 JUDGE**입니다. 이미 적용된 ReviewOffset snapshot이나 Head Default를 다른 Shot에 복사하는 함수가 아닙니다. COPY X·COPY Y·COPY JUDGE·COPY ALL은 메모리상의 편집 후보를 채우고, RESULT SAVE가 별도 _EDIT_ 파일을 만듭니다. OFFSET APPLY는 여전히 독립 동작입니다. [CMenuCorrection.ReviewData.Edit.cs:304–345](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Edit.cs#L304-L345) [CMenuCorrection.ReviewData.Edit.cs:371–416](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Edit.cs#L371-L416) [CReviewResultFile.cs:171–197](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L171-L197)

| 동작 | 바뀌는 자료 | 실측/가공에 대한 의미 |
|---|---|---|
| COPY X / COPY Y | 대상 결과의 해당 축 편집 후보 | 반대축·판정은 자동 변경하지 않고 대상 Shot을 새로 측정하지 않음 |
| COPY JUDGE / ALL | 대상 편집 판정, 또는 좌표+판정 | 복사된 OK는 새 측정 합격 증거가 아님 |
| RESULT SAVE | 새 EDIT Revision | 현재 Offset/Recipe/Product를 함께 적용하지 않음 |
| OFFSET APPLY | Current+Delta인 새 ReviewOffset와 적용 이력 | 다음 가공 준비에 사용하는 별도 저장 |
| REVIEW_OFFSET_SCALE / ALIGN_OFFSET_SCALE | 현재 가공 기여값에 곱하는 비율 | 원래 저장 Offset을 축소 저장하거나 반복 곱하지 않음 |
| Default APPLY | Recipe의 Head별 기본값 | Review 결과 수정·ReviewOffset 원복과 다른 수명 |

보정 레벨을 비율(%)이라는 뜻으로 쓸 때, ReadOffsetScale은 키가 없으면100%, 있으면0 이상 정수만 허용하고 percent/100을 반환합니다. 소스에 100% 상한은 없습니다. 두 비율은 각각 Align/Review의 Scanner 변환 후 기여값에 한 번 곱합니다. Default·FirstBeam·RecipeOffset에는 이 곱셈이 적용되지 않습니다. 0%도 저장 이력 삭제가 아니라 이번 가공 기여를0으로 만드는 선택입니다. [CShotCoordinatePlanBuilder.cs:55–70](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L55-L70) [CShotCoordinatePlanBuilder.cs:206–224](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L206-L224) [CShotCoordinatePlanBuilder.cs:272–278](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L272-L278)

### EDIT 결과가 Offset으로 들어가는지는 결과 형식에 따라 다르다

MeasuredRows는 RESULT_SOURCE가 한 행이라도 있으면 MEASURED·RETAINED·EDITED를 사용합니다. UNMEASURED·ERROR 및 보간행은 제외합니다. Direct·ROUGH는 이 후보 중 OK만 사용하고 FINE/AUTO는 후보 중 비OK가 하나라도 있으면 전체를 차단합니다. 반면 RESULT_SOURCE가 전혀 없는 파일은 OK/NG 판정 행으로 fallback합니다. 새 ONE SHOT writer도 그 열을 만들지 않으므로, 그 파일을 EDIT해 OK로 저장하면 수정값이 fallback 적용 후보가 될 수 있습니다. “편집 결과는 언제나 보정에 적용된다” 또는 “언제나 적용에서 제외된다”는 설명은 둘 다 현재 코드와 맞지 않습니다. [CMenuCorrection.ReviewData.Offset.cs:393–423](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L393-L423) [CMenuCorrection.ReviewData.Offset.cs:451–488](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L451-L488) [CReviewResultFile.cs:456–470](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L456-L470) [CReviewResultFile.cs:1110–1119](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L1110-L1119)

FINE에서는 이제 EDITED도 anchor 후보입니다. NG를 EDITED/OK로 바꾸면 그 수정값이 계산에 사용될 수 있으나 새 실측 합격을 의미하지 않습니다. EDITED/NG는 후보에서 사라지지 않아 전체 적용을 차단합니다. 따라서 편집 후에는 숫자와 판정·출처·적용 범위를 함께 검토해야 합니다. [CMenuCorrection.ReviewData.Offset.cs:298–301](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L298-L301) [CMenuCorrection.ReviewData.Offset.cs:451–488](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L451-L488)

### 중복 적용과 원복 경계

EDIT/REINSP 파일은 BASE와 다른 경로입니다. source identity가 경로 기준인 history에서 새 Revision을 과거 BASE와 같은 측정 계보로 묶어 중복 차단한다는 근거는 없습니다. 먼저 BASE를 적용한 뒤 부분 EDIT 또는 REINSP Revision을 다시 적용하면, 아직 MEASURED로 남은 다른 행의 delta가 재누적되는 경로를 시험해야 합니다. 파일명에 Revision이 있다고 기준 OffsetRevision·부모 결과 해시·적용 소비 ID가 자동 기록되는 것은 아닙니다. [CReviewResultFile.cs:274–315](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L274-L315) [CReviewOffsetFile.cs:860–904](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L860-L904)

검증할 조합은 (1) BASE 적용 후 일부 EDIT, (2) BASE 적용 후 일부 REINSP, (3) 다음 날짜 같은 경로, (4) 다른 경로 복제, (5) Offset Rollback 후 같은 결과 재적용입니다. 기대 관찰값은 실제 후보 키·Current/Delta/Final·새 snapshot·history source identity입니다. ReviewOffset Rollback은 결과 EDIT/REINSP 파일이나 판정을 되돌리지 않으며, Default의 실패 쌍 복원과도 다릅니다.


## 11. 화면 색·산포도 축·보정율·품질 판정의 차이

11.13.0의 산포도는 Judge 색, ShotMap은 결과존재 색이었습니다. **11.17.0은 L1~L4 임계색으로 변경**되어 산포도는 행 LevelBrush, Shot은 같은 Shot의 최대 Level, Cell은 포함 행의 최대 Level을 씁니다. 기본0.010/0.020/0.030mm는 품질 tolerance가 아닌 표시값입니다. 이전 색 설명을 대체합니다. [CMenuCorrection.ReviewData.Display.cs:315–332](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Display.cs#L315-L332) [CMenuCorrection.ReviewData.Display.cs:789–814](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Display.cs#L789-L814) [CMenuCorrection.ReviewData.Display.cs:1178–1195](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Display.cs#L1178-L1195)

산포도 MIN/MAX/UNIT는 mm 그리기 범위입니다. 점 선택·축 확대·색 편집은 ReviewOffset이나 Judge를 재저장하지 않습니다. Offset scale(%)는 저장된 값의 현재 가공 기여율이며 L1~L4와 별개입니다. [CMenuCorrection.ReviewData.Display.cs:713–746](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Display.cs#L713-L746) [CShotCoordinatePlanBuilder.cs:206–224](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L206-L224)

## 12. Fine 보간의 유지 사항과 재개 파일 필터 개선

같은 X열에서 세 줄을 측정했다고 실제 보정이 구간 선형인 것은 아닙니다. AUTO SaveCore, 수동 FINE APPLY, 파일 FINE/AUTO APPLY는 모두 CalculateFineOffsets를 사용합니다. anchor가1개면 상수,2개면 직선,3개면2차 Lagrange이며 n개면 n−1차입니다. 내부는 모든 anchor를 함께 사용하지만 현재12/08에서는 범위 밖을 양끝값으로 고정합니다. 논리열 주입도 추가됐고 별도 Workspace의 X fallback은 남습니다. 이전 외삽 정책을 현재 잔건으로 그대로 세지 않습니다. [CReviewManager.cs:3672–3699](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CReviewManager.cs#L3672-L3699) [CAutoFineReviewCoordinator.cs:123–153](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L123-L153) [CMenuCorrection.cs:3278–3325](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L3278-L3325) [CMenuCorrection.ReviewData.Offset.cs:451–488](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L451-L488)

별도 ProjectFineResultRows에는 인접 Y 선형 확장과 양 끝 고정 코드가 남아 있습니다. 현재 ReviewData Offset의 ProjectCorrectionRows 호출은 ROUGH 경로이며 별도 Fine projection을 활성 Fine UI가 호출한다고 확정한 근거는 없습니다. “화면은 선형인데 저장은 Lagrange”라고 일반화하지 않습니다. [CReviewManager.cs:838–951](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CReviewManager.cs#L838-L951) [CMenuCorrection.ReviewData.Offset.cs:426–474](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L426-L474)

| 기존 조건 | 확인된 경계 | 후속 시험 |
|---|---|---|
| anchor0/10/0µm, Y0/50/100mm | Y25 Lagrange7.5µm / 구간선형5µm | 고객 구간 선형 요구와 합의 |
| 처음/마지막 유효 anchor 바깥 | 첫/마지막 값 고정 | 내부 overshoot·masked 끝 구간 잔차 검증 |
| 재개 전 완료 row | live 보존 / CSV RETAINED | live APPLY와 재LOAD APPLY 비교 |
| 파일 MeasuredRows | source 있으면 MEASURED/RETAINED/EDITED | 보존점 포함 live/파일 anchor 일치와 수정값 소비 검증 |
| 수동 FINE 대상 | HeadNo>0 전체, Use 필터 없음 | AUTO/REVIEW DATA의 Use=true 비교 |
| 같은 Cell/열 여러 Head | 논리열 또는 X fallback, HeadNo 없음 | 혼합 구성·동일Y 예외 |

[CReviewManager.cs:2787–2830](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CReviewManager.cs#L2787-L2830) [CReviewResultFile.cs:1267–1285](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L1267-L1285) [CMenuCorrection.cs:6955–6964](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L6955-L6964) [CMenuCorrection.ReviewData.Offset.cs:451–488](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L451-L488)

이전 필터의 가상 반례는 Y0의0µm RETAINED와 Y50/100의10/0µm MEASURED에서 live의 Y25=7.5µm, 파일=15µm였습니다. 현재 필터는 RETAINED를 포함하므로 같은 원본 함수를 복사한 회귀에서 live/파일 모두7.5µm로 일치했습니다. 다항식 자체는 그대로이며 실제 장비의 정확도를 검증한 결과는 아닙니다.

## 13. 저장·중복 방지: 11.19 검증 기록과20f 정정

| 항목 | 현재 실행 경로 | 이번 검증과 한계 |
|---|---|---|
| 날짜 중복 | `FindSourceApplicationAcrossHistory`가 Recipe의 날짜별 `_apply/**/AppliedSources.csv`를 fingerprint 검증하여 색인 | 같은/새 인스턴스 모두 익일 동일경로 차단 재현 |
| 명시적 재적용 | UI가 기존 이력을 보여 주고 재적용을 확인한 경우 `allowDuplicate=true` | 사용자 선택으로 재누적 가능; 자동 무조건 차단이 아님 |
| 원복 | 최신본 이동·활성 이력 조정 후 cache 무효화 |20f Manual은 _committed 성공 증거와 소비 토큰을 유지해 같은 raw 재누적을 차단 |
| 경로/계보 | identity는 파일 경로 | 다른 경로 복제·새 Revision을 같은 측정계보로 묶지는 않음 |
| 외부 변경 |20f는 경로·크기·시각·SHA fingerprint로 외부 이력 변경 재색인 | 이전021에서 재현한 cache 한계에 대한 보호가 추가됨 |

[CReviewOffsetFile.cs:184–269](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L184-L269) [CReviewOffsetFile.cs:599–705](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L599-L705) [CReviewOffsetFile.cs:489–575](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L489-L575) [CMenuCorrection.cs:2498–2535](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L2498-L2535)

이전021 동작의 합성 시험에서는 두 writer의 cache 갱신 한계를 재현했습니다.20f에는 프로세스간 lease와 history fingerprint/SHA 재검사가 추가되어 이 문장을 현재 미보호 상태로 인용하면 안 됩니다. 이번 전체 장비 다중 인스턴스·네트워크 파일시스템 장애 시험을 새로 실행한 것은 아닙니다. 현행 근거: [CReviewOffsetFile.cs:602–638](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L602-L638)

현재 보정 적격 형식은 ALL_SHOT/ONE_SHOT/ONE_LINE/ROUGH/FINE/AUTO입니다. BEAM_INSPECTION은 UI와 적용형식 switch 모두 보정 대상에서 제외됩니다. 완료 여부, 현재 Recipe 대상키·최신 Offset·같은 source 재적용 확인은 각각 별도 가드입니다. [CMenuCorrection.ReviewData.Offset.cs:268–306](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L268-L306) [CMenuCorrection.ReviewData.Offset.cs:523–538](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L523-L538)
