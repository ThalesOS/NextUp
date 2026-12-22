# NextUp — Arquitetura & Design de Produto

Documento de referência técnica e visual para o **NextUp** (SaaS de Filas Virtuais e Agendamentos de Alta Concorrência), estruturado para desenvolvimento em dupla sem conflitos de Git e com padrões de engenharia de produção.

---

## 1. Visão Geral da Arquitetura

Adotaremos um **Monólito Modular (Modular Monolith)** no backend + **SPA/SSR desacoplada** no frontend.

> [!TIP]
> **Por que Monólito Modular e não Microsserviços?**
> Para uma dupla construindo um SaaS em 2–3 semanas, microsserviços trazem latência de rede, deploy complexo e transações distribuídas sem ganho real. O Monólito Modular entrega fronteiras rígidas por domínio (fácil dividir tarefas entre Dev A e Dev B) mantendo simplicidade operacional, ACID no PostgreSQL e deploy único.

```mermaid
flowchart LR
    subgraph Clients["Clientes"]
        Mobile["Cliente Mobile (Sem Login)\n/b/{slug}"]
        Admin["Painel Estabelecimento (JWT)\n/admin"]
    end

    subgraph Frontend["Frontend (Next.js / Angular)"]
        UI["Web App + STOMP Client"]
    end

    subgraph Backend["Backend - Spring Boot 3 (Java 21)"]
        API["REST Controllers + ProblemDetail (RFC 7807)"]
        WS["Spring WebSocket (STOMP Broker)"]
        Sec["Security Filter + TenantContext (ThreadLocal)"]
        ModAuth["Módulo Auth & Tenant"]
        ModCat["Módulo Catalog (Services & Hours)"]
        ModQueue["Módulo Virtual Queue"]
        ModAppt["Módulo Appointments"]
    end

    subgraph Infra["Infraestrutura (Docker Compose)"]
        PG[("PostgreSQL 16\n+ Flyway")]
        Redis[("Redis 7\nDistributed Lock")]
        Mail["Mailpit\n(SMTP Dev)"]
    end

    Mobile --> UI
    Admin --> UI
    UI -- "HTTPS / JSON" --> API
    UI <-- "WS / STOMP\n/topic/tenant/{slug}/queue" --> WS

    API --> Sec
    Sec --> ModAuth
    Sec --> ModCat
    Sec --> ModQueue
    Sec --> ModAppt

    ModQueue --> WS
    ModAuth --> PG
    ModCat --> PG
    ModQueue --> PG
    ModAppt --> PG
    ModAppt -- "Redisson Lock" --> Redis
    ModAppt -- "Confirmação" --> Mail
```

---

## 2. Estrutura do Repositório (Monorepo)

Um único repositório (`ThalesOS/NextUp`) facilita PRs full-stack, versionamento sincronizado de contratos e CI unificado:

```text
NextUp/
├── .github/
│   └── workflows/
│       └── ci.yml                 # Build + JUnit 5 + Testcontainers em todo PR
├── .env.example                   # Variáveis de ambiente padrão (JWT, DB, Redis, URLs)
├── docker-compose.yml             # Stack completa em 1 comando (Postgres, Redis, Mailpit, Backend, Frontend)
├── docs/
│   └── ARCHITECTURE.md            # Este documento versionado no repo
├── backend/                       # Java 21 + Spring Boot 3 (Maven)
│   ├── Dockerfile                 # Multi-stage: Maven/JDK 21 (build) -> JRE 21 Alpine (runtime)
│   ├── .dockerignore
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/com/nextup/
│       │   │   ├── NextUpApplication.java
│       │   │   ├── shared/        # TenantContext, ProblemDetail, Configs (Redis, WS, OpenAPI)
│       │   │   ├── tenant/        # Gestão de estabelecimentos e slug
│       │   │   ├── auth/          # Users, JWT, SecurityFilterChain
│       │   │   ├── catalog/       # Services e BusinessHours
│       │   │   ├── queue/         # Filas, Tickets, máquina de estados, STOMP publisher
│       │   │   └── appointment/   # Slots, agendamentos, Redis Distributed Lock
│       │   └── resources/
│       │       ├── application.yml
│       │       └── db/migration/  # Flyway (V1__init.sql, ...)
│       └── test/                  # Unitários + Integração (Testcontainers) + Stress Test
└── frontend/                      # Next.js (App Router + TypeScript + Tailwind)
    ├── Dockerfile                 # Multi-stage: Node 20 (build standalone) -> Node 20 Alpine (runtime)
    ├── .dockerignore
    └── ...
```

### Regra de Ouro do Monólito Modular (Package-by-Feature)
- Cada módulo (`tenant`, `auth`, `catalog`, `queue`, `appointment`) possui suas próprias subpastas: `controller`, `service`, `repository`, `domain`, `dto`.
- Módulos **não acessam repositórios uns dos outros** — toda comunicação entre módulos acontece via `Service` ou eventos internos do Spring (`ApplicationEventPublisher`).
- **Benefício direto para a dupla:** Dev A trabalha em `auth/`, `tenant/` e `appointment/`; Dev B trabalha em `catalog/` e `queue/`. Quase zero conflito de merge.

---

## 3. Os 3 Pilares de Engenharia

### 3.1. Isolamento Multi-Tenant
Todo dado de negócio pertence a um `tenant_id` (UUID). O isolamento opera em dois fluxos:

1. **Rotas Autenticadas (`/api/admin/**`):**
   - O JWT carrega as claims `sub` (userId), `tenantId` e `role` (`OWNER` ou `ATTENDANT`).
   - Um `OncePerRequestFilter` valida o token e popula `TenantContext.setTenantId(tenantId)` (baseado em `ThreadLocal`).
   - Um bloco `try / finally` **sempre** executa `TenantContext.clear()` ao final da requisição para evitar vazamento entre threads do pool do Tomcat.
   - **Regra absoluta:** o `tenant_id` nunca é aceito via body/query string em endpoints admin.
2. **Rotas Públicas (`/api/public/{slug}/**`):**
   - O cliente não tem login. O backend resolve o `tenant_id` a partir do `{slug}` da URL (ex: `/api/public/barbearia-do-ze/queue/status`), validando se `active = true`.

---

### 3.2. Controle de Concorrência (Anti Double-Booking)

Proteção em **duas camadas** (Application Lock + Database Safety Net):

```mermaid
sequenceDiagram
    participant C1 as Cliente 1 (14:00)
    participant C2 as Cliente 2 (14:00)
    participant API as AppointmentService
    participant Redis as Redis (Redisson)
    participant PG as PostgreSQL

    par Mesmo milissegundo
        C1->>API: POST /appointments (14:00)
        C2->>API: POST /appointments (14:00)
    end

    API->>Redis: tryLock("lock:appt:{tenant}:{attendant}:14:00", wait=0s, lease=5s)
    Redis-->>API: C1 adquire lock (true)
    Redis-->>API: C2 falha no lock (false)
    API-->>C2: 409 Conflict (RFC 7807)

    API->>PG: BEGIN TX + valida disponibilidade + INSERT appointment
    Note over PG: Índice único parcial impede<br/>duplicata mesmo se Redis cair
    PG-->>API: COMMIT OK
    API->>Redis: unlock()
    API-->>C1: 201 Created
```

- **Camada 1 (Redis / Redisson):** Lock distribuído na chave `lock:appt:{tenantId}:{attendantId}:{startTimeEpoch}` com `waitTime = 0` (fail-fast) e `leaseTime = 5s`.
- **Camada 2 (PostgreSQL):** Índice único parcial garantindo unicidade no banco para agendamentos ativos:
  ```sql
  CREATE UNIQUE INDEX uq_active_appointment_slot
  ON appointments (tenant_id, attendant_id, start_time)
  WHERE status IN ('CONFIRMED', 'IN_SERVICE');
  ```
- **Na Fila Virtual (`queue_tickets`):** Uso de `@Version` (Optimistic Locking) para evitar que dois atendentes chamem ou alterem a mesma senha simultaneamente.
- **Prova de Fogo:** Teste de integração com Testcontainers (Postgres + Redis reais) usando `ExecutorService` + `CountDownLatch` disparando **20 threads simultâneas** para o mesmo slot → exatamente **1** retorna `201 Created` e **19** retornam `409 Conflict`.

---

### 3.3. Fila em Tempo Real (WebSockets + STOMP)

- **Handshake:** `/ws` (com fallback SockJS se necessário e CORS configurado).
- **Tópico público por estabelecimento:** `/topic/tenant/{slug}/queue`.
- **Máquina de Estados do Ticket:**

```mermaid
stateDiagram-v2
    [*] --> WAITING: Cliente entra na fila
    WAITING --> CALLED: Atendente chama próximo
    WAITING --> CANCELED: Cliente desiste
    CALLED --> IN_SERVICE: Cliente comparece
    CALLED --> NO_SHOW: Cliente não apareceu
    IN_SERVICE --> COMPLETED: Atendimento finalizado
    COMPLETED --> [*]
    NO_SHOW --> [*]
    CANCELED --> [*]
```

- **Regra de Broadcast:** Sempre que um ticket entra ou muda de estado (ou a fila é pausada/reaberta), o `QueueService` commita a transação (`TransactionSynchronizationManager` / `@TransactionalEventListener(phase = AFTER_COMMIT)`) e só então publica o evento STOMP. Isso evita enviar atualizações de transações que sofreram rollback.
- **Cálculo de ETA:** `pessoas_na_frente * duracao_media_servicos_a_frente` (ou duração do serviço selecionado quando fila única).

---

## 4. Modelagem de Dados (PostgreSQL + Flyway)

Adicionamos `business_hours` à modelagem inicial para que o cálculo de slots disponíveis de agendamento seja dinâmico por estabelecimento.

```mermaid
erDiagram
    TENANTS ||--o{ USERS : "possui"
    TENANTS ||--o{ SERVICES : "oferece"
    TENANTS ||--o{ BUSINESS_HOURS : "define"
    TENANTS ||--o{ QUEUES : "abre"
    TENANTS ||--o{ APPOINTMENTS : "recebe"
    QUEUES ||--o{ QUEUE_TICKETS : "contem"
    SERVICES ||--o{ QUEUE_TICKETS : "referencia"
    SERVICES ||--o{ APPOINTMENTS : "referencia"
    USERS ||--o{ APPOINTMENTS : "atende"

    TENANTS {
        uuid id PK
        varchar name
        varchar slug UK
        boolean active
        timestamp created_at
    }

    USERS {
        uuid id PK
        uuid tenant_id FK
        varchar name
        varchar email
        varchar password_hash
        varchar role
        boolean active
    }

    SERVICES {
        uuid id PK
        uuid tenant_id FK
        varchar name
        int duration_minutes
        numeric price
        boolean active
    }

    BUSINESS_HOURS {
        uuid id PK
        uuid tenant_id FK
        smallint day_of_week
        time open_time
        time close_time
        boolean is_closed
    }

    QUEUES {
        uuid id PK
        uuid tenant_id FK
        date queue_date
        varchar status
        int last_ticket_number
        timestamp opened_at
    }

    QUEUE_TICKETS {
        uuid id PK
        uuid tenant_id FK
        uuid queue_id FK
        uuid service_id FK
        varchar ticket_code
        varchar customer_name
        varchar customer_phone
        varchar status
        int position
        timestamp joined_at
        timestamp called_at
        bigint version
    }

    APPOINTMENTS {
        uuid id PK
        uuid tenant_id FK
        uuid service_id FK
        uuid attendant_id FK
        varchar customer_name
        varchar customer_phone
        timestamp start_time
        timestamp end_time
        varchar status
        timestamp created_at
    }
```

### Índices Essenciais (`V1__init.sql`)
- `tenants(slug)` — UNIQUE
- `users(tenant_id, email)` — UNIQUE
- `queues(tenant_id, queue_date)` — UNIQUE (1 fila principal por dia por tenant no MVP)
- `queue_tickets(queue_id, status, position)` — busca rápida do próximo da fila
- `appointments(tenant_id, attendant_id, start_time) WHERE status IN ('CONFIRMED', 'IN_SERVICE')` — UNIQUE parcial anti double-booking

---

## 5. Contrato Inicial da API (REST & STOMP)

Todos os erros seguem **RFC 7807 (`ProblemDetail`)** via `@RestControllerAdvice` (`type`, `title`, `status`, `detail`, `timestamp`).

### Rotas Públicas (Sem Login — resolvidas por `{slug}`)
| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `GET` | `/api/public/{slug}` | Info do estabelecimento, serviços ativos e status da fila |
| `GET` | `/api/public/{slug}/queue` | Resumo da fila atual (tamanho, tempo médio, senha atual) |
| `POST` | `/api/public/{slug}/queue/tickets` | Entra na fila virtual → retorna `201` com `ticketCode` (ex: `A-014`) e `position` |
| `GET` | `/api/public/{slug}/queue/tickets/{ticketId}` | Status individual da senha (usado ao reabrir a página) |
| `GET` | `/api/public/{slug}/appointments/slots?serviceId=&attendantId=&date=` | Lista horários livres do dia |
| `POST` | `/api/public/{slug}/appointments` | Cria agendamento (protegido por Redis Lock + constraint) → `201` ou `409` |

### Rotas Privadas (JWT obrigatório — `tenant_id` extraído do token)
| Método | Endpoint | Role | Descrição |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Público | Cria Tenant + usuário `OWNER` (onboarding SaaS) |
| `POST` | `/api/auth/login` | Público | Retorna JWT (`accessToken`) |
| `CRUD` | `/api/admin/services` | `OWNER` | Gerencia serviços, preço e duração |
| `PUT` | `/api/admin/business-hours` | `OWNER` | Configura expediente semanal |
| `POST` | `/api/admin/queue/open` | `OWNER/ATTENDANT` | Abre a fila do dia |
| `PATCH` | `/api/admin/queue/status` | `OWNER/ATTENDANT` | Pausa, retoma ou encerra a fila |
| `POST` | `/api/admin/queue/call-next` | `OWNER/ATTENDANT` | Chama o próximo ticket `WAITING` → `CALLED` |
| `PATCH` | `/api/admin/queue/tickets/{id}/status` | `OWNER/ATTENDANT` | Move ticket para `IN_SERVICE`, `COMPLETED` ou `NO_SHOW` |
| `GET` | `/api/admin/appointments?date=` | `OWNER/ATTENDANT` | Visualiza agenda do dia |

### Payload do Evento STOMP (`/topic/tenant/{slug}/queue`)
```json
{
  "eventType": "TICKET_CALLED",
  "queueStatus": "OPEN",
  "currentTicketCode": "A-012",
  "waitingCount": 4,
  "estimatedWaitMinutes": 35,
  "updatedTicket": {
    "id": "uuid",
    "ticketCode": "A-012",
    "status": "CALLED",
    "position": 0
  },
  "timestamp": "2026-12-22T18:30:00Z"
}
```

---

## 6. Design de Produto & UI/UX

O visual do **NextUp** deve equilibrar **simplicidade radical** para o cliente no celular e **velocidade operacional** para o atendente no balcão.

### Direção Visual (Design System)
- **Estética:** Clean SaaS moderno (estilo Linear / Cal.com) — muito respiro, bordas sutis, hierarquia tipográfica clara e feedback de estado imediato.
- **Paleta de Cores:**
  - **Superfícies:** Branco puro (`#FFFFFF`) e Cinza gelo (`#F8FAFC`) no modo claro; painel admin pode ter sidebar escura (`#0F172A`) para contraste profissional.
  - **Primária (Ação / Marca):** Índigo vibrante (`#4F46E5`) — transmite confiança e modernidade para barbearias, clínicas e restaurantes.
  - **Semântica de Fila (Alto Contraste):**
    - `WAITING`: Azul/Índigo suave (`#EFF6FF` / `#1D4ED8`)
    - `CALLED` ("Sua vez!"): Esmeralda vibrante (`#10B981`) com animação de pulso + alerta sonoro/vibração
    - `IN_SERVICE`: Âmbar (`#F59E0B`)
    - `NO_SHOW` / `PAUSED`: Vermelho coral (`#EF4444`)
- **Tipografia:**
  - **UI & Títulos:** `Plus Jakarta Sans` ou `Inter`
  - **Senhas (`A-014`), Horários e Contadores:** `JetBrains Mono` (tabular-nums para não "tremer" quando o tempo atualiza ao vivo).

### Telas Principais & Fluxos

#### 1. Área Pública — Mobile-First (`/b/{slug}`)
1. **Home do Estabelecimento:** Nome, badge ao vivo (`Fila Aberta • 4 pessoas • ~25 min`) e dois cards grandes: **"Entrar na Fila Agora"** e **"Agendar Horário"**.
2. **Tela Viva da Senha (o coração da experiência):**
   - Cartão central com a senha gigante (`A-014`), posição (`3º na fila`) e tempo estimado (`~20 min`).
   - Indicador de conexão ao vivo (`● Atualizando em tempo real` via WebSocket).
   - Quando o status muda para `CALLED`, a tela muda para verde esmeralda, toca um chime suave (Web Audio API) e vibra (`navigator.vibrate`) avisando **"É a sua vez! Dirija-se ao atendimento."**.
   - Persistência em `localStorage` para o cliente não perder a senha se fechar o navegador.
3. **Fluxo de Agendamento:** 3 passos rápidos — Escolher Serviço → Escolher Profissional + Data/Slot livre → Nome/Telefone → Confirmação (com tratamento amigável caso tome `409 Conflict`: *"Ops, esse horário acabou de ser reservado! Escolha outro abaixo."*).

#### 2. Painel do Estabelecimento — Desktop/Tablet (`/admin`)
- **Sidebar fixa:** Fila ao Vivo, Agenda, Serviços & Horários, QR Code do Estabelecimento.
- **Tela Fila ao Vivo (Operação com 1 clique):**
  - Topo: Status da fila (toggle `Aberta / Pausada / Fechada`) + botão primário em destaque **"Chamar Próximo"**.
  - Coluna/Card **Em Chamada / Atendimento Atual** com botões grandes: `Iniciar Atendimento`, `Finalizar`, `Não Compareceu`.
  - Lista ordenada **Aguardando** atualizada em tempo real via STOMP.
- **Gerador de QR Code:** Gera o QR Code apontando para `/b/{slug}` pronto para baixar/imprimir e colar no balcão.

---

## 7. Estratégia de Testes & CI/CD

| Camada | Ferramenta | O que valida |
| :--- | :--- | :--- |
| **Unitário** | JUnit 5 + Mockito | Cálculo de slots, máquina de estados da fila, regras de ETA |
| **Integração** | Spring Boot Test + **Testcontainers** | Migrations Flyway, isolamento multi-tenant, endpoints REST com Postgres + Redis reais |
| **Concorrência** | `ExecutorService` + `CountDownLatch` | 20 threads disputando o mesmo horário → 1x `201` e 19x `409` |
| **CI** | GitHub Actions (`.github/workflows/ci.yml`) | Roda `mvn test` em todo Push e Pull Request para `main` |

---

## 8. Build & Execução com 1 Comando Docker

O projeto inteiro — **banco de dados, cache, e-mail de dev, backend (Maven/Spring Boot) e frontend (Next.js)** — será containerizado e orquestrado pelo `docker-compose.yml` na raiz para subir do zero sem precisar instalar Java, Maven ou Node na máquina:

```bash
docker compose up --build
```

> [!TIP]
> Para rodar em segundo plano: `docker compose up --build -d`. Para derrubar e limpar volumes: `docker compose down -v`.
> Durante o dia a dia de dev (com hot-reload na IDE / `npm run dev`), também será possível subir apenas a infraestrutura: `docker compose up postgres redis mailpit`.

### Estratégia dos Dockerfiles (Multi-stage)
- **`backend/Dockerfile`:**
  1. **Stage `builder` (`maven:3.9-eclipse-temurin-21-alpine`):** copia `pom.xml`, baixa dependências em cache (`mvn dependency:go-offline`), copia `src/` e gera o JAR (`mvn clean package -DskipTests`).
  2. **Stage `runtime` (`eclipse-temurin:21-jre-alpine`):** imagem enxuta rodando com usuário não-root, expondo a porta `8080` e com healthcheck em `/actuator/health`. O Flyway aplica as migrations automaticamente no boot.
- **`frontend/Dockerfile`:**
  1. **Stage `deps` + `builder` (`node:20-alpine`):** instala dependências (`npm ci`) e compila o Next.js com `output: "standalone"`.
  2. **Stage `runtime` (`node:20-alpine`):** copia apenas o bundle standalone + `.next/static` + `public/`, rodando com usuário não-root na porta `3000`.

### Serviços, Portas e Ordem de Subida (`depends_on` + `healthcheck`)

| Serviço | Imagem / Build | Porta Local | Dependências (`condition: service_healthy`) |
| :--- | :--- | :--- | :--- |
| **`postgres`** | `postgres:16-alpine` | `5432` | — (healthcheck `pg_isready`) |
| **`redis`** | `redis:7-alpine` | `6379` | — (healthcheck `redis-cli ping`) |
| **`mailpit`** | `axllent/mailpit` | `1025` (SMTP) / `8025` (Web UI) | — |
| **`backend`** | `./backend/Dockerfile` | `8080` (API + Swagger + `/ws`) | `postgres`, `redis` |
| **`frontend`** | `./frontend/Dockerfile` | `3000` (Web App Next.js) | `backend` |

---

## 9. Stack Fechada

- **Backend:** Java 21 + Spring Boot 3 com **Maven**
- **Frontend:** **Next.js** (App Router + TypeScript + Tailwind CSS + cliente STOMP)
- **Orquestração & Build:** Docker + Docker Compose (`docker compose up --build` sobe 100% da stack)
- **Infra:** PostgreSQL 16 + Flyway, Redis 7, Mailpit
- **Testes & CI:** JUnit 5 + Testcontainers + GitHub Actions
