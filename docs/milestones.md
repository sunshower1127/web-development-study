# Milestones

이 문서는 로드맵을 실행 가능한 단위로 나눈다.

각 마일스톤은 완성된 기능보다 학습 주제의 관찰 가능성을 우선한다. 기능이 작더라도 HTTP, DB, 보안, SSR, 운영 관점에서 무엇이 일어나는지 설명하고 검증할 수 있으면 완료로 본다.

## M0. Project Foundation

목표: 프로젝트가 학습과 실험을 반복할 수 있는 기본 구조를 갖춘다.

산출물:

- monorepo 디렉터리 구조
- Go API 서버 골격
- React Router Framework Mode 앱 골격
- Docker Compose 기본 파일
- 개발용 환경 변수 예시
- 기본 실행 명령 문서화

완료 기준:

- 로컬에서 프론트 서버와 Go 서버를 각각 실행할 수 있다.
- Go 서버의 `/healthz`가 정상 응답한다.
- 프론트에서 Go 서버 health check 결과를 확인하는 페이지가 있다.
- README에 실행 순서가 적혀 있다.

## M1. Go HTTP Server Basics

목표: 프레임워크 뒤에 숨지 않고 Go HTTP 서버의 기본 동작을 직접 관찰한다.

산출물:

- routing
- middleware chain
- request id
- structured access log
- timeout 설정
- body size limit
- graceful shutdown
- health check와 readiness check

완료 기준:

- 요청마다 request id가 생성되고 응답 헤더와 로그에 남는다.
- timeout과 body size limit이 실제로 동작하는 재현 절차가 있다.
- 서버 종료 시 in-flight request를 고려한 graceful shutdown을 설명할 수 있다.

## M2. PostgreSQL Foundation

목표: 콘텐츠 서비스에 필요한 최소 데이터 모델과 DB 운영 기본기를 만든다.

산출물:

- PostgreSQL Docker Compose 구성
- migration 도구 선택과 초기 migration
- article, author, admin user 초안 schema
- seed data
- connection pool 설정
- transaction 예제
- pagination API

완료 기준:

- 빈 DB에서 migration과 seed를 실행해 같은 상태를 재현할 수 있다.
- article 목록과 상세 API가 DB에서 데이터를 읽는다.
- pagination이 offset 또는 cursor 중 하나의 명시적 정책으로 구현되어 있다.
- transaction이 필요한 쓰기 작업이 하나 이상 있다.

## M3. SSR/BFF First Slice

목표: 가까운 Node SSR/BFF 서버와 먼 Go API 서버의 책임 경계를 만든다.

산출물:

- React Router Framework Mode 기본 라우트
- 공개 article 목록 페이지
- 공개 article 상세 페이지
- loader에서 Go API 호출
- 에러 경계
- BFF에서 Go API base URL 관리

완료 기준:

- 브라우저는 Go API를 직접 호출하지 않고 Node SSR 서버를 통해 화면을 받는다.
- article 상세 페이지의 HTML에 서버에서 렌더링된 본문이 포함된다.
- Go API 장애 시 프론트의 에러 경계가 동작한다.
- SSR/BFF와 Go API의 책임 경계가 문서화되어 있다.

## M4. Admin Authentication

목표: auth provider 없이 관리자 인증의 핵심 요소를 직접 구현한다.

산출물:

- admin login/logout
- password hashing
- session cookie
- session storage
- HttpOnly, SameSite, Secure 정책
- CSRF token
- session rotation
- 관리자 보호 라우트

완료 기준:

- 로그인 전에는 관리자 페이지에 접근할 수 없다.
- 로그인 성공 시 session cookie가 발급된다.
- CSRF token 없이 mutation 요청이 실패한다.
- session rotation이 언제 일어나는지 설명되어 있다.

## M5. Admin CMS Slice

목표: 실제 데이터를 수정하는 관리자 기능을 만들고 validation, transaction, 권한 경계를 다룬다.

산출물:

- article 생성
- article 수정
- article 게시/비공개 전환
- server-side validation
- optimistic UI를 쓰지 않는 기본 form flow
- audit log 초안

완료 기준:

- 관리자는 article을 생성하고 공개 페이지에서 확인할 수 있다.
- validation 실패가 HTTP status와 field error로 표현된다.
- 데이터 변경은 audit log에 남는다.
- mutation 경로에서 인증과 CSRF 검증이 모두 적용된다.

## M6. Security Hardening

목표: 웹 보안 기본 주제를 실제 취약 지점과 방어 코드로 연결한다.

산출물:

- XSS 방어 정책
- SQL injection 방어 확인
- CORS 정책
- CSP 기본값
- rate limit
- secure error response
- secret 관리 규칙

완료 기준:

- 악성 script 입력이 공개 페이지에서 실행되지 않는다.
- SQL injection 시도가 parameterized query로 방어된다.
- 허용되지 않은 origin의 요청 정책이 명확하다.
- rate limit 초과 시 일관된 에러 응답을 반환한다.

## M7. SEO and Public Web

목표: 검색 엔진과 공유 미리보기에 필요한 공개 웹 표면을 직접 구성한다.

산출물:

- title과 meta description
- canonical URL
- Open Graph
- structured data
- sitemap.xml
- robots.txt
- redirect 정책
- 404 정책

완료 기준:

- article 상세 HTML에서 주요 SEO 메타데이터를 확인할 수 있다.
- sitemap이 공개 article 기준으로 생성된다.
- 비공개 article은 sitemap에 포함되지 않는다.
- canonical, redirect, 404 정책이 문서화되어 있다.

## M8. Cache and Traffic

목표: 대규모 트래픽 대비의 첫 단계로 HTTP cache와 서버 cache를 직접 실험한다.

산출물:

- Cache-Control 정책
- ETag
- If-None-Match 처리
- Redis cache
- DB index 튜닝
- load test script
- timeout budget
- connection pool 튜닝

완료 기준:

- 조건부 요청에서 `304 Not Modified`가 반환된다.
- 캐시 hit/miss를 로그나 metric으로 확인할 수 있다.
- load test 전후 병목 지점이 기록되어 있다.
- DB index 추가 전후 쿼리 계획 차이를 설명할 수 있다.

## M9. Files and Images

목표: 파일 업로드를 보안, 저장소, 공개 접근 정책과 함께 다룬다.

산출물:

- image upload
- MIME validation
- extension validation
- file size limit
- image resize
- public/private asset policy
- signed URL 개념 실험
- object storage 대체 전략 문서

완료 기준:

- 허용되지 않은 파일 타입 업로드가 거부된다.
- 원본 파일과 공개용 변환 파일의 책임이 분리된다.
- 공개 asset URL 정책이 문서화되어 있다.
- storage를 로컬에서 object storage로 바꿀 때의 변경 지점이 정리되어 있다.

## M10. Observability

목표: 운영 중 문제를 추적할 수 있도록 로그, metric, trace의 최소 기반을 만든다.

산출물:

- structured logging
- request id propagation
- access log
- application metrics
- slow query logging
- error reporting hook
- audit log 조회 화면

완료 기준:

- SSR/BFF 요청과 Go API 요청을 같은 request id로 연결해 볼 수 있다.
- 주요 endpoint의 latency와 error count를 확인할 수 있다.
- slow query가 재현되고 로그에 남는다.
- 관리자 작업 이력을 조회할 수 있다.

## M11. Deployment and Operations

목표: 로컬 개발 앱을 운영 가능한 형태에 가깝게 패키징하고 배포 절차를 이해한다.

산출물:

- production Docker image
- production-like Docker Compose
- reverse proxy
- TLS 설정 실험
- environment variable policy
- migration on deploy
- backup/restore
- rollback 절차

완료 기준:

- clean machine 가정에서 Docker Compose로 서비스를 띄울 수 있다.
- reverse proxy 뒤에서 SSR/BFF와 Go API가 동작한다.
- DB backup과 restore를 실제로 수행한 기록이 있다.
- 배포 실패 시 rollback 절차가 문서화되어 있다.

## M12. Enterprise Features

목표: 기업형 제품에서 자주 등장하는 확장 요구사항을 작은 범위로 실험한다.

산출물:

- RBAC
- multi-tenant data model
- feature flag
- background job
- queue
- webhook
- idempotency key
- API versioning

완료 기준:

- 역할별 관리자 권한 차이가 실제 동작으로 드러난다.
- tenant 경계가 DB query와 API에서 모두 보장된다.
- 중복 webhook 요청이 idempotency key로 처리된다.
- background job 실패와 재시도 정책이 기록된다.

## M13. Next.js Comparison

목표: 학습한 SSR/BFF 개념을 Next.js App Router와 비교한다.

산출물:

- 일부 공개 페이지 Next.js App Router 포팅
- loader/action과 Server Component, Server Action, Route Handler 비교
- cache 동작 비교
- metadata 처리 비교
- deployment assumption 비교

완료 기준:

- 같은 article 상세 페이지가 React Router 버전과 Next.js 버전으로 비교된다.
- Next.js가 숨기는 부분과 직접 제어하기 쉬운 부분이 정리되어 있다.
- 이후 Next.js를 주력으로 사용할 때 가져갈 원칙이 문서화되어 있다.

## Suggested Order

처음에는 M0부터 M5까지를 하나의 MVP로 본다.

M0-M5가 끝나면 공개 article을 SSR로 보여주고, 관리자가 로그인해서 article을 만들고 수정할 수 있다. 그 다음 M6-M10에서 보안, SEO, 성능, 파일, 관측성을 붙이고, M11-M13에서 운영과 확장, Next.js 비교로 넘어간다.
