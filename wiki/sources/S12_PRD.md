# S12: Product Requirements Document (PRD v0.5)

**Category**: Source | **Original**: `raw/12_CorpBrain_PRD_v0.5.md`

## Summary
VPS를 구현 레벨로 구체화한 **36KB 제품 요구사항 정의서**. 기능 우선순위(MoSCoW), 사용자 스토리 및 수용 기준(AC), 실험 설계, 요금제를 상세 정의한다.

## 기능 요구사항 핵심

### Must-Have (Sprint 1)
| ID | 기능 | 핵심 AC |
|----|------|---------|
| **F1** | [[Zero_UI]] 백그라운드 자동 수집기 | Slack Events API + Jira Webhooks, 비동기 큐, 지수 백오프 |
| **F2** | [[Semantic_Fusion]] 자율 지식 구조화 | 타임스탬프 + 시맨틱 임베딩 병합, Context Collision 감지 |
| **F3** | [[Trust_Anchor]] 원본 딥링크 매핑 | 모든 요약 문장에 100% 딥링크, 마우스 오버 시 1초 내 팩트체크 |
| **F4** | [[Privacy_Guard]] 기밀 마스킹 | 정규식+NER 이중 적용, 200건 회귀 테스트, 누락 시 Build Break |

### 핵심 실험 설계
- **실험 1**: 딥링크 제공 유무 → 초안 승인율 **20%↑** 기대
- **실험 2**: 마스킹+ROI 시연 → 도입 승인율 **30%↑** 기대

### 사용자 스토리 요약
- **CB-STORY-001** (C1): Zero-UI 병합 초안 → 1-Click 승인. TTC ≤ 10분
- **CB-STORY-002** (A1): 기밀 마스킹 100% → 경영진 승인 돌파
- **CB-STORY-003** (E1): 딥링크 1초 팩트체크 → 위약금 리스크 제거

### 북극성 지표
| 지표 | Baseline | Target |
|------|----------|--------|
| TTC (Time-to-Conversion) | 60분 | **≤ 10분** |
| 초안 무수정 승인율 | 0% | **≥ 80%** |
| 베타→유료 전환율 | 0% | **≥ 15%** |
| D30 리텐션 | 0% | **≥ 90%** |

## 🔗 Related Pages
- [[MVP_Scope]] — 본 문서의 위키 개념
- [[Zero_UI]] — F1 상세 정의
- [[Semantic_Fusion]] — F2 상세 정의
- [[Trust_Anchor]] — F3 상세 정의
- [[Privacy_Guard]] — F4 상세 정의
- [[HITL]] — F5 상세 정의
- [[Revenue_Model]] — F6 + 요금제 상세
- [[Data_Flywheel]] — F5의 RL 메커니즘
- [[Target_Persona]] — User Story 매핑
- [[AOS_DOS]] — 기능 우선순위 근거
- [[S11_VPS]] — 선행: 가치 제안
- [[S13_SRS]] — 후속: 시스템 명세
- [[CorpBrain]] — 프로젝트 마스터 엔티티

