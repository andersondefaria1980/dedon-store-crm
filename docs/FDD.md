### FDD: Dedon Store CRM (entrega v1)

Versão: 1.0  
Data: 2026-05-08  
Responsável: equipe técnica (owner de produto: Anderson de Faria)

---

### 1. Contexto e motivação técnica

Substituir planilhas compartilhadas por um **monólito web** com **API REST JSON versionada em `/v1`**, **frontend React**, **backend Node.js** e **PostgreSQL** como fonte de verdade, empacotado em **containers** para validação local antes da definição de cloud.

O problema técnico central é **centralizar estado consistente** (cadastro de cliente, histórico de relacionamento, vendas importadas do PDV) com **autenticação obrigatória**, **perfis fixos**, **auditoria consultável**, **importação idempotente de CSV** e **observabilidade mínima**, sem integração direta com o PDV nesta fase.

Atores: **vendedor**, **gerente**, **dono**, **suporte** (perfis fixos); limites: sem app nativo, sem matriz avançada de permissões, sem edição de cadastro de cliente nem edição ou exclusão de histórico de relacionamento na primeira entrega, conforme PRD.

Encaixe no desenho de alto nível: um único deploy com frontend e API, PostgreSQL relacional, integrações outbound para **CEP** e **e-mail** (provedores a definir), importação inbound por arquivo CSV manual.

---

### 2. Objetivos técnicos

- **Latência de busca**: listagem com filtro por nome ou CPF com resposta **inferior a 2 segundos** em condições normais (meta de produto).
- **Endpoints síncronos**: meta de **p95 abaixo de 150 ms**, exceto importação de CSV que pode ser mais longa conforme tamanho do arquivo (hipótese de meta).
- **Integridade**: **unicidade de CPF** no cadastro; **importação idempotente** de vendas sem duplicar pedido (chave de negócio mínima: `codigoPedido` mais vínculo consistente ao cliente).
- **Segurança**: login obrigatório, autorização por perfil nas rotas e ações previstas, senhas com hash seguro, TLS em produção quando hospedado (hipótese), sessões protegidas (hipótese).
- **Observabilidade**: logs estruturados, métricas de erro por endpoint, alertas básicos de indisponibilidade, auditoria persistida e consultável para eventos relevantes de cadastro e histórico de relacionamento.
- **Disponibilidade**: **99,5%** uptime mensal (meta de produto).

---

### 3. Escopo e exclusões

**Incluído**

- Autenticação obrigatória e perfis fixos: vendedor, gerente, dono, suporte.
- Cadastro de cliente (criação) com validações, abertura da ficha após salvar; listagem paginada com filtro por nome ou CPF e estado vazio com mensagem definida no PRD.
- Ficha do cliente com painel direito para histórico de relacionamento (criação e listagem).
- Importação manual de CSV de vendas do PDV: validação de formato e colunas, processamento, associação por `codigoCliente`, relatório de erros por linha, registro de execuções de importação, idempotência.
- Histórico de vendas na ficha após importação bem-sucedida.
- Auditoria consultável para alterações relevantes em cadastro e em histórico de relacionamento.
- Integrações: serviço de CEP (preenchimento de endereço no cadastro); serviço de e-mail para fluxos operacionais suportados (ex.: recuperação de acesso).
- Containerização para testes locais; APIs em `/v1`.

**Excluído**

- App mobile nativo; automações de marketing; integração direta PDV via API; segmentação avançada; WhatsApp.
- Gestão avançada de permissões (papéis customizados, delegação fina).
- Edição de cadastro de cliente após criação (primeira entrega).
- Busca textual dentro do histórico de relacionamento ou dentro do histórico de vendas (primeira entrega).
- Edição ou exclusão de registros de histórico de relacionamento após salvo (primeira entrega), salvo decisão explícita futura fora deste escopo.

---

### 4. Fluxos detalhados e diagramas

**Fluxo principal (sessão e uso do CRM)**

- Usuário acessa o frontend; sem sessão válida, é direcionado ao login.
- Backend valida credenciais, associa perfil fixo, estabelece sessão ou token (detalhe de mecanismo: hipótese JWT ou sessão servidor, a confirmar na implementação).
- Usuário navega para listagem de clientes, aplica filtro nome ou CPF, abre ficha.
- Para novo cliente: preenche formulário; opcionalmente informa CEP e recebe preenchimento assistido; salva; sistema valida, persiste, audita criação, retorna sucesso e exibe ficha.
- Na ficha: registra evento de relacionamento; sistema valida, persiste, audita, atualiza lista no painel direito.
- Na tela de importação: seleciona CSV; sistema valida cabeçalhos e tipos, processa em transação ou lotes conforme implementação, ignora ou reporta linhas com cliente inexistente, aplica idempotência por pedido, persiste execução de importação, atualiza listagens; vendas aparecem na ficha por cliente.

**Fluxos alternativos e exceções**

- CPF duplicado ou inválido: rejeição com mensagem clara; sem persistência.
- CSV com colunas divergentes ou arquivo inválido: bloqueio antes de processar linhas; mensagem explícita.
- Linhas com dados inválidos: importação parcial permitida conforme política, com contagem e detalhamento por linha (PRD: reportar “X linhas com erro”).
- `codigoCliente` sem cliente correspondente: linha não importada; consta no relatório.
- Pedido já importado: não duplicar (idempotência).
- CEP indisponível ou não encontrado: usuário preenche manualmente; sem bloquear salvamento por falha do serviço externo (fallback operacional).
- E-mail de recuperação falha: erro registrado; usuário pode tentar novamente; mensagem genérica ao cliente final por segurança (detalhar política na implementação).

**Diagramas** (opcional)

```mermaid
sequenceDiagram
    participant U as Usuário
    participant FE as Frontend React
    participant API as API Node /v1
    participant DB as PostgreSQL
    participant CEP as Serviço CEP
    U->>FE: Login
    FE->>API: POST /v1/auth/login
    API->>DB: validar usuário
    API-->>FE: sessão ou token
    U->>FE: Cadastro cliente + CEP
    FE->>CEP: consulta CEP (ou via API BFF)
    CEP-->>FE: endereço
    FE->>API: POST /v1/clients
    API->>DB: insert + auditoria
    API-->>FE: 201 + cliente
```

---

### 5. Contratos públicos (assinaturas, endpoints, headers, exemplos)

Convenções gerais (hipótese): `Content-Type: application/json` para corpos JSON; autenticação via header `Authorization: Bearer <token>` ou cookie de sessão conforme escolha de implementação; correlation id opcional `X-Request-Id` para rastreio.

**Autenticação**

- Tipo: endpoint  
- Assinatura/Rota: `POST /v1/auth/login`  
- Método: POST  
- Semântica de status e headers:
  - `200`: credenciais válidas; corpo com token ou indicação de sessão estabelecida.
  - `401`: credenciais inválidas.
  - `429`: excesso de tentativas (política de rate limit a definir no gateway ou API).

**Exemplo de requisição**

```json
{
  "email": "usuario@loja.exemplo",
  "password": "<segredo>"
}
```

**Exemplo de resposta**

```json
{
  "accessToken": "<jwt_opcional>",
  "tokenType": "Bearer",
  "expiresIn": 3600,
  "profile": "vendedor"
}
```

---

**Clientes: listagem**

- Tipo: endpoint  
- Assinatura/Rota: `GET /v1/clients?q=<nome ou CPF>&page=1&limit=20`  
- Método: GET  
- Semântica de status e headers:
  - `200`: lista paginada; quando vazia, array vazio (frontend exibe mensagem fixa do PRD).
  - `400`: parâmetros inválidos (ex.: página ou limite fora do permitido).

**Exemplo de resposta**

```json
{
  "items": [
    {
      "id": "uuid",
      "nomeCompleto": "Maria Silva",
      "cpf": "00000000000",
      "codigoCliente": "PDV-12345"
    }
  ],
  "page": 1,
  "limit": 20,
  "total": 1
}
```

---

**Clientes: criação**

- Tipo: endpoint  
- Assinatura/Rota: `POST /v1/clients`  
- Método: POST  
- Semântica de status e headers:
  - `201`: cliente criado; `Location` opcional com URI do recurso.
  - `400`: validação de campos ou formato.
  - `409`: CPF já cadastrado.
  - `403`: perfil sem permissão.

**Exemplo de requisição**

```json
{
  "nomeCompleto": "Maria Silva",
  "cpf": "00000000000",
  "dataNascimento": "1990-01-15",
  "email": "maria@email.com",
  "telefone": "+5551999999999",
  "endereco": {
    "cep": "90000000",
    "logradouro": "Rua Exemplo",
    "numero": "100",
    "complemento": "Sala 2",
    "bairro": "Centro",
    "cidade": "Porto Alegre",
    "estado": "RS",
    "pais": "Brasil"
  },
  "comercial": {
    "status": "ativo",
    "condicaoPagamento": "cartão",
    "observacoes": ""
  },
  "codigoCliente": "PDV-12345"
}
```

**Exemplo de resposta**

```json
{
  "id": "uuid",
  "nomeCompleto": "Maria Silva",
  "cpf": "00000000000",
  "createdAt": "2026-05-08T12:00:00Z"
}
```

---

**Cliente: detalhe com vendas e relacionamento (padrão REST agregado ou múltiplas rotas)**

Opção A (hipótese): `GET /v1/clients/:id` retorna dados cadastrais; `GET /v1/clients/:id/relationship-events` e `GET /v1/clients/:id/sales` retornam listas.

- `GET /v1/clients/:id/relationship-events` método GET  
- `POST /v1/clients/:id/relationship-events` método POST  

**Exemplo de POST relacionamento**

```json
{
  "occurredAt": "2026-05-08T14:30:00Z",
  "tipoRelacionamento": "suporte",
  "tipoContato": "telefone",
  "titulo": "Dúvida sobre garantia",
  "descricao": "Cliente ligou para perguntar prazo."
}
```

**Exemplo de resposta 201**

```json
{
  "id": "uuid",
  "clientId": "uuid",
  "occurredAt": "2026-05-08T14:30:00Z",
  "tipoRelacionamento": "suporte",
  "tipoContato": "telefone",
  "titulo": "Dúvida sobre garantia",
  "createdAt": "2026-05-08T14:31:00Z"
}
```

---

**CEP (pode ser BFF ou proxy para não expor chave no frontend)**

- Tipo: endpoint  
- Assinatura/Rota: `GET /v1/address/by-cep?cep=90000000`  
- Método: GET  
- Limites: timeout curto (ex.: 2 s hipótese); sem retry agressivo em usuário síncrono.

---

**Importação CSV**

- Tipo: endpoint  
- Assinatura/Rota: `POST /v1/imports/sales` com `multipart/form-data` campo `file`  
- Método: POST  
- Semântica:
  - `202`: importação aceita para processamento assíncrono (se job em fila), ou `200` se síncrono até limite de tamanho (decisão de implementação).
  - `400`: arquivo inválido ou colunas obrigatórias ausentes: `codigoCliente`, `codigoPedido`, `dataHora`, `valorVenda`, `Produto`, `Quantidade`.

**Exemplo de resposta de resultado (processamento concluído)**

```json
{
  "importId": "uuid",
  "status": "completed",
  "linesTotal": 1000,
  "linesImported": 980,
  "linesSkippedDuplicate": 10,
  "linesError": 10,
  "errors": [
    { "line": 42, "reason": "CLIENT_NOT_FOUND", "codigoCliente": "X" }
  ]
}
```

---

**Listagem de importações**

- Assinatura/Rota: `GET /v1/imports?page=1&limit=20`  
- Método: GET  

---

**Auditoria**

- Assinatura/Rota: `GET /v1/audit/events?entityType=client&entityId=<uuid>` (filtros hipótese; alinhar com modelo de dados).  
- Método: GET  
- Resposta inclui usuário, tipo de evento, timestamp, payload resumido sem dados sensíveis em excesso.

---

Limites globais (hipótese): tamanho máximo de CSV por política de infra (ex.: 20 MB); paginação default `limit=20`, máximo `100`; timeouts de importação maiores que leitura pontual.

Versionamento: prefixo `/v1`; mudanças incompatíveis exigem `/v2`.

---

### 6. Erros, exceções e fallback

**Matriz de erros previstos e tratamentos**

| Condição | Tratamento HTTP / aplicação | Notas |
| --- | --- | --- |
| Validação de entrada | `400` com corpo de erro estruturado (código, mensagem, campos) | Alinhado a formulários |
| CPF duplicado | `409` | Impede insert |
| Não autenticado | `401` | Redireciona login no FE |
| Sem permissão para perfil | `403` | Regra por rota |
| Cliente não encontrado | `404` em recurso por id | |
| CSV inválido | `400` | Pré-validação de cabeçalho |
| Erros por linha no CSV | `200` ou `422` conforme política; PRD pede relatório por linha | Definir contrato único no OpenAPI |
| Falha de persistência | `500` | Log e métrica; retry idempotente onde aplicável |
| CEP indisponível | resposta parcial ou erro suave; cadastro continua manual | Sem travar negócio |
| E-mail falhou | log e alerta; usuário pode repetir fluxo | Não vazar detalhes internos |

**Estratégias de resiliência**

- Timeouts em chamadas a CEP e provedor de e-mail; retries com backoff apenas onde seguro (ex.: envio de e-mail), não em operações não idempotentes sem chave de deduplicação.
- Circuit breaker opcional para CEP após taxa de falhas (hipótese).
- Importação grande: processamento assíncrono com fila ou job interno (hipótese) para não bloquear workers.

**Política de fallback**

- Degradação graciosa do preenchimento por CEP: formulário manual completo.
- Importação: falha total se cabeçalho incorreto; falha parcial de linhas com relatório preservando idempotência para reenvio.

**Invariantes**

- Um CPF ativo único na base por cliente (escopo de unicidade conforme modelo).
- Mesmo `codigoPedido` não gera duas vendas importadas equivalentes para o mesmo contexto de importação (definição exata da chave composta na camada de dados).
- Eventos de auditoria não podem ser silenciados para operações cobertas pelo PRD.

---

### 7. Observabilidade

**Métricas**

- `http_server_duration_seconds` histogram por rota e método.
- `http_server_errors_total` por rota e código.
- `import_sales_lines_processed_total`, `import_sales_failures_total`.
- `cep_lookup_total`, `cep_lookup_failures_total`.
- `auth_login_failures_total` (sem logar senha).
- Uptime e healthcheck: `GET /health` e `GET /ready` (hipótese).

**Logs**

- Formato: JSON estruturado (nível info, warn, error).
- Campos essenciais: `timestamp`, `level`, `service`, `requestId`, `userId` (quando autenticado), `route`, `durationMs`, `statusCode`, `errorCode` (quando houver).  
- Redação: não registrar CPF completo, token ou senha; mascarar identificadores sensíveis conforme política mínima de privacidade.

**Tracing**

- Spans: HTTP entrada, consulta DB, chamada CEP, job de importação.
- Amostragem: baseline 10% em produção (hipótese), aumentável por incidente; trace completo em ambiente de staging.

**Dashboards e alertas**

- Painel: taxa de erro 5xx, latência p95 por endpoint crítico, fila de importações falhas.
- Alertas: indisponibilidade healthcheck, taxa de erro acima de limiar, tempo de importação acima de SLA operacional.

---

### 8. Dependências e compatibilidade

| Componente | Versão mínima | Observações |
| --- | --- | --- |
| Node.js (LTS) | 20.x ou 22.x (hipótese) | Alinhar no repositório com `.nvmrc` ou equivalente |
| PostgreSQL | 15+ (hipótese) | Índices para busca por nome e CPF |
| React | 18+ (hipótese) | SPA consumindo `/v1` |
| Container runtime | Docker compatível com Compose atual | Paridade local e CI |

**Garantias de compatibilidade**

- Contratos `/v1` estáveis dentro da major; campos novos opt-in nos responses quando possível.
- Migrações de banco versionadas; rollback documentado para releases críticos.
- CSV do PDV: contrato de colunas documentado; alteração no PDV exige nova versão de importador ou mapeamento configurável (fora do escopo imediato salvo necessidade).

---

### 9. Critérios de aceite técnicos

- Rotas `/v1` cobrem cadastro, listagem filtrada, ficha, relacionamento, importação e listagem de importações, login e consulta de auditoria conforme perfis.
- Validação de CPF e unicidade enforced na API e no banco (constraint quando aplicável).
- Importação lê colunas obrigatórias do PRD, rejeita arquivo inválido, reporta erros por linha, não duplica `codigoPedido` já importado, associa vendas ao cliente via `codigoCliente`.
- Listagem com filtro responde dentro da meta de 2 s em teste de carga leve definido no plano de QA.
- p95 de endpoints síncronos abaixo de 150 ms em ambiente de referência (exceto importação), conforme medição acordada.
- Auditoria registrada e consultável para criação de cliente e eventos de relacionamento.
- Logs estruturados e métricas de erro por endpoint disponíveis; alertas básicos configurados.
- Testes: unitários, integração, e2e dos fluxos principais, testes de segurança de login e perfis, carga leve em busca e importação, conforme PRD.

---

### 10. Riscos e mitigação

### Degradação de performance na busca conforme base cresce

- **Probabilidade:** média  
- **Impacto:** atendimento lento, violação da meta de 2 s  
- **Mitigação:**  
    - Índices em CPF e estratégia de busca por nome (ex.: prefixo ou `ILIKE` limitado conforme PRD)  
    - Paginação obrigatória e revisão de planos de consulta  
    - Monitoramento de p95 e alertas  
- **Plano de contingência:** otimização de queries, cache de leitura em camada aplicável, aumento de recurso de DB  

### Inconsistência do CSV exportado do PDV

- **Probabilidade:** alta  
- **Impacto:** dados de vendas incorretos ou incompletos no CRM  
- **Mitigação:**  
    - Validação rigorosa de cabeçalhos e tipos  
    - Relatório por linha e idempotência para reprocessamento seguro  
    - Documentação de template para operação  
- **Plano de contingência:** correção do arquivo e nova importação; análise pontual no banco sob controle de mudança  

### Indisponibilidade de integrações externas (CEP, e-mail)

- **Probabilidade:** média  
- **Impacto:** UX degradada ou atraso em recuperação de acesso  
- **Mitigação:** timeouts curtos, fallback manual para CEP; fila ou retry controlado para e-mail  
- **Plano de contingência:** troca temporária de provedor ou desativação de feature não crítica com comunicação interna  

### Superfície de segurança de autenticação própria

- **Probabilidade:** baixa a média conforme implementação  
- **Impacto:** vazamento de credenciais ou sessão indevida  
- **Mitigação:** hash de senha com algoritmo moderno, TLS em produção, testes de segurança de login e perfis, princípio do menor privilégio por rota  
- **Plano de contingência:** rotação de segredos, bloqueio de contas em abuso, avaliação futura de IdP (PRD já cita Google no futuro)  

---
