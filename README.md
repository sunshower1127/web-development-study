# Web Development Study

웹 서버와 기업형 웹 서비스 도메인 지식을 보완하기 위한 학습 프로젝트다.

이 프로젝트의 목표는 프레임워크 사용법 자체를 익히는 것이 아니라, 실제 웹 서비스를 운영할 때 필요한 서버, 보안, SEO, 성능, 배포, 관측성, 데이터베이스 지식을 작은 서비스에 단계적으로 붙여가며 이해하는 것이다.

## 방향

하나의 서비스를 계속 키우는 방식으로 진행한다.

초기 서비스 모델은 `public knowledge base + admin CMS`로 둔다. 공개 페이지는 SEO와 SSR 학습 표면이 되고, 관리자 영역은 인증, 권한, 보안, 데이터 수정, 감사 로그 같은 기업형 요구사항을 붙이기 좋다.

## 기본 구조

```txt
Browser
  -> Node SSR/BFF server
      -> Go API server
          -> PostgreSQL
```

프론트의 가까운 서버는 SSR과 BFF 역할을 맡고, 먼 서버는 실제 데이터와 도메인 로직을 다루는 Go API 서버로 둔다.

## 선택한 스택

- Frontend SSR/BFF: React Router Framework Mode
- Backend API: Go
- Database: PostgreSQL
- Local infra: Docker Compose
- Cache/Queue: 이후 챕터에서 Redis 추가
- Reverse proxy: 이후 챕터에서 Caddy 또는 Nginx 추가
- Cloud: 로컬에서 충분히 학습한 뒤 마지막 단계에서 배포

## 선택 이유

React Router Framework Mode는 기존 Remix v1/v2의 React 기반 SSR 프레임워크 역할을 이어받은 안정적인 선택지다. React/JSX 기반이므로 최종적으로 Next.js로 넘어갈 때 컴포넌트와 SSR/BFF 개념 전이가 쉽다.

SvelteKit은 좋은 SSR 프레임워크지만, Svelte 컴포넌트 모델과 문법을 따로 익히는 비용이 있다. 이 프로젝트의 목표가 Svelte 학습이 아니라 웹 서버 도메인 지식 보완이므로 우선순위에서 제외한다.

Next.js는 최종 목적지일 가능성이 높지만, 처음부터 Next.js로 시작하면 프레임워크가 많은 문제를 감싸버릴 수 있다. 먼저 React Router Framework Mode로 HTTP, loader/action, headers, cookies, SSR, BFF 흐름을 더 직접적으로 관찰하고, 후반부에 Next.js App Router와 비교한다.

## 학습 원칙

어떤 챕터의 핵심 주제는 프레임워크 내장 기능이나 외부 SaaS로 먼저 해결하지 않는다.

예를 들어 인증을 다루는 챕터에서는 auth provider부터 붙이지 않고, password hashing, session cookie, CSRF, session rotation을 직접 구현하고 관찰한다. 캐시 챕터에서는 프레임워크 캐시 API보다 HTTP `Cache-Control`, `ETag`, `If-None-Match`를 먼저 다룬다.

프레임워크는 학습을 숨기는 도구가 아니라, 브라우저와 서버 사이에서 관찰 가능한 실험 표면이어야 한다.

## 문서

- [기술 선택 결정](/Users/sunwookim/Projects/web-development-study/docs/decisions/001-stack-and-framework.md)
- [학습 로드맵](/Users/sunwookim/Projects/web-development-study/docs/chapters/00-roadmap.md)
- [마일스톤](/Users/sunwookim/Projects/web-development-study/docs/milestones.md)
