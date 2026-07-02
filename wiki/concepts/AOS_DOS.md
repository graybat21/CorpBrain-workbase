# AOS/DOS (기회 판단 프레임워크)

**Category**: Concept
**Aliases**: Adjusted Opportunity Score, Discovered Opportunity Score, 기회 포트폴리오

## 정의
**AOS(Adjusted Opportunity Score)**는 "고객이 이 문제를 얼마나 절박하게 생각하는가?"를, **DOS(Discovered Opportunity Score)**는 "이 문제를 해결하는 것이 매출/확산에 얼마나 큰 영향을 미치는가?"를 종합 평가하는 프레임워크이다.

## 산출 공식
- **AOS** = Importance × (10 - Satisfaction) / 10
  - 기준: 2.5 초과 시 'High' / 2.5 이하 시 'Low'
- **DOS** = AOS × Market Relevance
  - 기준: 1.5 초과 시 'High' / 1.5 이하 시 'Low'

## Q1 핵심 혁신 기회 (MVP 1순위)

| Pain / Goal | AOS | DOS | 전략적 해석 |
|-------------|-----|-----|------------|
| Zero-UI 장벽 (CORE-2, CJM-2) | 4.0 | 3.6 | 온보딩 이탈을 막는 핵심 |
| AI 환각 의심 (CORE-3, CJM-3) | 4.0 | 3.6 | B2B 신뢰의 절대 기준 (딥링크) |
| 보안 유출 우려 (CJM-1) | 4.0 | 3.6 | 엔터프라이즈 도입 1차 관문 (마스킹) |
| 시맨틱 융합 누락 (EXT-2) | 4.0 | 2.8 | 다중 채널 불신 종식 |
| 수동 문서화 과부하 (CORE-1) | 3.0 | 2.7 | 프로덕트 본질적 가치 |
| 경영진 보안 결재 (ADJ-1) | 3.0 | 2.4 | B2B 결재 허들 돌파 |
| ROI 증명 부족 (ADJ-2, CJM-4) | 3.2 | 2.4 | 세일즈 무기 |

## Q4 자원 투입 보류

| Pain / Goal | AOS | DOS | 비고 |
|-------------|-----|-----|------|
| 맥락 단절 (CORE-4) | 2.4 | 1.4 | 장기 로드맵 |
| 관리자 셋업 (ADJ-3) | 1.2 | 0.0 | CS 수동 대체 가능 |
| 망분리 통제 (NON-1/2) | 0.4 | -0.4 | SaaS 매출 불가 |

## 🔗 Related Pages
- [[Zero_UI]] — Q1 최상위 기회
- [[Trust_Anchor]] — Q1 최상위 기회
- [[Privacy_Guard]] — Q1 최상위 기회
- [[Semantic_Fusion]] — Q1 상위 기회
- [[HITL]] — Q4 보류 영역이나 RL 데이터 수집에 필수
- [[Target_Persona]] — 페르소나별 Pain 점수 산출 기반
- [[MVP_Scope]] — Q1 기회 → Must-Have 기능 매핑
- [[Revenue_Model]] — ROI 증명(ADJ-2)과 연결
- [[S09_AOS_DOS_기회판단]] — 원본 분석 문서
- [[S11_VPS]] — AOS/DOS 통합 매트릭스 포함
- [[CorpBrain]] — 프로젝트 마스터 엔티티
