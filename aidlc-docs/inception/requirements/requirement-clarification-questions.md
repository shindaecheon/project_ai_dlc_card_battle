# Requirements Clarification Questions

Q1, Q2, Q3, Q10에서 추천을 요청하셨습니다. 프로젝트 특성(소규모 단일 매장, 로컬 배포, 테이블 10개 이하)을 고려한 추천안을 드립니다.

---

## Clarification 1: 백엔드 기술 스택 (Q1 추천)

**추천: Node.js + Express (TypeScript)**

추천 이유:
- SSE(Server-Sent Events) 구현이 자연스러움
- 프론트엔드와 동일 언어(TypeScript)로 개발 효율성 극대화
- 소규모 시스템에 적합한 경량 프레임워크
- npm 생태계로 빠른 개발 가능

이 추천안에 동의하십니까?

A) 동의 — Node.js + Express (TypeScript) 사용
B) 다른 선택 — Python + FastAPI 선호
C) 다른 선택 — Java + Spring Boot 선호
X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Clarification 2: 프론트엔드 기술 스택 (Q2 추천)

**추천: React (TypeScript)**

추천 이유:
- 가장 큰 생태계와 커뮤니티 (문제 해결 용이)
- 컴포넌트 기반 구조로 메뉴 카드, 장바구니 등 UI 구성에 적합
- TypeScript로 타입 안전성 확보
- 단일 앱에서 고객/관리자 라우팅 분리 용이 (React Router)

이 추천안에 동의하십니까?

A) 동의 — React (TypeScript) 사용
B) 다른 선택 — Vue.js (TypeScript) 선호
C) 다른 선택 — Next.js 선호
X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Clarification 3: 데이터베이스 (Q3 - 가장 저렴한 옵션)

**추천: SQLite**

추천 이유:
- 완전 무료 + 별도 서버 프로세스 불필요 (운영비 0원)
- 설치/설정 불필요 — 파일 하나로 동작
- 소규모 단일 매장(테이블 10개 이하)에 충분한 성능
- 로컬 배포 환경에 가장 적합
- 백업 = 파일 복사 한 번

참고: PostgreSQL/MySQL도 무료이지만 별도 DB 서버 프로세스 실행이 필요합니다. SQLite는 애플리케이션에 내장되어 가장 단순하고 저렴합니다.

이 추천안에 동의하십니까?

A) 동의 — SQLite 사용 (가장 단순, 가장 저렴)
B) 다른 선택 — PostgreSQL 선호 (무료이나 별도 서버 필요, 더 강력)
C) 다른 선택 — MySQL 선호 (무료이나 별도 서버 필요)
X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Clarification 4: Property-Based Testing (Q10 추천)

**추천: C) No — PBT 규칙 건너뛰기**

추천 이유:
- 이 프로젝트는 주로 CRUD 기반 주문 관리 시스템
- 복잡한 알고리즘이나 데이터 변환 로직이 제한적
- 소규모 MVP 단계에서 PBT는 과도한 복잡성 추가
- 일반 단위 테스트로 충분히 품질 확보 가능

이 추천안에 동의하십니까?

A) 동의 — PBT 규칙 건너뛰기
B) 다른 선택 — Partial 적용 (순수 함수에만)
X) Other (please describe after [Answer]: tag below)

[Answer]: A
