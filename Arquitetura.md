# Arquitetura

A arquitetura segue o modelo **C4** (contexto, contêineres e componentes). O sistema é um **monólito modular em camadas**: um frontend React (SPA) conversa com uma API REST em Node.js, que guarda os dados em PostgreSQL. Tudo roda em contêineres Docker numa máquina virtual da Azure.

## Nível 1 — Contexto

Quem usa o sistema e com quais serviços externos ele conversa.

```mermaid
flowchart TB
    master["👤 Administrador / Gestor<br/><i>Monta trilhas, convida pessoas<br/>e acompanha o progresso</i>"]
    colaborador["👤 Colaborador<br/><i>Faz as trilhas do seu cargo</i>"]
    onboardhub["<b>OnboardHub</b><br/><i>Plataforma de trilhas de onboarding</i>"]
    video["Plataformas de vídeo<br/><i>YouTube / Vimeo</i>"]
    newrelic["New Relic<br/><i>Monitoramento (APM)</i>"]

    master -- "usa pelo navegador (HTTPS)" --> onboardhub
    colaborador -- "usa pelo navegador (HTTPS)" --> onboardhub
    colaborador -. "assiste vídeos incorporados" .-> video
    onboardhub -- "envia métricas e erros" --> newrelic

    classDef person fill:#0a1530,color:#fff,stroke:#0a1530
    classDef system fill:#5645d4,color:#fff,stroke:#4534b3
    classDef external fill:#f6f5f4,color:#37352f,stroke:#c8c4be
    class master,colaborador person
    class onboardhub system
    class video,newrelic external
```

## Nível 2 — Contêineres

O que roda em produção, dentro da VM `onboardhub-vm` (Ubuntu 24.04, Azure).

```mermaid
flowchart TB
    browser["👤 Navegador"]

    subgraph vm["VM Azure — Docker Compose"]
        web["<b>web</b><br/>Caddy 2 + build do React<br/><i>HTTPS automático, serve o site<br/>e encaminha /api para a API</i>"]
        api["<b>api</b><br/>Node.js 22 + Express 5 + TypeScript<br/><i>Regras de negócio, autenticação JWT,<br/>agente New Relic</i>"]
        db[("<b>db</b><br/>PostgreSQL 16<br/><i>volume persistente</i>")]
    end

    newrelic["New Relic"]
    ghcr["GitHub Container Registry<br/><i>imagens onboardhub-web e onboardhub-api</i>"]

    browser -- "HTTPS 443" --> web
    web -- "HTTP /api/* → :3333" --> api
    api -- "SQL (pg)" --> db
    api -- "telemetria" --> newrelic
    ghcr -. "docker compose pull no deploy" .-> vm

    classDef box fill:#5645d4,color:#fff,stroke:#4534b3
    classDef store fill:#e6e0f5,color:#391c57,stroke:#5645d4
    classDef external fill:#f6f5f4,color:#37352f,stroke:#c8c4be
    class web,api box
    class db store
    class newrelic,ghcr,browser external
```

## Nível 3 — Componentes da API

A API é organizada por **módulos de domínio**. Cada módulo tem **rotas** (HTTP e validação com Zod), **serviço** (regras de negócio) e **repositório** (SQL). As rotas nunca falam SQL direto, e os repositórios nunca conhecem HTTP.

```mermaid
flowchart LR
    req["Requisição HTTP"] --> mw["Middlewares<br/><i>requireAuth (JWT + recarga do usuário)<br/>requireRole</i>"]

    subgraph modules["Módulos"]
        auth["auth<br/><i>cadastro, login, sessão</i>"]
        invites["invites<br/><i>convites por e-mail ou link</i>"]
        team["job-roles + members<br/><i>cargos e pessoas</i>"]
        trails["trails<br/><i>trilhas, módulos, passos,<br/>publicação, cargos</i>"]
        learning["learning<br/><i>minhas trilhas e progresso</i>"]
        reports["reports<br/><i>painel e CSV</i>"]
    end

    mw --> auth & invites & team & trails & learning & reports
    auth & invites & team & trails & learning & reports --> repo["Repositórios<br/><i>SQL parametrizado (pg)</i>"]
    repo --> pg[("PostgreSQL")]
    modules -. "erros" .-> err["errorHandler<br/><i>Zod → 400 · AppError → status · resto → 500</i>"]

    classDef mod fill:#e6e0f5,color:#391c57,stroke:#5645d4
    class auth,invites,team,trails,learning,reports mod
```

### Frontend

SPA em React 19 + TypeScript (Vite), com React Router. Organização:

| Pasta | Conteúdo |
|---|---|
| `src/api` | Cliente HTTP (`/api`, token JWT, erros padronizados) e funções por domínio |
| `src/auth` | Contexto de sessão e guardas de rota por papel |
| `src/components` | Componentes reutilizáveis (campos, alertas, barra de progresso, hooks de formulário) |
| `src/layout` | Layout autenticado (menu lateral) e layout das telas de acesso |
| `src/pages` | Telas por área: equipe, trilhas (lista e fluxo), minhas trilhas, painel, landing |

O modo **Fluxo** do editor usa a biblioteca React Flow (MIT) para desenhar a trilha como um grafo de nós.

## Modelo de dados

```mermaid
erDiagram
    companies ||--o{ users : "tem"
    companies ||--o{ job_roles : "tem"
    companies ||--o{ invites : "emite"
    companies ||--o{ trails : "tem"
    job_roles |o--o{ users : "cargo de"
    job_roles |o--o{ invites : "cargo sugerido"
    trails ||--o{ trail_modules : "dividida em"
    trail_modules ||--o{ trail_steps : "contém"
    trails ||--o{ trail_job_roles : "atribuída a"
    job_roles ||--o{ trail_job_roles : "recebe"
    users ||--o{ step_progress : "conclui"
    trail_steps ||--o{ step_progress : "concluído em"

    companies {
        uuid id PK
        text name
    }
    users {
        uuid id PK
        uuid company_id FK
        text email "único"
        text password_hash
        text role "master|gestor|colaborador"
        uuid job_role_id FK
    }
    job_roles {
        uuid id PK
        uuid company_id FK
        text name "único por empresa"
    }
    invites {
        uuid id PK
        uuid company_id FK
        text token_hash
        text email
        text role
        uuid job_role_id FK
        timestamptz expires_at
        timestamptz accepted_at
        timestamptz revoked_at
    }
    trails {
        uuid id PK
        uuid company_id FK
        text title
        text status "draft|published"
        timestamptz published_at
    }
    trail_modules {
        uuid id PK
        uuid trail_id FK
        text title
        int position
    }
    trail_steps {
        uuid id PK
        uuid module_id FK
        text title
        text kind "text|link|video|image"
        text body
        text url
        int position
    }
    trail_job_roles {
        uuid trail_id PK
        uuid job_role_id PK
    }
    step_progress {
        uuid user_id PK
        uuid step_id PK
        timestamptz completed_at
    }
```

As migrações SQL ficam em `backend/db/migrations` e são aplicadas automaticamente quando a API inicia.

## Decisões técnicas

| Decisão | Motivo |
|---|---|
| **Monólito modular em camadas** em vez de microsserviços | Projeto individual com prazo de um semestre: um só deploy, uma só base de código e transações simples, sem perder a separação por domínio. |
| **Backend próprio (Express + PostgreSQL)** em vez de BaaS | O Playbook veta plataformas que entregam banco, autenticação e API prontos; ter a API própria dá controle sobre regras e isolamento entre empresas. |
| **Isolamento por `company_id` + chaves estrangeiras compostas** | Além de filtrar toda consulta pela empresa, o banco recusa ligar registros de empresas diferentes. Uma falha no código não vaza dados. |
| **Usuário recarregado do banco a cada requisição** | Mudança de papel ou remoção de alguém vale na hora, sem esperar o token expirar. |
| **Convite com token aleatório guardado como hash** | Se o banco vazar, os links de convite não podem ser reconstruídos. |
| **SQL escrito à mão (pg) em vez de ORM** | Consultas de relatório e restrições do banco ficam explícitas e fáceis de explicar. |
| **Mesmo domínio para site e API (Caddy com `/api`)** | Evita CORS, um só certificado HTTPS e uma só porta aberta. |
| **VM + Docker Compose em vez de PaaS** | O Playbook pede domínio técnico sobre o ambiente; a VM da Azure for Students não tem custo dentro do crédito. |
| **Ordem dos passos por botões, não por arrastar** | Acessível por teclado e simples de testar; arrastar pode vir depois. |
| **Mídia no Azure Blob Storage, fora do banco** | O banco guarda só os metadados (módulo `media`); o contêiner é privado e a API entrega links temporários de leitura. Em desenvolvimento, os arquivos vão para o disco pela mesma interface. |
| **Limite de tentativas em memória, na própria API** | Sem serviço extra para uma única instância. Os contadores zeram a cada deploy; com mais instâncias, iriam para um armazenamento compartilhado. |
| **Token de sessão no `localStorage`** | Simples para uma SPA no mesmo domínio da API. O risco de XSS é reduzido pela Content-Security-Policy restrita e pela validade de 1 dia. |
| **Cargo obrigatório para colaborador** | A trilha chega à pessoa pelo cargo; sem cargo ela não veria nada. A API recusa convite, mudança de papel ou exclusão de cargo que deixaria um colaborador sem cargo. |
| **Editar trilha publicada vale na hora** | Evita manter duas versões da mesma trilha; o editor avisa quantas pessoas já recebem a trilha. |
