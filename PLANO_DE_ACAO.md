# Plano de Ação — Usage Metering & Billing Engine (Capstone FlyRank)

> Backend que mede uso, aplica limites de plano e calcula custos, com integração Stripe em modo teste.

**Stack escolhida:** Node.js + Fastify + TypeScript, PostgreSQL + Prisma, Zod (validação), Vitest (testes), Stripe SDK oficial (Node).

---

## 0. Decisões técnicas (fechadas antes de codar)

| Item | Decisão |
|---|---|
| Runtime | Node.js 20+ / TypeScript |
| Framework | Fastify |
| Banco | PostgreSQL (Docker local) |
| ORM | Prisma |
| Validação | Zod |
| Testes | Vitest + Supertest |
| Pagamentos | Stripe (test mode) + Stripe CLI para webhooks locais |
| Dinheiro | sempre inteiro em **centavos** (nunca float) |
| Autenticação de tenant | header simples `X-Tenant-Id` ou API key fake (não é o foco do capstone — manter simples) |
| Repo | público, nome `flyrank-capstone-metering-billing` |

**Ação imediata:** criar o repositório no GitHub (público) antes de escrever qualquer código, e clonar aqui em `D:\PROGAMACAO\CAPSTONE-FlyRank`. Ver checklist da Fase 0 abaixo.

---

## Fase 0 — Bootstrap do repositório (~1h, não contido no brief mas necessário)

- [ ] Criar repo público `flyrank-capstone-metering-billing` no GitHub
- [ ] `git init`, primeiro commit vazio com `.gitignore` (node_modules, .env, dist)
- [ ] `npm init -y` + `tsconfig.json` + estrutura de pastas
- [ ] Instalar dependências base: `fastify`, `@fastify/sensible`, `typescript`, `prisma`, `@prisma/client`, `zod`, `stripe`, `dotenv`
- [ ] Instalar dev deps: `vitest`, `light-my-request` (injeção de requests do Fastify em testes), `ts-node`, `@types/*`
- [ ] `docker-compose.yml` com Postgres local
- [ ] `.env.example` com todas as variáveis (sem valores reais)
- [ ] Script `npm run dev`, `npm test`, `npm run build` funcionando com "hello world"

**Estrutura de pastas sugerida:**
```
src/
  routes/          # handlers HTTP (usage, billing, webhooks)
  services/        # lógica de negócio (metering, quota, pricing, stripe)
  db/              # prisma client, seed
  middleware/      # idempotency, error handler, tenant resolver
  lib/             # helpers puros (ex: cálculo de custo de tokens)
prisma/
  schema.prisma
  seed.ts
tests/
  unit/
  integration/
README.md
capstone.yaml
EVIDENCE.md
BUILDLOG.md
.env.example
```

---

## Fase 1 — Design (~4-6h)

### 1.1 Modelo de dados (Prisma schema)

Entidades mínimas:

- **Plan** — `id`, `name` (free/pro), `price_cents`, `api_call_limit`, `ai_token_limit`, `stripe_price_id`
- **Tenant** — `id`, `name`, `email`, `plan_id`, `stripe_customer_id`, `stripe_subscription_id`, `current_period_start`, `current_period_end`
- **UsageEvent** — `id`, `tenant_id`, `idempotency_key` (**unique**), `type` (`api_call` | `ai_tokens`), `quantity`, `token_breakdown` (jsonb: input/cached_input/output/reasoning, só para `ai_tokens`), `cost_cents`, `created_at`
- **WebhookEvent** — `id`, `stripe_event_id` (**unique**), `type`, `payload`, `received_at` — usado só para deduplicar webhooks Stripe

**Regra de idempotência:** constraint `UNIQUE(tenant_id, idempotency_key)` na tabela `UsageEvent`. Se a mesma chave chegar de novo, retornar o evento já existente (200) em vez de criar outro.

- [ ] Desenhar o `schema.prisma` com as 4 tabelas acima
- [ ] Rodar `prisma migrate dev` e confirmar migração aplicada
- [ ] Escrever `seed.ts` com os planos Free/Pro e 1 tenant de teste

### 1.2 Definição dos planos

| Plano | Preço | Limite API calls/mês | Limite AI tokens/mês |
|---|---|---|---|
| Free | R$0 | 1.000 | 100.000 |
| Pro | R$99 (9900 cents) | 100.000 | 5.000.000 |

(valores ilustrativos — ajustar, o importante é que sejam claros e testáveis)

### 1.3 Regras de resposta HTTP (decisão de design importante)

- **429 Too Many Requests** → tenant está **dentro do plano atual mas estourou a cota do período** (throttle temporário / aguardar próximo ciclo). Usado quando ainda faz sentido tentar de novo depois.
- **402 Payment Required** → tenant precisa **fazer upgrade** para continuar usando (ex: Free bateu o teto rígido e a única saída é virar Pro). Resposta deve incluir link/instrução para checkout.

Documentar essa regra explicitamente no README — é um dos pontos que os avaliadores vão testar (probes comportamentais).

### 1.4 Contrato da API

| Método | Rota | Descrição |
|---|---|---|
| POST | `/usage/api-call` | registra 1 evento de chamada de API (idempotente via header) |
| POST | `/usage/ai-tokens` | registra evento de uso de tokens de IA (input/cached/output/reasoning) |
| GET | `/usage/summary` | uso atual, limites do plano, custo acumulado do período |
| POST | `/billing/checkout` | cria Stripe Checkout Session para upgrade Free→Pro |
| POST | `/webhooks/stripe` | recebe webhooks (verificação de assinatura + dedup) |
| GET | `/health` | healthcheck |

Header obrigatório em `POST /usage/*`: `Idempotency-Key: <uuid>`.

- [ ] Escrever o contrato de API em `README.md` (request/response de cada rota, incluindo exemplos de erro 429/402)
- [ ] Definir schemas Zod para cada payload

---

## Fase 2 — Lógica central de billing (~9-13h)

### 2.1 Idempotência
- [ ] Middleware/service que, dado `tenant_id + idempotency_key`, verifica se já existe `UsageEvent` — se sim, retorna o evento existente sem criar novo
- [ ] Constraint de banco (`UNIQUE`) como segunda linha de defesa contra race condition (duas requisições simultâneas)
- [ ] Teste: enviar a mesma requisição 2x (mesma idempotency key) → só 1 evento no banco, resposta idêntica

### 2.2 Aplicação de cotas
- [ ] Service `checkQuota(tenant, type)` que soma uso do período atual e compara com limite do plano
- [ ] Retornar 429 quando estourar cota mas ainda há tolerância / faz sentido reter
- [ ] Retornar 402 quando exigir upgrade (ex: Free excedeu hard cap)
- [ ] Teste: consumir até o limite, próxima chamada deve falhar com o status correto e corpo explicando o motivo

### 2.3 Reset de período
- [ ] Definir janela de billing (mensal, baseada em `current_period_start/end` do tenant)
- [ ] Query de uso deve sempre filtrar pelo período vigente

---

## Fase 3 — Integração Stripe (~8-12h)

### 3.1 Setup
- [ ] Criar conta Stripe (test mode), pegar chaves de teste
- [ ] Criar produto "Pro" + price no dashboard (ou via script), salvar `stripe_price_id`
- [ ] Instalar Stripe CLI, autenticar (`stripe login`)

### 3.2 Checkout
- [ ] `POST /billing/checkout` cria uma Stripe Checkout Session (modo assinatura) vinculada ao `stripe_customer_id` do tenant (criar customer se não existir)
- [ ] Retornar a URL de checkout
- [ ] Ao completar checkout no navegador (test mode, cartão `4242 4242 4242 4242`), o tenant deve ser promovido a Pro **via webhook**, não via redirect direto (mais correto/realista)

### 3.3 Webhooks
- [ ] `POST /webhooks/stripe` valida assinatura com `stripe.webhooks.constructEvent` usando `STRIPE_WEBHOOK_SECRET`
- [ ] Rejeitar (400) qualquer requisição sem assinatura válida — **este é um dos probes de avaliação (webhook forjado)**
- [ ] Deduplicar por `stripe_event_id` (tabela `WebhookEvent`) — reprocessar o mesmo evento não deve aplicar a mudança 2x
- [ ] Tratar pelo menos: `checkout.session.completed` (ativa Pro), `customer.subscription.deleted` (volta a Free)
- [ ] Testar localmente com `stripe listen --forward-to localhost:3000/webhooks/stripe` e `stripe trigger checkout.session.completed`

**Importante:** para o webhook, é preciso do **raw body** (não JSON parseado) nessa rota específica, porque a verificação de assinatura Stripe precisa do payload bruto. No Fastify isso se faz registrando um `addContentTypeParser('application/json', { parseAs: 'buffer' }, ...)` só na rota do webhook (ou isolando essa rota num plugin próprio com `Content-Type` customizado), em vez do parser JSON default do `@fastify/*`.

---

## Fase 4 — Cálculo de custo + testes + documentação (~7-10h)

### 4.1 Regras de precificação de tokens de IA
Regras do brief que precisam virar código explícito e testável:
- Tokens de entrada **em cache** são mais baratos que tokens de entrada normais → preço diferente por categoria
- Tokens de **raciocínio** (reasoning) contam como **saída** para fins de custo (não como uma categoria à parte)
- Categorias **não podem ser somadas** ingenuamente — cada uma tem preço próprio; o custo total é a soma dos custos parciais, não a soma das quantidades multiplicada por um preço único

Exemplo de tabela de preço (por 1M tokens, valores ilustrativos):
| Categoria | Preço |
|---|---|
| Input normal | $3.00 |
| Input em cache | $0.30 |
| Output (inclui reasoning) | $15.00 |

- [ ] Função pura `calculateAiTokenCost({input, cachedInput, output, reasoning})` → retorna centavos
- [ ] `output_total = output + reasoning` antes de aplicar o preço de output
- [ ] Testes unitários cobrindo cada categoria isolada + combinação
- [ ] Função pura `calculateApiCallCost(quantity)` (custo fixo por chamada, se aplicável ao plano)

### 4.2 Testes (mapeando para as 5 probes comportamentais do avaliador)
- [ ] Idempotência: mesma requisição 2x → 1 evento só
- [ ] Cota estourada → 429 com corpo claro
- [ ] Necessidade de upgrade → 402 com corpo claro
- [ ] Webhook forjado (assinatura inválida) → 400
- [ ] Webhook duplicado (mesmo `stripe_event_id` 2x) → processado só uma vez
- [ ] Checkout completo → tenant muda de plano corretamente
- [ ] Cálculo de custo de tokens IA bate com a tabela de preços (casos unitários + caso combinado)

- [ ] Rodar cobertura e garantir que os cálculos de dinheiro e as regras de idempotência/cota estão 100% cobertos

### 4.3 Documentação
- [ ] `README.md`: como rodar localmente, contrato de API completo, decisões de design (429 vs 402, regras de pricing), como testar webhooks
- [ ] `capstone.yaml`: manifesto para o avaliador (comando de start, comando de test, portas, variáveis obrigatórias)
- [ ] `EVIDENCE.md`: cada item do checklist de "definição de pronto" com prova (print, trecho de log, comando + saída)
- [ ] `BUILDLOG.md`: honesto sobre onde IA ajudou (ex: "Claude gerou o boilerplate do middleware de idempotência, revisei e ajustei a constraint de unicidade"), decisões tomadas, dificuldades
- [ ] `.env.example` atualizado com todas as chaves usadas (`DATABASE_URL`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_PRICE_ID_PRO`, etc.) — **sem nenhum valor real**

---

## Fase 5 — Preparação da demo (~2-3h)

Roteiro de 6 minutos (praticar com cronômetro):

1. **(1 min)** Mostrar `/usage/summary` de um tenant Free perto do limite → estourar cota → 429/402 claro
2. **(1 min)** Reenviar a mesma requisição (mesma idempotency key) → mostrar que não duplicou cobrança/evento
3. **(2 min)** Fazer checkout Stripe ao vivo (cartão de teste) → mostrar webhook chegando no terminal (`stripe listen`) → tenant vira Pro no banco/summary
4. **(1 min)** Forjar um webhook (curl com assinatura errada) → mostrar 400
5. **(1 min)** Mostrar os números de uso/limite/custo do summary batendo com o que os testes automatizados verificam

- [ ] Preparar dados de seed que deixem o cenário "quase no limite" pronto sem precisar gerar 1000 requisições ao vivo
- [ ] Ensaiar a demo pelo menos 1x cronometrando
- [ ] Ter um terminal já com `stripe listen` rodando antes de começar

---

## Checklist de entrega final

- [ ] `README.md`
- [ ] `capstone.yaml`
- [ ] `EVIDENCE.md`
- [ ] `BUILDLOG.md`
- [ ] `.env.example`
- [ ] Repositório público no GitHub, nome `flyrank-capstone-metering-billing`
- [ ] Nenhum secret commitado (checar histórico do git também, não só o estado atual)
- [ ] Todo valor monetário armazenado como inteiro em centavos
- [ ] `npm test` roda e passa do zero (clone limpo)
- [ ] Comando de run documentado e funcionando

---

## Cronograma sugerido (30-45h totais)

| Fase | Horas | Quando |
|---|---|---|
| 0. Bootstrap | ~1h | Dia 1 |
| 1. Design | 4-6h | Dia 1-2 |
| 2. Lógica central | 9-13h | Dia 2-4 |
| 3. Stripe | 8-12h | Dia 4-6 |
| 4. Custo + testes + docs | 7-10h | Dia 6-7 |
| 5. Demo | 2-3h | Dia 8 |

---

## Riscos e mitigação

| Risco | Mitigação |
|---|---|
| Webhook signature verification quebra por causa do parser de JSON padrão do Fastify | Registrar `addContentTypeParser` com `parseAs: 'buffer'` isolado na rota `/webhooks/stripe` (plugin/encapsulamento próprio), parser JSON normal nas demais rotas |
| Race condition na idempotência (2 requisições simultâneas) | Confiar na constraint `UNIQUE` do banco, não só na checagem em memória |
| Confundir 429 com 402 | Documentar a regra em uma linha no README e testar os dois casos explicitamente |
| Soma ingênua de categorias de token | Escrever teste unitário específico para pegar esse erro antes do avaliador |
| Secret vazado no commit | `.gitignore` com `.env` desde o primeiro commit; nunca usar `git add .` sem revisar `git status` |

---

## Próximos passos imediatos

1. Criar o repositório GitHub público `flyrank-capstone-metering-billing`
2. Rodar Fase 0 (bootstrap) neste diretório
3. Voltar aqui e começar Fase 1 (schema Prisma + contrato de API)
