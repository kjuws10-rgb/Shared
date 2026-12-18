# 02. 가공·Review 영향과 확인 순서

[분석 목차](README.md) · Ver 12.17.0 · 543678f2c0c5632cfffefca3a42214eb50f93a8c

**수동 MOTION에서 AUX를 0으로 맞춰도 다음 MOF 가공은 준비 단계에서 새 값을 다시 확인합니다.** 이 작업이 바꾸는 것은 보조 엔코더의 기준입니다. 설계 좌표나 모델의 최종 Review 보정값을 초기화하는 기능과는 대상이 다릅니다.

## 호출 경로별 차이

|경로|대상과 실행 순서|결과를 보는 곳|
|---|---|---|
|수동 MOTION|표에서 한 행 또는 ALL 선택 → 확인 후 축 설정 대조 → 공통 0 확인|Head별 AUX 표시와 고유 축별 진행창. 이 버튼에서 가공 Task를 시작하지 않습니다. [수동 요청](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L109-L185)|
|Manual MOF|가공 파일 생성·전송 → 인터록 확인 → 가공 계획의 Head별 AUX 확인 → Task RUN → 스캔 준비|수동 가공의 ZERO, RUN, SCAN 단계. [수동 가공 순서](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L3553-L3581)|
|Stage AUTO, DoReady부터|DoReady에서 새 파일 생성·전송 → 신호 정리 → Process 준비 → AUX 확인 → Task RUN|Process의 MOF 초기화 단계에서 확인합니다. [전송과 초기화 분리](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L4096-L4114) · [Process 대기](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L5373-L5384)|
|Stage AUTO, Process 단독|직전 파일 세트를 읽고 전송 → 같은 Process 준비로 진입|AUX 확인은 실행 파일을 새로 만들지 않습니다. 기존 파일의 좌표가 현재 조건과 맞는지는 따로 대조합니다. [파일 재사용](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L4116-L4124) · [단독 진입](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L5313-L5321)|

일반 Stage AUTO의 Process 준비 순서는 **Stage Y 준비 위치·Busy OFF 확인 → 필요 시 0선 검사 준비 → 보조 엔코더 0 확인 → Task RUN → Process ABLE 응답**입니다. 0선 검사 준비는 Vision과 검사 버퍼를 준비하는 별도 단계입니다. AUX 0 확인이 실패하면 이 순서에서 다음 Task RUN으로 진행하지 못합니다. 개별 축의 10초 제한과 자동 시퀀스 동작의 기본 2분 제한을 구분합니다.

[Process 실행과 신호](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L5724-L5769) · [시퀀스 제한 및 실패 기록](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L5488-L5519) · [MAIN 시퀀스 표시](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMain.cs#L3340-L3340)

## 설정·좌표·저장에 미치는 영향

- **축 선택** — 수동 화면은 Hnn_ENCODER_AXIS가 비어 있으면 Hnn_X_AXIS를 보고 둘 다 없으면 거부합니다. MOF의 대상 생성식에는 마지막 기본값 GX가 있습니다. 상위 설정 검증을 통과한다는 전제에서 두 경로가 서로 다른 대상을 만들 여지가 있습니다. [화면의 축 선택](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L37-L44) · [축명과 연결 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L84-L97) · [이름 조회](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L2242-L2269) · [MOF 대상](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L3570-L3574)
- **현재 위치와 보정** — 장치 호출은 보조 엔코더 채널의 값을 설정합니다. 이 수동 경로에는 Recipe CSV 쓰기, 스캐너 설계점 재계산, Review Offset 저장이 없습니다. 화면에서 0을 보더라도 실제 기판 위치나 잔차가 0임을 의미하지 않습니다. [채널 지정](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L711-L729) · [읽기·쓰기와 캐시](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Automation/CAutomationManager.cs#L1134-L1167)
- **검사와 가공의 동시 요청** — 수동 AUX를 시작할 때 Review 진행·정리, Power Measure, Stage 요청, PM 잠금 등을 검사합니다. AUX가 진행 중이면 AUTO 전환과 MAIN START가 제한됩니다. 이 검사를 모든 외부 장치 접근에 걸린 잠금으로 확대할 수는 없습니다. [시작 전 경합 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L1395-L1447) · [수동 조건](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L2815-L2822) · [AUTO 전환](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L861-L907) · [MAIN START](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L2092-L2126)
- **변경 범위** — 이번 13개 파일의 차이에는 JHMI 및 Recipe CSV 입출력, Cell·Shot·Beam 계산, Head 배정, Masking, Review Plan·Sampling Rule, Vision 프로토콜, ReviewResult·Correction Offset·Product 저장 형식의 직접 수정이 없습니다. 통신과 상태 갱신이 늦어지는 경우의 실제 시퀀스 영향은 별도 확인해야 합니다.

## 우선 확인할 시나리오

아래는 코드 분기에서 도출한 시험안입니다. 이번 분석 중 설비를 실행하거나 측정한 결과는 없습니다.

|우선순위|시험 조건|기대 동작과 확인할 차이|
|---|---|---|
|높음|확인창을 띄운 뒤 적용된 Option과 디스크의 축 또는 Task가 달라짐|대상이 일치하지 않으면 공통 연산을 시작하지 않습니다. [실행 직전 대조](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L134-L146)|
|높음|두 Head가 같은 제어기·같은 축을 가리키지만 Task가 다름|요청 2 Head를 1축으로 집계하고 첫 번째 Task를 씁니다. 실제 축 공유가 의도한 구성인지 확인합니다. [축 중복 제거](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Automation/CAutomationManager.cs#L1487-L1505)|
|높음|첫 축 완료 뒤 다음 축의 확인 중 MOVE STOP 또는 통신 끊김|취소와 실패 표시를 분리하고 이미 처리한 축의 값을 확인합니다. 전체 자동 원복은 없습니다. [STOP](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.cs#L3633-L3645) · [종료 처리](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L161-L185)|
|중간|표시는 0.000이지만 원값이 0이 아니거나 이전의 0 표본만 남음|표시 반올림이나 오래된 표본으로 성공 처리하지 않습니다. 쓰기 뒤에는 응답 이후 수집된 더 높은 버전의 0이 필요합니다. [표시 형식](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.cs#L7851-L7864) · [확인 조건](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Automation/CAutomationManager.cs#L1508-L1551)|
|중간|시뮬레이션의 모든 축이 처음부터 0|쓰기 생략 경로만 확인됩니다. 쓰기 거부·응답 후 비영점·늦은 수집은 별도의 모의 응답으로 구분합니다. [시뮬레이션 분기](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Automation/CAutomationManager.cs#L1134-L1157)|
