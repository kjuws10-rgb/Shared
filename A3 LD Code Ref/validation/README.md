# 12.11.1 검증 기록

원본 master `9864b096b93ac57652014d5b64393d6f3bd50097`, 비교 `c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9`. 현재 실행한 검증만 아래에 연결합니다.

- [현재 전수 문서 검증](static-validation.json) · [원문/심볼 대조](model-source-audit.json) · [전 source 링크](generated-source-link-audit.json)
- [오프라인 검색·모든 SVG](browser-validation.json) · [핵심 그림 렌더](diagram-browser-validation.json)
- [실제 Mermaid 구문 검사](mermaid-validation.json)
- [핵심6SVG 연결선 라벨·노드 간섭 검사](diagram-label-layout.json)
- [수동 상세장·보고서 행 검증](manual-integrated-validation.json) · [독립 원문 추적](architecture-review.json) · [보고서 교차검토](report-content-independent.json) · [독립 기준선](baseline-independent.json)
- [추출기29 회귀](extractor-regression-validation.json) · [Python17 회귀](python-regression-validation.json) · [새 원본 추출](source-model-extraction.json)
- [도구/manual 실제 소비](tool-consumption-audit.json) · [파일 분류](source-classification-counts.json) · [공개 범위 점검](publication-privacy-check.json)
- [생성·검증 실행 구분](generator-validation-summary.json) · [시각 수정 전후 원문·RAG 보존](visual-refresh-protection.json)
- [별도 검증 Clone Debug 솔루션 빌드](product-build.json) · [원본862파일 전후 SHA](source-preservation.json)

제품 Debug 빌드는 경고0·오류0입니다. 문서 부분 의미 추출 Error11,940/Hidden705/Warning30/Info5와 다른 결과입니다. 장비 프로그램·벤더 SDK·AeroScript는 실행/로드/역컴파일하지 않았으며, 실제 통신/스테이지 이동/레이저/실기판 정밀도는 검증하지 않았습니다.

그림 라벨의 실제 가림을 발견해 수정한 전후 두 스냅샷에서 각각 생성·전량 검증했습니다. 현재 assertion은 최종 스냅샷1회의 수치이며 합산하지 않습니다. 원본/도구가 같은 29+17 회귀와 부분 의미 추출·원문감사 결과는 재사용했습니다. 첫 정적 PASS를 시각 오류 없음으로 해석하지 않습니다.

이전 검증은 history에 원래 Git 바이트로 보존합니다. 이전 순수 계산20/20·Core300 등은 이번 실행 PASS에 합산하지 않습니다. 현재 source에는 Config/Data 추적 레코드가 없으며 외부 운영 기록을 복제하지 않았습니다. 검색 자료 갱신은 가중치 학습이나 Codex 동급 성능 검증이 아닙니다.
