# 12.04.0 검증 기록

원본 master `1ae1e0ec14397888be6f3d084c575f7c210c34af`, 비교 `20f78e62955134bfb69f97bca39bf93ccfaaa30f`.

- [현재 전체 문서 검증](static-validation.json) · [실제 원문/심볼 독립 대조](model-source-audit.json)
- [오프라인 HTML 검색/모든 SVG](browser-validation.json) · [핵심 그림 실제 렌더](diagram-browser-validation.json)
- [수동 상세장 Commit/행 검증](manual-integrated-validation.json) · [UI 소스 교차추적](manual-ui-crosscheck.json) · [저장/소비자와 CSV 스키마](review-offset-crosscheck.json)
- [추출기29 회귀](extractor-regression-validation.json) · [Python17 회귀](python-regression-validation.json) · [새 원본 부분 의미 추출](source-model-extraction.json)
- [manual/도구 입력 소비](tool-consumption-audit.json) · [파일 분류](source-classification-counts.json) · [비공개/운영 자료 점검](publication-privacy-check.json)
- [전후 원본 HEAD/3,863 SHA/clean/Push DISABLED](source-preservation.json)

부분 의미 추출의 진단은 여러 csproj/WPF/벤더 경계를 정식 빌드로 재현한 결과가 아닙니다. 이번에는 설비 정식 빌드·장비 프로그램/벤더 DLL/AeroScript 실행을 하지 않았습니다. 이전 Core300 PASS/Controller stub CS0246는 history/20f78e62955134bfb69f97bca39bf93ccfaaa30f의 원래 실행으로 보존하며 이번 PASS로 합산하지 않습니다.

운영 CSV/bak/Data JSON은 schema-only이고 실측 레코드를 복제하지 않습니다. Recipe의 Align Offset42,802값 변경은 실제 값 없이 변경유형/개수만 기록했습니다. 공개 JSON은 로컬 경로를 치환하며 원본/공개 SHA를 manifest에 별도로 남깁니다. 문서 갱신은 모델 가중치 학습·Codex 동급 정확도 검증이 아닙니다.

기존 최상단의 core-test-summary 등 연결되지 않은 과거 파일도 보존했습니다. 이번 결과는 이 목차와 manifest가 지정한 보고서로 확인하며, 나머지 파일은 해당 sourceCommit과 원래 실행 범위의 이력으로 읽어야 합니다.
