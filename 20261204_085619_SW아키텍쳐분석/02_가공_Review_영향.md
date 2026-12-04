# 가공·Review와 전체 구조에 미치는 영향

| 우선 확인 영역 | 이번 영향 |
| --- | --- |
| 가공/리뷰 Recipe·JHMI | JHMI 정의 코드 형식 변경 없음. Recipe 운영 설정/최종 Offset 레코드 변경은 별도 존재 |
| Cell/Model/Shot/Beam 설계·Head 배정 | 공통 계산기/좌표계획 산식의 소스 변경 없음. 단, Recipe의 Align Offset 값이 바뀌므로 보정 후 Scanner/Review 좌표는 별도 확인. Monitor가 완성 계획을 재사용하는 표시 경계 변경 |
| Masking·체스·Laser on/off | 선택 판정 구현 변경 없음. Cell/Shot 그림의 배경/강조 분리이며 출사 판정 변경이 아님 |
| Review Plan·Sampling Rule | 생산 규칙/좌표 생성 구현 변경 없음. 실제 표시 범위·선택/hover 반응의 갱신 방식 변경 |
| Vision·측정 단위·판정 | 패킷/해상도/Flip/Δ 변환 계산 변경 없음. 화면 숨김/Map·Scatter 선택에 따라 렌더 작업 생략 |
| ReviewResult·Correction Offset | 결과 writer 형식 변경 없음. 최종 Offset 표시 전용 read 추가, 저장/적용 조건부 검증과 분리 |
| Product 연결 | 운영 Product CSV가 바뀌었지만 연결 코드 변경 없음. 실제 운영 레코드 미복제 |
| Script/Station 준비 | 공통 좌표 생성·DoReady/START 구현 변경 없음. 캐시로 옛 준비 Script가 자동 갱신된다고 해석하지 않음 |

## 화면 변화와 실제 명령의 구분

Manual 결과 지도는 기존 점 배치·Hit 영역을 만들고 key→hit 인덱스를 함께 저장합니다. 선택/hover/드래그 사각형만 변하면 별도 DrawingGroup을 갱신하고, 데이터/형상/줌/이동이 바뀌면 전체 렌더를 수행합니다. 따라서 최적화의 확인 대상은 그림과 선택 영역이 계속 같은 위치를 가리키는지입니다. [레이어 구성](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionMapControl.cs#L786-L799), [overlay 갱신](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionMapControl.cs#L951-L1024), [hit 등록](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionMapControl.cs#L1306-L1327).

Recipe Cell 지도는 점과 마커를 논리 행·열의 고정 격자로 표시합니다. 물리 보정량 때문에 타일 자체를 이동시키지 않으므로, 최종 보정된 실제 좌표는 좌표/값 상세와 구분해서 읽어야 합니다. [같은 격자의 점/마커/Hit](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L405-L443).

Sample은 다시 보일 때 Refresh를 호출하고, 숨겨진 동안의 지도 갱신과 접힌 Offset 영역의 렌더를 줄입니다. Map과 Scatter를 바꾸거나 영역을 펼칠 때 필요한 쪽을 다시 구성합니다. [가시성 이벤트](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L124-L133), [메인/백그라운드 통지](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L221-L234), [표시 종류 분기](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1212-L1270).

모터 상태의 즉시 조회도 Task로 옮겨 UI 대기를 줄이지만, 이것이 모터 이동·측정·보정의 물리 동작을 바꾸지는 않습니다. 실제 통신 시간과 실패는 여전히 따로 확인해야 합니다. [조회 경계](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L60-L68).

운영 설정이나 보정 파일이 바뀌면 표시/최종 좌표/Script 소비까지 같은 버전으로 이어지는지 새 CSV 저장·화면 전환·DoReady 시나리오로 확인합니다. 이번 변경은 캐시 hit rate나 실기 cycle 개선량을 측정한 성능 인증이 아닙니다.
