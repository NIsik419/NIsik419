# 안녕하세요, 지민입니다 👋

**답을 검증하는 개발자**입니다.
문제를 발견하면 원인을 먼저 가설로 세우고, 직접 검증한 뒤 고칩니다.

- 🎓 서울과학기술대학교 컴퓨터공학과 4학년
- 🔍 Backend Developer / 2026년 하반기 채용 준비 중
- 🌱 Spring Boot, PostgreSQL, 분산 시스템 학습 중

---

## 🛠 Tech Stack

**Backend**
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)

**Database**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white)

**Infra / DevOps**
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**Frontend**
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)

---

## 📌 Projects

### ☕ cafun — ABSA 기반 카페 리뷰 추천 서비스
*(2인 팀 프로젝트)*

캡스톤 프로젝트. NestJS → Spring Boot 3.3 마이그레이션, PostgreSQL + Flyway, Spring Security + JWT, TestContainers, k6 부하테스트.
백엔드 아키텍처 설계, ML 모델(DualHeadBERT 기반 ABSA) 학습, 프론트엔드(Next.js) 전반 담당.

**트러블슈팅 하이라이트**
- pg_trgm `similarity()`는 구조적으로 GIN 인덱스를 못 타는 문제 → `%` 연산자로 전환
- `ConcurrentHashMap` 순회 순서 비결정성 → cafe ID를 보조 정렬 키로 추가해 해결
- `@TransactionalEventListener(AFTER_COMMIT)`로 캐시 갱신 시 커밋 전 stale read 문제 해결
- 클래스 불균형 상황에서 val_loss는 오해를 주는 지표 → negative F1로 early stopping 기준 변경

[![Repo](https://img.shields.io/badge/GitHub-cafun__backend-181717?style=flat-square&logo=github)](https://github.com/NIsik419/cafun_backend)

---

### 🌏 KOIN — 외국인 커뮤니티 서비스
*(팀 프로젝트 · koin-kr organization · ~9인 팀 백엔드)*

스타트업 단계 실서비스 백엔드 개발. 인증 도메인 배포, partial unique index 기반 동시성 제어, pg_trgm vs tsvector 검색 실험, 카메라-투-콘텐츠 AI 연동 담당.

**트러블슈팅 하이라이트**
- 한국어↔영어 교차 검색을 pg_trgm·tsvector 양쪽으로 실측 비교해 tsvector는 유사도 0으로 완전 불가함을 확인 → 이 결과 하나로 번역 API 계획(KN-103)을 통째로 폐기하고 AI가 검색 키워드를 한/영/사용자언어 3개로 직접 생성하는 구조로 전환
- 관리자 배너 동시 활성화 시 중복 활성 배너가 생기는 경합 조건 발견 → 낙관적 락은 서로 다른 row 충돌은 못 잡는다고 판단해 `is_active=true` 부분 유니크 인덱스로 DB 레벨에서 "활성 배너 최대 1개" 제약을 강제
- 대댓글 멘션 하드 삭제가 조용히 무시되는 버그를 영속성 컨텍스트 상태 추적 끝에 원인 특정 — 부모 컬렉션이 이미 로드된 상태에서 `cascade+orphanRemoval`이 delete를 취소하는 것이었고, 벌크 UPDATE로 참조를 먼저 끊는 방식으로 해결
- Gemini→GPT-4o 마이그레이션 중 단색 테스트 이미지로는 통과했던 스키마가 실제 사진에서 `InvalidDefinitionException`으로 깨지는 걸 발견 — `@Builder`가 no-args 생성자를 억제해서 생긴 문제로, 실전 데이터로 재검증하지 않았으면 배포 후 전체 이미지 분석이 실패했을 결함
- 카메라로 인식한 콘텐츠에 큐레이션을 연결하는 기능에서 큐레이션을 게시글과 같은 DTO로 응답했다가 제목·썸네일이 빈 값으로 나가는 버그 발생 — 같은 테이블에서 나온다는 것과 같은 구조로 담을 수 있다는 건 다른 문제임을 확인하고 전용 DTO로 분리
- 인증 도메인 검증 강화 배포 시 프론트가 아직 신형 값을 안 보내는 상태에서 백엔드가 먼저 구형 값을 막아 신규가입 500 오류 발생 → 스키마 변경은 프론트 배포 확산 시점을 먼저 확인한 뒤 강화하는 순서를 팀 규칙으로 문서화

[![Repo](https://img.shields.io/badge/GitHub-koin__server-181717?style=flat-square&logo=github)](https://github.com/koin-kr/koin_server)

---

## 📫 Contact

- Email:
- Blog:
- Notion Portfolio:

---

<!-- ⭐ From [지민's GitHub](https://github.com/yourusername) -->
