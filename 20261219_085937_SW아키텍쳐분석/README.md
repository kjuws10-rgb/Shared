# A3 가공·Review 변경 분석 · Ver 12.18.0

- 원본 저장소: https://github.com/kjuws10-rgb/A3Drilling.git
- 분석 브랜치: master
- 원본 최신 Commit: f5126ea4caf51660a4c20e40aceaacddb32e705d
- 비교 기준 Commit: 543678f2c0c5632cfffefca3a42214eb50f93a8c
- 실행 시각: 2026-12-19 08:59:37 Asia/Seoul
- 문서 버전: 12.19.0

**레이저에 명령을 보낸 뒤에는 선택한 Head의 새 응답을 확인해야 합니다.** 실기에서 TX ONLY는 포트에 명령을 썼다는 뜻입니다. 수신 오류로 ON과 OFF 표시가 모두 어두워지면 발진 상태를 알 수 없습니다.

|화면|이번 변경|확인할 점|
|---|---|---|
|Monitor · LASER|한 Head의 상태 15항목을 순차 조회하고 한 묶음으로 표시합니다.|발진 여부는 ?D 응답으로 확인합니다. SHG 초기 입력 0은 새 입력 검사에서 거절됩니다.|
|Manual · CurPos|표시용 좌표 대신 각 축에서 위치를 다시 읽습니다.|선택한 모든 축이 5초를 공유합니다. 여러 축을 같은 시각에 읽지는 않습니다.|
|Manual Inspection|다른 레시피로 교체되면 이전 조회를 취소합니다.|이전 결과가 늦게 도착해도 새 화면에 표시되지 않는지 확인합니다. 저장된 보정 파일은 유지됩니다.|
|M-BET · XPS · Pico|초기화 확인, 연결 해제와 정지 실패 처리를 보완했습니다.|응답 누락, 위치 미도달, 정지 실패를 나눠 확인합니다.|

![가공과 리뷰에서 값이 확정되는 순서](diagrams/integrated-flow.svg)

## 읽는 순서

[00. 변경 파일 10개](00_Commit_변경요약.md) · [01. 데이터 구조와 흐름](01_데이터구조와흐름.md) · [02. 가공·Review 영향](02_가공_Review_영향.md) · [03. 통합 흐름도](03_통합흐름도.md) · [04. 위험도별 확인 항목](04_위험도별발견사항.md) · [05. 검증 기록](05_근거와검증.md)

[전체 코드 레퍼런스](../A3%20LD%20Code%20Ref/README.md) · [장치 통신 해설](../A3%20LD%20Code%20Ref/manual/architecture/12-18-devices.md) · [검사·모니터 화면 해설](../A3%20LD%20Code%20Ref/manual/architecture/12-18-monitor.md)
