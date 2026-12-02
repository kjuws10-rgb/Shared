# A3Drilling 아키텍처·Code Ref 갱신 · 2026-12-02

- 원본 저장소: https://github.com/kjuws10-rgb/A3Drilling.git
- 분석 브랜치: master
- 원본 최신 Commit: `20f78e62955134bfb69f97bca39bf93ccfaaa30f`
- 비교 기준 Commit: `0219666f9053b907d96d7e0aa7d0c6c1be3a73d4`
- 실행 시각: 2026-12-02 08:56:22 Asia/Seoul
- 문서/도구 갱신 버전: 12.02.0. 원본 프로그램 버전은 2026.11.30.0이며 변경하지 않았습니다.

**주요 변화는 Manual Inspection 추가와 측정 보정의 저장·공유 경로 통합입니다.** 화면의 측정 편차 Δ와 CSV의 최종 보정 F는 다른 값입니다. 현재 Correction의 INSPECTION 탭은 SAMPLE 화면입니다. 보정 미리보기에서 갱신은 `F=Δ`, 누적은 `F=B+Δ`이며 모드를 선택해야 적용할 수 있습니다. 최신 저장 CSV를 Monitor·Recipe·Station 준비가 각각 읽습니다. 이미 준비한 Script는 즉석 수정하는 대신 무효화하고 다시 준비해야 합니다.

| 읽을 자료 | 내용 |
| --- | --- |
| [Commit 변경 요약](00_Commit_변경요약.md) | 1 Commit·1,381파일의 종류와 범위 |
| [데이터 구조와 저장](01_데이터구조와흐름.md) | raw·Δ·F·STATE·결과 CSV·세션·bundle 구분 |
| [가공·Review 영향](02_가공_Review_영향.md) | 좌표 변환, 적용·초기화·재준비·UI 동기화 |
| [통합 흐름도](03_통합흐름도.md) | 프로그램 전체와 새 연결 경로 |
| [위험도별 발견사항](04_위험도별발견사항.md) | Field 정밀도·회전 Cell·파일 완료 경계·검증 공백 |
| [근거와 검증](05_근거와검증.md) | 문서 검증과 합성 시험, 장비 빌드의 구분 |
| [전체 Code Ref](../A3%20LD%20Code%20Ref/README.md) | 파일별 백과사전·수동 상세장·오프라인 검색 자료 |

![최종 Review 보정과 공유 흐름](diagrams/integrated.svg)

운영 CSV/세션 JSON의 실제 레코드와 인증정보는 이 보고서에 복제하지 않습니다. 아래 설명은 현재 소스와 합성 검증 범위이며 장비 실행·벤더 DLL 로드·AeroScript 실행 결과가 아닙니다.
