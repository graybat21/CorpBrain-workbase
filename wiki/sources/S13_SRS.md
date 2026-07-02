# S13: Software Requirements Specification (SRS v0.5)

**Category**: Source | **Original**: `raw/13_SRS-draft.md`

## Summary
PRD를 **ISO/IEC/IEEE 29148:2018** 표준에 준거하여 개발·인프라 요구사항으로 변환한 **57KB 소프트웨어 요구사항 명세서**이다.

## 핵심 기술 제약 (Constraints)

### 시스템 내부
| ID | 제약 |
|----|------|
| C-TEC-001 | 이벤트 수신과 파이프라인 처리를 **경량 메시지 큐(Redis)** 비동기 분리. 데이터 유실률 **0%** |
| C-TEC-002 | **PostgreSQL** Primary DB 단일화. RAW_EVENT + SEMANTIC_DRAFT 통합 관리 |
| C-TEC-003 | 파서 원천 기술 자체 개발 금지. 외부 오픈소스 조달 |

### 시스템 외부
| ID | 제약 |
|----|------|
| C-TEC-004 | 외부 LLM API 사용 금지. **독립 Private Cloud 내 오픈소스 sLLM(Gemma) Self-Hosted** |
| C-TEC-005 | 서드파티 앱 연동 시 **최소 읽기 권한(Read-only)**만 요구 |
| C-TEC-006 | LLM 서버 장애 시 융합 엔진 중단 but Webhook 수신 유지 |

## 성능 목표 (SLA/SLO)
| 지표 | 목표 |
|------|------|
| API 수신 지연 | **p95 ≤ 2초** |
| 초안 융합 생성 지연 | **p95 ≤ 15초** |
| 마스킹 누락률 | **0%** (200건 회귀 테스트) |
| HITL 대시보드 응답 | **p95 ≤ 1초** |

## DB 핵심 설계
- `RAW_EVENT` 테이블: `source_deeplink_url` **NOT NULL** → 시스템 레벨 100% 딥링크 강제
- Trust-Anchor 메커니즘의 기반 구조

## Stakeholders
| 역할 | 페르소나 | 관심사 |
|------|---------|--------|
| 파편화 융합형 실무자 | C1 | TTC 10분 이내, Zero-UI |
| B2B 도입 검토자 | A1 | 기밀 유출 0%, ROI 증명 |
| 멀티호밍 한계 시험자 | E1 | 환각 방어 100%, 딥링크 1초 |

## 🔗 Related Pages
- [[MVP_Scope]] — 시스템 레벨 구현 대상
- [[Zero_UI]] — F1 시스템 구현
- [[Semantic_Fusion]] — F2 시스템 구현, Gemma LLM 종속성
- [[Trust_Anchor]] — F3 시스템 구현, DB NOT NULL 설계
- [[Privacy_Guard]] — F4 시스템 구현, 회귀 테스트 명세
- [[HITL]] — F5 시스템 구현
- [[HaaS]] — C-TEC-004 Self-Hosted LLM과의 연관
- [[Target_Persona]] — Stakeholder 매핑
- [[S11_VPS]] — 선행: 가치 제안
- [[S12_PRD]] — 선행: 기능 요구사항
- [[CorpBrain]] — 프로젝트 마스터 엔티티

