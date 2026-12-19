# 안녕하세요, 김지민입니다

**Spring Boot 백엔드 개발자**입니다. AI 모델과 LLM 응답을 실제 서비스로 서빙하고 운영하는 일에 관심이 많습니다.

- 서울과학기술대학교 컴퓨터공학과 (2027년 2월 졸업 예정)
- 운영 중인 서비스 KOIN 백엔드 (2026.07~)
- 백엔드 · AI 서빙 · AI 에이전트 신입/인턴 준비 중

---

## Tech Stack

**Backend** Java · Spring Boot · NestJS
**Database / Cache** PostgreSQL · Redis · Flyway
**AI / ML** Python · PyTorch · Gemini API
**Infra / Test** AWS · Docker · GitHub Actions · k6 · Testcontainers

---

## Projects

### KOIN — 외국인 대상 커뮤니티 · 지도 · AI 카메라 서비스 (운영 중)

백엔드 · Spring Boot, JPA, PostgreSQL, Redis, Gemini

- **AI 카메라 후속 질문 데이터 수집:** Gemini 응답 스키마에 사진 대상 이름과 추천 질문 키를 추가해 저장만 하고, 앱 응답은 그대로 뒀습니다. 키는 서버에서 검증하고, 쌓인 응답을 세어 다음 기능 순서를 정하는 근거로 쓰고 있습니다.
- **사용자 차단 끝까지 적용:** API만 있던 차단을 게시글 · 댓글 · 알림 조회에 적용했습니다. 조회 메서드 17개를 하나씩 확인해 빠진 대상을 찾았고, 필터 전 상태로 캐시되던 댓글 Redis 캐시는 버전을 올려 정리했습니다.
- **10개 언어 리뷰 번역:** 처음 조회될 때 번역해 저장합니다. (review, locale) UNIQUE 제약으로 동시 요청에도 행이 하나만 남는 것을 12스레드 통합 테스트(Testcontainers PostgreSQL)로 확인했습니다.
- **측정으로 범위 줄이기:** AI 카메라 결과와 관련 게시물 연결을 pg_trgm 검색만으로 먼저 재 보고(잘못 연결 0건), 계획돼 있던 번역 단계를 범위에서 뺐습니다.
- **참조 무결성 · 동시성:** orphanRemoval 때문에 조용히 취소되던 대댓글 삭제를 bulk UPDATE로 풀었고, 배너 동시 활성화는 부분 유니크 인덱스로 막았습니다.

> KOIN 서버 코드는 회사 비공개 저장소라 코드 링크 대신 맡은 작업과 검증 결과를 중심으로 정리했습니다. 요청하시면 PR 화면을 직접 보여드릴 수 있습니다.

### cafun — 카페 리뷰 측면 감성 분석(ABSA) 추천 서비스

졸업 캡스톤 · 2인 · 모델, 프론트엔드, 검색 · 추천 백엔드 담당

- **NestJS → Spring Boot 이전 (단독):** 모델 추론을 API 서버에서 떼어내 결과를 DB에 미리 계산해 두는 구조로 바꿨고, 스키마는 Flyway로 관리합니다.
- **pg_trgm 인덱스 문제:** similarity() 함수는 GIN 인덱스를 쓸 수 없다는 걸 EXPLAIN으로 확인하고 % 연산자로 바꿨습니다(10,000행 기준 20.2ms → 5.8ms). 짧은 한글 검색어가 빠지는 걸 보고 임계값을 0.3에서 0.2로 낮췄습니다.
- **불균형 데이터에서 모델 고르기:** val_loss가 가장 낮은 모델의 부정 F1이 0.40인 걸 보고 조기 종료 기준을 부정 F1로 바꿔 0.84를 확보했습니다(KLUE-BERT 2헤드 모델).

[Spring Boot 백엔드](https://github.com/NIsik419/projectwithspring) · [모델 학습](https://github.com/2025-2026-Capstone-Design/cafe_learning) · [프론트엔드](https://github.com/2025-2026-Capstone-Design/cafe_front)

### 지금 만드는 것

- [book-club-game](https://github.com/NIsik419/book-club-game) — 책을 읽고 등록하면 장르 담당 부원이 합류하는 Live2D 기반 수집형 웹앱. Spring Boot · PostgreSQL 백엔드와 React · TypeScript PWA로 개발 중입니다.
- [seoul-tourist](https://github.com/NIsik419/seoul-tourist) — KOIN 홍보용 3D 웹 투어. 홍대와 경복궁을 걸으며 번역 · 스캔 · 정산 기능을 체험하는 TypeScript 웹앱입니다.
- Python AI 서빙 포트폴리오 — FastAPI, 스트리밍, tool calling, MCP, 비용 기록, 모델 폴백, 평가를 한 단계씩 만들고 있습니다.

---

## How I Work

Claude Code는 코드 조사와 영향 범위 확인에 씁니다. 맡기기 전에 어디서 멈추고 보고할지 먼저 정하고, 결과는 직접 확인한 뒤 반영합니다. 운영 DB에 닿는 명령은 도구가 실행하지 않게 나눠 둡니다.
