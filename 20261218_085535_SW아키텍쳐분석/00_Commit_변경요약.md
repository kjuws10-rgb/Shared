# 00. Ver 12.16.0에서 12.17.0으로

[분석 목차](README.md)

원본 master c685e8bb1d4a6561222c2760cabffde8882a1e21 → 543678f2c0c5632cfffefca3a42214eb50f93a8c. 한 커밋에서 13개 파일이 바뀌었습니다. 새 파일 3개, 기존 파일 수정 10개, 추가 627행, 삭제 96행입니다. 이름 변경과 파일 삭제는 없습니다.

## 변경이 이어지는 두 경로

- Manual MOTION은 화면에서 고른 대상과 저장된 설정을 비교합니다. 합의된 축 목록을 MOF에서 쓰던 공통 연산에 넘기고 확인한 축 수를 진행창에 표시합니다.
- Monitor는 MELSEC 읽기 요청과 화면 표시를 분리합니다. 추가 조회 결과를 같은 캐시에 기록하므로 화면 외부에서 값을 읽는 시퀀스까지 검토했습니다.

|상태|최종 원본|추가|삭제|영향|
|---|---|---:|---:|---|
|수정|[CAutomationManager.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Automation/CAutomationManager.cs#L1-L1844)|35|15|기존 가공 호출을 유지하고 진행 상태를 받을 수 있게 했습니다. 이미 0인 축도 새 표본을 확인한 뒤 진행 수에 넣습니다.|
|수정|[CMelsec.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Melsec/CMelsec.cs#L1-L3513)|158|41|일반 폴링과 추가 단발 조회를 구분하고 갱신 요청, 완료 대기, 실패 시 캐시 처리를 추가했습니다.|
|수정|[CSettingManager.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Managers/CSettingManager.cs#L1-L299)|7|0|저장과 같은 잠금 안에서 지정한 설정 구역을 읽습니다. 실행 캐시는 바꾸지 않습니다.|
|수정|[CRootView.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L1-L3482)|13|3|수동 동작 허용 조건을 연결하고 AUX 처리 중 AUTO 전환과 공정 시작을 막습니다. 종료 시 Monitor 갱신도 해제합니다.|
|수정|[Drilling.UI.csproj](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Drilling.UI.csproj#L1-L26)|1|1|UI 버전이 2026.12.16.0에서 2026.12.17.0으로 바뀌었습니다.|
|신규|[CMenuManual.AuxZero.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L1-L187)|187|0|행·전체 선택, 설정 대조, 대상 중복 제거, 진행창과 취소 처리를 맡습니다.|
|수정|[CMenuManual.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.cs#L1-L8855)|30|5|AUX 실행 중 다른 동작과 탭 이동을 제한합니다. 정지·메뉴 이탈을 취소 처리와 연결합니다.|
|수정|[CMenuMonitor.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L1-L8304)|98|20|탭 진입과 REFRESH, 화면 갱신의 읽기 범위를 구분합니다. WRITE 이후 읽을 수 있는 항목을 재조회합니다.|
|수정|[CMonitorStatusPollingService.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L1-L492)|11|7|표시용 MELSEC 값 묶음을 게시할 때 같은 잠금 아래 최신 그룹을 읽습니다.|
|신규|[CMotionAuxZeroProgressDialog.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml#L1-L22)|22|0|축 이름, 처리 단계와 진행 건수를 표시하는 창입니다.|
|신규|[CMotionAuxZeroProgressDialog.xaml.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml.cs#L1-L46)|46|0|진행 문구와 완료 수를 반영하고 처리 중 창을 닫는 동작을 제한합니다.|
|수정|[CManualView.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Views/CManualView.xaml#L1-L1774)|17|2|수동 MOTION 표에 보조축 이름과 피드백, 한 행 및 전체 실행 명령을 연결합니다.|
|수정|[CMonitorView.xaml](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Views/CMonitorView.xaml#L1-L3925)|2|2|REFRESH에 그룹 선택 상자의 현재 선택값을 직접 전달합니다.|

## 저장 형식의 영향

새 진행 객체와 보조축 표시값, 단발 블록 요청은 실행 중의 상태입니다. 이번 변경에는 Recipe·Review Offset CSV, JHMI, ReviewResult, Product, 가공 스크립트 형식을 새로 정의하는 파일이 없습니다. 장치 피드백과 장치에서 읽은 캐시는 변할 수 있으므로 이전 파일과 새 파일의 형식이 같다는 이유로 실기 결과까지 같다고 단정할 수 없습니다.
