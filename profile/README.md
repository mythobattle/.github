```
    ███╗   ███╗██╗   ██╗████████╗██╗  ██╗ ██████╗ ██████╗  █████╗ ████████╗████████╗██╗     ███████╗
    ████╗ ████║╚██╗ ██╔╝╚══██╔══╝██║  ██║██╔═══██╗██╔══██╗██╔══██╗╚══██╔══╝╚══██╔══╝██║     ██╔════╝
    ██╔████╔██║ ╚████╔╝    ██║   ███████║██║   ██║██████╔╝███████║   ██║      ██║   ██║     █████╗
    ██║╚██╔╝██║  ╚██╔╝     ██║   ██╔══██║██║   ██║██╔══██╗██╔══██║   ██║      ██║   ██║     ██╔══╝
    ██║ ╚═╝ ██║   ██║      ██║   ██║  ██║╚██████╔╝██████╔╝██║  ██║   ██║      ██║   ███████╗███████╗
    ╚═╝     ╚═╝   ╚═╝      ╚═╝   ╚═╝  ╚═╝ ╚═════╝ ╚═════╝ ╚═╝  ╚═╝   ╚═╝      ╚═╝   ╚══════╝╚══════╝
                                Card Game — Mythology Battle Arena
                                      https://mythobattle.com

```

<div align="center">

[![Ruby Version](https://img.shields.io/badge/ruby-3.4.5-CC342D?logo=ruby)](https://www.ruby-lang.org/)
[![Rails Version](https://img.shields.io/badge/rails-8.0.4-CC342D?logo=rubyonrails)](https://rubyonrails.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14+-blue.svg?logo=postgresql)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-6+-red.svg?logo=redis)](https://redis.io/)
[![License](https://img.shields.io/badge/License-MIT-lightgrey.svg)](LICENSE)

</div>

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  MYTHOBATTLE — Ruby on Rails 8.0.4 + Hotwire + Three.js                      ║
╠══════════════════════════════════════════════════════════════════════════════╣
║  Card game single-player baseado em mitologia grega, egípcia e nórdica.      ║
║  43 cartas · JWT Auth · IA com 3 dificuldades · Animações 3D                 ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

<details>
<summary><kbd>▶ Key Features (click to expand)</kbd></summary>

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  [■] JWT Authentication       — Middleware Rack sem Devise                  │
│  [■] 43 Cartas Míticas        — 15 gregas, 14 egípcias, 14 nórdicas         │
│  [■] Mecânica Super Trunfo    — 5 rodadas, escolha de atributo              │
│  [■] IA com 3 dificuldades    — easy / normal / hard                        │
│  [■] Animação 3D              — Virada de carta com Three.js + Stimulus     │
│  [■] Coleção de Cartas        — Sistema de coins e desbloqueio              │
│  [■] Enciclopédia Pública     — Lore em português, sem login                │
│  [■] Hotwire                  — Turbo Frames para updates sem reload        │
│  [■] HashID URLs              — IDs obfuscados nas rotas                    │
│  [■] Rate Limiting            — Rack::Attack no endpoint de login           │
│  [■] Autorização Pundit       — Escopo por usuário em matches e collection  │
│  [■] Serialização Blueprinter — JSON limpo e performático                   │
│  [■] Segurança                — Brakeman + bundler-audit no CI              │
│  [■] Testes RSpec             — Models, services e requests                 │
│  [■] Foil Cards               — 9 cartas com efeito shimmer CSS             │
└─────────────────────────────────────────────────────────────────────────────┘
```

</details>

---

## Table of Contents

```
┌──────────────────────────────────────────────────────┐
│  01 · Quick Start                                    │
│  02 · Technology Stack                               │
│  03 · Architecture                                   │
│  04 · Setup                                          │
│  05 · API Endpoints                                  │
│  06 · Game Mechanics                                 │
│  07 · Testing                                        │
│  08 · Security                                       │
│  09 · Deployment                                     │
└──────────────────────────────────────────────────────┘
```

---

## 01 · Quick Start

<details>
<summary><kbd>▶ Option 1: Docker (Recommended)</kbd></summary>

```bash
# Start all services (Rails, PostgreSQL, Redis)
docker compose up -d

# Setup database and seed cards
docker compose exec web rails db:create db:migrate db:seed

# Access the app
open http://localhost:3000
```

</details>

<details>
<summary><kbd>▶ Option 2: Local Development (Without Docker)</kbd></summary>

```bash
# Install dependencies
bundle install

# Copy environment variables
cp .env.example .env

# Setup database
rails db:create db:migrate db:seed

# Start Redis (separate terminal)
redis-server

# Start Rails server
rails server

# Access the app
open http://localhost:3000
```

</details>

```
  App:      http://localhost:3000
  API:      http://localhost:3000/api/v1
  Cards:    http://localhost:3000/cards
```

---

## 02 · Technology Stack

```
╔══════════════════════╦════════════════════════════════════════════════════╗
║  LAYER               ║  TECHNOLOGY                                        ║
╠══════════════════════╬════════════════════════════════════════════════════╣
║  Language            ║  Ruby 3.4.5                                        ║
║  Framework           ║  Rails 8.0.4 (Monolith)                            ║
║  Database            ║  PostgreSQL 14+                                    ║
║  Frontend            ║  Hotwire (Turbo + Stimulus)                        ║
║  3D Animations       ║  Three.js (via importmap CDN)                      ║
║  CSS                 ║  Tailwind CSS                                      ║
║  Assets              ║  Propshaft + Importmap (sem bundler JS)            ║
║  Authentication      ║  JWT (Rack middleware sem Devise)                  ║
║  URL Obfuscation     ║  HashID (Base62)                                   ║
║  Background Jobs     ║  Solid Queue                                       ║
║  Caching             ║  Solid Cache + Redis                               ║
║  Authorization       ║  Pundit                                            ║
║  Serialization       ║  Blueprinter                                       ║
║  Rate Limiting       ║  Rack::Attack                                      ║
║  Logging             ║  Lograge                                           ║
║  Testing             ║  RSpec, FactoryBot, Shoulda Matchers               ║
║  Security            ║  Brakeman, bundler-audit                           ║
║  Deploy              ║  Kamal                                             ║
╚══════════════════════╩════════════════════════════════════════════════════╝
```

---

## 03 · Architecture

MythoBattle segue uma arquitetura de **monolito modular**:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  MODULE             │  RESPONSIBILITY                                       │
├─────────────────────┼───────────────────────────────────────────────────────┤
│  auth               │  JWT service, middleware e controllers de sessão      │
│  cards              │  Model, serializer, policy e controller de cartas     │
│  game               │  MatchService, CpuAiService, models e controllers     │
│  collection         │  Coleção do jogador, coins e desbloqueio              │
└─────────────────────┴───────────────────────────────────────────────────────┘
```

```
app/
  modules/
    auth/           controllers/, services/
    cards/          controllers/, models/, serializers/, policies/
    game/           controllers/, models/, services/, serializers/, policies/
    collection/     controllers/, models/, serializers/
  middlewares/
    jwt_authentication.rb
```

---

## 04 · Setup

### Variáveis de Ambiente

```bash
cp .env.example .env
```

| Variável              | Descrição                          |
|-----------------------|------------------------------------|
| `DATABASE_URL`        | URL de conexão PostgreSQL          |
| `REDIS_URL`           | URL do Redis                       |
| `JWT_SECRET`          | Chave secreta para tokens JWT      |
| `RAILS_MASTER_KEY`    | Master key do Rails credentials    |

### Database

```bash
rails db:create db:migrate db:seed
```

O seed carrega as 30 cartas míticas com atributos balanceados por raridade.

---

## 05 · API Endpoints

```
POST   /api/v1/auth/register          — Cria conta (username, email, senha)
POST   /api/v1/auth/login             — Login, retorna JWT (24h)

GET    /api/v1/cards                  — Lista cartas (paginado, público)
GET    /api/v1/cards/:id              — Detalhes de uma carta (público)

POST   /api/v1/matches                — Inicia nova partida  [auth]
GET    /api/v1/matches/:id            — Estado da partida    [auth]
POST   /api/v1/matches/:id/play       — Joga uma rodada      [auth]

GET    /api/v1/collection             — Coleção do jogador   [auth]
```

---

## 06 · Game Mechanics

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  REGRAS DA PARTIDA                                                          │
├─────────────────────────────────────────────────────────────────────────────┤
│  • Partida com 5 rodadas                                                    │
│  • Jogador escolhe carta + atributo (Força, Agilidade, Magia, Defesa)       │
│  • CPU responde de acordo com a dificuldade configurada                     │
│  • Vitória: +10 coins  |  Derrota: +2 coins                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│  DIFICULDADES                                                               │
├─────────────────────────────────────────────────────────────────────────────┤
│  easy    — CPU escolhe carta aleatória                                      │
│  normal  — CPU escolhe a melhor carta para o atributo escolhido             │
│  hard    — CPU antecipa o deck do jogador e contra-ataca                    │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Cartas

- 43 cartas: 15 gregas, 14 egípcias, 14 nórdicas
- Atributos: Força, Agilidade, Magia, Defesa (1–100, soma ~200)
- Raridades: `common`, `rare`, `epic`, `legendary`
- 9 cartas foil com efeito shimmer CSS (todas as legendárias)

---

## 07 · Testing

```bash
# Rodar todos os testes
bundle exec rspec

# Rodar por contexto
bundle exec rspec spec/models/
bundle exec rspec spec/services/
bundle exec rspec spec/requests/
```

Cobertura mínima esperada:

| Camada   | Cobertura |
|----------|-----------|
| Models   | 100%      |
| Services | 90%       |
| Requests | 80%       |

---

## 08 · Security

```bash
# Análise estática de segurança
bundle exec brakeman

# Auditoria de dependências
bundle exec bundler-audit check --update
```

- JWT Bearer token em todas as rotas `/api/`
- CSRF protection nas rotas HTML
- Rack::Attack: rate limit em `/api/v1/auth/login` (5 req/min por IP)
- Strong parameters obrigatório em todos os controllers
- IDs sequenciais nunca expostos nas URLs (HashID)
- Pundit para escopo por usuário em matches e collection

---

## 09 · Deployment

MythoBattle usa [Kamal](https://kamal-deploy.org/) para deploy.

```bash
# Primeiro deploy
kamal setup

# Deploys subsequentes
kamal deploy

# Verificar status dos containers
kamal details
```

Configuração em `.kamal/secrets` e `config/deploy.yml`.

---

## Definition of Done

Uma feature está pronta quando:

1. Código implementado e passando RuboCop (0 offenses)
2. Specs passando
3. Brakeman sem warnings críticos
4. Funciona no browser sem JS errors no console
5. `rails db:seed` roda sem erros

---

## Fora de Escopo (v1)

- Multiplayer real-time
- Loja de pacotes com pagamento
- Ranking global
- Modo torneio
- App mobile
