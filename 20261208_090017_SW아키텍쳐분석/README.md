# A3Drilling 아키텍처·Code Ref 갱신 · 2026-12-08

- 원본 저장소: https://github.com/kjuws10-rgb/A3Drilling.git
- 분석 브랜치: master
- 원본 최신 Commit: `c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9`
- 비교 기준 Commit: `1ae1e0ec14397888be6f3d084c575f7c210c34af`
- 실행 시각: 2026-12-08 09:00:17 Asia/Seoul
- 문서 버전: 12.08.0 / 원본 프로그램: 2026.12.7.0 / 변경 없는 생성·추출 도구: 12.02.0

**이번 변경의 핵심은 외부 설정 환경, 연결 상태 처리, Fine 보정 경계입니다.** Config/Data의 추적 파일3,005개가 삭제돼 새 checkout만으로는 필수 CSV가 준비되지 않습니다. Fine은 마스킹 없는 검사 행을 고르고, 측정 범위 밖에는 끝점 편차를 유지합니다. 별도 환경 파일의 배포와 회전 좌표 조건은 현장 확인이 필요합니다.

| 문서 | 내용 |
| --- | --- |
| [Commit 변경 요약](00_Commit_변경요약.md) | 1Commit·3,036경로·31구현 파일 |
| [데이터 구조와 흐름](01_데이터구조와흐름.md) | 외부 Config/Data·Fine 입출력·최종 Review 저장 |
| [가공·Review 영향](02_가공_Review_영향.md) | 좌표/Mask/검사 행/보정 소비자 |
| [통합 흐름도](03_통합흐름도.md) | 시작 환경부터 가공·Review·저장까지 |
| [위험도별 발견사항](04_위험도별발견사항.md) | 확인된 제약과 현장 확인 조건 |
| [근거와 검증](05_근거와검증.md) | 현재 실행과 과거 근거의 구분 |
| [전체 Code Ref](../A3%20LD%20Code%20Ref/README.md) | 전 파일·타입·멤버·annotation·검색자료 |

![전체 구조](diagrams/integrated.svg)

장비 프로그램·벤더 DLL·AeroScript는 실행하지 않았습니다. 설정·운영 레코드를 외부에서 가져와 Shared에 복제하지 않았으며 순수 계산 검사와 문서 검증은 설비 정밀도 합격 판정이 아닙니다.
