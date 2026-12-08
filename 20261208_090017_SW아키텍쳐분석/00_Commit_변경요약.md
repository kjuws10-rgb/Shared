# Commit 변경 요약

`1ae1e0ec14397888be6f3d084c575f7c210c34af` → `c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9`、**Ver12.7.0 한 Commit**입니다. 전체3,036경로는 삭제3,005/수정29/추가2입니다. 실제 구현은31파일이며 나머지는 Config280·Data2,725개 추적 삭제입니다. 현재 추적 파일은3,863→860개입니다.

| 영역 | 변경 경로 |
| --- | ---: |
| Config | 280 |
| Data | 2,725 |
| Drilling.Common | 17 |
| Drilling.UI | 14 |

| 변경 | 구현 파일 | 핵심 내용 |
| --- | --- | --- |
| M | [CAlarmManager.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Alarm/CAlarmManager.cs) | 스냅샷 기반 점검의 오류 반환·중복 통지 관리 |
| M | [CInterLockManager.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/InterLock/CInterLockManager.cs) | Offline 상태 표시·기존 AlarmOn 기반 허용 판정 소비 |
| M | [CInterfaceManager.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Interface/CInterfaceManager.cs) | Offline 실장치 일괄 연결·진행률·광학/알람 스냅샷 공유 |
| M | [CMelsec.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Interface/Melsec/CMelsec.cs) | 접속/폴링 상태와 오류 처리 보완 |
| M | [CPicoMotor.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs) | 연결/명령 상태 처리 보완 |
| M | [CPowerMeter.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Interface/Serial/CPowerMeter.cs) | 수신 프레임 복구와 읽기 전용 명령 재시도 |
| M | [CLogManager.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Log/CLogManager.cs) | ProgramOpen 로그의 외부 Config 루트 연결 |
| M | [CManager.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Managers/CManager.cs) | 공유 상태 소비·Station 출력 루트 전달·알람 경계 |
| M | [CSettingManager.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Managers/CSettingManager.cs) | Interface 저장 후 재로딩/재연결 |
| M | [CMotionManager.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs) | 실장치 Offline 축의 Alarm/Servo/Home/speed 스냅샷 |
| M | [CXpsComm.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/XPS/CXpsComm.cs) | 접속 상태·조회 실패 처리 |
| M | [CAutoFineReviewCoordinator.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CAutoFineReviewCoordinator.cs) | Mask/Chess 구분과 Fine 계획 거부 전파 |
| M | [CReviewManager.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewManager.cs) | Fine 보간 입력에 논리 MatrixColumn 전달 |
| M | [CReviewRulePlanBuilder.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CReviewRulePlanBuilder.cs) | 마스킹 없는 Fine 행 선택과 부족 시 ValidationMessage |
| M | [CFineOffsetInterpolator.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs) | 논리 열 key와 범위 밖 끝점 값 유지 |
| M | [CStationManager.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Station/CStationManager.cs) | dataDirectory 전달 |
| M | [CStationProcess.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Station/CStationProcess.cs) | Protect-window Offline 완료 보류·Data/Log 루트 변경 |
| M | [CApp.xaml.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs) | 시작 실패 처리와 Dispatcher 예외 기록 |
| M | [CAppStartup.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CAppStartup.cs) | A3_LD_ENV_ROOT 외부 Config/Data 루트 |
| M | [Drilling.UI.csproj](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Drilling.UI.csproj) | 프로그램 버전 2026.12.7.0·새 UI 포함 |
| M | [CMenuCorrection.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuCorrection.cs) | Fine 계획 검증 전달 |
| M | [CMenuMonitor.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuMonitor.cs) | 모니터 상태 소비 |
| M | [CMenuReview.SampleInspectionExecution.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs) | Sample START의 계획 거부 처리 |
| M | [CMenuReview.SampleInspectionPreview.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs) | Sample 미리보기의 계획 검증 표시 |
| M | [CMenuSetting.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuSetting.cs) | 일괄 연결 창 실행 |
| M | [CMonitorStatusPollingService.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs) | 상태 폴링 경계 |
| A | [CInterfaceConnectProgressDialog.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml) | 일괄 연결 진행 UI 신규 |
| A | [CInterfaceConnectProgressDialog.xaml.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Popup/CInterfaceConnectProgressDialog.xaml.cs) | 백그라운드 실행·현재 연결 후 중단 |
| M | [CManualInspectionSamplePreviewContract.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs) | 검증 메시지 계약 |
| M | [CManualInspectionSampleView.xaml.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs) | 계획 오류 표시/조작 상태 |
| M | [CSettingView.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CSettingView.xaml) | ALL CONNECT 진입점 |

삭제된 CSV/scan/운영 자료를 최신 Commit에 존재하는 파일처럼 링크하거나 다시 복제하지 않았습니다. 관련 수동 설명은 현재 reader/writer 코드와 외부 파일 계약을 근거로 유지합니다. 원본에는 Config/Data를 재생성하는 정의 CSV가 없어 별도 준비가 필요합니다. 루트 .gitignore의 변경은 없습니다.
