# Zero-UI (제로 UI)

**Category**: Concept
**Aliases**: Zero-Effort, 백그라운드 자동 수집, Zero-UI Collector

## 정의
사용자가 별도의 창을 띄우거나 데이터를 수동 업로드할 필요 없이, **백그라운드에서 자동으로 데이터를 수집·처리하는 아키텍처 패턴**이다. CorpBrain의 가장 근본적인 설계 철학이자, 기존 위키/문서화 도구(Notion, Confluence 등)의 구조적 약점인 '수동 편집 및 콜드 스타트'를 파괴하는 핵심 무기이다.

## 왜 필요한가?

### 현상 유지라는 가장 강력한 대체재
Porter's 5 Forces 분석에서 CorpBrain의 가장 강력한 경쟁자는 다른 솔루션이 아니라 **"기존 메신저에서 검색하면 충분하다"는 현상 유지 관성**으로 식별되었다. 10인 미만 소기업에는 문서를 수동으로 작성·업로드할 전담 인력이 없으며, 기존 솔루션(Notion, Slite 등)의 '수동 편집 및 콜드 스타트'가 도입 실패의 근본 원인이다.

### AOS/DOS 분석 결과
Zero-UI 관련 Pain(CORE-2, CJM-2)의 기회 점수:
- **AOS (고객 니즈 강도)**: 4.0 (최상위)
- **DOS (시장 파급력)**: 3.6 (최상위)
- **Quadrant**: Q1 핵심 혁신 기회

## 기술적 구현
- **Slack Events API** 및 **Jira Webhooks**를 통한 단방향 백그라운드 데이터 수집
- 경량 메시지 큐(Redis Pub/Sub)를 경유한 비동기 적재
- 써드파티 API Rate Limit 대비 지수 백오프(Exponential Backoff) 재시도 로직
- Sprint 1: Slack 우선 구현, Sprint 2: Jira 이관

## 관련 수치
- 기존 수동 문서화: 1일 평균 **60~120분** 낭비
- Zero-UI 도입 후 목표: **10분 이내** (83.3% 단축)
- 북극성 지표(TTC: Time-to-Conversion)의 핵심 달성 수단

## 🔗 Related Pages
- [[Semantic_Fusion]] — Zero-UI로 수집된 데이터를 병합하는 후속 엔진
- [[Trust_Anchor]] — 자동 수집된 데이터의 신뢰성을 보장하는 메커니즘
- [[HITL]] — 자동 생성된 초안에 대한 인간 검토 프로세스
- [[Zero_Effort_Automation]] — Zero-UI를 포함하는 상위 자동화 개념
- [[KSF]] — KSF #1: Zero-Effort 데이터 수집의 백그라운드 완전 자동화
- [[MVP_Scope]] — F1 기능으로 MVP Must-Have에 배정
- [[Target_Persona]] — C1 이수아의 핵심 니즈 기능
- [[CorpBrain]] — 프로젝트 마스터 엔티티
- [[S01_Business_One_Pager]] — 최초 제안된 단계별 데이터 수집 자동화
- [[S12_PRD]] — F1 기능 상세 정의
- [[S13_SRS]] — 시스템 레벨 구현 요구사항
