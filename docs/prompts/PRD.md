### PRD: Dedon Store CRM Cadastro de clientes em nuvem com histórico e importação de vendas por CSV

Versão: 1.0  
Data: 2026-04-29  
Responsável: Anderson de Faria, Dono da Loja

---

### Resumo

O Dedon Store CRM é um **novo sistema web em nuvem** para centralizar **cadastro de clientes** (dados pessoais, contato, endereço e dados comerciais), **histórico de relacionamento** e **histórico de vendas** importado manualmente via CSV exportado do PDV. A solução existe para substituir o modelo atual baseado em **planilhas compartilhadas no Google Drive**, reduzindo inconsistência e falta de histórico durante atendimento e suporte, permitindo acesso remoto e continuidade no relacionamento com o cliente.

---

### Contexto e problema

Público-alvo
- Vendedores e atendentes
- Gerente
- Dono da loja
- Suporte

Cenários de uso chave
- Consultar perfil do cliente (nome ou CPF) com histórico de compras e relacionamento para atendimento personalizado
- Cadastrar novo cliente com dados completos e dados comerciais para consulta futura
- Registrar interações pós-venda no histórico de relacionamento para manter continuidade do atendimento
- Importar vendas do PDV via CSV e refletir histórico na ficha do cliente

Onde essa feature será implantada
- **Novo sistema** web em container, com API REST JSON versionada **`/v1`**, frontend em **React**, backend em **Node.js** e banco **PostgreSQL**. Cloud e hospedagem ainda serão definidas após validação local.

Problemas priorizados
- **Dados desatualizados e fragmentados em planilhas (alta)**: impacto em lentidão no atendimento, suporte inadequado e perda de oportunidades; exemplo real com busca de mais de 20 minutos e insatisfação do cliente
- **Baixa confiabilidade do registro manual de compras mesmo com abas separadas (alta)**: nem sempre todos registram, gerando histórico incompleto
- **Histórico de compras em planilha separada e desatualizada (alta)**: dificulta reclamações e análise do perfil no momento do atendimento

---

### Objetivos e métricas

| Objetivo | Métrica | Meta |
| --- | --- | --- |
| Melhorar velocidade do atendimento | p95 do tempo de atendimento | De 25 minutos para 12,5 minutos (50 por cento de redução) |
| Aumentar conversão nas vendas | Taxa de conversão (vendas / atendimentos) | De 5 por cento para 7,5 por cento (aumento de 50 por cento) |
| Reduzir insatisfação relacionada a falhas de histórico/atendimento | Reclamações por mês | De 50 para 25 (redução de 50 por cento) |
| Centralizar histórico para personalização | Qualidade do histórico disponível na ficha | **Hipótese de produto**: toda venda importável do CSV existente no PDV deve ficar visível na ficha do cliente após importação bem-sucedida, sem duplicação por pedido |

---

### Escopo

Incluso
- **Autenticação obrigatória** com perfis fixos: **vendedor**, **gerente**, **dono**, **suporte** (sem ferramenta avançada de gestão de permissões customizadas)
- **Cadastro de clientes** com validações e abertura da ficha após salvar
- **Listagem paginada** de clientes com filtro por **nome ou CPF**, com mensagem quando vazio
- **Registro de histórico de relacionamento** na ficha do cliente, exibindo lista no painel lateral direito
- **Importação manual de CSV de vendas** do PDV com registro de tentativas/importações e atualização da lista após conclusão
- **Histórico de vendas na ficha do cliente** após importação
- **Auditoria** de alterações em cadastro e em histórico de relacionamento, com **trilha consultável**
- Integrações externas planejadas: **serviço de CEP** e **serviço de e-mail**
- Implantação em **containers** para testes locais; cloud a definir

Fora de escopo
- App mobile nativo
- Automações de marketing
- Integração direta com PDV via API
- Segmentação avançada de clientes
- WhatsApp
- **Gestão avançada de permissões** (papéis customizados, matriz detalhada, delegação fina)
- **Edição de cadastro de cliente** após criação (primeira entrega)
- **Busca interna** dentro do histórico de relacionamento e dentro do histórico de vendas (primeira entrega)
- **Edição/exclusão** de registros de histórico de relacionamento após salvo (primeira entrega), exceto se necessário por correção operacional (permanece fora até decisão explícita)

---

### Requisitos funcionais

#### FR-001 Cadastro de clientes (criação)

Cadastro de clientes com dados pessoais, contato, endereço e dados comerciais, com validações e abertura da ficha após sucesso.

**Fluxo principal**
- Usuário autenticado acessa o menu de cadastro de cliente
- Preenche dados pessoais: nome completo, CPF, data de nascimento
- Preenche contato: e-mail, telefone
- Preenche endereço: CEP, logradouro, número, complemento, bairro, cidade, estado, país
- Preenche dados comerciais: status ativo/inativo, condição de pagamento, observações
- Clica em salvar
- Sistema valida e persiste
- Sistema exibe sucesso e abre a ficha do cliente com os dados preenchidos
- Cliente fica disponível para consulta na listagem

**Fluxos alternativos e exceções**
- CPF já existente: bloquear e informar que o CPF já está cadastrado
- Campos obrigatórios faltando ou formato inválido: bloquear salvamento (botão salvar só habilita quando obrigatórios estão válidos)

**Erros previstos**
- CPF inválido
- Campos obrigatórios não preenchidos
- Campos com formato inválido
- Erro do servidor ao salvar

**Prioridade:** alta

---

#### FR-002 Listagem e filtro de clientes

Listagem paginada de clientes com filtros no topo por nome ou CPF.

**Fluxo principal**
- Usuário autenticado acessa o menu de listagem
- Sistema exibe lista paginada de clientes
- Usuário aplica filtro por nome ou CPF
- Sistema retorna resultados filtrados
- Usuário abre o cliente (ex.: clique no nome) para ver a ficha

**Fluxos alternativos e exceções**
- Nenhum cliente encontrado: lista vazia com texto “nenhum cliente encontrado de acordo com os filtros aplicados”

**Erros previstos**
- Erro retornado pelo servidor ao carregar ou buscar

**Prioridade:** alta

---

#### FR-003 Registro de histórico de relacionamento (criação e visualização)

Registro de interações com data/hora, tipos e descrição, exibindo histórico em lista no painel direito da ficha do cliente.

**Fluxo principal**
- Usuário autenticado abre a ficha do cliente a partir da listagem
- Usuário preenche data/hora com opção de usar data/hora atual
- Seleciona tipo de relacionamento (venda, atendimento, suporte)
- Seleciona tipo de contato (telefone, WhatsApp, e-mail, pessoalmente, etc.)
- Informa título e descrição
- Salva
- Sistema valida, persiste e atualiza a lista do histórico no painel direito

**Fluxos alternativos e exceções**
- Campos obrigatórios faltando: impedir salvar e indicar o que falta

**Erros previstos**
- Campos obrigatórios faltando
- Data/hora inválida
- Erro do servidor ao salvar

**Prioridade:** media

---

#### FR-004 Importação de histórico de vendas via CSV do PDV

Importação manual de arquivo CSV exportado do PDV, com validação de formato, processamento e associação ao cliente via `codigoCliente`, registrando execuções.

**Fluxo principal**
- Usuário exporta CSV do PDV (fora do escopo deste PRD) com colunas: `codigoCliente`, `codigoPedido`, `dataHora`, `valorVenda`, `Produto`, `Quantidade`
- Usuário autenticado acessa a tela de importação
- Sistema exibe lista de importações já realizadas
- Usuário inicia importação de novo arquivo, seleciona CSV e importa
- Sistema valida formato e colunas obrigatórias
- Sistema processa linhas e associa vendas ao cliente por `codigoCliente`
- Sistema aplica idempotência para não duplicar vendas já importadas (baseada em chave de negócio, no mínimo `codigoPedido` e identificação consistente do cliente)
- Ao concluir, exibe sucesso e atualiza a lista de importações
- Vendas importadas passam a aparecer na ficha do cliente

**Fluxos alternativos e exceções**
- Arquivo inválido ou colunas divergentes: bloquear e informar
- Dados inválidos por coluna: reportar “X linhas com erro” com detalhamento por linha
- Cliente não encontrado para `codigoCliente`: não importar a linha e reportar no resultado
- Duplicidade: não importar novamente

**Erros previstos**
- “arquivo inválido”
- “coluna obrigatória faltando”
- “X linhas com erro”
- “cliente não encontrado”
- Erro do servidor durante o processamento

**Prioridade:** baixa

---

#### FR-005 Autenticação e perfis fixos

Login obrigatório e acesso por perfis fixos, sem matriz avançada de permissões.

**Fluxo principal**
- Usuário acessa o sistema
- Informa credenciais
- Sistema autentica e associa o usuário a um dos perfis: vendedor, gerente, dono, suporte
- Sistema aplica regras mínimas de autorização por perfil para as telas e ações previstas nesta entrega

**Fluxos alternativos e exceções**
- Credenciais inválidas: bloquear acesso

**Erros previstos**
- Falha de autenticação
- Erro do servidor

**Prioridade:** alta

---

#### FR-006 Auditoria consultável

Registrar e permitir consulta de trilhas de auditoria para alterações sensíveis no cadastro e no histórico de relacionamento.

**Fluxo principal**
- Ocorre evento de criação/alteração relevante (cadastro e histórico de relacionamento)
- Sistema registra auditoria com identificação do usuário, entidade afetada, tipo de evento e timestamp
- Usuário autorizado consulta a trilha quando necessário

**Erros previstos**
- Erro do servidor ao registrar ou consultar auditoria

**Prioridade:** alta

---

#### FR-007 Integração com serviço de CEP (preenchimento de endereço)

**Hipótese operacional**: uso de serviço de CEP para auxiliar o preenchimento do endereço durante o cadastro.

**Fluxo principal**
- Usuário informa CEP
- Sistema consulta serviço de CEP
- Sistema preenche campos de endereço quando possível
- Usuário confirma/ajusta e salva o cadastro

**Erros previstos**
- CEP inválido ou não encontrado
- Indisponibilidade do serviço de CEP
- Erro do servidor

**Prioridade:** media

---

#### FR-008 Integração com serviço de e-mail (comunicações operacionais)

**Hipótese operacional**: uso de e-mail para fluxos operacionais do login próprio (ex.: recuperação de acesso), sem definir o provedor agora.

**Fluxo principal**
- Sistema dispara e-mail quando um fluxo suportado ocorrer (ex.: recuperação)
- Usuário recebe e conclui o fluxo conforme interface

**Erros previstos**
- Falha no envio do e-mail
- Erro do servidor

**Prioridade:** baixa

---

### Requisitos não funcionais

Performance
- Busca na listagem com filtro por nome ou CPF deve responder em **menos de 2 segundos** em condições normais de uso
- **Hipótese**: demais endpoints síncronos com meta de p95 abaixo de 150 ms, exceto importação de CSV que pode ser mais longa dependendo do tamanho do arquivo

Disponibilidade
- **99,5 por cento** de uptime mensal

Segurança e autorização
- Login obrigatório
- Autorização por perfis fixos (vendedor, gerente, dono, suporte)
- Trilha de auditoria para alterações relevantes em cadastro e histórico de relacionamento
- **Hipótese**: comunicação em trânsito com TLS em produção (quando hospedado), senhas com armazenamento seguro (hash), sessões protegidas

Observabilidade
- Logs estruturados
- Métricas de erro por endpoint
- Trilha de auditoria consultável
- Alertas básicos de indisponibilidade

Confiabilidade e integridade de dados
- Não permitir duplicidade de CPF no cadastro
- Importação de vendas **idempotente** para evitar duplicação de histórico de vendas
- Consistência entre cliente e vendas importadas via `codigoCliente`

Compatibilidade e portabilidade
- Interface web responsiva para desktop e mobile (navegador)
- APIs REST JSON versionadas em **`/v1`**
- Execução em **container** para testes locais e futura implantação

Compliance
- Sem regras formais adicionais neste momento, além de boas práticas mínimas para dados pessoais e registro em auditoria

Acessibilidade no frontend consumidor
- Não se aplica nesta primeira entrega além de boas práticas básicas de formulário (rótulos e mensagens claras)

---

### Arquitetura e abordagem

Abordagem
- Monólito web com separação clássica: **frontend React**, **API Node.js** com rotas REST **`/v1`**, **PostgreSQL** como fonte de verdade, empacotado em **container** para testes locais

Componentes
- Frontend web (React)
- API backend (Node.js)
- Banco de dados (PostgreSQL)
- Módulo de autenticação/login (próprio nesta fase)
- Módulo de auditoria
- Módulo de importação de CSV (validação, processamento, registro de importações)

Integrações
- Importação manual de CSV exportado do PDV (arquivo)
- Serviço de CEP (consulta de endereço)
- Serviço de e-mail (envio)

### Decisões e trade-offs

#### Decisão: Frontend em React
- **Justificativa:** tecnologia amplamente difundida no mercado
- **Trade-off:** maior complexidade de build, necessidade de boas práticas de estado e curva de aprendizado no frontend

#### Decisão: Backend em Node.js
- **Justificativa:** tecnologia muito utilizada no mercado
- **Trade-off:** atenção a performance e concorrência, dependência de bibliotecas e gestão de versões

#### Decisão: PostgreSQL como banco relacional
- **Justificativa:** custo e performance adequados para o caso
- **Trade-off:** administração de migrações e backups, tuning e potencial custo em versão gerenciada

#### Decisão: Login próprio agora e integração com Google no futuro
- **Justificativa:** necessidade imediata de uso interno com simplicidade de implantação inicial
- **Trade-off:** responsabilidade de implementar e manter segurança de senhas e fluxos de recuperação; risco maior do que usar IdP pronto desde o início

#### Decisão: Containers locais primeiro, cloud e hospedagem depois
- **Justificativa:** validar rápido o produto antes de comprometer infraestrutura
- **Trade-off:** risco de retrabalho na infraestrutura, diferenças entre ambiente local e produção, decisões de deploy adiadas

---

### Dependências

#### Técnico: Serviço de CEP disponível para consulta estável
Seleção do provedor, chaves quando necessário, e comportamento esperado quando o CEP não retorna dados.

#### Organizacional: Definição de campos obrigatórios e regras comerciais como condição de pagamento
Precisa ficar decidido antes de fechar formulários e validações, para não gerar retrabalho e dados inconsistentes.

#### Externo: Contrato estável do CSV exportado pelo PDV
Precisa garantir nomes de colunas e formato compatíveis com a importação, além de consistência do `codigoCliente` como chave de ligação com o cadastro.

---

### Riscos e mitigação

#### Baixa adesão dos vendedores ao registro pode reduzir a utilidade do CRM
- **Probabilidade:** baixa
- **Impacto:** poucos registros de cliente e de histórico, tornando o sistema pouco efetivo para personalização e gestão de relacionamento
- **Mitigação:**
  - Exigir registro mínimo antes de encerrar atendimento (**Hipótese de processo**, depende de alinhamento com operação)
  - UX rápida com poucos clicks para registro essencial
  - Treinamento do time
  - Métricas por vendedor
- **Plano de contingência:** dono da loja supervisiona e define meta de cadastro para o time

#### Importação de vendas por CSV ficar inconsistente no dia a dia
- **Probabilidade:** media
- **Impacto:** vendas desatualizadas no histórico, impactando recomendações e suporte mesmo sem “quebrar” a loja fisicamente
- **Mitigação:**
  - Validação rigorosa do CSV
  - Relatório de erros por linha
  - Idempotência por `codigoPedido`
  - Processo diário com responsável pela importação
- **Plano de contingência:** correção rápida do arquivo pelo time e nova importação

#### Vazamento de dados sensíveis de clientes
- **Probabilidade:** baixa
- **Impacto:** perda de confiança, exposição de CPF/telefone/endereço, riscos legais e impacto na imagem
- **Mitigação:**
  - Controle de acesso por perfil
  - Auditoria
- **Plano de contingência:** não definido (gap explícito; recomenda-se definir playbook mínimo antes de produção com dados reais)

#### Performance de buscas degradar com crescimento da base
- **Probabilidade:** media
- **Impacto:** atendimento mais lento na hora da consulta
- **Mitigação:**
  - Índices no banco para CPF/nome
  - Paginação obrigatória
  - Cache de consultas mais comuns
  - Limitar busca por nome ao modo **começa com**
  - Monitorar p95 e alertas
- **Plano de contingência:** equipe analisa causa e corrige o mais rápido possível

#### Erros humanos no preparo e exportação do CSV
- **Probabilidade:** alta
- **Impacto:** importação incompleta ou histórico de vendas com dados incorretos no CRM
- **Mitigação:**
  - Template e instruções
  - Validação linha a linha
  - Pré-visualização antes de importar
  - Dry-run quando implementável
  - Bloquear importação se colunas divergirem
- **Plano de contingência:** análise das importações e registros no banco de dados para identificar e corrigir inconsistências

---

### Critérios de aceitação
Checklist objetivo que define se a feature está pronta.

- É possível **cadastrar cliente** com validação de campos obrigatórios e formatos, bloqueando CPF duplicado e inválido, e abrindo a ficha após sucesso
- É possível **listar clientes com paginação** e filtrar por **nome ou CPF**, exibindo estado vazio com mensagem quando não houver resultados
- **Não** é requisito desta entrega **editar cadastro** após criação
- É possível **registrar histórico de relacionamento** na ficha do cliente e ver a lista atualizada no painel direito
- **Não** é requisito desta entrega **editar, excluir** histórico de relacionamento após salvo
- **Não** é requisito desta entrega buscar texto dentro do histórico de relacionamento ou dentro do histórico de vendas
- É possível **importar CSV** de vendas com validação de formato e colunas, relatório de erros por linha, rejeição de cliente inexistente, e **sem duplicar pedidos** já importados
- Após importação bem-sucedida, o **histórico de vendas aparece na ficha do cliente**
- Existe tela/listagem de **importações** e ela é atualizada após cada execução
- **Login obrigatório** e presença dos **perfis** definidos (ainda que a atribuição seja simples nesta fase)
- **Auditoria consultável** para eventos relevantes de cadastro e histórico de relacionamento
- Observabilidade mínima entregue: **logs estruturados**, **métricas de erro por endpoint**, **alertas básicos de indisponibilidade**

---

### Testes e validação

Tipos de teste obrigatórios
- Testes unitários
- Testes de integração
- Testes e2e básicos dos fluxos principais
- Testes de segurança de login e perfis
- Testes de carga leve em busca e importação de CSV

Estratégia de validação
- TDD para regras críticas
- QA manual guiado por roteiro para fluxos principais
- Validação exploratória na loja com usuários reais
