# MVP Scope (MVP 범위 및 북극성 지표)

**Category**: Concept
**Aliases**: MVP, 북극성 지표, TTC, MoSCoW, Feature Map

## 정의
CorpBrain MVP의 **기능 범위(MoSCoW)**, **북극성 지표(TTC)**, **제외 범위**, **성공 측정 기준**을 정의하는 제품 스코프 문서이다.

## 북극성 지표 (North Star Metric)
- **TTC (Time-to-Conversion)**: 탐색 시작부터 문서화 완료(초안 승인)까지 소요 시간
- Baseline: **60분** (수작업)
- Target: **≤ 10분** (단축률 83%+)
- 측정: Mixpanel, `draft_generated` → `draft_approved` 시간차

## 기능 우선순위 (MoSCoW)

### Must-Have (Sprint 1)
| ID | 기능 | 관련 Concept |
|----|------|-------------|
| **F1** | Zero-UI 백그라운드 자동 수집기 | [[Zero_UI]] |
| **F2** | 자율 지식 구조화 및 초안 생성 (Semantic Fusion Engine) | [[Semantic_Fusion]] |
| **F3** | Trust-Anchor (원본 딥링크 매핑) | [[Trust_Anchor]] |
| **F4** | Privacy-Guard (엔터프라이즈급 기밀 마스킹) | [[Privacy_Guard]] |

### Should-Have
| ID | 기능 | 관련 Concept |
|----|------|-------------|
| **F5** | HITL 승인 대시보드 (RL 피드백 루프 포함) | [[HITL]], [[Data_Flywheel]] |

### Could-Have
| ID | 기능 | 관련 Concept |
|----|------|-------------|
| **F6** | ROI 자동 산출 리포트 | [[Revenue_Model]] |

## 보조 KPI

| 지표 유형 | 지표명 | Target (MVP) |
|----------|--------|-------------|
| 획득 | 랜딩페이지 가입/데모 전환율 | ≥ 5.0% |
| 활성 | 첫 연동 후 초안 무수정 승인율 | ≥ 80.0% |
| 전환 | 베타 유저 → 유료 전환율 | ≥ 15.0% |
| 바이럴 | 사내 K-Factor | ≥ 1.2 |
| 유지 | D30 계정 리텐션 | ≥ 90.0% |

## 제외 범위 (Won't-Have)
- AI 초개인화 맞춤 추천 — 데이터 편향 위험, 핵심 가치 이탈
- 자체 Parsing 원천 기술 R&D — KSF #5 외부 조달 전략
- On-Premise 인프라 구축 — AOS 0.4 / DOS -0.4, 추후 엔터프라이즈 패키지로 분리

## 🔗 Related Pages
- [[Zero_UI]] — F1
- [[Semantic_Fusion]] — F2
- [[Trust_Anchor]] — F3
- [[Privacy_Guard]] — F4
- [[HITL]] — F5
- [[Revenue_Model]] — F6
- [[Data_Flywheel]] — F5의 핵심 메커니즘
- [[KSF]] — 기능 우선순위 배정의 근거
- [[AOS_DOS]] — Q1 기회 → Must-Have 매핑
- [[Target_Persona]] — 페르소나별 기능 매핑
- [[S11_VPS]] — MVP 제품 비전 원본
- [[S12_PRD]] — 기능 요구사항 상세 정의
- [[S13_SRS]] — 시스템 레벨 구현 명세
- [[CorpBrain]] — 프로젝트 마스터 엔티티
