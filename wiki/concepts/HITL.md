# HITL (Human-in-the-Loop)

**Category**: Concept
**Aliases**: 승인 대시보드, 인간 검토, 초안 승인 UX

## 정의
자동 생성된 AI 초안에 대해 **인간이 최종 검토·승인·수정하는 프로세스**이자, 그 피드백이 자율 지식 구조화 엔진의 강화학습(RL) 보상 함수로 즉각 반영되어 시스템의 분류 정확도를 자율적으로 높이는 **자기 진화형 제품 설계 패턴**이다.

## 설계 원칙: Zero-UI와 HITL의 조화
- **물리적 마찰은 0으로** (백그라운드 자동 수집)
- **심리적 안전감은 100%로** (가벼운 승인 UX)
- 사용자에게 요구하는 행동: 퇴근 전 대시보드에서 **'승인' 클릭 한 번**

## 핵심 KPI
- 초안 무수정 승인율 목표: **≥ 80%**
- 이 수치가 PMF(Product-Market Fit)의 핵심 지표
- C1 이수아: "퇴근 전 '초안 승인' 버튼 하나만 눌러 문서화가 끝났으면 좋겠다."

## RL 피드백 루프
사용자의 승인/반려 행동 → RL 보상 함수(Reward Function) → 분류 정확도 상승 → 승인율 향상의 선순환. 이것이 [[Data_Flywheel]]의 핵심 메커니즘이다.

## MoSCoW 분류
- **Should-Have** (MVP 우선순위 F5)
- AOS/DOS에서 오류 교정 마찰(EXT-3) DOS가 0.8로 낮아 Should-Have 분류
- 단, 승인 행위 자체가 RL 데이터 수집의 핵심이므로 MVP에서 반드시 포함

## 🔗 Related Pages
- [[Zero_UI]] — HITL의 선행 단계: 데이터 자동 수집
- [[Semantic_Fusion]] — HITL의 검토 대상: 자동 생성된 초안
- [[Trust_Anchor]] — 팩트체크를 통한 승인 판단 근거
- [[Privacy_Guard]] — 마스킹 누락 패턴의 수동 지정 인터페이스
- [[Data_Flywheel]] — HITL 피드백이 RL로 연결되는 플라이휠
- [[Autonomous_Gardening]] — HITL 피드백으로 학습된 가드닝 정책
- [[KSF]] — KSF #4: 직관적 문서 충돌 제어 및 HITL 피드백 루프 UX
- [[MVP_Scope]] — F5 기능으로 Should-Have 배정
- [[Target_Persona]] — C1의 핵심 사용 시나리오
- [[S08_고객여정지도]] — 온보딩 단계에서의 HITL 역할
- [[S12_PRD]] — F5 기능 상세 정의
- [[CorpBrain]] — 프로젝트 마스터 엔티티
