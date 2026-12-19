# A3 전체 구조·데이터 흐름 상세 안내

## 문서 12.19.0 · Ver 12.18.0

레이저에서 명령을 보낸 결과와 장치에 반영된 상태를 어떻게 구분하는지 살펴봅니다. 레시피 전환 직후 이전 검사 결과가 늦게 도착하는 경우도 함께 설명합니다.

[장치 송신과 실제 응답](12-18-devices.md) · [Monitor와 검사 화면 갱신](12-18-monitor.md)

## 이전 문서 12.18.0 · Ver 12.17.0

이번 변경은 수동 MOTION의 AUX ZERO SET과 Monitor의 MELSEC 현재값 조회입니다. 한쪽은 축의 새 피드백이 0인지 확인하고, 다른 쪽은 쓰기 전송과 현재값 재조회를 구분합니다. 아래 두 장에서 실제 수신값을 확인하는 방법과 실패 시 남는 상태를 비교할 수 있습니다.

[수동 보조축 0 확인](12-17-aux-zero.md) · [MELSEC 현재값과 재조회](12-17-monitor.md)

## 이전 문서 12.17.0 · Ver 12.16.0

수동 Shift의 ABS·REL, 기존 스크립트 재사용 조건, 최종 Review Offset 갱신과 파워 기록을 중심으로 네 커밋의 변경을 정리했습니다. 아래 날짜별 과거 설명은 당시 버전의 이력입니다.

[시작과 파워 보정](12-16-runtime.md) · [가공과 Head 배정](12-16-process.md) · [Review와 저장](../review/12-16-review.md)

> 최신 원본 기준: **2026-12-19 · master Ver12.18.0 · `f5126ea4caf51660a4c20e40aceaacddb32e705d`**. 아래 수동 소스 추적과 자동 구문 설명을 구분합니다.

## 이전 갱신 · 문서12.11.1 / master Ver12.9.0

c8→9864 한 Commit의 24경로(+710/−347)를 추적했습니다. 새 수식이 아니라 Native 자동 계산·직접검사 분류 작업 제한·이동 없는 Find Mark·재검 non-OK 묶음 거부·적용 진행창이 핵심입니다. 장치 쪽은 실제 Automation1 축 이름 검사와 SocketServer peer 집계 표시가 추가됐습니다.

| 상세 장 | 현재 변경 |
|---|---|
| [01 시작](01-startup-and-composition.md)·[06 동시성](06-threading-snapshots-and-logs.md) | Dispatcher 미처리 예외·worker 연결·UI modal 수명 |
| [05 장치](05-device-interfaces-and-drivers.md) | Connect/Start 뒤 축 대조·Offline·listener와 client 구분 |
| [11 검사 UI](11-manual-inspection-ui-and-offset-flow.md)·[Review08](../review/08_ManualInspection_최종보정_연결.md) | Native/live/저장 사본·Revision·최종 보정의 경계 |
| [07 영향](07-change-impact-and-offline-reference.md) | 새 위험·기존 잔건·검증 시나리오 |

프로그램 Ver12.9.0·문서12.11.1·추출기12.02.0을 구분합니다. extractor 부분 의미 추출은 설비 정식 빌드가 아닙니다. 본 담당은 정적 검토만 했습니다. master 밖 파워 feature/compact12.11.0는 포함하지 않습니다. 운영 레코드·인증값은 복제하지 않았고 이전 날짜 절/시험은 당시 이력으로 보존합니다.

---


## 이전 검토 이력 · 12.08.0 문서 / 원본 Version2026.12.7.0

먼저 **코드 저장소**와 **외부 운영 환경**을 나눠 봅니다. 이번 Git에서는 Config/Data가 제거됐지만 필수 JHMI reader가 남아 있습니다. A3_LD_ENV_ROOT는 환경루트를 선택하며 승인된 양식·Recipe·최종 보정/이력 배포를 대신하지 않습니다. 빈 checkout은 Setting 양식 선행 읽기에서 시작 실패할 수 있는 분기가 소스로 확인됐습니다.

| 읽을 장 | 이번 중점 |
|---|---|
| [01 시작](01-startup-and-composition.md)·[02 저장](02-recipe-settings-and-csv.md) | 외부 루트·필수 양식·시작 실패·자동 생성의 한계 |
| [03 좌표/Fine](03-coordinate-script-and-mof.md)·[11 검사 UI](11-manual-inspection-ui-and-offset-flow.md) | clean 행 선정·검사 사유 전파·논리 열·Y 범위 밖 clamp와 남은 회전 제약 |
| [04 Product/Station](04-product-and-station-lifecycle.md) | 보호윈도우 Offline 보류·환경 Data의 MOF 성공 Shift |
| [05 장치](05-device-interfaces-and-drivers.md)·[06 동시성](06-threading-snapshots-and-logs.md) | 일괄 연결/중지·저장 후 재접속·PowerMeter frame·Offline 표시/허용·중복 취득 계층 제거 |
| [08 알람](08-alarm-cause-analysis.md)·[09 로그](09_Log_PM_큐와_이력추적.md) | 진단과 실제 정지의 구분·외부 catalog·환경 Log 경로 |
| [07 영향](07-change-impact-and-offline-reference.md) | 위험도·분리 검증·Offline 검색자료의 범위 |

이 12/08 절은 당시 c8 검토 이력입니다. 현재 활성 소스 링크는 9864에 고정합니다. 과거 도입 기록과 시험 결과는 보존하되 현재 실행으로 합산하지 않습니다. 이번 작업에서 정식 빌드·UI·장비·vendor DLL·AeroScript를 실행하지 않았고, 외부 사양/운영 CSV 레코드를 복제하지 않았습니다.

## 이전 갱신 · 12.04.0 문서 / 원본 Version2026.12.3.0

이번 원본은 표시 전용 최종 Offset 읽기, Monitor 좌표 계획·선택 문맥 캐시, Recipe 격자/클릭 일치, Sample 비가시·미사용 지도 갱신 생략과 선택·포인터 overlay를 보완합니다. 기존 측정·저장·가공 경로를 UI 캐시와 분리해 읽습니다. 실제 성능 수치·설비 빌드·가공 합격을 뜻하지 않습니다.

| 읽을 장 | 이번 핵심 |
|---|---|
| [01 시작·조립](01-startup-and-composition.md) | 재표시 갱신·AUTO 기본 안내의 변경 범위 |
| [02 저장](02-recipe-settings-and-csv.md) | 표시 캐시와 실제 적용 read의 분리 |
| [03 좌표](03-coordinate-script-and-mof.md) | Monitor 전체 계획과 선택 점 갱신·Recipe 논리 격자 |
| [06 스레드·그리기](06-threading-snapshots-and-logs.md) | typed 이벤트·worker poll·retained overlay |
| [07 변경 영향](07-change-impact-and-offline-reference.md) | 변경별 검증·선택 강조 정적 후보 |
| [11 현재 INSPECTION](11-manual-inspection-ui-and-offset-flow.md) | 보이는 Matrix/Scatter만 갱신·재표시 시나리오 |

## 이전 갱신 · 12.02.0 문서 / 원본 Ver2026.11.30.0

Manual Inspection이 master에 포함됐습니다. 작업 편차Δ와기존B·최종F,초기화상태,새CSV저장과다른화면/Station재준비경계를함께읽습니다. 현재 INSPECTION 탭은 SAMPLE 화면으로, 갱신 F=Δ / 누적 F=B+Δ를 사용자가 선택합니다. 별도 Controller의 B+Δ·Bulk·10단계 Undo API와 현재 탭의 동작을 구분합니다.

| 새 상세장 | 내용 |
| --- | --- |
| [11. Manual Inspection UI·최종 보정 공유](11-manual-inspection-ui-and-offset-flow.md) | 현재 SAMPLE/provider와 별도 Controller·Δ/B/F·갱신/누적·모델 Init·Monitor/Recipe/DoReady |
| [Review 08. 최종 보정 저장 경계](../review/08_ManualInspection_최종보정_연결.md) | 좌표계·writer·출처소비·초기화·Field·정전/재시작확인 |

아래날짜별변경기록은과거검토범위입니다. 이전'feature미병합'설명을현재구현으로읽지않습니다. 현재 활성 소스 링크는 9864 Commit에 고정하고각소스파일의줄범위를확인합니다.


이 묶음은 프로그램 시작부터 조건 파일·좌표·Script·Product·장치·동시성까지 연결해서 읽는 상세 장입니다. 파일별 전체 레퍼런스와 함께 사용합니다. 원본 코드에 주석을 추가하거나 장비 프로그램을 변경한 산출물이 아닙니다.

> 기준: `A3Drilling/master` · `f5126ea4caf51660a4c20e40aceaacddb32e705d`. 본 장은 해당 Commit의 소스를 정적으로 읽어 설명합니다. 정식 설비 빌드·장비 연결·가공을 실행한 결과가 아닙니다.


| 장 | 설명 |
|---|---|
| [01. 프로그램은 어떻게 시작되고 누가 무엇을 소유하는가](01-startup-and-composition.md) | 구성·초기화·화면 소유권 |
| [02. Recipe·Setting·JHMI·CSV를 함께 이해하기](02-recipe-settings-and-csv.md) | JHMI 정의·값·캐시·저장 순서 |
| [03. Recipe 좌표가 Head Script와 MOF 실행 입력이 되기까지](03-coordinate-script-and-mof.md) | Head·Offset·Encoder·Manifest |
| [04. Product와 Station: 기판 한 장을 끝까지 추적하기](04-product-and-station-lifecycle.md) | 기판 상태·결과·재시작·시퀀스 |
| [05. Device Interface·Automation1·Motion·MELSEC의 경계](05-device-interfaces-and-drivers.md) | 통신 등록·SDK 래퍼·Motion·MELSEC |
| [06. 스레드·스냅샷·취소·로그를 이용해 멈춤과 오동작 찾기](06-threading-snapshots-and-logs.md) | 잠금·취소·상태 취득·로그 |
| [07. 변경 영향 검토와 Offline Studio에서 이 문서를 쓰는 방법](07-change-impact-and-offline-reference.md) | 변경 영향·출처·검색·유지보수 |
| [08. 알람 원인 분석: 전후 로그에서 무엇을 알 수 있는가](08-alarm-cause-analysis.md) | 기준시각·비교구간·후보 규칙·NG 요약·표시 한계 |

모든 그림은 오프라인에서도 읽을 수 있는 로컬 SVG와 Mermaid 원문을 함께 제공합니다. SVG는 설명용 구조도이며 실장비 타이밍 도면이 아닙니다. `diagram-spec.json`은 노드/연결을 재사용하기 위한 데이터입니다.

이전 갱신은 `96e22cd` → `28764c9`(Ver11.19.0)의 두 Commit을 반영합니다. AK Margin을 Recipe에서 공통 Setting으로 옮긴 생산자·소비자, AUTO 시퀀스 INIT, PM 진입·해제·수명 표시, 화면 캐시·취소, INSPECTION RUN/RESULT 구성을 현재 소스에 맞췄습니다. 이전 11.13/11.17 설명은 이력과 기존 잔건으로 구분해 보존합니다.

가장 큰 영향은 **공통 AK Margin을 바꾸면 여러 Recipe의 좌표 기준이 함께 바뀐다**는 점입니다. 옛 Recipe 값 자동 이관이나 저장된 보정의 기준 일치 검증까지 완료된 기능은 아닙니다. AUTO INIT은 PC 출력·작업 소유권·Action 상태를 정리한 후 감시를 다시 시작하며, PM은 UI 조작 잠금과 이력 호출을 연결합니다. Home·실제 설비 정지·수명 초과 자동 차단을 검증한 결과가 아닙니다.

Level은 오차 크기의 표시 등급이고 측정 JUDGE와 다릅니다. 현장 좌표·장비 동작·성능·정식 빌드는 미검증입니다. 원본 코드는 수정하지 않았으며 운영 측정 CSV 실제 행과 인증값은 문서에 복제하지 않습니다. 회의의 RecipeSet/Job Change·조건부 파워 보정·미확정 I/F 방향도 구현 사실과 구분합니다.

> 2026-11-21 갱신: `28764c9` → `334b359`의 유일한 소스 변경은 `CLogManager.cs` 1,562행 추가입니다. 이전의 “로그 서비스 선언·PM 저장 형식 미확인”은 아래 새 근거로 대체합니다. Recipe·좌표·ReviewResult·Offset 계산과 저장 코드는 이 범위에서 바뀌지 않았습니다.

| 새 상세 장 | 내용 |
|---|---|
| [09. 로그 서비스·PM 이력·Review 추적](09_Log_PM_큐와_이력추적.md) | 모든 멤버의 수동 계약표·생산자/소비자·UTF-16/UTF-8·비동기 큐·파일 실패·취소·PM 재시작·민감값 주의 |

기존 15개 전문 장과 이 안내를 보존하고, 로그 상세 장 1개를 추가했습니다. 자동 구문/부분 의미 분석의 멤버 목록과 이 수동 소스 추적은 별도입니다. 최신 타입 선언이 보인다는 사실을 정식 설비 빌드·런타임 안전성·장비 시험의 성공으로 해석하지 않습니다.

## 이전 검토 기록 · 11.23.0

| 상세장 | 목적 |
|---|---|
| [10. Stage Glass Data·Product 필드 분리](10-stage-glass-data-and-product-fields.md) | WF600 44개 수신 항목·43개 Product 필드·PPID와 Recipe·두 판정·CSV·SIM 경계 |

`334b359` → `0219666` 한 Commit을 추적했다. 기존 가공/Review 구조는 보존하고, Stage 수신→Monitor 생성→Product 사전/CSV→표시의 생산자와 소비자를 갱신했다. 이 문단은 당시 master Ver11.23.0의 검토 이력입니다. 12/08 c8 기준에도 Manual Inspection이 포함되어 있었으며 아래 현행 장을 우선합니다.
