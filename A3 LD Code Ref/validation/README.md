# 12.08.0 검증 기록

원본 master `c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9`, 비교 `1ae1e0ec14397888be6f3d084c575f7c210c34af`.

- [현재 전수 문서 검증](static-validation.json) · [원문/심볼 독립 대조](model-source-audit.json)
- [오프라인 HTML 검색·모든 SVG](browser-validation.json) · [핵심 그림 렌더](diagram-browser-validation.json)
- [수동 상세장 Commit·행 검증](manual-integrated-validation.json) · [아키텍처 추적](manual-ui-crosscheck.json) · [Review 추적](review-offset-crosscheck.json) · [보고서 독립 검토](report-content-independent.json)
- [현재 순수 계산20사례](review-math-validation.json) · [추출기29 회귀](extractor-regression-validation.json) · [Python17 회귀](python-regression-validation.json)
- [새 원본 부분 의미 추출](source-model-extraction.json) · [manual/도구 입력 소비](tool-consumption-audit.json) · [파일 분류](source-classification-counts.json)
- [공개 범위 점검](publication-privacy-check.json) · [원본860파일 전후 SHA·clean·Push DISABLED](source-preservation.json)

순수 계산은 별도 검증 clone의 실제 CCellPatternCalculator/CFineOffsetInterpolator 두 파일만 독립 console에서 합성 값으로 검사했습니다. 90도 global DesignY 중복 거부를 확인한 사례는 회전 지원 합격을 뜻하지 않습니다. Sampling UI·Stage·통신·저장 경로의 실행 시험이 아닙니다.

부분 의미 추출 Error11,884/Warning30/Hidden703/Info5는 문서 추출 진단입니다. 설비 정식 빌드·장비 프로그램·벤더 DLL·AeroScript 실행은 하지 않았습니다. 이전 Core300 등은 history와 기존 비연결 파일의 원래 실행 기록이며 이번 PASS에 합산하지 않습니다. 현재 결과는 이 목차와 manifest가 가리키는 보고서로 구분합니다.

현재 source에는 Config/Data 추적 파일이0개입니다. 외부 설정/운영 기록을 대신 가져와 문서화하지 않았습니다. 삭제된 경로의 자동 문서는 제거하되 수동 설명과 역사 검증을 보존합니다. 공개 JSON의 로컬 경로는 치환하고 전후 SHA를 manifest에 기록합니다. 문서 갱신은 모델 가중치 학습·Codex 동급 정확도 검증이 아닙니다.
