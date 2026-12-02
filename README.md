# Ingressa — Plataforma

Um **SaaS multi-tenant de inscrição para eventos**: cada empresa ou associação
que se cadastra gerencia os próprios eventos, inscritos, relatórios e check-in
pelo celular no local do evento.

> **Sobre este repositório.** Aqui está a **camada de infraestrutura** do
> Ingressa: como o sistema é empacotado, orquestrado e executado. O código-fonte
> da aplicação é privado (produto comercial em produção). O que este repositório
> mostra é a engenharia de plataforma: build de imagem, isolamento de serviços,
> persistência, configuração e as decisões técnicas por trás de cada escolha.

![Go](https://img.shields.io/badge/Go-1.25-00ADD8?logo=go&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-multi--stage-2496ED?logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)

---

## Sumário

- [Sobre o projeto](#sobre-o-projeto)
- [Arquitetura](#arquitetura)
- [Stack](#stack)
- [Como o sistema sobe](#como-o-sistema-sobe)
- [Configuração](#configuração)
- [Decisões de engenharia (Docker)](#decisões-de-engenharia-docker)
- [Roadmap](#roadmap)

---

## Sobre o projeto

Um SaaS de inscrições para eventos, pensado para igrejas e associações. Cada
cliente (tenant) tem sua conta, seus eventos e suas configurações, isolados dos
demais no mesmo banco de dados.

Fluxo de negócio, em alto nível: a empresa se cadastra, cria o evento e publica
um link público; as pessoas se inscrevem sem login; no dia do evento, a equipe
faz o check-in por QR Code; a empresa acompanha tudo em um painel.

---

## Arquitetura

```
                        docker compose up
                               │
        ┌──────────────────────┴───────────────────────┐
        │            rede default do Compose           │
        │                                              │
        │   ┌─────────────────────────────┐            │
  :8090─┼──▶│  app  (Go 1.25)             │            │
        │   │  API + frontend estático    │            │
        │   │  usuário: ingressa (uid 1000)            │
        │   └──────────────┬──────────────┘            │
        │                  │ host: "db"   porta: 5432  │
        │                  ▼                           │
        │   ┌─────────────────────────────┐            │
        │   │  db  (postgres:16-alpine)   │            │
        │   │  healthcheck: pg_isready    │            │
        │   └──────────────┬──────────────┘            │
        └──────────────────┼───────────────────────────┘
                           ▼
                 volume nomeado: db_data
              (sobrevive a down; só some com down -v)
```

**A decisão mais importante do diagrama:** a aplicação encontra o banco pelo
**nome do serviço** (`db`), não por `localhost`. Dentro da rede do Compose cada
serviço tem DNS interno, e a porta usada é a **interna** (5432), não a publicada.
É a mesma imagem com configuração diferente, sem uma linha de código alterada.

---

## Stack

| Camada             | Tecnologia                           |
| ------------------ | ------------------------------------ |
| Linguagem          | Go 1.25                              |
| Banco              | PostgreSQL 16                        |
| Frontend           | HTML/CSS/JS estático (sem framework) |
| Container          | Docker (multi-stage) + Compose       |
| Orquestração local | Docker Compose                       |

---

## Como o sistema sobe

> Este repositório contém os arquivos de infraestrutura, **não** o código-fonte
> da aplicação. Os comandos abaixo são os usados no repositório privado do
> produto; um `docker compose up` aqui não encontra o código Go para compilar.

**Pré-requisitos:** Docker Engine 28+ (Compose v2 embutido), Git e a porta 8090 livre.

```bash
cp .env.example .env        # edite com valores reais; nenhum segredo vive no repositório
docker build -t ingressa .  # build multi-stage
docker compose up --build   # sobe banco e aplicação
curl -i http://127.0.0.1:8090
```

Em ordem: o banco inicializa e aplica o schema pelo `initdb.d`; o healthcheck do
Postgres fica `healthy`; só então a aplicação sobe e conecta.

```bash
docker compose down       # para tudo (dados do banco permanecem)
docker compose down -v    # para tudo E apaga o volume do banco
docker compose logs -f app
```

Para recriar o banco do zero é preciso apagar o volume (`down -v`): o script de
schema roda apenas no primeiro boot, com o volume de dados vazio.

---

## Configuração

Nenhuma credencial vive neste repositório. O `docker-compose.yml` referencia
variáveis resolvidas a partir de um `.env` local, que **não é versionado**. O
[`.env.example`](./.env.example) documenta quais existem, sem nenhum valor real.

- Banco: `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_HOST`, `DB_PORT`, `DB_URL`.
- Segurança: `JWT_SECRET` e `SETTINGS_ENC_KEY`, geradas com `openssl rand -base64 32`,
  diferentes entre si e nunca reaproveitadas. A aplicação **recusa subir** sem elas.

> Cuidado: `docker compose config` e `docker compose exec app env` mostram os
> valores resolvidos no terminal. Não use esses comandos em gravações ou prints.

---

## Decisões de engenharia (Docker)

- **Build multi-stage (`golang:1.25-alpine` → `alpine:3.22`).**

  **O problema:** pra compilar Go você precisa do compilador inteiro (~300+ MB de toolchain). Mas pra rodar o programa, você só precisa do binário final. Se você usasse uma imagem só, carregaria o compilador junto — imagem gorda e cheia de ferramentas que um atacante poderia usar.

  **O que eu fiz:**

  ```dockerfile
  FROM golang:1.25-alpine AS builder   # estágio 1: tem o Go completo
  RUN go build -o /app/servidor ...    # compila aqui

  FROM alpine:3.22                     # estágio 2: começa do zero, minúsculo
  COPY --from=builder /app/servidor .  # traz SÓ o binário do estágio 1
  ```

  **Por que resolve:**

  o estágio 1 é jogado fora no fim — só o `COPY --from=builder` sobrevive. A imagem final tem o binário + o alpine pelado (da ordem de 40 MB), sem o Go.

- **Usuário não-root (`ingressa`, uid 1000).**

  **O problema:** por padrão, processo dentro de container roda como root. Se alguém explorar uma falha na sua aplicação, ganha root dentro do container — e isso facilita escapar pra máquina hospedeira.

  **O que eu fiz:**

  ```dockerfile
  RUN addgroup -S ingressagroup && adduser -S -G ingressagroup -u 1000 ingressa
  USER ingressa                        # daqui pra frente, roda como ele
  ```

  o `ingressa` é um usuário comum, sem poderes. Se a aplicação for comprometida, o atacante fica preso com privilégios mínimos. É o princípio do menor privilégio.

  O detalhe do `chown` na pasta uploads:

  ```dockerfile
  RUN mkdir -p uploads && chown ingressa:ingressagroup uploads/
  ```

  **Por que resolve:**

  Como o app roda como `ingressa` (não root), ele precisa ser dono da pasta onde grava arquivos, senão dá "permission denied" ao subir um upload.


- **Healthcheck + `depends_on: condition: service_healthy`.**

  **O problema:** quando você sobe app + banco juntos, o container do Postgres inicia em segundos, mas o Postgres lá dentro demora mais uns instantes até aceitar conexões. Seu app tentava conectar antes disso e dava `log.Fatalf` — morria na largada. É uma condição de corrida.

  o `depends_on` "curto" (só `depends_on: db`) não resolve — ele só espera o container iniciar, não o Postgres ficar pronto.

  **O que eu fiz:**

  ```yaml
  db:
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER} -d ${DB_NAME}"]
      interval: 5s
      retries: 5
  app:
    depends_on:
      db:
        condition: service_healthy    # só suba o app quando o db estiver SAUDÁVEL
  ```

  **Por que resolve:** o `pg_isready` fica perguntando ao Postgres "você já aceita conexão?" a cada 5s. Só quando ele responde "sim" (fica `healthy`) é que o Docker libera o app pra subir. A corrida acaba.

- **Volume nomeado `db_data`.**

  **O problema:** container é efêmero por natureza — quando você o destrói, tudo que estava dentro dele some. Se o banco guardasse os dados dentro do próprio container, todo `down` apagaria seus eventos e inscritos.

  **O que eu fiz:**

  ```yaml
  db:
    volumes:
      - db_data:/var/lib/postgresql/data   # os dados do Postgres moram AQUI

  volumes:
    db_data:                               # volume gerenciado pelo Docker
  ```

  **Por que resolve:** `/var/lib/postgresql/data` (onde o Postgres grava tudo) aponta pra um volume, que vive fora do ciclo de vida do container. Resultado:

  - `docker compose down` → destrói os containers, mas o volume fica → dados preservados.
  - `docker compose down -v` → o `-v` diz "apague os volumes também" → aí sim zera tudo.

- **Schema via `/docker-entrypoint-initdb.d/`.**

  **O problema:** um Postgres novo sobe vazio — sem suas tabelas. Alguém precisa criar as tabelas e as extensões (`uuid-ossp`, `pgcrypto`). O app só faz migrações incrementais (`ALTER TABLE`), ele não cria o schema base do zero.

  **O que eu fiz:**

  ```yaml
  db:
    volumes:
      - ./db/schema.sql:/docker-entrypoint-initdb.d/schema.sql:ro
  ```

  **Por que resolve:** a imagem oficial do Postgres tem uma regra: qualquer `.sql` na pasta `/docker-entrypoint-initdb.d/` é executado automaticamente no primeiro boot. O `schema.sql` é montado lá (`:ro` = read-only, o Postgres só lê, não altera). Então, na primeira subida, ele cria todo o schema sozinho.

  **A pegadinha crucial:** isso roda só quando o volume está vazio (primeiro boot de verdade). Se você já subiu uma vez, o volume tem dados, e o Postgres ignora a pasta. Por isso, pra re-testar do zero, precisa `docker compose down -v` antes (apagar o volume → próxima subida é "primeiro boot" de novo).

- **`.dockerignore`.**

  **O problema:** quando você roda `docker build`, o Docker copia a pasta inteira do projeto (o "contexto de build") pra dentro do processo. Sem filtro, ele arrastaria `.git/`, pastas de rascunho, scripts locais e — pior — o `.env` com segredos.

  **O que eu fiz:**

  ```
  .git/
  .env
  .env.*
  uploads/
  ```

  **Por que resolve:**

  - Build mais rápido/leve — não copia lixo pesado (o `.git/` sozinho pode ser enorme).
  - Cache estável — sem isso, **todo commit** alteraria o `.git/` e invalidaria a camada `COPY . .`, forçando recompilação mesmo sem mudança em código Go.
  - Segurança — o `.env` não vaza pra dentro da imagem. Se ele entrasse, qualquer um com a imagem poderia extrair as senhas com `docker history`.

- **Sem `ca-certificates` instalado, de propósito.**

  **O problema aparente:** a aplicação faz chamadas HTTPS de saída (gateways de pagamento e SMTP com TLS). Uma imagem sem store de certificados raiz falharia com `x509: certificate signed by unknown authority`.

  **O que eu fiz:** testei um build comparativo, com e sem `apk add --no-cache ca-certificates`. O TLS validou nos dois casos.

  **Por que resolve:** a base `alpine:3.22` já inclui `ca-certificates-bundle` — o arquivo com as raízes concatenadas, que é o que o Go procura. A linha custava 1,8 MB e não resolvia nada. Ela é obrigatória em `FROM scratch` e nas imagens `-slim` do Debian; nesta base, não.


---

## Roadmap

- [x] Containerização (Docker multi-stage + Compose)
  - [x] Imagem de produção enxuta, usuário não-root
  - [x] Volume nomeado (dados sobrevivem ao restart)
  - [x] Healthcheck do banco antes da aplicação subir
  - [x] Schema inicial aplicado automaticamente no primeiro boot
  - [x] Segredos fora do código, injetados por ambiente
- [ ] Nginx como proxy reverso
- [ ] Backup automatizado do volume do Postgres
- [ ] CI/CD (build, testes, lint, `govulncheck`)
- [ ] Infraestrutura como código (Terraform)
- [ ] Observabilidade

---

## Licença

Distribuído sob a licença MIT. Ver [`LICENSE`](./LICENSE).

A licença cobre os arquivos de infraestrutura e a documentação deste
repositório. O código-fonte da aplicação Ingressa é privado e não está incluído.
