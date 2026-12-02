# 12.02.0 검증 기록

원본 master `20f78e62955134bfb69f97bca39bf93ccfaaa30f`, 비교 `0219666f9053b907d96d7e0aa7d0c6c1be3a73d4`.

- [전체 근거와 보완 검증의 복합 최종 결과](static-validation.json)
- [최초 전체 검사와 59건 링크 오류 원본](full-static-initial.json) · [Markdown 표시 교정과 영향 레코드 검증](markdown-fence-targeted-validation.json)
- [오프라인 HTML 검색·전체 SVG](browser-validation.json) · [새 그림 실제 렌더](diagram-browser-validation.json)
- [수동 상세장·소스범위 통합검증](manual-integrated-validation.json) · [UI 독립추적](manual-ui-crosscheck.json) · [보정 독립추적](review-offset-crosscheck.json)
- [추출기29회귀](extractor-regression-validation.json) · [Python17회귀](python-regression-validation.json) · [실제모델 추출](source-model-extraction.json)
- [분류 정책 검토](source-classification-review.json) · [초기 추출 실패 보존](extractor-initial-failure.json)
- [Core300 합성 시험](core-test-summary.json) · [Controller stub 실패 기록](controller-test-summary.json)
- [전후3,638파일 SHA·HEAD·clean·Push DISABLED](source-preservation.json)

최초 전체 검사19,872,416건에서 소스·선언·annotation·RAG 원문은 통과했고 테스트 Markdown 상대 링크59건이 실패했습니다. 소스 원문을 코드 블록으로 감싸는 형식 교정 뒤 변경JSONL의 기존/변경 레코드와 기본Markdown 전체 탐색·fence를13,062건 검증했습니다. source/ID/SHA/행·전체384,090레코드는 동일합니다. 최종 static 보고서는 이 두 층을 합친 결과이며 전체 validator를 다시 실행했다고 주장하지 않습니다.

C#273·타입선언1,215·명시적멤버20,222·호출72,714를 추출했습니다. 부분 의미분석 Error11,816은 여러 csproj/WPF/벤더 경계를 정식 빌드로 재현하지 않은 문서 추출 진단이며 설비 빌드 결과가 아닙니다. Core300 PASS도 현재 SAMPLE/provider 저장 전체와 장비 인터락의 검증이 아닙니다. Controller stub은 누락 타입 CS0246로 컴파일되지 않았습니다. 정식 장비 빌드·장비/벤더 DLL/AeroScript 실행은 하지 않았습니다.

운영 CSV/Data JSON은 schema-only이고 원문 레코드를 복제하지 않습니다. 과거 검증은 history에 원래 Git 바이트로 보존하고 현재 시험에 합산하지 않습니다. 공개 보고서는 로컬 경로를 제거했으며 manifest는 원본 근거SHA와 공개 보고서SHA를 구분합니다. 문서 갱신은 모델 학습이나 Codex 동급 정확도 검증을 뜻하지 않습니다.

[검증용 PNG의 Git 바이트 보존](png-packaging-validation.json): 기존 전체 text 규칙에 PNG 예외를 추가해 원본과 Git 저장 바이트가 같은지6개를 확인했습니다. 최초 게시 전 발견·교정했고 Source/RAG/annotation/HTML/SVG는 바뀌지 않았습니다.
