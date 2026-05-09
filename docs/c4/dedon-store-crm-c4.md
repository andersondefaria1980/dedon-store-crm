# C4 Diagrams - Dedon Store CRM

## Arquivos gerados

**Criados**:
- `dedon-store-crm-c1.puml` - System Context
- `dedon-store-crm-c2.puml` - Container
- `dedon-store-crm-c3.puml` - Component
- `dedon-store-crm-c4.puml` - Code (class diagrams)

## Idioma detectado

O FDD está em **Português (pt-BR)**. Todos os diagramas foram gerados em português com acentuação correta. Termos técnicos e nomes de tecnologias foram mantidos em inglês quando apropriado (ex.: API, CSV, PostgreSQL).

## Elementos explícitos extraídos do FDD

- Nome do sistema: Dedon Store CRM (v1)
- Atores: Vendedor, Gerente, Dono, Suporte
- Containers: Frontend (React), API (Node.js /v1), PostgreSQL
- Sistemas externos: Serviço CEP, Serviço de E-mail, PDV (CSV)
- Endpoints e contratos públicos: `/v1/auth/login`, `/v1/clients`, `/v1/imports/sales`, `/v1/audit/events`, entre outros (ver seção 5 do FDD)
- Invariantes e regras: unicidade de CPF, idempotência por `codigoPedido`, sem edição/exclusão de histórico em v1

## Inferências documentadas

- Autenticação: assumido **JWT** como padrão provável para SPA React (documentar decisão na implementação). Justificativa: FDD menciona token ou sessão como hipótese.
- Versões: assumidas versões LTS (React 18+, Node 20+, PostgreSQL 15+) na ausência de especificações.
- Orquestração: assumido `docker-compose` para testes locais, conforme menção a containers para validação local.
- Idempotência de importação: inferida implementação por chave única composta `(codigoPedido, codigoCliente)` no banco.

Todas as inferências acima foram anotadas aqui e deverão ser confirmadas durante a implementação; não foram adicionadas como informações factuais nos diagramas além de notas concisas.

## Itens excluídos (confirmados no FDD)

- App mobile nativo, integrações diretas PDV via API, gestão avançada de permissões, edição/exclusão de histórico na v1, busca textual no histórico.

## Descrição resumida dos diagramas

### C1 - System Context
- Mostra Dedon Store CRM e atores (Vendedor, Gerente, Dono, Suporte) e integrações externas (Serviço CEP, Serviço de E-mail, PDV via CSV).

### C2 - Container
- Mostra Frontend React, API Node.js `/v1`, PostgreSQL, e integrações externas (CEP, E-mail, CSV).

### C3 - Component
- Decompõe a API em componentes: API Routes, Auth Service, Client Service, Relationship Service, Import Service, Audit Service e Database Layer.

### C4 - Code
- Diagrama em nível de código com pacotes: Public API (controllers), Authentication, Clients (struct `Client` e `ClientService`), Importação (ImportService, ImportResult), Audit (AuditEvent, AuditService) e interfaces de repositório.

## Arquivos criados

- `docs/c4/dedon-store-crm-c1.puml`
- `docs/c4/dedon-store-crm-c2.puml`
- `docs/c4/dedon-store-crm-c3.puml`
- `docs/c4/dedon-store-crm-c4.puml`

## Próximos passos recomendados

1. Revisão interna dos .puml para confirmar todas as inferências (autenticação, versões, estratégia de importação).
2. Gerar PNGs com `plantuml` localmente se desejar imagens prontas (posso executar se autorizar). Exemplo de comando:

```bash
plantuml docs/c4/dedon-store-crm-c1.puml
plantuml docs/c4/dedon-store-crm-c2.puml
plantuml docs/c4/dedon-store-crm-c3.puml
plantuml docs/c4/dedon-store-crm-c4.puml
```

3. Confirmar decisões abertas (JWT vs Sessão, versões, processamento síncrono vs assíncrono da importação) para ajustar diagramas e código.

## Checklist de conformidade (resumo)

- [x] Arquivos `.puml` criados com `@startuml` / `@enduml` e `!pragma charset UTF-8`
- [x] C1-C3 usam `!include <C4/...>` e `SHOW_LEGEND()`
- [x] C4 usa diagramas de classe (sem include C4)
- [x] Títulos seguem o padrão `title C[N] • [Nível] - Dedon Store CRM`
- [x] Notas concisas e termos técnicos mantidos em inglês quando aplicável

---

Se quiser que eu gere as imagens PNG agora ou faça a revisão interna e correções automáticas, diga qual opção prefere.# Diagramas C4 — Dedon Store CRM (entrega v1)

## Arquivos PlantUML criados

**Criados**

- `dedon-store-crm-c1.puml`: diagrama C1 Contexto do Sistema
- `dedon-store-crm-c2.puml`: diagrama C2 Container
- `dedon-store-crm-c3.puml`: diagrama C3 Component (dentro do backend)
- `dedon-store-crm-c4.puml`: diagrama C4 Nível de Código (contratos REST `/v1` e DTOs)

**Omitidos por falta de informação**

Nenhum nível foi omitido. O arquivo `docs/FDD.md` fornece contexto, stack, limites externos, agrupamento lógico do backend e lista de endpoints com exemplos suficientes para C1 até C4.

Para renderizar, use uma ferramenta compatível com PlantUML e com a biblioteca C4 (includes `C4_Context`, `C4_Container`, `C4_Component`).

---

## Sumário da análise

### Elementos explícitos do FDD (`docs/FDD.md`)

- **Escopo técnico**: monólito web; API REST JSON versionada `/v1`; frontend React; backend Node.js; PostgreSQL; containers; observabilidade mínima; auditoria consultável.
- **Atores/perfil**: vendedor, gerente, dono da loja, suporte; autenticação obrigatória e RBAC simplificado por perfil fixo.
- **Fluxos externos**: serviço de CEP outbound; provedor de e-mail outbound; importação inbound por CSV manual (sem integração PDV direta nesta etapa).
- **Endpoints nominalmente descritos**: autenticação (`POST /v1/auth/login`); clientes (`GET`, `POST /v1/clients`); relacionamento (`GET`, `POST` em `/v1/clients/:id/relationship-events`); vendas na ficha (`GET /v1/clients/:id/sales`); CEP via API (`GET /v1/address/by-cep`); importações (`POST /v1/imports/sales`, `GET /v1/imports`); auditoria (`GET /v1/audit/events`).
- **Regras produto relacionadas aos diagramas**: unicidade de CPF; idempotência de importação usando `codigoPedido` e vínculo consistente ao cliente; invariantes sobre auditoria; matriz HTTP de erros; métricas, logs e tracing; decisões opcionais (JWT versus sessão, processamento síncrono ou assíncrono da importação, healthchecks).

### Inferências (documentadas apenas aqui na análise)

- **Nome do servidor HTTP**: “Express ou equivalente Node”, pois o FDD não fecha framework; apenas Node.js aparece como stack backend.
- **Local da consulta CEP no navegador**: o FDD cita frontend que dispara fluxo ou “BFF”; o diagrama de componentes tratou `/v1/address/by-cep` como parte do backend, coerente com não expor chaves de provedor no browser.
- **Componente `Observabilidade`**: aparece dentro do boundary do backend porque o FDD exige métricas, logs e tracing acoplados às requisições e jobs; pode ser biblioteca middleware em vez de serviço separado.
- **`RotasSaudeOpcional` no C4**: health/readiness aparecem no FDD como hipótese; mantidos apenas como elemento opcional para não sobredesenhar obrigatoriedade antes da implementação.
- **DTOS de página de relacionamento/vendas/import/auditoria**: corpos exatos nem sempre detalham todos os campos; caixas de DTO marcadas para alinhamento posterior ao schema OpenAPI e ao modelo físico PostgreSQL.

### Exclusões confirmadas em relação aos diagramas

Conforme o FDD não incluem no escopo atual: aplicativo mobile nativo; WhatsApp e automações de marketing; PDV por API ao vivo; edição do cadastro de cliente depois da criação; busca dentro do texto do histórico de relacionamento ou de vendas; edição/remoção de eventos após criados na primeira entrega; matriz granular de permissões.

### Natureza dos componentes (C4 modelo)

Serviços de CEP e e-mail são **sistemas externos** (processos e APIs fora da aplicação). OpenTelemetry/logging instrumentam o backend **dentro do processo** do Node como bibliotecas empacotadas, não aparecem como containers separados no C2.


## Descrições por diagrama

### C1 — Contexto do sistema

**Público-alvo**: patrocinadores e produto. **Elementos**: quatro personas operacionais, o sistema Dedon Store CRM e dois externos (CEP, e-mail). **Valor**: mostra onde o CRM desloca trabalho antes feito só em planilhas e faz explícito que o PDV não é integração direta nesta fase.


### C2 — Container

**Público-alvo**: líder técnico e arquitetura. **Contêineres**: SPA React, backend Node/API `/v1`, PostgreSQL gerenciado no desenho lógico, mais integrações HTTPS/SMTP. **Implantação**: execução em containers local e eventual cloud; relacionamentos HTTPS entre browser e backend e TCP/pg com o banco.


### C3 — Component (backend API)

**Público-alvo**: desenvolvedores sênior. **Interior do boundary backend**: pipeline HTTP que encaminha módulos de autenticação, clientes, relacionamento, vendas expostas após CSV, importação, auditoria, proxy CEP, e-mail externo e observabilidade. **Valor**: relaciona cada rota importante do FDD ao módulo responsável antes de granularizar código.


### C4 — Código / contratos

**Público-alvo**: desenvolvedores implementando MVP. Organiza cada família REST descrita pelo FDD, amarra DTO aos exemplos JSON do documento, e consolida em notas paralelas invariantes convenções erro resiliência e observabilidade para manter comportamento aceitável alinhado ao aceite técnico do próprio FDD.
