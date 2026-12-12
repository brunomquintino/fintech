<h1 align="center">💰 Sistema Fintech</h1>
<p align="center"><b>Plataforma Full-Stack de controle financeiro pessoal com assistente virtual inteligente</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white"/>
  <img src="https://img.shields.io/badge/Spring_Boot-3.x-6DB33F?logo=springboot&logoColor=white"/>
  <img src="https://img.shields.io/badge/Oracle-Database-F80000?logo=oracle&logoColor=white"/>
  <img src="https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white"/>
  <img src="https://img.shields.io/badge/IBM_watsonx-Assistant-052FAD?logo=ibm&logoColor=white"/>
  <img src="https://img.shields.io/badge/Node--RED-4-8F0000?logo=nodered&logoColor=white"/>
  <img src="https://img.shields.io/badge/licen%C3%A7a-MIT-green"/>
</p>

<p align="center">
  <a href="#-demonstração">Demo</a> •
  <a href="#-arquitetura">Arquitetura</a> •
  <a href="#-tecnologias">Tecnologias</a> •
  <a href="#-como-rodar-o-projeto">Como rodar</a> •
  <a href="#-endpoints-da-api">Endpoints</a> •
  <a href="#-funcionalidades">Funcionalidades</a> •
  <a href="#-roadmap">Roadmap</a>
</p>

---

## 📖 Sobre o projeto

O **Fintech** é um sistema para acompanhamento financeiro pessoal: o usuário cadastra contas, categoriza receitas e despesas, define metas e orçamentos mensais e acompanha indicadores em um dashboard. Além da interface web, um **assistente virtual** permite consultar saldo, extrato e lançar despesas por **Telegram, Discord ou WhatsApp**, com respostas enriquecidas por IA generativa.

O projeto foi construído em **7 fases** ao longo do 1º ano do curso de Análise e Desenvolvimento de Sistemas da FIAP, seguindo metodologia ágil (Scrum) e evoluindo de um protótipo em console Java até uma aplicação distribuída com API REST, front-end SSR e camada conversacional.

**Problema que resolve:** a maioria das pessoas não acompanha para onde vai o dinheiro. O Fintech reduz o atrito ao permitir registrar um gasto em 5 segundos por mensagem de chat e visualizar o impacto imediatamente no dashboard.

## 🎬 Demonstração

| Dashboard (Next.js) | Assistente (Telegram) |
|---|---|
| ![dashboard](docs/img/dashboard.gif) | ![telegram](docs/img/telegram.gif) |

🔗 **Deploy:** [fintech-web.vercel.app](https://fintech-web.vercel.app) · 📄 **Swagger:** `http://localhost:8080/swagger-ui.html`

> ⚠️ Substitua os GIFs e o link do deploy pelos reais antes de publicar.

## 🏗️ Arquitetura

O sistema segue o padrão **MVC distribuído em camadas**, com cada camada em seu próprio repositório e ciclo de deploy:

```mermaid
flowchart TB
    subgraph Clients["👤 Clientes"]
        BR[Navegador]
        TG[Telegram]
        DC[Discord]
        WA[WhatsApp Business]
    end

    subgraph View["🖥️ VIEW · fintech-web (Next.js 15 · App Router)"]
        SC[Server Components<br/>listagens / SSR]
        CC[Client Components<br/>formulários · hooks]
        CTX[Context API<br/>Auth · Theme · Carrinho de metas]
        AR[API Routes / BFF<br/>/api/auth · proxy]
    end

    subgraph Bot["🤖 CAMADA CONVERSACIONAL · fintech-assistant"]
        NR[Node-RED<br/>webhooks · fluxos · formatação]
        WX[IBM watsonx Assistant<br/>intenções · entidades · ações]
        LLM[IA Generativa<br/>via OpenAPI]
    end

    subgraph Controller["🔌 CONTROLLER · fintech-api (Spring Boot 3)"]
        CTRL[Controllers REST<br/>@RestController]
        SRV[Services<br/>regras de negócio]
        REPO[Repositories<br/>Spring Data JPA]
        VAL[Bean Validation<br/>@ControllerAdvice]
    end

    subgraph Model["🗄️ MODEL · fintech-database"]
        ORA[(Oracle Database<br/>T_FIN_*)]
    end

    BR --> SC & CC
    CC --> AR
    SC & AR -->|HTTP/JSON| CTRL
    TG & DC & WA -->|webhook| NR
    NR <--> WX
    WX --> LLM
    NR -->|HTTP/JSON| CTRL
    CTRL --> VAL --> SRV --> REPO
    REPO -->|JPA / Hibernate · ojdbc| ORA
```

### Modelo de dados (resumo)

```mermaid
erDiagram
    T_FIN_USUARIO ||--o{ T_FIN_CONTA : possui
    T_FIN_USUARIO ||--o{ T_FIN_META : define
    T_FIN_USUARIO ||--o{ T_FIN_ORCAMENTO : planeja
    T_FIN_CONTA ||--o{ T_FIN_TRANSACAO : registra
    T_FIN_CATEGORIA ||--o{ T_FIN_TRANSACAO : classifica
    T_FIN_CATEGORIA ||--o{ T_FIN_ORCAMENTO : limita

    T_FIN_USUARIO {
        NUMBER id_usuario PK
        VARCHAR2 nm_usuario
        VARCHAR2 ds_email UK
        VARCHAR2 ds_senha_hash
        DATE dt_cadastro
    }
    T_FIN_CONTA {
        NUMBER id_conta PK
        NUMBER id_usuario FK
        VARCHAR2 nm_conta
        CHAR tp_conta
        NUMBER vl_saldo
    }
    T_FIN_TRANSACAO {
        NUMBER id_transacao PK
        NUMBER id_conta FK
        NUMBER id_categoria FK
        CHAR tp_transacao
        NUMBER vl_transacao
        DATE dt_transacao
        VARCHAR2 ds_descricao
    }
    T_FIN_CATEGORIA {
        NUMBER id_categoria PK
        VARCHAR2 nm_categoria UK
        CHAR tp_categoria
    }
    T_FIN_META {
        NUMBER id_meta PK
        NUMBER id_usuario FK
        VARCHAR2 nm_meta
        NUMBER vl_alvo
        NUMBER vl_atual
        DATE dt_limite
    }
    T_FIN_ORCAMENTO {
        NUMBER id_orcamento PK
        NUMBER id_usuario FK
        NUMBER id_categoria FK
        NUMBER nr_mes
        NUMBER nr_ano
        NUMBER vl_limite
    }
```

### Fluxo "consultar saldo pelo Telegram"

```mermaid
sequenceDiagram
    actor U as Usuário
    participant T as Telegram
    participant N as Node-RED
    participant W as watsonx Assistant
    participant A as fintech-api
    participant O as Oracle

    U->>T: "qual meu saldo?"
    T->>N: webhook (update JSON)
    N->>W: /message {text}
    W-->>N: intent=#consultar_saldo (0.94)
    N->>A: GET /api/contas/{id}/saldo
    A->>O: SELECT vl_saldo ...
    O-->>A: 2.350,40
    A-->>N: 200 {"saldo": 2350.40}
    N->>N: formata mensagem (UX Writing)
    N-->>T: sendMessage
    T-->>U: "Seu saldo é R$ 2.350,40 💰"
```

## 🧰 Tecnologias

| Camada | Tecnologias | Por quê |
|---|---|---|
| **Banco de dados** | Oracle Database 21c/XE, Oracle Data Modeler, SQL Developer | SGBD corporativo mais usado em bancos e fintechs; constraints e sequences garantem integridade |
| **Back-end** | Java 17, Spring Boot 3, Spring Web, Spring Data JPA (Hibernate), Bean Validation, springdoc-openapi, Maven, ojdbc11 | Padrão de mercado para APIs corporativas; camadas Controller/Service/Repository facilitam testes e manutenção |
| **Front-end** | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS, react-icons, Recharts | SSR/SSG para performance e SEO; tipagem reduz bugs; utility-first acelera UI consistente |
| **Conversacional** | IBM watsonx Assistant, Node-RED, Telegram Bot API, Discord API, WhatsApp Business API, Chatfuel | Orquestração visual low-code conectando NLU a múltiplos canais sem reescrever lógica |
| **IA Generativa** | LLM via extensão OpenAPI no watsonx | Explicações em linguagem natural e respostas fora do roteiro |
| **Qualidade & Processo** | Git/GitHub (PRs), Conventional Commits, Insomnia, Scrum (GitHub Projects), UML/Mermaid | Rastreabilidade e colaboração como em time real |
| **Deploy** | Vercel (web), Render/Railway ou Docker Compose (API + Oracle XE) | Deploy contínuo a partir da `main` |

## 🚀 Como rodar o projeto

### Pré-requisitos
- Java 17+ e Maven 3.9+
- Node.js 20+ e npm
- Oracle Database (XE via Docker, ou credenciais FIAP)
- Node-RED 4+ (opcional, para o assistente)
- Conta IBM Cloud com instância do watsonx Assistant (opcional)

### 1) Banco de dados — [`fintech-database`](https://github.com/brunomquintino/fintech-database)
```bash
# Oracle XE local via Docker
docker run -d --name oracle-xe -p 1521:1521 -e ORACLE_PASSWORD=oracle gvenzl/oracle-xe:21-slim

git clone https://github.com/brunomquintino/fintech-database.git
cd fintech-database
# executar no SQL Developer / sqlplus, nesta ordem:
#   scripts/01_ddl.sql   → cria tabelas, constraints e sequences
#   scripts/02_dml.sql   → carga inicial (categorias padrão + dados de exemplo)
#   scripts/03_dql.sql   → consultas analíticas (opcional)
```

### 2) API — [`fintech-api`](https://github.com/brunomquintino/fintech-api)
```bash
git clone https://github.com/brunomquintino/fintech-api.git
cd fintech-api
cp .env.example .env            # preencha DB_URL, DB_USER, DB_PASSWORD
./mvnw spring-boot:run          # sobe em http://localhost:8080
# Swagger: http://localhost:8080/swagger-ui.html
```
`src/main/resources/application.properties` lê as variáveis:
```properties
spring.datasource.url=${DB_URL:jdbc:oracle:thin:@localhost:1521/XEPDB1}
spring.datasource.username=${DB_USER}
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=validate
```

### 3) Web — [`fintech-web`](https://github.com/brunomquintino/fintech-web)
```bash
git clone https://github.com/brunomquintino/fintech-web.git
cd fintech-web
cp .env.example .env.local      # NEXT_PUBLIC_API_URL=http://localhost:8080
npm install
npm run dev                     # http://localhost:3000
```

### 4) Assistente — [`fintech-assistant`](https://github.com/brunomquintino/fintech-assistant)
```bash
git clone https://github.com/brunomquintino/fintech-assistant.git
# 1. Importe watsonx/skill-fintech.json na sua instância do watsonx Assistant
# 2. Importe node-red/flows.json no Node-RED (Menu → Import)
# 3. Configure as credenciais nos nós: TELEGRAM_TOKEN, DISCORD_TOKEN, WATSONX_APIKEY, API_URL
# 4. Deploy no Node-RED e envie "oi" para o bot no Telegram
```

### Tudo de uma vez (Docker Compose)
```bash
git clone https://github.com/brunomquintino/fintech.git
cd fintech && docker compose up -d   # oracle-xe + fintech-api + fintech-web + node-red
```

## 🔌 Endpoints da API

Base URL: `http://localhost:8080/api` · Formato: JSON · Documentação completa no Swagger.

| Método | Rota | Descrição | Status |
|---|---|---|---|
| `POST` | `/usuarios` | Cadastra usuário | 201 |
| `GET` | `/usuarios/{id}` | Detalha usuário | 200 / 404 |
| `GET` | `/contas?usuarioId=` | Lista contas do usuário | 200 |
| `POST` | `/contas` | Cria conta | 201 |
| `GET` | `/contas/{id}/saldo` | Saldo atual da conta | 200 / 404 |
| `PUT` | `/contas/{id}` | Atualiza conta | 200 |
| `DELETE` | `/contas/{id}` | Remove conta (sem transações) | 204 / 409 |
| `GET` | `/transacoes?contaId=&mes=&ano=` | Lista transações com filtros e paginação | 200 |
| `POST` | `/transacoes` | Lança receita/despesa (atualiza saldo) | 201 / 400 |
| `PUT` | `/transacoes/{id}` | Edita transação | 200 |
| `DELETE` | `/transacoes/{id}` | Estorna transação | 204 |
| `GET` | `/categorias` | Lista categorias | 200 |
| `POST` | `/categorias` | Cria categoria | 201 |
| `GET` | `/metas?usuarioId=` | Lista metas com % atingido | 200 |
| `POST` | `/metas` | Cria meta | 201 |
| `PATCH` | `/metas/{id}/aporte` | Registra aporte na meta | 200 |
| `GET` | `/orcamentos?usuarioId=&mes=&ano=` | Orçamento × realizado por categoria | 200 |
| `GET` | `/relatorios/resumo?usuarioId=&mes=&ano=` | Receitas, despesas, saldo e top categorias | 200 |
| `GET` | `/relatorios/evolucao?usuarioId=&meses=6` | Série histórica para gráficos | 200 |

**Exemplo — `POST /api/transacoes`**
```json
{
  "contaId": 1,
  "categoriaId": 4,
  "tipo": "DESPESA",
  "valor": 89.90,
  "data": "2026-10-06",
  "descricao": "Supermercado"
}
```
**Resposta `201 Created`**
```json
{
  "id": 1042,
  "contaId": 1,
  "categoria": "Alimentação",
  "tipo": "DESPESA",
  "valor": 89.90,
  "data": "2026-10-06",
  "descricao": "Supermercado",
  "saldoContaAposLancamento": 2260.50
}
```
**Erro padronizado `400 Bad Request`**
```json
{
  "timestamp": "2026-10-06T14:22:10Z",
  "status": 400,
  "erros": [{ "campo": "valor", "mensagem": "deve ser maior que zero" }],
  "path": "/api/transacoes"
}
```

## ✨ Funcionalidades

**Web (Next.js)**
- 🔐 Login e área autenticada (`/dashboard`) via API Route + Context
- 📊 Dashboard com KPIs (saldo total, receitas × despesas do mês, % de metas) e gráfico por categoria
- 💳 CRUD de contas, transações, categorias, metas e orçamentos em tabelas com paginação e filtros
- 🌗 Tema claro/escuro persistente; layout responsivo (mobile-first) com Tailwind
- ⚡ Listagens renderizadas no servidor (Server Components) + mutações com Server Actions

**API (Spring Boot)**
- ✅ Validação de entrada com mensagens em português e erros padronizados
- 🔁 Atualização de saldo transacional ao lançar/estornar transações
- 📈 Endpoints analíticos reaproveitando consultas SQL otimizadas (JOINs, GROUP BY, CASE)
- 📚 Swagger/OpenAPI gerado automaticamente

**Assistente (watsonx + Node-RED)**
- 🗣️ Intenções: `#saudacao` `#consultar_saldo` `#ver_extrato` `#lancar_despesa` `#lancar_receita` `#consultar_meta` `#ajuda` `#despedida`
- 🏷️ Entidades: `@categoria`, `@periodo`, `@conta`, `@sys-number`, `@sys-date`
- 📲 Canais: Telegram, Discord, WhatsApp Business (via Chatfuel), Instagram/Messenger (fluxos prontos)
- 🧠 IA generativa para explicar gastos ("por que gastei mais este mês?") quando a intenção não é reconhecida
- 📐 Métricas definidas: taxa de contenção, intenções não reconhecidas, CSAT, tempo médio de resposta, transações criadas via bot, custo por conversa

**Banco de dados (Oracle)**
- 🧱 6 tabelas normalizadas (3FN) com PK/FK/UNIQUE/CHECK, sequences e comentários
- 🔎 20 consultas analíticas documentadas (`03_dql.sql`)

## 📁 Estrutura deste repositório (hub)

```
fintech/
├── README.md
├── docker-compose.yml
├── docs/
│   ├── requisitos.md            # RFs, RNFs, critérios de aceite
│   ├── uml/                     # casos de uso, classes, sequência, atividades (Mermaid)
│   ├── der/                     # modelo relacional (.dmd + .png)
│   ├── backlog.md               # épicos e sprints
│   ├── metricas-chatbot.md      # KPIs e framework de avaliação
│   ├── esg-e-green-it.md        # impacto socioambiental e eficiência
│   └── img/                     # GIFs e screenshots
└── insomnia/
    └── fintech-api.json         # collection de testes
```

## 🧪 Testes
```bash
# API
cd fintech-api && ./mvnw test
# Web
cd fintech-web && npm run lint && npm run build
```

## 🗺️ Roadmap
- [x] Modelagem e scripts Oracle
- [x] Core Java com JDBC/DAO
- [x] API REST Spring Boot com CRUD completo
- [x] Front-end Next.js com dashboard
- [x] Assistente watsonx integrado ao Telegram/Discord
- [ ] Autenticação JWT com Spring Security
- [ ] Testes automatizados (JUnit 5 + Testcontainers; Testing Library)
- [ ] CI/CD com GitHub Actions
- [ ] Notificações proativas (orçamento estourado) via bot
- [ ] App mobile (2º ano FIAP)

## 🌱 Impacto e ESG
O Fintech nasceu com foco em **educação financeira** (pilar **S**ocial) e aplica práticas de **Green IT**: consultas otimizadas, SSR com cache, imagens otimizadas e hospedagem em provedores com energia renovável — menos processamento, menor pegada de carbono. Detalhes em [`docs/esg-e-green-it.md`](docs/esg-e-green-it.md).

## 👤 Autor

**Bruno Marques Quintino** — Desenvolvedor Full-Stack Jr. · FIAP ADS
[LinkedIn](https://www.linkedin.com/in/bruno-marques-quintino-321700303/) · [GitHub](https://github.com/brunomquintino) · bmarquesquintino@gmail.com

## 📄 Licença
Distribuído sob a licença MIT. Veja [`LICENSE`](LICENSE).
