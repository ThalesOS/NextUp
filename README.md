# NextUp

Plataforma SaaS **Multi-Tenant** de **Filas Virtuais em Tempo Real** e **Agendamentos de Alta Concorrência** para barbearias, clínicas e restaurantes.

## Stack

- **Backend:** Java 21 + Spring Boot 3 (Maven), Spring Security (JWT), Spring Data JPA, Spring WebSocket (STOMP), Flyway
- **Banco & Cache:** PostgreSQL 16 + Redis 7 (Distributed Lock com Redisson)
- **E-mail Dev:** Mailpit (SMTP + Web UI local)
- **Frontend:** Next.js (App Router + TypeScript + Tailwind CSS + STOMP Client)
- **Infra & Build:** Docker + Docker Compose (`docker compose up --build` sobe toda a stack)
- **Testes & CI:** JUnit 5 + Testcontainers + GitHub Actions

## Documentação

- Arquitetura, diagramas, modelagem ERD, contratos REST/STOMP e design UI/UX: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

---

## Como Rodar

### Pré-requisitos

- **Docker** (Docker Desktop no Windows/macOS ou Docker Engine + Compose v2 no Linux)

> Não é necessário instalar Java, Maven ou Node.js na máquina para rodar a stack completa via Docker.

### 1. Configurar variáveis de ambiente

Copie o arquivo de exemplo para `.env` na raiz do repositório:

```bash
cp .env.example .env
```

No PowerShell (Windows):

```powershell
Copy-Item .env.example .env
```

### 2. Subir toda a stack em 1 comando

```bash
docker compose up --build
```

Para rodar em segundo plano (detached):

```bash
docker compose up --build -d
```

### 3. Modo Desenvolvimento Local (Híbrido)

Se quiser rodar **Backend** (na IDE / `mvn spring-boot:run`) e **Frontend** (`npm run dev`) com hot-reload localmente, suba apenas a infraestrutura:

```bash
docker compose up -d postgres redis mailpit
```

Os valores padrão do `.env.example` já apontam `POSTGRES_HOST`, `REDIS_HOST` e `MAIL_HOST` para `localhost`, enquanto o `docker-compose.yml` injeta automaticamente os nomes dos containers (`postgres`, `redis`, `mailpit`) quando o backend roda via Docker.

---

## Serviços, Portas e URLs Úteis

| Serviço | Container | Porta Local | URL / Acesso |
| :--- | :--- | :--- | :--- |
| **Frontend (Next.js)** | `nextup-frontend` | `3000` | http://localhost:3000 |
| **Backend (Spring Boot)** | `nextup-backend` | `8080` | http://localhost:8080 |
| **Swagger / OpenAPI** | `nextup-backend` | `8080` | http://localhost:8080/swagger-ui.html |
| **Actuator Health** | `nextup-backend` | `8080` | http://localhost:8080/actuator/health |
| **WebSocket (STOMP)** | `nextup-backend` | `8080` | `ws://localhost:8080/ws` |
| **Mailpit (Web UI)** | `nextup-mailpit` | `8025` | http://localhost:8025 |
| **Mailpit (SMTP)** | `nextup-mailpit` | `1025` | `localhost:1025` |
| **PostgreSQL 16** | `nextup-postgres` | `5432` | `jdbc:postgresql://localhost:5432/nextup` |
| **Redis 7** | `nextup-redis` | `6379` | `redis://localhost:6379` |

---

## Comandos Úteis

```bash
# Validar o docker-compose.yml com o .env atual
docker compose config

# Ver status e healthcheck dos containers
docker compose ps

# Acompanhar logs do backend em tempo real
docker compose logs -f backend

# Derrubar os containers preservando dados do banco e Redis
docker compose down

# Derrubar os containers e limpar volumes (reset completo do banco/Redis)
docker compose down -v
```

---

## Estrutura do Monorepo

```text
NextUp/
├── .github/workflows/          # CI (GitHub Actions)
├── .env.example                # Template de variáveis de ambiente
├── docker-compose.yml          # Orquestração completa da stack (1 comando)
├── docs/ARCHITECTURE.md        # Arquitetura & Design de Produto
├── backend/                    # Monólito Modular (Java 21 + Spring Boot 3)
│   ├── Dockerfile              # Multi-stage: Maven/JDK 21 -> JRE 21 Alpine (non-root)
│   ├── .dockerignore
│   └── src/main/java/com/nextup/
│       ├── shared/             # config, exception (RFC 7807), tenant (TenantContext)
│       ├── tenant/             # controller, service, repository, domain, dto
│       ├── auth/               # controller, service, repository, domain, dto, security
│       ├── catalog/            # controller, service, repository, domain, dto
│       ├── queue/              # controller, service, repository, domain, dto, websocket
│       └── appointment/        # controller, service, repository, domain, dto, lock
└── frontend/                   # Next.js (App Router + Tailwind)
    ├── Dockerfile              # Multi-stage: Node 20 (standalone) -> Node 20 Alpine (non-root)
    ├── .dockerignore
    └── src/
        ├── app/b/[slug]/       # Área pública mobile-first (fila ao vivo + agendamento)
        ├── app/admin/          # Painel do estabelecimento (fila, agenda, serviços, QR)
        ├── components/         # ui, public, admin
        ├── hooks/
        ├── lib/                # api, ws
        └── types/
```
