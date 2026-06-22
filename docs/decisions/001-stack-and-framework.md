# 001. Stack and Framework Decision

## Status

Accepted.

## Context

이 프로젝트는 웹 서버와 기업형 웹 서비스 운영 지식을 학습하기 위한 프로젝트다.

사용자는 Electron 프로젝트 경험이 있고 React, Node, Python, Go, Rust, Java 등 언어와 클라이언트 애플리케이션 경험은 넓지만, 전통적인 웹 서버와 운영 도메인 경험을 보완하고 싶어 한다.

학습하고 싶은 주제는 대규모 트래픽 대비, 보안, SEO, 데이터베이스, 배포, 관측성, 기업형 요구사항 등이다. 따라서 프레임워크의 편의 기능을 빠르게 소비하는 것보다, 웹 서비스가 내부적으로 어떻게 동작하고 어떤 운영 문제가 생기는지 직접 관찰하는 것이 중요하다.

## Decision

초기 스택은 다음과 같이 결정한다.

```txt
Browser
  -> React Router Framework Mode SSR/BFF server
      -> Go API server
          -> PostgreSQL
```

- Frontend SSR/BFF: React Router Framework Mode
- Backend API: Go
- Database: PostgreSQL
- Local infra: Docker Compose
- Cache/Queue: 필요 챕터에서 Redis 추가
- Reverse proxy: 필요 챕터에서 Caddy 또는 Nginx 추가
- Cloud: 로컬 학습 이후 배포 챕터에서 결정

## Why React Router Framework Mode

최종적으로 Next.js로 넘어갈 가능성이 크기 때문에 React 기반 SSR 프레임워크가 유리하다.

React Router Framework Mode는 Remix v1/v2가 제공하던 서버 렌더링, route module, loader/action, form mutation, headers/cookies, error boundary 흐름을 React Router 쪽으로 흡수한 안정적인 선택지다.

이 선택은 Next.js App Router로 넘어갈 때 다음 개념 전이를 기대할 수 있다.

```txt
React Router loader/action  -> Next Server Component data fetching, Server Action, Route Handler 비교
React Router route module   -> Next app route segment 비교
Node SSR/BFF server         -> Next server runtime 이해
headers/cookies 직접 제어   -> Next headers(), cookies() 의미 이해
```

## Why Not SvelteKit

SvelteKit은 좋은 SSR 프레임워크이고 라우팅, SSR, endpoint, adapter 개념도 명확하다.

하지만 Svelte의 컴포넌트 모델과 문법은 React/Next와 꽤 다르다. 이 프로젝트의 목표는 Svelte를 익히는 것이 아니라 웹 서버 도메인 지식을 보완하는 것이므로, Svelte 문법과 반응성 모델을 새로 익히는 시간은 비용이 될 수 있다.

따라서 SvelteKit은 이번 프로젝트의 1차 선택에서 제외한다.

## Why Not Next.js First

Next.js는 최종 목적지에 가까운 프레임워크일 수 있다.

하지만 처음부터 Next.js로 시작하면 caching, routing, server action, metadata, image optimization, deployment integration 같은 많은 주제가 프레임워크의 추상화 아래로 들어갈 수 있다. 이 프로젝트에서는 먼저 HTTP, SSR, BFF, headers, cookies, cache, auth, DB, deployment의 원리를 직접 관찰하는 것이 중요하다.

따라서 초반에는 React Router Framework Mode로 시작하고, 후반부에 같은 기능 일부를 Next.js App Router로 포팅하거나 비교한다.

## Remix Naming Clarification

문서와 코드에서는 가능한 한 `Remix` 대신 `React Router Framework Mode`라고 부른다.

현재 맥락에서 기존 Remix v1/v2의 React 기반 SSR 프레임워크 후속 경로는 React Router v7/v8 Framework Mode다. 반면 Remix 3는 이름은 Remix지만 React 기반 후속작이 아니라 새로운 방향의 풀스택 JavaScript 프레임워크이며, 현재는 beta 성격이 강하다.

따라서 이 프로젝트에서는 Remix 3를 사용하지 않는다.

## Learning Rule

챕터의 핵심 주제는 프레임워크 내장 기능이나 외부 SaaS로 먼저 해결하지 않는다.

예시:

- 인증: auth provider 이전에 password hashing, session cookie, CSRF, session rotation 직접 구현
- 캐시: 프레임워크 cache API 이전에 `Cache-Control`, `ETag`, `If-None-Match` 직접 구현
- SEO: SEO helper 이전에 title, meta, canonical, sitemap, robots 직접 구성
- 파일 업로드: SaaS storage SDK 이전에 MIME 검증, size limit, signed URL 정책 직접 설계
- 운영: managed platform만 쓰기 전에 Docker, reverse proxy, health check, graceful shutdown 직접 구성

프레임워크는 학습 주제를 숨기는 도구가 아니라 관찰 가능한 실험 표면으로 사용한다.
