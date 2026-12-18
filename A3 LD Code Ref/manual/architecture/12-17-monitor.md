# Monitor에서 읽은 MELSEC 값은 언제 갱신되는가

Ver 12.17.0 · master 543678f2c0c5632cfffefca3a42214eb50f93a8c · 호출 경로를 직접 추적했습니다. 실기 시험은 수행하지 않았습니다.

**REFRESH를 누르면 화면에 선택한 그룹보다 넓은 범위를 읽습니다.** Current의 OK는 표시할 수 있는 값을 받았다는 뜻입니다. 요청한 값과 일치하는지, 지금도 같은 값인지는 별도로 확인해야 합니다.

![MELSEC 갱신 요청과 화면 표시의 차이](12-17-monitor.svg)

## 1. 어떤 주소를 언제 읽는가

|계기|실제 요청|화면에 보이는 변화|
|---|---|---|
|MELSEC 탭이 활성화된 뒤 첫 화면 구성|일반 폴링 블록을 즉시 읽을 대상으로 바꾸고 추가 블록 전체를 요청합니다.|먼저 기존 화면을 구성합니다. 조회가 끝나면 최신 요청에 한해 다시 표시합니다. [최초 요청](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L917-L921) · [요청 수명](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3161-L3195)|
|그룹 선택 후 REFRESH|선택값을 버튼에 직접 전달합니다. 같은 그룹을 다시 골라도 전체 조회합니다. 그룹이 바뀌면 먼저 캐시로 화면을 바꿉니다.|선택한 그룹과 통신 범위가 다릅니다. 그룹 밖 주소의 오류로도 전체 요청이 실패할 수 있습니다. [선택값 연결](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Views/CMonitorView.xaml#L2952-L2966) · [그룹 처리](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3125-L3159)|
|탭을 열어 둔 동안|화면 갱신 시 추가 블록 중 읽기·쓰기가 모두 가능한 행을 요청합니다. 이전 요청이 진행 중이면 건너뜁니다.|기본 화면 확인 간격은 2초입니다. 화면 표시용 자료를 만드는 별도 서비스의 250 ms 반복과 PLC 통신 주기는 서로 다릅니다. [화면 주기](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L40-L44) · [갱신 호출](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L2455-L2466) · [같은 화면에서도 요청](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L988-L1003) · [서비스 반복](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L11-L20)|
|탭·메뉴 이탈, 프로그램 종료|이 화면에서 시작한 추가 조회의 대기를 취소합니다. 일반 통신 작업은 자체 주기에 따릅니다.|새 요청이 이전 요청을 대체합니다. 이미 시작한 장치 읽기는 끝난 뒤 아직 유효한 맵의 캐시에 반영될 수 있습니다. [종료](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L291-L300) · [메뉴 전환](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L387-L391) · [탭 처리](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L775-L799) · [수신 결과 반영](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L3079-L3103)|

### 추가 블록을 가르는 조건

사용 중이며 읽기 가능한 행 가운데 지정된 ID에 해당하고 PollMs가 0이어야 합니다. IOF_POS_ARRAY_1~500, Stage Distortion의 ABLE·COMPLETE, PROCESS_WAPAGE_ALIGNBASE_ 및 PROCESS_DISTORTION_ 계열, DISTORTION_POS 계열, 지정된 카메라 GLS_RESULT_X/Y가 대상입니다. 다른 ID는 PollMs가 0이어도 기본 폴링에 들어갈 수 있습니다. SIM_DISTORTION_ 가상 주소는 추가 블록에서 제외합니다. [ID 조건](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L2457-L2466) · [맵 분류](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L2711-L2755) · [가상 경로](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L3218-L3221)

같은 장치와 주소 종류에서 읽기 전용과 읽기·쓰기를 나누어 묶습니다. Word 단위 주소는 겹치거나 같은 주기로 맞닿았을 때 전송 한도 안에서 합칩니다. 일반 블록의 스케줄과 추가 조회 대기열을 구분하면서, 결과는 ID별 공용 캐시에 기록합니다. [묶음 구성](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L2755-L2815) · [전체 및 부분 요청](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L2817-L2845)

## 2. Current가 만들어지는 과정

```mermaid
flowchart TD
  A[조회 요청] --> B{전체 조회인가}
  B -->|예| C[일반 블록과 모든 추가 블록]
  B -->|아니요| D[추가 블록 중 읽기와 쓰기 가능]
  C --> E[중앙 통신 작업자가 순서 결정]
  D --> E
  E --> F[수신값 해석과 읽기 배율 적용]
  F --> G[ID별 캐시와 수신 시각]
  G --> H[선택 그룹에 맞춘 표시 자료]
  H --> I[Current와 상태 갱신]
```

1. **우선순위** — 통신 작업자는 쓰기·개별 요청을 처리한 뒤 폴링 기회를 갖습니다. 제어와 일반 폴링에서 읽을 블록이 없을 때 추가 조회 한 블록을 고릅니다. 한 차례에 최대 네 번 시도하며 두 번째부터 경과 8 ms 이상이거나 다른 명령이 대기하면 다음 시도를 미룹니다. 8 ms는 실제 장치 응답의 제한 시간이 아닙니다. [작업 순서](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L199-L230) · [추가 시도 조건](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L2961-L2983) · [선택 순서](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L2998-L3053)
2. **완료 기준** — 요청 당시 기록한 블록별 시도 번호보다 모든 번호가 커졌는지 확인합니다. 마지막 시도가 실패한 블록이 있으면 오류를 전달합니다. 제한은 3초이고 약 20 ms 간격으로 확인합니다. 시간 초과 시 시도 번호가 그대로인 추가 블록을 Stale로 바꿉니다. 한 번의 REFRESH에서 모든 주소를 같은 시각에 취득했다는 보장은 없습니다. [시간 설정](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L13-L17) · [대기와 정리](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L2846-L2881)
3. **수치와 단위** — DOUBLE은 두 Word를 부호 있는 32비트 정수로 합친 뒤 ReadScale을 곱합니다. FLOAT는 부동소수점으로 해석합니다. 예를 들어 정수 1250과 배율 0.001이면 논리값은 1.250입니다. 실제 단위는 해당 주소의 정의를 확인합니다. Monitor는 DOUBLE과 FLOAT를 소수 셋째 자리까지 보여 줍니다. [자료형 변환](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L3139-L3168) · [표시 자릿수](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L354-L365)
4. **화면 반영** — 화면용 잠금 안에서 현재 그룹을 다시 읽고 맵과 캐시를 함께 가져옵니다. 선택 그룹 외에 IF_·HANDSHAKE_ 상태도 표시 자료에 남깁니다. 화면 표는 선택한 그룹의 행을 만듭니다. 대기 중에는 대시, 오류나 오래된 값에는 ERR가 나타날 수 있습니다. 값과 상태가 바뀐 행에서 알림을 보냅니다. [표시 자료](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L288-L352) · [표 구성](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L4633-L4685) · [행 알림](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L7426-L7439)

### 수신 실패가 미치는 범위

- 추가 블록만 실패하면 해당 블록을 오류로 표시합니다. 일반 폴링 실패는 같은 장치의 두 종류 블록을 함께 갱신하고 재시도를 2초 늦춥니다. 장치를 닫을 때도 두 종류를 모두 무효화합니다. [지연 설정](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L48-L55) · [실패 분기](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L3117-L3136) · [장치 닫기](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L2433-L2453)
- 실제 통신에서 수신 함수가 오류를 반환하거나 수신 크기가 달라지면 공용 통신 상태도 실패로 바뀝니다. 장치가 잠시 Offline으로 보였다가 다음 수신 성공으로 돌아올 수 있습니다. 추가 주소에서 문제가 났다면 같은 시각의 장치 상태와 제어 신호를 함께 대조합니다. [통신 실패 기록](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L1628-L1636) · [실통신 수신](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L1690-L1763) · [장치 상태 전달](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CInterfaceManager.cs#L418-L426)

## 3. WRITE 성공과 값 일치의 차이

쓰기 잠금, 입력 형식과 확인창을 거친 뒤 입력 문자열을 저장해 통신 작업에 전달합니다. 쓰기 전용이면 여기서 끝납니다. 읽기·쓰기가 모두 가능하면 같은 ID를 다시 읽습니다. 이때 입력값을 Current에 복사하지 않습니다. [확인과 재조회](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3198-L3258) · [자료형별 전송](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3326-L3369) · [접근 권한](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L7474-L7488)

|상황|해석|
|---|---|
|10을 요청했는데 다시 읽은 값이 9|전송이 성공해도 화면에 9가 나올 수 있습니다. Monitor 쓰기 경로에는 두 값의 일치 판정이 없습니다.|
|전송 후 다시 읽기 실패|전송 성공 상태에 재조회 실패 설명이 붙습니다. 단발 ID는 그 사이 새 수신이 없을 때만 과거 값을 오류로 바꿉니다. 취소는 이 오류 처리에서 제외됩니다. [단발 재확인](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L2621-L2645)|
|Stage·Review 출력|시퀀스는 같은 ID를 다시 읽고 요청값과의 차이가 허용 범위 이내인지 검사합니다. [출력 확인](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStageReviewSequences.cs#L328-L353)|

쓰기 직후 겹친 값을 대기 상태로 바꾸는 [캐시 무효화](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L2918-L2932)는 일반 폴링 블록을 순회합니다. 별도 단발 블록은 이 순회에서 제외됩니다. 이전 수신값이 남은 짧은 구간에는 화면의 값만 보고 쓰기 성공을 판단하지 말고 재조회 결과와 수신 시각을 대조합니다.

## 4. 현장에서 구분할 사례

- 읽기 전용인 단발 ID는 시간만 지나도 자동으로 Stale이 되지 않습니다. 탭을 열어 둔 채 값이 바뀌면 수신 시각과 전체 조회 전후의 값을 비교합니다. [오래된 값 판단](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L2696-L2709)
- 새 REFRESH 직전 이미 진행 중인 읽기가 끝나면 그 시도 번호가 증가합니다. 필요할 때 요청 시각, 실제 수신 시각과 맵 교체 여부를 함께 기록합니다. [시도 번호](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L2824-L2861) · [결과 게시](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L3083-L3103)
- 화면 추가 조회는 공용 캐시에 값을 게시하되 별도의 읽기 기록은 갱신하지 않습니다. 같은 주소를 읽는 자동 시퀀스의 조건도 확인합니다. [기록 구분](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L3087-L3096) · [자동 시퀀스 입력](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L4002-L4012)
