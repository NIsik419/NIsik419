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
*(팀 프로젝트 · koin-kr organization)*

스타트업 단계 실서비스 백엔드 개발. 인증 도메인 배포, partial unique index 기반 동시성 제어, pg_trgm vs tsvector 검색 실험, 프로필 이미지 기능 개발.

[![Repo](https://img.shields.io/badge/GitHub-koin__web-181717?style=flat-square&logo=github)](https://github.com/koin-kr/koin_server)

---

## 📫 Contact

- Email:
- Blog:
- Notion Portfolio:

---

<!-- ⭐ From [지민's GitHub](https://github.com/yourusername) -->
