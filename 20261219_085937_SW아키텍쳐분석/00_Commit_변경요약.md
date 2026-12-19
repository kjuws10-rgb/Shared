# 00. Ver 12.17.0에서 Ver 12.18.0으로

[분석 목차](README.md)

원본 master 543678f2c0c5632cfffefca3a42214eb50f93a8c → f5126ea4caf51660a4c20e40aceaacddb32e705d. 커밋 1개에서 10개 파일을 수정했습니다. 추가 569행, 삭제 275행입니다. 파일 추가·삭제·이름 변경은 없습니다.

|대표 소스 위치|추가|삭제|변경 내용|
|---|---:|---:|---|
|[CInterfaceManager.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L971-L1014)|92|58|Talon의 명령 전송과 결과 조회를 분리했습니다. 읽기 중 한 항목이 실패하면 완전한 이전 수치와 오류를 보관합니다. XPS 해제도 장치별 해제 경로를 사용합니다.|
|[CBeamExpander.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L180-L192)|25|6|INIT·RESET에는 독립된 응답을 요구합니다. 이동은 실제 위치로 판정합니다.|
|[CTalonLaser.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L126-L166)|113|75|응답을 기다릴 명령을 구분합니다. 발진 응답과 설명 문구를 분리하고 응답 형식을 검사합니다.|
|[CXpsComm.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L75-L89)|9|4|연결 해제 시작 후에는 통신이 끝날 때까지 기다려 소켓을 닫습니다. 그룹 상태 조회 뒤 정지와 해제 여부를 다시 봅니다.|
|[Drilling.UI.csproj](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Drilling.UI.csproj#L17-L22)|1|1|UI 버전이 2026.12.17.0에서 2026.12.18.0으로 바뀌었습니다.|
|[CManualInspectionController.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L211-L249)|75|30|레시피 전환 시 이전 읽기를 취소합니다. 이미 종료한 객체가 상태를 다시 표시하지 않도록 검사합니다.|
|[CMenuManual.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L4257-L4324)|60|21|수동 가공에서 CurPos를 고르면 실제 피드백을 다시 요청합니다. 유효한 기준점을 모두 확보한 뒤 프로그램을 준비합니다.|
|[CMenuMonitor.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L1419-L1497)|153|45|레이저 입력 및 대상 재검사, 실제 조회값 표시, Pico 정지 실패 후 재시도와 경고를 추가했습니다.|
|[CMonitorStatusPollingService.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L55-L89)|31|32|LASER용 중복 주기 조회를 없앴습니다. 실기는 광학 표본을, 모의 장치는 해당 번호의 저장값을 사용합니다.|
|[CMonitorView.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CMonitorView.xaml#L1079-L1088)|10|3|레이저 제어 제목 옆에 상태 문구와 도구 설명을 표시합니다.|

## 기존 경로와 연결되는 지점

- 시리얼 통신 → 장치별 캐시 → 광학 수집 결과 → Monitor·PM·알람 화면을 추적했습니다. 같은 장치라도 화면별로 사용하는 값과 오류 확인 방법이 다릅니다.
- 수동 좌표 취득은 형상 가공과 레이저 동작에 공통으로 적용됩니다. 자동 가공의 레시피 좌표 생성 방식은 이번 변경에 포함되지 않습니다.
- 검사 결과의 읽기와 화면 갱신이 달라졌습니다. 측정 편차 계산식이나 최종 보정 파일의 스키마 변경은 확인되지 않았습니다.

[변경된 호출 경로](01_데이터구조와흐름.md) · [가공과 장치 세부 근거](02_가공_Review_영향.md)
