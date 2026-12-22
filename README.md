# NextUp

Plataforma SaaS **Multi-Tenant** de **Filas Virtuais em Tempo Real** e **Agendamentos de Alta Concorrência** para barbearias, clínicas e restaurantes.

## Stack

- **Backend:** Java 21 + Spring Boot 3 (Maven), Spring Security (JWT), Spring Data JPA, Spring WebSocket (STOMP), Flyway
- **Banco & Cache:** PostgreSQL 16 + Redis 7 (Distributed Lock com Redisson)
- **Frontend:** Next.js (App Router + TypeScript + Tailwind CSS + STOMP Client)
- **Infra & Build:** Docker + Docker Compose (`docker compose up --build` sobe toda a stack)
- **Testes & CI:** JUnit 5 + Testcontainers + GitHub Actions

## Documentação

- Arquitetura, diagramas, modelagem ERD, contratos REST/STOMP e design UI/UX: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

## Estrutura do Monorepo

```text
NextUp/
├── .github/workflows/          # CI (GitHub Actions)
├── docs/ARCHITECTURE.md        # Arquitetura & Design de Produto
├── backend/                    # Monólito Modular (Java 21 + Spring Boot 3)
│   └── src/main/java/com/nextup/
│       ├── shared/             # config, exception (RFC 7807), tenant (TenantContext)
│       ├── tenant/             # controller, service, repository, domain, dto
│       ├── auth/               # controller, service, repository, domain, dto, security
│       ├── catalog/            # controller, service, repository, domain, dto
│       ├── queue/              # controller, service, repository, domain, dto, websocket
│       └── appointment/        # controller, service, repository, domain, dto, lock
└── frontend/                   # Next.js (App Router + Tailwind)
    └── src/
        ├── app/b/[slug]/       # Área pública mobile-first (fila ao vivo + agendamento)
        ├── app/admin/          # Painel do estabelecimento (fila, agenda, serviços, QR)
        ├── components/         # ui, public, admin
        ├── hooks/
        ├── lib/                # api, ws
        └── types/
```
