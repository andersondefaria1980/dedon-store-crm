# Diagramas Mermaid - Dedon Store CRM

## Visão Geral
Dedon Store CRM centraliza cadastro de clientes, histórico de relacionamento e importação de vendas em um monólito web com Frontend React, API Node.js e PostgreSQL. O fluxo exige autenticação obrigatória, autorização por perfil fixo e auditoria persistida para eventos relevantes. A operação também depende de integrações outbound de CEP e e-mail, com fallback operacional quando necessário. O objetivo técnico é manter consistência de dados, idempotência na importação e boa observabilidade de erros, latência e disponibilidade.

## Elementos Identificados

### Fluxos externos
- Usuário autenticado acessa Frontend React e consome API REST em /v1.
- Serviço de CEP apoia preenchimento de endereço no cadastro.
- Serviço de e-mail suporta fluxos operacionais como recuperação de acesso.
- Operação envia arquivo CSV manual para importação de vendas.

### Processos internos
- Login valida credenciais, associa perfil fixo e estabelece sessão ou token.
- Cadastro de cliente valida CPF, aplica unicidade, persiste dados e registra auditoria.
- Registro de relacionamento valida evento, persiste histórico e registra auditoria.
- Importação CSV valida cabeçalho, processa linhas, associa cliente e gera relatório.
- Listagens usam paginação e filtros por nome ou CPF.

### Variações de comportamento
- CPF inválido ou duplicado gera rejeição sem persistência.
- CSV inválido bloqueia processamento antes das linhas.
- Erros por linha permitem importação parcial com relatório.
- Cliente ausente no CSV gera linha não importada.
- CEP indisponível aciona preenchimento manual sem bloquear cadastro.
- Falha de e-mail registra erro e permite nova tentativa.

### Contratos públicos
- POST /v1/auth/login
- GET /v1/clients
- POST /v1/clients
- GET /v1/clients/:id/relationship-events
- POST /v1/clients/:id/relationship-events
- POST /v1/imports/sales
- GET /v1/imports
- GET /v1/audit/events
- GET /v1/address/by-cep

## Diagramas

### Jornada Operacional
Este diagrama mostra a jornada ponta a ponta mais frequente no CRM, iniciando em autenticação e seguindo até uso operacional. Ele é útil para alinhar Frontend, API e banco sobre a ordem esperada das interações síncronas. A visualização reduz ambiguidade sobre onde acontecem validações e persistências principais. Também destaca os pontos em que auditoria é registrada durante o uso diário.

```mermaid
sequenceDiagram
    participant U as Usuário
    participant FE as Frontend
    participant API as API /v1
    participant DB as PostgreSQL

    U->>FE: Acessa CRM
    FE->>API: POST /auth/login
    API->>DB: Valida login
    DB-->>API: Usuário OK
    API-->>FE: Sessão ativa
    U->>FE: Busca cliente
    FE->>API: GET /clients
    API->>DB: Consulta filtro
    DB-->>API: Lista página
    API-->>FE: Lista clientes
    U->>FE: Salva cliente
    FE->>API: POST /clients
    API->>DB: Insert cliente
    API->>DB: Grava audit
    API-->>FE: Cliente criado
    U->>FE: Novo evento
    FE->>API: POST /relationship-events
    API->>DB: Insert evento
    API->>DB: Grava audit
    API-->>FE: Evento criado
```

**Notas**:
- O fluxo prioriza operações síncronas com retorno imediato ao usuário.
- A auditoria aparece em criação de cliente e relacionamento, conforme escopo.

---

### Cadastro com CEP
Este diagrama detalha o fluxo de criação de cliente com suporte de CEP e fallback manual. Ele deve ser usado para implementar validações de formulário e tratamento de indisponibilidade externa sem bloquear o negócio. A sequência evidencia a regra de unicidade de CPF antes da persistência final. Também deixa claro que a falha do serviço de CEP não impede o salvamento.

```mermaid
flowchart TD
    A[Inicia cadastro] --> B{Tem CEP}
    B -->|Não| C[Preenche manual]
    B -->|Sim| D[Consulta CEP]
    D --> E{CEP OK}
    E -->|Sim| F[Auto preenche]
    E -->|Não| C
    F --> G[Valida campos]
    C --> G
    G --> H{CPF válido}
    H -->|Não| I[Mostra erro]
    H -->|Sim| J{CPF único}
    J -->|Não| K[Conflito CPF]
    J -->|Sim| L[Salva cliente]
    L --> M[Registra audit]
    M --> N[Abre ficha]
```

**Notas**:
- O fallback manual de CEP mantém continuidade operacional.
- A persistência só ocorre após validação de formato e unicidade.

---

### Processamento de Importação
Este diagrama representa o processamento da importação CSV com validações estruturais e resultado consolidado. Ele é relevante para evitar dúvidas sobre quando bloquear arquivo e quando permitir processamento parcial. A visão mostra o caminho de pré-validação, execução por linha e fechamento com relatório. Também reforça a atualização do histórico de vendas por cliente após conclusão.

```mermaid
flowchart TD
    A[Recebe CSV] --> B[Valida arquivo]
    B --> C{Cabeçalho OK}
    C -->|Não| D[Retorna erro]
    C -->|Sim| E[Processa linhas]
    E --> F{Linha válida}
    F -->|Não| G[Marca erro]
    F -->|Sim| H[Busca cliente]
    H --> I{Cliente existe}
    I -->|Não| J[Cliente ausente]
    I -->|Sim| K[Valida pedido]
    K --> L{Pedido novo}
    L -->|Não| M[Marca duplicado]
    L -->|Sim| N[Grava venda]
    G --> O[Atualiza contagem]
    J --> O
    M --> O
    N --> O
    O --> P{Fim linhas}
    P -->|Não| E
    P -->|Sim| Q[Gera relatório]
    Q --> R[Atualiza ficha]
```

**Notas**:
- O bloqueio total ocorre apenas em arquivo inválido ou cabeçalho incorreto.
- O relatório final agrega importadas, duplicadas e linhas com erro.

---

### Regra de Idempotência
Este diagrama foca no ponto mais crítico da importação: impedir duplicação de pedido para o mesmo contexto. Ele deve ser usado para alinhar API e banco sobre chave de negócio e comportamento repetido de envio. A lógica reduz risco de inconsistência em reprocessamentos operacionais. A sequência também mostra como manter contadores de resultado para feedback confiável.

```mermaid
sequenceDiagram
    participant OP as Operação
    participant API as Import API
    participant DB as PostgreSQL

    OP->>API: Envia linha
    API->>DB: Busca pedido
    DB-->>API: Pedido existe?
    alt Pedido novo
        API->>DB: Insere venda
        DB-->>API: Insert OK
        API-->>OP: Conta importada
    else Pedido repetido
        API-->>OP: Conta duplicada
    end
    API-->>OP: Estado parcial
```

**Notas**:
- A decisão de duplicidade usa codigoPedido com vínculo consistente ao cliente.
- O retorno parcial sustenta importação segura e reenvio controlado.

---

### Controle de Acesso
Este diagrama descreve a decisão de autorização por perfil fixo em cada rota protegida. Ele ajuda a separar responsabilidade entre autenticação, autorização e execução de ação. O fluxo é importante para prevenir acesso indevido e manter rastreabilidade de recusas. Também orienta respostas HTTP corretas para falta de sessão e falta de permissão.

```mermaid
flowchart TD
    A[Recebe requisição] --> B{Sessão válida}
    B -->|Não| C[Retorna 401]
    B -->|Sim| D[Extrai perfil]
    D --> E[Carrega regra]
    E --> F{Perfil permite}
    F -->|Não| G[Retorna 403]
    F -->|Sim| H[Executa ação]
    H --> I[Registra audit]
    I --> J[Retorna sucesso]
```

**Notas**:
- Perfis são fixos: vendedor, gerente, dono e suporte.
- A autorização é aplicada por rota e ação prevista no produto.

---

### Contratos Essenciais
Este diagrama reúne contratos públicos principais e seus tipos de retorno para integração interna. Ele é útil quando times precisam alinhar rapidamente quais endpoints sustentam o núcleo do CRM. A estrutura evita ambiguidade sobre responsabilidades de cada API e dos objetos de resultado. Também facilita evolução versionada em /v1 sem quebrar consumidores.

```mermaid
classDiagram
    class AuthAPI {
        +login(email, password)
        +returns Token
    }

    class ClientAPI {
        +list(q, page, limit)
        +create(client)
        +detail(clientId)
    }

    class RelationshipAPI {
        +listEvents(clientId)
        +createEvent(clientId, event)
    }

    class ImportAPI {
        +uploadCSV(file)
        +listImports(page, limit)
    }

    class AuditAPI {
        +listEvents(entityType, entityId)
    }

    class Token {
        +accessToken
        +tokenType
        +expiresIn
        +profile
    }

    class ImportResult {
        +importId
        +status
        +linesTotal
        +linesImported
        +linesError
    }

    AuthAPI --> Token
    ImportAPI --> ImportResult
    ClientAPI --> RelationshipAPI
```

**Notas**:
- Os métodos representam contratos públicos já descritos no FDD.
- O prefixo de versionamento é /v1 para estabilidade de integração.

---

### Observabilidade e Resiliência
Este diagrama consolida como métricas, logs e fallback apoiam operação estável do sistema. Ele deve ser usado para planejar monitoramento técnico e respostas rápidas a incidentes. A visão evidencia os pontos observados: API, integração externa, importação e saúde do serviço. Também conecta sinais operacionais a alertas para manter disponibilidade e qualidade.

```mermaid
flowchart LR
    A[Requisição API] --> B[Mede latência]
    A --> C[Conta erros]
    A --> D[Log JSON]
    E[Consulta CEP] --> F{CEP ativo}
    F -->|Não| G[Fallback manual]
    F -->|Sim| H[Endereço pronto]
    I[Importa CSV] --> J[Conta linhas]
    I --> K[Conta falhas]
    L[Health check] --> M[Painel técnico]
    B --> M
    C --> M
    D --> M
    J --> M
    K --> M
    M --> N[Dispara alerta]
```

**Notas**:
- As métricas refletem latência, erros HTTP e resultados de importação.
- O fallback de CEP evita interrupção do cadastro em falha externa.
