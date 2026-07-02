# S01: Business One-Pager

**Category**: Source | **Original**: `raw/01_CorpBrain_Business_One_Pager.md`

## Summary
CorpBrain 프로젝트의 **최초 구상 문서**. 서비스의 핵심 가치, 타겟 고객, 기술적 고려사항, 인프라 딜리버리 옵션, 비즈니스 모델 후보군을 한 장으로 압축한 Executive Summary이다.

## 핵심 내용

### 서비스 정의
- **서비스명**: CorpBrain (가칭)
- **핵심 가치**: 중소기업(10인 미만)의 산재된 기업 지식을 자동 수집하여 '사내 전용 위키(AI 에이전트)'로 구축
- **사업 단계**: 초기 아이디어 검증 및 BM/인프라 아키텍처 다각도 검토

### 해결 대상 문제 4가지
1. **지식 파편화**: Slack, 카톡, 이메일, Jira, GitHub 등 다양한 채널에 정보 분산
2. **지식 유실**: 핵심 인력 퇴사 시 노하우 상실
3. **검색 비효율성**: HWP, PPT, PDF, 이미지 등 다양한 포맷에서 빠른 탐색 불가
4. **데이터 보안**: 상용 LLM에 사내 기밀 업로드에 대한 강한 거부감

### 단계별 수집 자동화
- Phase 1: 매뉴얼 업로드 기반 → 신뢰도 검증
- Phase 2: API 연동 백그라운드 수집 자동화

### 인프라 옵션 3가지
- **Option A**: Managed Cloud SaaS
- **Option B**: On-Premise Appliance (물리 설치)
- **Option C**: BYOC (고객사 클라우드 배포)

### BM 후보 3가지
- **BM 1**: SaaS 월/연 구독 (Notion AI, Glean 유사)
- **BM 2**: 솔루션 구축 + 유지보수 (전통 ERP 유사)
- **BM 3**: HW+SW 번들 렌탈 (정수기 방식)

## 🔗 Related Pages
- [[CorpBrain]] — 프로젝트 마스터 엔티티
- [[Zero_UI]] — Phase 2 수집 자동화의 구체화
- [[Autonomous_Gardening]] — 자율 지식 구조화 엔진
- [[HaaS]] — Option B/BM 3의 구체화
- [[Zero_Effort_Automation]] — 핵심 가치의 상위 개념
- [[BCD_Fusion_Strategy]] — 인프라 옵션의 전략적 발전
- [[Revenue_Model]] — BM 후보의 구체화
- [[S02_5Forces_융합전략]] — 시장 구조 분석 (후속 문서)
- [[S05_문제정의서]] — 문제 정의의 정교화 (후속 문서)

