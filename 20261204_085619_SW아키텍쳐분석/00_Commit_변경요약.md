# Commit 변경 요약

`20f78e62955134bfb69f97bca39bf93ccfaaa30f` → `1ae1e0ec14397888be6f3d084c575f7c210c34af`, 새 Commit은 **Ver. 12.3.0** 한 개입니다. 243개 경로 중 구현 파일은 C#12개와 csproj1개입니다. 나머지230개는 Recipe/최종 Offset·적용 이력, 측정 결과·세션·Product 운영 자료입니다. 신규225경로/수정18경로이며 삭제/이름변경은 없습니다.

| 영역 | 변경 경로 수 |
| --- | ---: |
| Config | 35 |
| Data | 195 |
| Drilling.Common | 1 |
| Drilling.File | 1 |
| Drilling.UI | 11 |

| 구현 파일 | 핵심 변화 |
| --- | --- |
| [CReviewManager.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/CReviewManager.cs) | 표시용 읽기 API의 기본 fallback 추가 |
| [CReviewOffsetFile.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.File/ReviewOffset/CReviewOffsetFile.cs) | 최신 Offset 표시 전용 파일 메타데이터 캐시 |
| [Drilling.UI.csproj](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Drilling.UI.csproj) | 프로그램 버전 2026.12.3.0 |
| [CBindingBase.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/CBindingBase.cs) | 화면 속성별 typed Changed 이벤트·분기 보완 |
| [CCoordinateShotMapPreviewDrawing.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CCoordinateShotMapPreviewDrawing.cs) | Shot 지도 배경과 선택 강조 분리 |
| [CMenuMain.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMenuMain.cs) | AUTO/Manual FINE 대기 안내 문구 변경 |
| [CMenuMonitor.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMenuMonitor.cs) | 표시 스냅샷·계획·선택 문맥 재사용/백그라운드 계산 |
| [CMenuRecipe.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMenuRecipe.cs) | 표시 읽기 사용과 세로/가로 배치 통지 조정 |
| [CMonitorStatusPollingService.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs) | 즉시 모터 상태 폴링의 Task 경계 |
| [CRecipeCellPatternPreviewDrawing.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs) | 점·선택/제외 마커·Hit를 같은 고정 논리격자로 배치 |
| [CManualInspectionMapControl.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionMapControl.cs) | pointer/선택 overlay와 key→hit 인덱스 |
| [CManualInspectionSampleView.xaml.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs) | 보이는 화면/선택한 Map·Scatter만 갱신 |
| [CMonitorView.xaml.cs](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CMonitorView.xaml.cs) | SelectedItem 객체 비교로 선택명령 재진입/중복 전달 방지 |

## 변경을 읽는 순서

1. **저장층**: `LoadLatestForDisplay`가 새로 생겼습니다. 같은 레시피/경로/파일크기/수정·생성 시각이면 화면용 결과 객체를 재사용합니다. 기존 `LoadLatest`·조건부 저장은 별도로 남습니다.
2. **소비자**: Monitor와 Recipe의 화면 읽기만 새 API를 사용합니다. Monitor는 좌표계획과 선택 Cell/Shot 문맥을 재사용해 Shot 선택마다 전체 계획을 다시 만들지 않습니다.
3. **그림/통지**: 지도 배경을 유지하며 선택/hover 레이어만 바꿉니다. Sample 화면은 비가시·접힌 영역이나 선택하지 않은 Map/Scatter의 작업을 줄입니다. CBindingBase의 기존 통지 체계에 빠진 속성 이벤트를 보완합니다.
4. **운영 데이터**: Recipe는 헤더 없는 TAB/NAME/VALUE43,375행이며 전후 key 집합은 같습니다(추가/삭제/중복0). 수치값 변경42,802개가 모두 Align Offset 계열이고 Review Offset/기타 계열의 Recipe 값 변경은0입니다. 별도 최종 Review CSV32개도 추가됐습니다. 계산기 코드가 같더라도 배포 Recipe와 최신 보정 파일이 달라지면 최종 좌표가 달라질 수 있습니다. 실제 값은 이 문서에 옮기지 않습니다.

새 안내 문구가 AUTO FINE 전체 동작을 이번 Commit에서 신규 구현했다는 뜻은 아닙니다. `CMenuMain`의 변경은 문구2곳이며 실제 시퀀스 구현과 구분합니다.

Recipe의 Cell 지도는 Corrected−Base를 화면 위치에 더하던 방식을 없애고 점/마커/선택 영역을 같은 고정 논리격자로 맞췄습니다. 이 행·열 지도는 최종 보정된 물리 좌표 산포도와 다른 보기입니다. Monitor의 선택 전 ScrollIntoView 호출은 그대로 있고, 새 객체 비교는 선택명령의 중복 전달을 막는 조건입니다.
