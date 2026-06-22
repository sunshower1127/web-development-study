# 00. Roadmap

## Product Shape

초기 제품 형태는 `public knowledge base + admin CMS`다.

공개 영역은 SEO, SSR, cache, routing, metadata, sitemap, robots, canonical URL을 학습하기 좋다. 관리자 영역은 인증, 권한, 보안, 데이터 수정, 감사 로그, 파일 업로드, 운영 기능을 붙이기 좋다.

## Chapter 1. HTTP Server Basics

- Go HTTP server
- routing
- middleware
- request/response lifecycle
- headers
- cookies
- timeout
- body size limit
- graceful shutdown
- health check

## Chapter 2. PostgreSQL and Data Modeling

- Docker Compose PostgreSQL
- connection pool
- migration
- schema design
- transaction
- index
- pagination
- N+1 query problem
- seed data

## Chapter 3. SSR and BFF

- React Router Framework Mode setup
- Node SSR server
- route module
- loader/action
- form submit
- redirect
- error boundary
- SSR page calling Go API
- BFF responsibility boundary

## Chapter 4. Authentication and Sessions

- password hashing
- login/logout
- session cookie
- HttpOnly
- SameSite
- Secure
- CSRF token
- session rotation
- admin authorization

## Chapter 5. Web Security Basics

- XSS
- SQL injection
- CSRF
- CORS
- CSP
- rate limit
- request body validation
- secret management
- secure error responses

## Chapter 6. SEO and Public Pages

- server-rendered public article page
- title/meta description
- canonical URL
- Open Graph
- structured data
- sitemap.xml
- robots.txt
- redirects
- 404 policy

## Chapter 7. Performance and Traffic

- cache-control
- ETag
- conditional request
- Redis cache
- DB index tuning
- slow query logging
- load testing
- connection pool tuning
- timeout budget
- backpressure

## Chapter 8. Files and Images

- file upload
- MIME validation
- extension validation
- size limit
- image resize
- public/private asset policy
- signed URL concept
- object storage comparison

## Chapter 9. Observability

- structured logging
- request id
- access log
- metrics
- tracing concept
- error reporting
- audit log
- admin activity log

## Chapter 10. Deployment and Operations

- production Docker image
- Docker Compose production simulation
- reverse proxy
- TLS
- environment variables
- migration on deploy
- backup
- restore
- zero-downtime deployment concept
- rollback

## Chapter 11. Enterprise Features

- RBAC
- multi-tenant data model
- audit log hardening
- feature flag
- background job
- queue
- webhook
- idempotency key
- API versioning

## Chapter 12. Next.js Comparison

- port selected pages to Next.js App Router
- compare loader/action with Server Components, Server Actions, Route Handlers
- compare cache behavior
- compare metadata handling
- compare deployment assumptions
- document what Next.js hides and what it makes easier
