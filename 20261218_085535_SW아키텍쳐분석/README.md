# A3 가공·Review 변경 분석 · Ver 12.17.0

- 원본 저장소: https://github.com/kjuws10-rgb/A3Drilling.git
- 분석 브랜치: master
- 원본 최신 Commit: 543678f2c0c5632cfffefca3a42214eb50f93a8c
- 비교 기준 Commit: c685e8bb1d4a6561222c2760cabffde8882a1e21
- 실행 시각: 2026-12-18 08:55:35 Asia/Seoul
- 문서 버전: 12.18.0

**수동 AUX ZERO SET은 보조축의 피드백을 확인해 완료를 집계합니다. MELSEC WRITE는 전송에 성공한 뒤 현재값을 다시 읽지 못해도 성공 상태와 경고를 함께 반환할 수 있습니다.** 두 화면에서 ‘성공’이 보장하는 범위가 다릅니다.

|현장에서 볼 항목|확인할 내용|
|---|---|
|AUX ZERO SET|같은 제어기와 축을 공유하는 여러 Head는 한 번만 처리합니다. 중지 후에는 이미 처리한 축을 개별 확인합니다.|
|MELSEC REFRESH|그룹은 표시할 행을 정합니다. 실제 전체 조회는 그룹 밖의 주소도 포함하므로 실패한 주소와 수신 시각을 함께 확인합니다.|
|가공·검사|다음 MOF 준비 시 보조축을 다시 확인합니다. 설계 좌표·Masking·Review 보정의 계산식이나 저장 형식에는 직접 변경이 없습니다.|

![보조축과 MELSEC 전송·조회 비교](diagrams/integrated-flow.svg)

## 문서 안내

1. [변경 커밋과 13개 파일의 역할](00_Commit_변경요약.md)
2. [데이터 구조와 신호 흐름](01_데이터구조와흐름.md)
3. [가공·Review 영향과 검증 시나리오](02_가공_Review_영향.md)
4. [통합 흐름도와 호출 근거](03_통합흐름도.md)
5. [위험도별 발견사항](04_위험도별발견사항.md)
6. [빌드와 검증 결과](05_근거와검증.md)

[코드 레퍼런스](../A3%20LD%20Code%20Ref/README.md) · [수동 AUX 상세장](../A3%20LD%20Code%20Ref/manual/architecture/12-17-aux-zero.md) · [MELSEC 상세장](../A3%20LD%20Code%20Ref/manual/architecture/12-17-monitor.md)

비교 기준은 직전 A3Drilling 분석 20261217_090323과 레퍼런스 검증 기록에서 각각 확인했습니다. 아래 확인 사항은 소스에서 파악한 조건입니다. 실기 동작과 측정 정밀도는 시험하지 않았습니다.
