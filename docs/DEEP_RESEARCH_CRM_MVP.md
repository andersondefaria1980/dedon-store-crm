### Deep Research: Arquitetura de MVP para CRM simples (Dedon Store CRM)

Versão: 1.0  
Data: 2026-05-09  
Responsável: pesquisa técnica (base para arquitetura)

---

### 1. Objetivo desta pesquisa

Consolidar diretrizes arquiteturais para um **MVP de CRM simples** com stack **React + Node.js (API REST `/v1`) + PostgreSQL + containers**, com expectativa de **até ~1000 usuários**, cobrindo:

- Estrutura recomendada de componentes
- Decisões práticas de segurança e sessão
- Padrões de integridade no Postgres (unicidade e idempotência)
- Importação CSV robusta e idempotente
- Auditoria consultável sem overengineering
- Observabilidade mínima para operar o MVP
- Plano incremental (marcos) para implementação

---

### 2. Recomendação central

**Começar com um monólito modular** (um deploy, um banco) é a abordagem com melhor custo-benefício para o MVP, reduzindo custo operacional e acelerando iteração, mantendo caminho de evolução para extração futura quando houver necessidade real.

Referência de direção:
- [Martin Fowler, “MonolithFirst”](https://martinfowler.com/bliki/MonolithFirst.html)

---

### 3. Arquitetura alvo do MVP (visão de componentes)

**Frontend (React)**
- SPA com rotas protegidas
- Listagem paginada com filtro por nome/CPF
- Fluxo de cadastro de cliente com validações e suporte a CEP
- Ficha do cliente com painel de relacionamento e histórico de vendas
- Tela de importação de CSV e listagem de importações
- Tela de auditoria consultável (quando aplicável ao perfil)

**Backend (Node.js, REST `/v1`)**

Monólito com módulos internos (limites de responsabilidade claros):

- **Auth e perfis**: login obrigatório, perfis fixos, regras de autorização por rota/ação
- **Clientes**: criação, validação de CPF, busca/paginação, leitura de ficha
- **Relacionamento**: criação de eventos e listagem por cliente
- **Importação CSV**: validação de schema, processamento, associação, idempotência, registro de execuções
- **Auditoria**: registro e consulta de trilha (eventos relevantes)
- **Integrações**: CEP e e-mail (resiliência e fallback)

**Banco (PostgreSQL)**
- Fonte de verdade, constraints e índices como guardrails de integridade

**Execução (containers)**
- Ambiente local e CI com Docker/Compose
- Produção inicial com 1 instância do backend + DB gerenciado; escala horizontal quando necessário

---

### 4. Decisões arquiteturais críticas

#### 4.1 Monólito modular vs microserviços

**Recomendação**: monólito modular no MVP.

Motivos práticos:
- Menos pipeline/deploy e menos custo de operação
- Debug mais simples (stacktrace e logs em um lugar)
- Transações e integridade no mesmo banco
- Menos complexidade de consistência de dados

Referência:
- [Martin Fowler, “MonolithFirst”](https://martinfowler.com/bliki/MonolithFirst.html)

#### 4.2 Autenticação e sessão

O projeto exige login obrigatório e perfis fixos. Para MVP, o principal é escolher um mecanismo com boa segurança operacional e simplicidade.

Diretrizes base:
- Sessões são equivalentes ao fator de autenticação: proteção forte do identificador de sessão
- Rotação/renovação de sessão após login
- Timeout de inatividade e tempo máximo de sessão documentados
- Logout deve invalidar sessão/token

Referências:
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet)

Observação: a pesquisa não determina “cookie session” vs “JWT” como decisão final, mas recomenda privilegiar **simplicidade + revogação + segurança** para o contexto do MVP.

#### 4.3 PostgreSQL como guardião de invariantes

Para um CRM simples, o Postgres deve impor invariantes essenciais:
- **Unicidade de CPF** (constraint)
- **Idempotência de vendas importadas** por chave de negócio (unique index)

Referência primária para `ON CONFLICT`:
- [PostgreSQL Docs: `INSERT` (inclui `ON CONFLICT`)](https://postgresql.org/docs/current/sql-insert.html)

---

### 5. Importação CSV idempotente (padrão recomendado)

Requisitos do projeto:
- Validar formato e colunas obrigatórias
- Associar vendas ao cliente via `codigoCliente`
- Reportar erros por linha (ex.: cliente inexistente, dado inválido)
- Não duplicar vendas já importadas (idempotência por `codigoPedido` + vínculo consistente)
- Registrar execuções/importações

Padrão sugerido para MVP:

- **Pré-validação** de cabeçalhos e tipos: falhar rápido em schema divergente
- **Persistência com idempotência no destino**:
  - Definir `UNIQUE (client_id, codigo_pedido)` ou equivalente
  - Inserir com `INSERT ... ON CONFLICT DO NOTHING` para duplicidade
- **Registro de execução**:
  - Tabela `imports` (status, timestamps, totals)
  - Tabela `import_errors` (linha, motivo, payload mínimo)
- **Processamento**:
  - MVP pode ser síncrono se o tamanho for pequeno e controlado
  - Para arquivos potencialmente grandes, preferir **job assíncrono** no mesmo repositório (worker separado por comando), antes de adotar infraestrutura externa

---

### 6. Auditoria consultável (decisão prática)

O projeto pede auditoria consultável para alterações relevantes (cadastro e relacionamento).

**Recomendação para MVP**: registrar auditoria na camada de aplicação.

Motivos:
- Captura direta do usuário da aplicação e contexto do evento
- Evita custos e armadilhas de migração de triggers genéricas
- Mantém comportamento explícito e versionável no código

Alternativa (para tabelas de baixo throughput): triggers no Postgres, com atenção a migrações e latência.

Referência útil para triggers e trade-offs:
- [Christian Emmer, “Automatic Audit Logging with PostgreSQL Triggers”](https://emmer.dev/blog/automatic-audit-logging-with-postgresql-triggers/)

---

### 7. Observabilidade mínima (que não vira um projeto paralelo)

Objetivo: conseguir responder rapidamente “o que falhou?”, “onde está lento?”, “quantas importações deram erro?”.

**Logs**
- JSON estruturado
- `requestId`, `userId` (quando autenticado), `route`, `statusCode`, `durationMs`, `errorCode`
- Mascarar dados sensíveis (CPF, tokens, senhas)

**Métricas**
- Latência e taxa de erro por endpoint
- Contadores e tempos da importação CSV
- Falhas de autenticação

**Tracing**
- Instrumentar HTTP/Express e Postgres

Referências:
- [OpenTelemetry JavaScript automatic instrumentation](https://opentelemetry.io/docs/instrumentation/js/automatic/)
- [`@opentelemetry/instrumentation-express`](https://www.npmjs.com/package/@opentelemetry/instrumentation-express)
- [`@opentelemetry/instrumentation-pg`](https://www.npmjs.com/package/@opentelemetry/instrumentation-pg)

---

### 8. Guardrails: o que evitar no MVP

- Evitar microserviços sem motivação concreta (complexidade operacional sem benefício proporcional no MVP)
- Evitar importação CSV sem idempotência no banco (duplicações inevitáveis)
- Evitar auditoria somente por triggers genéricos sem considerar usuário do app e migrações
- Evitar tokens longos sem estratégia de revogação e expiração

---

### 9. Plano incremental de implementação (marcos)

#### Marco 0: Fundacional (primeiro deploy utilizável)
- Backend `/v1` com base de auth e perfis fixos
- Banco com migrations e constraints essenciais (CPF único)
- Listagem de clientes paginada com filtro e meta de performance definida
- Observabilidade mínima: logs estruturados e métricas HTTP básicas

#### Marco 1: Ficha do cliente e relacionamento
- Cadastro (criação) com validações e integração CEP com fallback
- Ficha do cliente com leitura consistente
- Registro e listagem de eventos de relacionamento
- Auditoria na aplicação para eventos relevantes

#### Marco 2: Importação CSV e histórico de vendas
- Endpoint de upload + validação de schema
- Processamento com idempotência (unique index + `ON CONFLICT`)
- Registro de importações e relatório por linha
- Exibição de histórico de vendas na ficha do cliente
- Métricas e tracing para importação

#### Marco 3: Robustez operacional
- Job assíncrono para importação se necessário
- Alertas e dashboards mínimos
- Regras de sessão, rotação e timeouts documentadas

