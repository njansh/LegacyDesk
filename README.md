# LegacyDesk

Backend de gestão de solicitações de atendimento (service desk / helpdesk), construído sob restrição proposital de stack legada: **Java 8 + Spring Boot 2.7.18**.

> **Status: em desenvolvimento (fase inicial).**
> O domínio de `User` está implementado e testado. O restante — `ServiceRequest`, autenticação, endpoints e auditoria — está documentado em `docs/` e no roadmap abaixo, mas ainda não está implementado no código.

## O que é

Clientes abrem solicitações, atendentes triam e encaminham a técnicos, supervisores acompanham SLA e desempenho, e administradores gerenciam usuários e permissões.

Papéis previstos: `CUSTOMER`, `ATTENDANT`, `TECHNICIAN`, `SUPERVISOR`, `ADMIN`.

## Por que Java 8?

O objetivo do projeto é praticar engenharia backend em um cenário real de legado: evoluir um sistema com restrições de versão, sem poder usar os recursos mais novos da linguagem e do framework, mantendo segurança, confiabilidade e testes.

## Estado atual do código

Implementado:

- `User` — modelo de domínio imutável, sem anotações JPA/Spring
  - `id` (UUID), `name` (até 100 caracteres), `email` (validado e normalizado para minúsculas), `password` (mín. 8 caracteres), `Role`, `active`, `createdAt` / `updatedAt`
  - Métodos: `createNew`, `activate()`, `deactivate()`, `changeRole()` — retornam novas instâncias
- `Role` — `ATTENDANT`, `TECHNICIAN`, `SUPERVISOR`, `ADMIN`
- Migrations Flyway:
  - `V1__init_schema.sql` — `system_metadata`
  - `V2__create_users_table.sql` — tabela `users` (UUID, e-mail único, papel com CHECK, índices em `email`, `role` e `active`)
- 7 testes unitários puros de `User` (JUnit 5 + AssertJ): criação válida, nome inválido, e-mail inválido, senha curta, ativar, desativar e trocar papel

Ainda não implementado:

- Controllers, services, repositories, DTOs e configuração de segurança
- Entidades `ServiceRequest`, `Customer`, `Assignment`, `RequestComment`, `RequestHistory` e `AuditEvent`
- Endpoints de autenticação e de solicitações

## Visão do produto (documentada em `docs/`)

### Ciclo de vida da solicitação — planejado

`OPEN → IN_PROGRESS → WAITING_CUSTOMER → RESOLVED → CLOSED`, com `CANCELLED`.
Transições inválidas devem ser rejeitadas com `409`.

### SLA por prioridade — planejado

| Prioridade | SLA |
|---|---|
| LOW | 72h |
| MEDIUM | 48h |
| HIGH | 24h |
| URGENT | 8h |

Horas úteis: 08:00–18:00, segunda a sexta.

### Segurança — planejada

- BCrypt para senhas
- JWT de 15 minutos + refresh token de 7 dias
- Bloqueio após 5 falhas de login
- Rate limit de 100 req/min por usuário
- Auditoria em tabela própria `audit_events`, append-only e imutável, separada do histórico operacional `request_history`

### Endpoints — planejados

```
POST /api/v1/auth/login
POST /api/v1/auth/refresh
POST /api/v1/auth/logout

GET /api/v1/requests
POST /api/v1/requests
GET /api/v1/requests/{id}
PATCH /api/v1/requests/{id}
POST /api/v1/requests/{id}/comments
POST /api/v1/requests/{id}/assign

GET /api/v1/customers
POST /api/v1/customers

GET /api/v1/admin/users
```

Formato de erro padrão: `error.code`, `error.message`, `error.details[]`, `error.timestamp`, `error.request_id`.

## Tech Stack

- **Java 8**
- **Spring Boot 2.7.18** — Web, Data JPA, Validation, Security
- **PostgreSQL 15** (runtime) / **H2** (testes)
- **Flyway** (migrations)
- **JUnit 5 + AssertJ** e `spring-security-test` (testes)
- **Docker / Docker Compose**
- **Maven Wrapper**

Não usa, por enquanto: Lombok, MapStruct, JWT, Swagger/OpenAPI, Redis, Kafka ou mensageria.

## Arquitetura

Arquitetura em camadas com ports/adapters, seguindo as regras documentadas em `docs/architecture-boundaries.md`:

- O domínio não depende de JPA nem de Spring
- Controllers não acessam repositórios diretamente
- Regras de negócio ficam no núcleo da aplicação

```
src/main/java/com/nadson/legacydesk/
├── LegacyDeskApplication.java
└── domain/
    └── model/
        ├── User.java
        └── Role.java
```

Documentação completa em `docs/`:

- `PROJECT_OVERVIEW.md` — visão do produto e papéis
- `domain-models.md` — modelos e regras de domínio
- `architecture-boundaries.md` — limites da arquitetura
- `audit-trail-strategy.md` — estratégia de auditoria
- `PROJECT_PROCESS.md` e `git-workflow.md` — processo, branches e commits

## Como rodar

### Pré-requisitos

- Java 8+
- Docker e Docker Compose
- Git

### 1. Subir o banco

```bash
docker compose up -d
```

Sobe apenas o PostgreSQL 15 na porta `5433` (banco `legacydesk_db`).

### 2. Rodar a aplicação

```bash
./mvnw spring-boot:run
```

A aplicação sobe na porta `8080` e o Flyway aplica as migrations `V1` e `V2`.

### 3. Rodar os testes

```bash
./mvnw clean test
```

## Roadmap

- [x] Fundação: projeto, Docker, Flyway e domínio de `User` com testes
- [ ] Autenticação: login, refresh token, segurança por papel
- [ ] `ServiceRequest`: criação, ciclo de vida, comentários e atribuição
- [ ] SLA: cálculo, alertas e `SLA_BREACHED`
- [ ] Auditoria: tabela `audit_events` e eventos de domínio
- [ ] Testes de integração e CI

## Licença

MIT — veja o arquivo `LICENSE`.
## Screenshots![Aplicação em execução](docs/screenshots/legacydesk-app.png)
