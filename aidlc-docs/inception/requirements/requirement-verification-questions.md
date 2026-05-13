# Requirements Verification Questions

아래 질문에 대해 [Answer]: 태그 뒤에 선택지 문자를 입력해 주세요.

---

## Question 1
백엔드 서버 기술 스택으로 무엇을 사용하시겠습니까?

A) Node.js + Express (JavaScript/TypeScript)
B) Python + FastAPI
C) Java + Spring Boot
D) Go (Gin/Echo)
X) Other (please describe after [Answer]: tag below)

[Answer]: 니가 추천해.

## Question 2
프론트엔드 기술 스택으로 무엇을 사용하시겠습니까?

A) React (TypeScript)
B) Vue.js (TypeScript)
C) Next.js (React 기반 풀스택 프레임워크)
D) Svelte/SvelteKit
X) Other (please describe after [Answer]: tag below)

[Answer]: 니가 추천해.

## Question 3
데이터베이스로 무엇을 사용하시겠습니까?

A) PostgreSQL (관계형)
B) MySQL (관계형)
C) MongoDB (NoSQL Document)
D) DynamoDB (AWS NoSQL)
X) Other (please describe after [Answer]: tag below)

[Answer]: 제일 저렴한 걸로.

## Question 4
배포 환경은 어디를 대상으로 하시겠습니까?

A) AWS (EC2, ECS, Lambda 등)
B) 로컬 서버 / On-premises
C) Docker 기반 (배포 환경 미정, 컨테이너화만 우선)
D) Vercel/Railway 등 PaaS 서비스
X) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 5
메뉴 이미지 저장 방식은 어떻게 하시겠습니까?

A) 외부 URL 링크만 사용 (이미지 호스팅은 별도 관리)
B) AWS S3 등 클라우드 스토리지에 업로드
C) 서버 로컬 파일 시스템 저장
X) Other (please describe after [Answer]: tag below)

[Answer]: C

## Question 6
예상 동시 접속자 수(매장 규모)는 어느 정도입니까?

A) 소규모 (1개 매장, 테이블 10개 이하)
B) 중규모 (1개 매장, 테이블 10~30개)
C) 대규모 (다수 매장 지원, 테이블 30개 이상)
X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 7
고객용 인터페이스와 관리자용 인터페이스를 어떻게 구성하시겠습니까?

A) 하나의 프론트엔드 앱에서 라우팅으로 분리
B) 별도의 프론트엔드 앱 2개 (고객용 / 관리자용)
C) 고객용은 별도 앱, 관리자용은 백엔드에 내장
X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 8
매장(store) 운영 모델은 어떻게 되나요?

A) 단일 매장 전용 시스템 (1개 매장만 지원)
B) 멀티테넌트 (여러 매장이 하나의 시스템을 공유, 각 매장 데이터 분리)
X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 9: Security Extensions
이 프로젝트에 보안 확장 규칙을 적용하시겠습니까?

A) Yes — 모든 SECURITY 규칙을 blocking constraint로 적용 (프로덕션 수준 애플리케이션에 권장)
B) No — 모든 SECURITY 규칙 건너뛰기 (PoC, 프로토타입, 실험적 프로젝트에 적합)
X) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 10: Property-Based Testing Extension
이 프로젝트에 속성 기반 테스트(Property-Based Testing) 규칙을 적용하시겠습니까?

A) Yes — 모든 PBT 규칙을 blocking constraint로 적용 (비즈니스 로직, 데이터 변환, 직렬화, 상태 관리가 있는 프로젝트에 권장)
B) Partial — 순수 함수와 직렬화 라운드트립에만 PBT 규칙 적용 (알고리즘 복잡도가 제한적인 프로젝트에 적합)
C) No — 모든 PBT 규칙 건너뛰기 (단순 CRUD, UI 전용 프로젝트, 비즈니스 로직이 거의 없는 통합 레이어에 적합)
X) Other (please describe after [Answer]: tag below)

[Answer]: 추천해줘.
