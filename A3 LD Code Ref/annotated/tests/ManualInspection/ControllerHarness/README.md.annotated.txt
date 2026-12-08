A3 LD Code Ref · 문서용 전체 주석 해설본
원본: tests/ManualInspection/ControllerHarness/README.md
Commit: c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9
각 L 행은 원본 행이며 // 해설은 구문 기반 보조 설명입니다. 행 끝의 ⟦EOL⟧ 표시는 원문에 없는 경계표시로, 이를 제거하면 끝 공백까지 원문 행을 복원할 수 있습니다. 이 사본을 빌드·장비 실행에 사용하지 마세요.

// 해설 L1: 전처리/영역 지시문입니다. 활성 빌드 조건을 확인합니다: # Manual Inspection Controller 교차검증
L000001 | # Manual Inspection Controller 교차검증 ⟦EOL⟧
L000002 |  ⟦EOL⟧
// 해설 L3: 위 선언/연산에 이어지는 원문입니다. 문맥은 아래 원문 줄과 해당 멤버 해설을 함께 읽습니다.
L000003 | `11.21.2`의 측정 결과 즉시 알림·범위 Init·0값 상태·원복 경계 신규 16개는 `MeasurementWorkflowCases.cs`에 있다. 기존 실제 Assembly 127개와 합쳐 143개이며, 소스 링크 140개는 중복 사전 검사다. 확인창 유무는 WPF 시험에서, 실제 요청 버전·도착·정지·Run 및 저장 경계는 Controller에서 별도로 검증한다. 최신 근거는 [MEASUREMENT_WORKFLOW_QA.md](../MEASUREMENT_WORKFLOW_QA.md)와 최종 manifest를 따른다. ⟦EOL⟧
L000004 |  ⟦EOL⟧
// 해설 L5: 위 선언/연산에 이어지는 원문입니다. 문맥은 아래 원문 줄과 해당 멤버 해설을 함께 읽습니다.
L000005 | 실제 Controller·공통 엔진을 실행하고 장비 Backend만 비동기 fake로 대체한다. 일반 WPF `Application`과 STA Dispatcher만 만들며 설비 `Drilling.UI.App`, `CRootView`, 실제 장비 Manager·벤더 SDK는 생성하지 않는다. ⟦EOL⟧
L000006 |  ⟦EOL⟧
// 해설 L7: 위 선언/연산에 이어지는 원문입니다. 문맥은 아래 원문 줄과 해당 멤버 해설을 함께 읽습니다.
L000007 | ```powershell ⟦EOL⟧
// 해설 L8: 전처리/영역 지시문입니다. 활성 빌드 조건을 확인합니다: # 독립 소스 링크 검사: 생산 프로젝트 bin을 갱신하지 않는다.
L000008 | # 독립 소스 링크 검사: 생산 프로젝트 bin을 갱신하지 않는다. ⟦EOL⟧
// 해설 L9: 위 선언/연산에 이어지는 원문입니다. 문맥은 아래 원문 줄과 해당 멤버 해설을 함께 읽습니다.
L000009 | dotnet restore tests/ManualInspection/ControllerHarness/ControllerHarness.csproj -p:UseActualAssemblies=false ⟦EOL⟧
// 해설 L10: 위 선언/연산에 이어지는 원문입니다. 문맥은 아래 원문 줄과 해당 멤버 해설을 함께 읽습니다.
L000010 | dotnet run --project tests/ManualInspection/ControllerHarness/ControllerHarness.csproj -p:UseActualAssemblies=false -- --report controller-source-link.json ⟦EOL⟧
L000011 |  ⟦EOL⟧
// 해설 L12: 전처리/영역 지시문입니다. 활성 빌드 조건을 확인합니다: # 실제 Drilling.UI / Common Assembly 경로: 다른 생산 빌드와 직렬로 실행한다.
L000012 | # 실제 Drilling.UI / Common Assembly 경로: 다른 생산 빌드와 직렬로 실행한다. ⟦EOL⟧
// 해설 L13: 위 선언/연산에 이어지는 원문입니다. 문맥은 아래 원문 줄과 해당 멤버 해설을 함께 읽습니다.
L000013 | dotnet restore tests/ManualInspection/ControllerHarness/ControllerHarness.csproj -p:UseActualAssemblies=true ⟦EOL⟧
// 해설 L14: 위 선언/연산에 이어지는 원문입니다. 문맥은 아래 원문 줄과 해당 멤버 해설을 함께 읽습니다.
L000014 | dotnet run --project tests/ManualInspection/ControllerHarness/ControllerHarness.csproj -p:UseActualAssemblies=true -- --report controller-production.json ⟦EOL⟧
// 해설 L15: 위 선언/연산에 이어지는 원문입니다. 문맥은 아래 원문 줄과 해당 멤버 해설을 함께 읽습니다.
L000015 | ``` ⟦EOL⟧
L000016 |  ⟦EOL⟧
// 해설 L17: 위 선언/연산에 이어지는 원문입니다. 문맥은 아래 원문 줄과 해당 멤버 해설을 함께 읽습니다.
L000017 | 기본 회귀는 명시적 확인·버전, 읽기 전용, 보정 저장 성공/실패, 원시값 중복 적용 방지, 대표 복사, Flying 범위, STOP 정리, 세션·CSV, 외부 결과 동기화·파일 감시와 기존 보정의 측정 이력을 확인한다. 실제 Assembly 모드는 기존 Flying 요청 계약과 실제 CSV의 모드 기록 검사도 수행한다. 소스 링크와 실제 Assembly 검사는 상당 부분 중복되므로 독립 기능 수처럼 합산하지 않는다. ⟦EOL⟧
L000018 |  ⟦EOL⟧
// 해설 L19: 위 선언/연산에 이어지는 원문입니다. 문맥은 아래 원문 줄과 해당 멤버 해설을 함께 읽습니다.
L000019 | `HardeningCases.cs`의 추가 경계 검사는 다음을 확인한다. ⟦EOL⟧
L000020 |  ⟦EOL⟧
// 해설 L21: 위 선언/연산에 이어지는 원문입니다. 문맥은 아래 원문 줄과 해당 멤버 해설을 함께 읽습니다.
L000021 | - 외부 갱신 이후 오래된 확인 요청을 실행하지 않으며, 새 Product Run에 이전 복사·측정·잔여 동작을 섞지 않는다. ⟦EOL⟧
// 해설 L22: 위 선언/연산에 이어지는 원문입니다. 문맥은 아래 원문 줄과 해당 멤버 해설을 함께 읽습니다.
L000022 | - 같은 Run의 Revision 변경·위치 감소는 미완료 작업을 조용히 삭제하거나 쓰기 가능 상태로 전환하지 않는다. 실제 Beam 추가는 기존 원시값과 공유 보정·원복 이력을 유지한다. ⟦EOL⟧
// 해설 L23: 위 선언/연산에 이어지는 원문입니다. 문맥은 아래 원문 줄과 해당 멤버 해설을 함께 읽습니다.
L000023 | - 다른 Run의 세션은 거절한다. 명시적 파일 조회 뒤 현재 native 세션을 가져오면 자동 동기화를 다시 허용한다. ⟦EOL⟧
// 해설 L24: 위 선언/연산에 이어지는 원문입니다. 문맥은 아래 원문 줄과 해당 멤버 해설을 함께 읽습니다.
L000024 | - UI Changed 구독자·상태 보고자 예외가 명령 semaphore를 잠그지 않으며, 앞 구독자 오류가 뒤 구독자 알림을 막지 않는다. ⟦EOL⟧
// 해설 L25: 위 선언/연산에 이어지는 원문입니다. 문맥은 아래 원문 줄과 해당 멤버 해설을 함께 읽습니다.
L000025 | - STOP에서 취소 callback·정지 명령·화면 알림이 실패해도 장비 Backend 정리를 기다리는 동안 Busy를 유지한다. ⟦EOL⟧
// 해설 L26: 위 선언/연산에 이어지는 원문입니다. 문맥은 아래 원문 줄과 해당 멤버 해설을 함께 읽습니다.
L000026 | - 보정 저장 도중 외부 알림은 commit 뒤에 처리한다. 저장 전 취소는 활성값을 바꾸지 않고 새 검증을 요구한다. ⟦EOL⟧
// 해설 L27: 위 선언/연산에 이어지는 원문입니다. 문맥은 아래 원문 줄과 해당 멤버 해설을 함께 읽습니다.
L000027 | - 실제 임시 디렉터리의 `FileSystemWatcher`를 켜고·끄고·다시 연결해도 자동으로 설비 명령/보정 쓰기를 실행하지 않는다. ⟦EOL⟧
// 해설 L28: 위 선언/연산에 이어지는 원문입니다. 문맥은 아래 원문 줄과 해당 멤버 해설을 함께 읽습니다.
L000028 | - 대표 복사 뒤 대표점을 다시 측정하더라도 적용 SourceIds JSON은 복사 당시의 불변 측정 token·Final을 기록한다. 직접 측정 후보는 현재 snapshot의 token을 기록한다. ⟦EOL⟧
L000029 |  ⟦EOL⟧
// 해설 L30: 위 선언/연산에 이어지는 원문입니다. 문맥은 아래 원문 줄과 해당 멤버 해설을 함께 읽습니다.
L000030 | 두 모드를 전환할 때 restore의 `UseActualAssemblies` 값을 실행 모드와 맞춰야 한다. 잘못된 모드의 assets로 `--no-restore`를 실행하면 전이 참조 누락 또는 소스/Assembly 타입 중복이 생길 수 있다. ⟦EOL⟧
L000031 |  ⟦EOL⟧
// 해설 L32: 위 선언/연산에 이어지는 원문입니다. 문맥은 아래 원문 줄과 해당 멤버 해설을 함께 읽습니다.
L000032 | 출력 JSON은 검사 이름별 결과, 실제 Controller Assembly SHA-256, 로드된 벤더 Assembly 목록을 포함한다. 합성값의 수치 일관성과 소프트웨어 상태 전이 검증이며 모션 도달 정밀도·Vision/트리거·실물 보정 성능을 확인한 결과가 아니다. ⟦EOL⟧
L000033 |  ⟦EOL⟧
L000034 |  ⟦EOL⟧
// 해설 L35: 위 선언/연산에 이어지는 원문입니다. 문맥은 아래 원문 줄과 해당 멤버 해설을 함께 읽습니다.
L000035 | `PresentationCases.cs`는 실제 Controller의 화면용 TimeProvider만 결정적으로 고정/진행시킨다. 4,000점 지도/120점 Flying burst에서 전점 기록·최초/최종 표시·전체 투영 5회, 오류 후 잔여 재측정, 진행 시계 경계, STOP 후 지연 정리 중 미게시 점의 즉시 표시와 Busy 유지를 확인한다. 이 시계는 설비 타이밍·토큰·파일 저장을 대체하지 않는다. 최신 실제 Assembly 검사는 108개이며 source-link preflight와 중복 합산하지 않는다. ⟦EOL⟧
L000036 |  ⟦EOL⟧
// 해설 L37: 위 선언/연산에 이어지는 원문입니다. 문맥은 아래 원문 줄과 해당 멤버 해설을 함께 읽습니다.
L000037 | `CellOverviewCases.cs`의 15개 추가 검사는 CSV를 연 작업에서 명시적 이동·측정·보정이 가능하면서도 기존 Recipe/Run/장비 조건을 유지하는지 확인한다. 최초 파일 전 원작업의 후보·raw·복사·한계·Level·checkpoint는 별도 보존한다. 파일을 연 사이 활성 보정이 바뀌면 새 B로 돌아가고 옛 raw를 새 보정 앵커로 다시 쓰지 않는다. 새 Run에는 이전 raw를 승격하지 않는다. 파일 읽기 실패, 파일 선택 취소, 연속 파일 열기, 오래된 확인 요청, 미완료 묶음을 재열기로 지우는 우회도 검사한다. 실제 회귀 중 미완료 파일 재열기 문제가 재현되었고, 생산 guard 수정 후 같은 시험을 통과했다. ⟦EOL⟧
