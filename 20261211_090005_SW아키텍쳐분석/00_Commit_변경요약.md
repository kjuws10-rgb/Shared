# Commit 변경 요약

`c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9` → `9864b096b93ac57652014d5b64393d6f3bd50097`. 원본 이력은 **1Commit: Ver 12.9.0**, 24파일(수정22·추가2·삭제0), +710/-347행입니다. Git diff는 읽기 전용 Clone에서 추적했습니다.

| 변경 | 파일 | 역할 |
| --- | --- | --- |
| M | `Drilling.Common/Automation/CScannerAxisConfiguration.cs` | 사용 Head/사용 축을 실제 AxisName과 대소문자까지 정확히 비교 |
| M | `Drilling.Common/Interface/Automation1/CAutomation1Comm.cs` | 연결을 비동기 작업으로 분리하고 축 불일치 시 닫기·Offline·명령 오류 반환 |
| M | `Drilling.Common/Interface/CInterfaceManager.cs` | validator를 기존/새 device에 주입; 일반 TCP 서버 peer 상태도 snapshot에 제공 |
| M | `Drilling.Common/Interface/Socket/CSocketServerComm.cs` | 현재 client dictionary에 접속자가 있는지 노출 |
| M | `Drilling.Common/Managers/CManager.cs` | Setting 캐시를 읽는 축 검사 callback 등록 |
| M | `Drilling.Common/Managers/CSettingManager.cs` | 수동 Connect가 끝난 후 실제 통신 status 반환 |
| M | `Drilling.UI/CApp.xaml.cs` | UI 예외를 기록한 뒤 Handled=true로 계속 진행하던 지정 제거 |
| M | `Drilling.UI/CRootView.cs` | 상단 통신카드와 모듈 상태 집계를 단순화 |
| M | `Drilling.UI/CRootView.xaml` | 상단 통신표시 레이아웃·상태 색 표현 변경 |
| M | `Drilling.UI/Drilling.UI.csproj` | 프로그램 Version 2026.12.7.0 → 2026.12.9.0 |
| M | `Drilling.UI/Menu/Menus/CMenuBase.cs` | 복수 장치 연결 상태 집계·서버 peer와 연결 상태 구분 |
| M | `Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs` | Native 계산만 허용·직접검사 게이트·XY판정복사·재검사 모두 OK일 때 새 Revision 반영 |
| M | `Drilling.UI/Menu/Menus/CMenuSetting.cs` | Automation1 Offline 상세 경고·연결 완료 상태 사용 |
| A | `Drilling.UI/Popup/COffsetApplyProgressDialog.xaml` | 보정 적용 중 표시용 modal 새 화면 |
| A | `Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs` | 창 렌더 후 비동기 저장·실패 재전파·진행 중 닫기 차단 |
| M | `Drilling.UI/Popup/CRecipeConfirmDialog.xaml.cs` | 보정 적용 확인·완료 및 소유 창 설정 |
| M | `Drilling.UI/Popup/CSelectedReviewShotsDialog.xaml` | Cell 열 표시 옵션과 선택 SHOT 목록 표현 조정 |
| M | `Drilling.UI/Popup/CSelectedReviewShotsDialog.xaml.cs` | Cell/Head 정렬·그룹·미선택 Head 빈 행 생략·동적 제목 |
| M | `Drilling.UI/Views/CManualInspectionMapControl.cs` | 전체 보기 제목은 Cell 진입·본문은 SHOT 선택/드래그, 이전 context menu 제거 |
| M | `Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs` | 직접 검사 flag·진행 중 표시 frame·결과 재열기 예외 계약 |
| M | `Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs` | live/saved 계산 분리·자동 계산·교체/누적 후보·저장 진행 창 |
| M | `Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs` | 직접검사 좌표만 편집/복사/동작; Find Mark; 실패 시 stale frame 해제 |
| M | `Drilling.UI/Views/CManualInspectionSampleView.xaml` | 메뉴/계산방식/결과영역 UI 단순화 |
| M | `Drilling.UI/Views/CManualInspectionSampleView.xaml.cs` | live 진행 결과·자동 미리보기·ROUGH/SELECT SHOT=PtoP·SELECT LINE=Flying·FINE 진입 Flying 기본 |

## 호출 관계와 영향 범위

| 생산자 → 소비자 | 바뀐 계약/행동 | 유지되는 경계 |
| --- | --- | --- |
| CManager → CInterfaceManager → CInterfaceDevice → Automation1 ConnectLocked | 실제 축 목록 검사 callback 전달 | 사용 안 하는 Head/축 제외, UI와 상태 polling이 같은 설정 정의 소비 |
| CSettingManager.ConnectInterface → CMenuSetting | Task에서 Task&lt;실제 status&gt;로 변경 | 상세 Offline 경고는 Automation1 분기이며 모든 드라이버 실패 UI를 고친 것은 아님 |
| SocketServer → Interface snapshot → CRootView/CMenuBase | listener Online과 peer 연결 여부를 구분 | peer가 있다는 사실은 장비 정상응답 확인과 다름 |
| 저장 결과 → ReadSampleResult → frame → 지도·context menu | IsDirectlyInspected를 판별해 직접 검사점과 계산점을 구분 | 이 flag는 전체 보간 계산을 direct-only로 바꾼 것이 아님 |
| frame → 자동 계산 → live/saved preview → 적용 후보 → 기존 writer | native 계산을 자동 선택하고 현재 frame만 표시 | live preview는 저장하지 않음, 최종 파일은 명시 적용 후 기존 writer 사용 |
| 재검사 → 임시 updates → 판정 검사 → Revision 저장 → frame 재열기 | NG/비정상 하나면 이번 updates 전체를 저장하지 않음 | 이미 이동·검사한 물리 동작을 되돌린다는 뜻 아님 |

근거: [컨트롤러 축명 검사](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L11-L32), [연결·명령 게이트](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L598-L650), [수동 연결 후 상태 확인](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuSetting.cs#L322-L375), [통신 상태 집계](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuBase.cs#L350-L395), [결과 작업과 재검사](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L34-L81), [보정 후보와 저장](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuReview.SampleOffsetApply.cs#L70-L93).

좌표 수식·Mask 판정·원본 결과/최종 Review CSV writer 파일은 이 diff에서 수정되지 않았습니다. 그 사실과 새 호출 경계의 동작 변경을 구분합니다.
