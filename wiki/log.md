# Wiki Operations Log

Append-only 시간순 변경 기록.

## [2026-07-02] Initialization | Knowledge Base Created
- Initialized wiki structure (`index.md` and `log.md`).
- Configured agent schema in `.agents/AGENTS.md`.

## [2026-07-02] Ingest | Phase 1~3 (Initial Batch)
- Ingested files 01~13 from `raw/` directory.
- Created shallow source summaries and basic concept pages.

## [2026-07-02] Full Rebuild | 위키 전면 재구축 및 Obsidian 그래프 뷰 최적화
- **진단**: 기존 위키가 원본 대비 2~3% 정보 밀도의 '목차 스텁' 수준으로 판단.
- **폴더 구조 재편**: `concepts/`, `entities/`, `sources/` 하위 폴더를 실제 활용하도록 재구성.
- **Concept 페이지 16개 생성**: 기존 5개(Autonomous_Gardening, Zero_Effort_Automation, HaaS, Target_Market, Target_Persona) 보강 + 11개 신규(Zero_UI, Semantic_Fusion, Trust_Anchor, Privacy_Guard, HITL, Data_Flywheel, BCD_Fusion_Strategy, KSF, AOS_DOS, Revenue_Model, MVP_Scope).
- **Source 요약 17개 심화 재작성**: 기존 13개를 3~5KB 수준으로 전면 심화 + 신규 2개(S06X 검증리포트, S06T TAM산출표) 추가.
- **Entity 페이지 1개 전면 보강**: CorpBrain.md를 프로젝트 허브로 확장.
- **Obsidian `[[wikilink]]` 형식 통일**: 모든 wiki 문서에 `## 🔗 Related Pages` 섹션 삽입.
- **raw 원본 문서 15개에 하단 참조 링크 추가**.
- `index.md` 전면 재작성.

## [2026-07-02] Migration | raw/assets 원본 파일 이동 및 참조 경로 일괄 수정
- `raw/assets/` 폴더 내에 있던 15개 원본 파일을 `raw/` 폴더로 일괄 이동하고, 비어 있는 `raw/assets/` 폴더를 삭제함.
- `wiki/sources/` 하위 소스 파일 15개와 `llm-wiki.md`, `llm-wiki.ko.md`, `01_결과물.md` 내의 기존 `raw/assets/` 및 `raw\assets\` 경로 참조를 `raw/` 및 `raw\`로 일괄 수정 완료.
