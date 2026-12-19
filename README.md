# 김지민 · Backend / AI Product Engineer

**답을 검증하는 개발자**입니다.

문제를 발견하면 원인을 가설로 세우고, 측정과 재현으로 검증한 뒤 고칩니다.  
Spring Boot 백엔드와 AI 기능을 실제 서비스에 연결하고, 동시성·검색·배포 과정에서 생기는 문제를 끝까지 추적합니다.

- 서울과학기술대학교 컴퓨터공학과 4학년
- 2026년 하반기 백엔드·AI 제품 엔지니어 채용 준비 중
- 관심 분야: PostgreSQL 동시성·검색, LLM 도구 호출, 에이전트 평가와 비용 측정

## Selected Work

### KOIN — 외국인 커뮤니티 서비스

스타트업 단계 실서비스의 백엔드 개발에 참여하고 있습니다. 약 9인 백엔드 팀에서 인증 도메인, 동시성 제어, 한·영 검색, 카메라 기반 AI 콘텐츠 연동을 담당했습니다.

- 한국어↔영어 교차 검색을 `pg_trgm`과 `tsvector`로 실측 비교해, 번역 API 중심 계획을 폐기하고 AI가 한·영·사용자 언어로 검색 키워드를 생성하는 구조로 전환
- 관리자 배너 동시 활성화 경합을 발견하고, 서로 다른 row의 충돌은 낙관적 락으로 막을 수 없다고 판단해 `is_active = true` 부분 유니크 인덱스로 DB 레벨 제약 적용
- 대댓글 멘션 하드 삭제가 무시되는 문제를 영속성 컨텍스트 상태 추적으로 특정하고, 벌크 UPDATE로 참조를 먼저 끊는 방식으로 해결
- Gemini에서 GPT-4o로 마이그레이션하며 실제 사진에서만 드러나는 스키마 결함을 발견하고 실전 데이터로 재검증
- 인증 스키마 강화 배포에서 프론트 확산 시점보다 백엔드 검증이 먼저 적용돼 발생한 가입 오류를 분석하고, 배포 순서를 팀 규칙으로 문서화

> 협업 레포는 비공개라 코드 링크 대신 담당 범위와 검증 결과를 중심으로 정리했습니다.

### [cafun](https://github.com/NIsik419/projectwithspring) — ABSA 기반 카페 추천 서비스

2인 캡스톤 프로젝트입니다. 성수동 카페 304곳의 리뷰를 DualHeadBERT 기반 ABSA 모델로 분석해 aspect 기반 추천을 제공합니다. 백엔드 아키텍처, ML 모델 학습, Next.js 프론트엔드를 담당했습니다.

- NestJS + 헥사고날 구조에서 Spring Boot + 모듈러 모놀리스 + 클린 아키텍처로 마이그레이션
- PostgreSQL, Flyway, Spring Security + JWT, TestContainers 적용
- `pg_trgm similarity()`가 GIN 인덱스를 타지 못하는 구조를 확인하고 `%` 연산자로 전환
- `ConcurrentHashMap` 순회 순서의 비결정성을 cafe ID 보조 정렬 키로 해결
- `@TransactionalEventListener(AFTER_COMMIT)`로 커밋 전 캐시 갱신에 따른 stale read 방지
- 클래스 불균형 상황에서 `val_loss` 대신 negative F1을 early stopping 기준으로 사용
- 추천 API를 k6로 측정해 50 VU, 30초 기준 337 req/s, p95 70ms, 에러율 0% 확인

### [book-club-game](https://github.com/NIsik419/book-club-game) — Live2D 기반 책 동아리 게임

책을 읽고 등록하면 장르 점수가 쌓이고, 담당 부원이 동아리에 합류하는 수집형 웹앱을 만들고 있습니다.

- Spring Boot, Spring Security + JWT, JPA, PostgreSQL
- React, Vite, TypeScript, PWA
- Live2D 캐릭터와 로비·해금 CG를 연결하는 게임 구조 설계 중

### [seoul-tourist](https://github.com/NIsik419/seoul-tourist) — KOIN 홍보용 3D 웹 투어

홍대와 경복궁을 브라우저에서 걸어보며 KOIN의 번역·스캔·정산 기능을 체험하는 싱글플레이 웹 투어입니다.

- TypeScript 기반 3D 웹 체험
- 상품·영수증·메뉴 스캔, 직원에게 물어볼 말 카드, 사진 촬영 등 실제 사용 흐름을 게임 형태로 구성
- 모바일 브라우저 조작과 지역별 투어 구성 구현

## Collaboration

- **KOIN** · 약 9인 백엔드 팀 · 인증, 동시성, 검색, 카메라 AI 연동 담당
- **cafun** · 2인 팀 · 백엔드 아키텍처, ABSA 모델, 프론트엔드 담당

협업 프로젝트에서는 맡은 기능을 구현하는 데서 끝내지 않고, 실패 조건을 재현하고 팀이 재사용할 수 있는 규칙과 문서로 남기는 것을 중요하게 생각합니다.

## Tech Stack

**Backend**  
Java · Spring Boot · NestJS · PostgreSQL · Flyway · Spring Security

**AI / Data**  
Python · PyTorch · DualHeadBERT · LLM API 연동 · ABSA

**Infra / Frontend**  
Docker · AWS · TypeScript · Next.js · React

## Currently Building

- Python AI 서빙 포트폴리오: FastAPI, 스트리밍, tool calling, MCP, 비용 기록, 모델 폴백, 평가
- Live2D 기반 책 동아리 게임
- Spring Boot와 PostgreSQL의 동시성·트랜잭션·검색 최적화 실험
