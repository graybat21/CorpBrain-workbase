# Semantic Fusion (시맨틱 융합 엔진)

**Category**: Concept
**Aliases**: 시맨틱 병합, Context Collision 해결, Autonomous Semantic Fusion Engine

## 정의
이기종 채널(Slack, Jira, 이메일 등)에서 수집된 **비정형 텍스트를 타임스탬프 기반 시간순 정렬과 시맨틱 임베딩 기반 의미론적 병합을 동시 수행**하여 하나의 구조화된 문서 초안으로 자동 생성하는 처리 엔진이다.

## 핵심 메커니즘

### Context Collision 해결
동일 이슈에 대해 Jira에는 결과(What)가, Slack에는 논의 과정(Why)이 분리 기록된다. Semantic Fusion은 이 **맥락 단절(Context Collision)**을 감지하고, 발화자·시간·원본 채널 메타데이터를 대조하여 Diff/Conflict를 자동 관리한다.

### '왜(Why)의 복원'
단순 검색이 아닌, **이기종 채널 간의 시맨틱 맥락 융합('Why의 복원')**이 CorpBrain의 핵심 해자(Moat)이다. Jira의 결과(What)와 Slack의 과정(Why)을 엮는 시맨틱 연결 기술이 타 서비스와의 결정적 차별점이다.

## 기술적 제약
- Self-Hosted 오픈소스 sLLM(Gemma) 기반 구동 — 외부 LLM API 사용 금지 (C-TEC-004)
- LLM 서버 장애 시 융합 엔진은 중단되나 Webhook 수신은 유지 (C-TEC-006)
- 초안 융합 생성 지연: **p95 ≤ 15초** (SRS 성능 목표)

## 관련 수치
- 문맥 충돌/오류 발생률 목표: **< 5%** (가설)
- 핵심 페르소나 E1(한유리)의 10개 채널 동시 융합이 스트레스 테스트 기준

## 🔗 Related Pages
- [[Zero_UI]] — 데이터를 자동 수집하는 선행 단계
- [[Trust_Anchor]] — 융합 결과의 신뢰성을 보장하는 후속 메커니즘
- [[HITL]] — 융합된 초안에 대한 인간 검토 프로세스
- [[Data_Flywheel]] — 사용자 피드백이 융합 정확도를 높이는 루프
- [[Privacy_Guard]] — 융합 전 PII 마스킹 처리
- [[Autonomous_Gardening]] — 융합된 지식의 자율 구조화
- [[KSF]] — KSF #2: SI의 소프트웨어화
- [[MVP_Scope]] — F2 기능으로 MVP Must-Have에 배정
- [[Target_Persona]] — C1/E1의 핵심 니즈
- [[S12_PRD]] — F2 기능 상세 정의
- [[S13_SRS]] — 시스템 레벨 구현 요구사항
- [[CorpBrain]] — 프로젝트 마스터 엔티티
