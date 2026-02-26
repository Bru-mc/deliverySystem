# deliverySystem

Sistema distribuído local para operação de lanchonetes e restaurantes em modo offline-first.

## 🧱 Fase 1 — Fundamentação do Produto (antes de qualquer código)

### 1) Visão do produto e escopo do MVP

**Visão:**
Entregar um sistema local, confiável e simples, que mantenha o fluxo operacional de pedidos funcionando sem internet, em tempo real, dentro da rede local do estabelecimento.

**Escopo do MVP (primeira versão vendável e utilizável):**
- **Caixa** cria e acompanha pedidos.
- **Cozinha** recebe pedidos, altera status e finaliza preparo.
- **Painel/TV** exibe pedidos prontos para retirada/entrega.
- **Admin local** gerencia catálogo, usuários e dispositivos pareados.
- **Servidor local central** mantém estado único e distribui eventos em tempo real.
- Funciona totalmente em **LAN/Wi-Fi local**, sem dependência de cloud para operar.

### 2) Limites oficiais do produto (o que NÃO faz no MVP)

Para manter foco e previsibilidade, o MVP **não inclui**:
- Marketplace multi-loja com geolocalização pública.
- Aplicativo de cliente final para pedidos remotos via internet.
- Roteirização avançada de entregas com mapas externos.
- Integrações fiscais complexas (SAT/NFC-e/SEFAZ) no primeiro ciclo.
- Gateway de pagamento online integrado no fluxo crítico.
- Arquitetura de microserviços e dependências cloud obrigatórias.
- Analytics avançado em tempo real com BI externo.

### 3) Casos de uso principais por perfil

#### Caixa
- Abrir atendimento e criar pedido.
- Adicionar/remover itens e observações.
- Enviar pedido para produção.
- Acompanhar status até entregue/cancelado.

#### Cozinha
- Receber fila de pedidos novos em tempo real.
- Aceitar/assumir preparo.
- Atualizar andamento (em preparo / pronto).
- Sinalizar indisponibilidade/cancelamento operacional.

#### Painel/TV
- Exibir lista pública de pedidos prontos.
- Atualizar automaticamente sem refresh manual.
- Destacar últimos chamados e manter legibilidade à distância.

#### Admin local
- Cadastrar/editar produtos e categorias.
- Gerenciar usuários por função (caixa/cozinha/admin).
- Parear e revogar dispositivos da rede local.
- Configurar parâmetros operacionais básicos.

### 4) Fluxo completo do pedido (estado oficial)

Fluxo canônico do MVP:

1. **CRIADO (Caixa)**
   - Pedido montado localmente e validado.
2. **ENVIADO (Servidor)**
   - Pedido persistido e publicado para cozinha.
3. **ACEITO (Cozinha)**
   - Cozinha confirma recebimento/assunção.
4. **EM_PREPARO (Cozinha)**
   - Pedido em produção.
5. **PRONTO (Cozinha)**
   - Pedido concluído e publicado no painel/TV.
6. **ENTREGUE (Caixa)**
   - Pedido finalizado operacionalmente.

Fluxo alternativo:
- **CANCELADO** pode ocorrer antes de “Entregue”, com motivo registrado.

Regras importantes:
- Estados são **imutáveis em sequência** (sem pular etapas arbitrariamente).
- Todas as transições passam pelo **servidor central**.
- Repetição de eventos deve ser tratada como **idempotente**.

### 5) Modelo de falha aceitável (não crítico)

Falhas toleradas no MVP, sem classificar como bug crítico:
- Atraso curto de atualização em clientes (ex.: reconexão de alguns segundos).
- Queda temporária de um cliente específico (tablet/cozinha/painel), desde que recupere ao reconectar.
- Reinício de interface sem perda do pedido já persistido no servidor.
- Reordenação visual momentânea da fila durante reconciliação.

Falhas **não aceitáveis** (críticas):
- Perda de pedido confirmado.
- Divergência de estado entre servidor e histórico final.
- Dupla finalização inconsistente sem trilha de auditoria.

### 6) Métricas de sucesso do produto (baseadas em uso real)

Métricas do MVP:
- **Confiabilidade operacional:** % de pedidos concluídos sem intervenção manual de contingência.
- **Tempo de ciclo:** tempo médio entre “Criado” e “Pronto”.
- **Latência percebida de atualização:** tempo de propagação Caixa ↔ Cozinha ↔ Painel.
- **Taxa de recuperação local:** % de sessões que reconectam e retomam operação sem suporte técnico.
- **Adoção por turno:** número de turnos completos operados somente no sistema.

Critério de sucesso inicial:
- Operar múltiplos turnos reais, em ambiente offline, sem perda de pedidos e com baixa necessidade de suporte.

### 7) Roadmap pós-MVP (deliberadamente fora do escopo atual)

Itens planejados para fases seguintes:
- Estoque e baixa automática por item/insumo.
- Módulo de entregadores e despacho.
- Integrações com marketplaces e canais externos.
- Pagamentos integrados (TEF/gateway/QR).
- Fiscal (NFC-e/SAT) e relatórios contábeis avançados.
- Sincronização opcional com nuvem para BI e multiunidade.

Regra de governança do roadmap:
- Qualquer novo item só entra após validação de estabilidade do fluxo principal de pedidos no mundo real.


## ⚙️ Fase 1.5 — Arquitetura Técnica do MVP

### Arquitetura oficial

- Modelo **centralizado** com um único servidor local como autoridade de estado.
- Persistência em banco embarcado **SQLite em modo WAL** para suportar concorrência local e recuperação robusta após reinício.
- Toda escrita ocorre **exclusivamente via API do servidor**; clientes (Caixa/Cozinha/Painel/Admin) nunca escrevem diretamente no banco.
- **WebSocket é canal de notificação** de mudanças e não fonte de verdade.
- O estado funcional deve ser sempre **reconstruível por leitura do banco** (`pedidos`, `itens_pedido`, `pedido_eventos` e tabelas de apoio).
- Operação principal é **100% offline**, funcional sem internet.
- Internet é opcional e restrita a: sincronização futura, suporte remoto e atualização controlada de versão.

### Consequências arquiteturais

- Em caso de divergência entre cliente e servidor, prevalece o estado persistido no servidor local.
- Reconexões de clientes devem resultar em reconciliação por consulta e não por confiança cega em eventos voláteis.
- Nenhum componente do fluxo crítico de pedido pode depender de serviço externo para operar.

## 📦 Estado Derivado (não persistir filas)

- O sistema não persiste entidades separadas para "fila da cozinha" ou "lista do painel".
- Essas visões devem ser sempre derivadas do estado atual do pedido (`pedidos.status`) e da timeline (`pedido_eventos`).
- Nenhum componente crítico deve depender de estruturas voláteis em memória como fonte de verdade.

Objetivo: evitar inconsistência e garantir reconstrução confiável após reinício.

## 🔁 Política de Recuperação após Falha

Ao iniciar o servidor local:

- Validar abertura do banco e integridade básica.
- Recarregar o estado sempre por leitura do banco (não por memória).
- Reconstruir filas e visões operacionais por consulta (ex.: cozinha por `status` + ordenação por tempo).
- Reestabelecer canal de WebSocket e, ao reconectar, clientes devem sincronizar via "buscar estado atual" (não depender de eventos passados).
- Registrar log de boot contendo versão do app e versão do schema.
- Se falhar migração ou integridade, entrar em modo restrito (somente leitura) e bloquear mutações até intervenção administrativa.

Objetivo: garantir que reinícios não causem perda de pedidos nem divergência de estado.

## 🧠 Fase 2 — Domínio e Regras de Negócio (modelo refinado)

### 8) Modelagem do domínio (tabelas finais)

```dbml
Table lojas {
  id uuid [pk]
  nome varchar [not null]
  timezone varchar [not null]
  created_at timestamp [not null]
  updated_at timestamp [not null]
}

Table estacoes {
  id uuid [pk]
  loja_id uuid [not null, ref: > lojas.id]
  nome varchar [not null]
  tipo varchar [not null]
  ativa boolean [not null]
  created_at timestamp [not null]
  updated_at timestamp [not null]
}

Table usuarios {
  id uuid [pk]
  loja_id uuid [not null, ref: > lojas.id]
  nome varchar [not null]
  email varchar [not null]
  senha_hash varchar [not null]
  funcao varchar [not null]
  ativo boolean [not null]
  created_at timestamp [not null]
  updated_at timestamp [not null]
}

Table dispositivos {
  id uuid [pk]
  loja_id uuid [not null, ref: > lojas.id]
  estacao_id uuid [ref: > estacoes.id]
  nome_amigavel varchar
  fingerprint varchar
  estado varchar [not null]
  pareado_at timestamp
  ultimo_acesso_at timestamp
  revogado_at timestamp
  motivo_revogacao varchar
  created_at timestamp [not null]
  updated_at timestamp [not null]
}

Table pareamentos {
  id uuid [pk]
  loja_id uuid [not null, ref: > lojas.id]
  estacao_id uuid [not null, ref: > estacoes.id]
  codigo varchar [not null]
  expira_at timestamp [not null]
  usado_at timestamp
  usado_por_dispositivo_id uuid [ref: > dispositivos.id]
  created_by_usuario_id uuid [ref: > usuarios.id]
  created_at timestamp [not null]
}

Table categorias {
  id uuid [pk]
  loja_id uuid [not null, ref: > lojas.id]
  nome varchar [not null]
  ordem int [not null]
  ativa boolean [not null]
  created_at timestamp [not null]
  updated_at timestamp [not null]
}

Table produtos {
  id uuid [pk]
  loja_id uuid [not null, ref: > lojas.id]
  categoria_id uuid [not null, ref: > categorias.id]
  sku varchar
  nome varchar [not null]
  descricao text
  preco decimal [not null]
  disponivel boolean [not null]
  created_at timestamp [not null]
  updated_at timestamp [not null]
}

Table sequencias_pedido_diarias {
  id uuid [pk]
  loja_id uuid [not null, ref: > lojas.id]
  dia date [not null]
  proximo_numero int [not null]
  updated_at timestamp [not null]
}

Table pedidos {
  id uuid [pk]
  loja_id uuid [not null, ref: > lojas.id]
  dia date [not null]
  numero_exibivel int [not null]
  status varchar [not null]
  valor_total decimal [not null]
  criado_por_usuario_id uuid [ref: > usuarios.id]
  criado_em_estacao_id uuid [ref: > estacoes.id]
  criado_em_dispositivo_id uuid [ref: > dispositivos.id]
  versao int [not null]
  created_at timestamp [not null]
  updated_at timestamp [not null]
  cancelado_at timestamp
  finalizado_at timestamp
}

Table itens_pedido {
  id uuid [pk]
  pedido_id uuid [not null, ref: > pedidos.id]
  produto_id uuid [ref: > produtos.id]
  nome_snapshot varchar [not null]
  preco_unitario_snapshot decimal [not null]
  quantidade int [not null]
  subtotal decimal [not null]
  created_at timestamp [not null]
}

Table pedido_eventos {
  id uuid [pk]
  pedido_id uuid [not null, ref: > pedidos.id]
  tipo varchar [not null]
  de_status varchar
  para_status varchar
  detalhes json
  usuario_id uuid [ref: > usuarios.id]
  estacao_id uuid [ref: > estacoes.id]
  dispositivo_id uuid [ref: > dispositivos.id]
  created_at timestamp [not null]
}

Table entregas_notificacao {
  id uuid [pk]
  loja_id uuid [not null, ref: > lojas.id]
  canal varchar [not null]
  pedido_id uuid [ref: > pedidos.id]
  evento_id uuid [ref: > pedido_eventos.id]
  dispositivo_id uuid [ref: > dispositivos.id]
  entregue_at timestamp
  ack_at timestamp
  created_at timestamp [not null]
}
```

### 9) Estados do pedido e transições permitidas (máquina de estados)

Estados oficiais (`pedidos.status`):
- `CRIADO`
- `ENVIADO`
- `ACEITO`
- `EM_PREPARO`
- `PRONTO`
- `ENTREGUE`
- `CANCELADO`

Transições permitidas:
- `CRIADO -> ENVIADO`
- `ENVIADO -> ACEITO`
- `ACEITO -> EM_PREPARO`
- `EM_PREPARO -> PRONTO`
- `PRONTO -> ENTREGUE`
- `CRIADO|ENVIADO|ACEITO|EM_PREPARO|PRONTO -> CANCELADO` (com permissão)

Regras de consistência:
- Cada transição gera um registro em `pedido_eventos` com `de_status`, `para_status` e autoria.
- `pedidos.versao` deve subir a cada mutação para controle de concorrência otimista.

### 10) Regras de prioridade e ordenação da fila

Ordem de processamento sugerida para cozinha:
1. Prioridade manual (armazenada em `pedido_eventos.detalhes`).
2. Tipo operacional da estação (`estacoes.tipo` + política local).
3. FIFO por instante de entrada no estado atual (`pedido_eventos.created_at`).
4. Desempate por `pedidos.created_at` e `pedidos.id`.

### 11) Identificação única do pedido

- Identificador técnico: `pedidos.id` (UUID).
- Identificação operacional: `pedidos.dia + pedidos.numero_exibivel`.
- Geração sequencial diária por loja via `sequencias_pedido_diarias`.

Regras:
- Reset diário por `loja_id + dia` (timezone da `loja`).
- Alocação de `numero_exibivel` deve ser atômica no servidor.
- Não reutilizar número no mesmo dia da mesma loja.

### 12) Geração e exibição do número do pedido para o cliente

- `numero_exibivel` é gerado no envio do pedido para produção.
- Caixa exibe o número imediatamente após persistência.
- Ticket impresso e QR são opcionais no MVP.
- Painel/TV exibe apenas número operacional (sem dados pessoais).

### 13) Regras de cancelamento/estorno e reabrir pedido

- Cancelamento até `PRONTO`: permitido com motivo em `pedido_eventos.detalhes`.
- Após `ENTREGUE`: usar estorno administrativo (evento dedicado), sem apagar histórico.
- Reabertura: permitida apenas para `CANCELADO`, por usuários autorizados, gerando novo evento auditável.

### 14) Gestão de permissões por estação

- **Caixa:** criar pedido, editar antes de envio, acompanhar status, marcar entregue.
- **Cozinha:** receber pedidos do seu escopo, aceitar, preparar e marcar pronto.
- **Painel:** somente leitura de chamados públicos.
- **Admin:** catálogo, usuários, dispositivos, pareamentos e auditoria.

Escopo por estação:
- Restrições de visibilidade por `estacoes.tipo` e políticas da loja.
- Toda mudança de acesso/escopo deve ficar auditada.

### 15) Logs de auditoria de pedidos

Auditoria primária em `pedido_eventos`:
- Quem: `usuario_id`, `estacao_id`, `dispositivo_id`
- O quê: `tipo`, `de_status`, `para_status`, `detalhes`
- Quando: `created_at`

Auditoria de entrega de eventos em `entregas_notificacao`:
- Rastreamento por canal/dispositivo.
- Controle de entrega (`entregue_at`) e confirmação (`ack_at`).

Requisito transversal:
- Histórico append-only para suporte, reconciliação e análise de incidentes.


## 🔒 Restrições e Integridade de Dados

Restrições mínimas obrigatórias de unicidade:

- `UNIQUE (loja_id, dia, numero_exibivel)` em `pedidos`
- `UNIQUE (loja_id, dia)` em `sequencias_pedido_diarias`
- `UNIQUE (loja_id, email)` em `usuarios`

Essas restrições são mandatórias para evitar inconsistências operacionais (duplicidade de número de pedido, colisão de sequência diária e identidade ambígua de usuário por loja).

## 🧾 Logs Técnicos Operacionais

Além de auditoria de domínio (`pedido_eventos`), o servidor deve manter logs técnicos para diagnóstico e suporte:

> Auditoria de domínio (`pedido_eventos`) faz parte do estado persistido do sistema e é usada para reconstrução e rastreabilidade. Logs técnicos são apenas para diagnóstico/suporte e não devem ser usados como fonte de verdade do estado.

- Inicialização/encerramento do servidor (boot/shutdown) com timestamp.
- Resultado de migrations (sucesso/falha) e versão aplicada.
- Falhas de transação e erros de persistência.
- Erros de concorrência (versão divergente / conflito).
- Tentativas de autenticação inválidas.
- Tentativas de operação por dispositivo revogado/bloqueado.
- Quedas e reconexões relevantes do canal de tempo real.

Regras:
- Logs devem ser persistidos localmente e rotacionados.
- Devem poder ser exportados pelo Admin para suporte remoto quando houver internet.

## 🚀 Índices obrigatórios para performance

Índices mínimos recomendados para o MVP:

- `pedidos(loja_id, status, created_at)`
- `pedido_eventos(pedido_id, created_at)`
- `itens_pedido(pedido_id)`
- `dispositivos(fingerprint)`

Justificativa operacional:

- Fila da cozinha depende de leitura rápida por loja/status/ordenação temporal.
- Auditoria e reconstrução de timeline exigem busca eficiente por `pedido_id` e tempo.
- Carregamento de itens por pedido precisa evitar full scan em picos de atendimento.
- Pareamento e autenticação de dispositivo requerem consulta direta por fingerprint.

## 🧾 Regras Transacionais Obrigatórias

As operações abaixo devem ser atômicas e executadas em **uma única transação**:

1. **Criação de pedido**
   - inserir `pedidos`
   - inserir `itens_pedido`
   - garantir consistência de `valor_total`

2. **Mudança de status**
   - atualizar `pedidos.status`
   - inserir registro em `pedido_eventos`
   - incrementar `pedidos.versao`

3. **Numeração operacional**
   - gerar/alocar `numero_exibivel`
   - persistir pedido com o número na mesma transação

Qualquer violação dessas regras (parcialidade, escrita fora de transação, ou atualização incompleta) é classificada como **bug crítico**.

## ♻️ Idempotência (operações críticas)

- Clientes devem enviar um `request_id` (UUID) em operações críticas (ex.: criar pedido, enviar pedido, mudar status, cancelar).
- O servidor deve garantir idempotência: a mesma operação com o mesmo `request_id` não pode gerar efeitos duplicados.
- Em caso de repetição (retry/reenvio), o servidor deve retornar a mesma resposta do primeiro processamento.

Objetivo: tolerar instabilidade de rede local, reconexões e duplo clique sem criar pedidos duplicados ou transições repetidas.

Nota: idempotência protege contra retries/duplo clique; controle de concorrência protege contra alterações simultâneas do mesmo pedido por diferentes clientes.

## 🔄 Controle de Concorrência

- O sistema usa concorrência otimista baseada em `pedidos.versao`.
- Toda mutação de pedido deve:
  - ler a versão atual;
  - executar update condicional (ex.: `WHERE id = ? AND versao = ?`);
  - incrementar `versao` em caso de sucesso.
- Se o update não afetar nenhuma linha (versão divergente), a operação deve falhar explicitamente (ex.: `409 Conflict`) e o cliente deve recarregar o estado atual do pedido.
- Não é permitido sobrescrever estado silenciosamente.

Objetivo: evitar condições de corrida entre Caixa/Cozinha/Admin em mudanças simultâneas no mesmo pedido.

## 📐 Invariantes do Domínio

Invariantes formais obrigatórios:

- Pedido não pode existir sem ao menos **1 item**.
- `valor_total` deve sempre ser igual à soma dos `subtotal` de `itens_pedido`.
- Pedido em estado `ENTREGUE` não pode regressar para estados anteriores.
- Pedido `CANCELADO` só pode ser reaberto com evento auditável em `pedido_eventos`.
- Dispositivo com estado revogado não pode autenticar nem abrir sessão operacional.
- Um pedido nunca pode mudar de loja (`loja_id` imutável após criação).

## 💾 Política de Backup

Política mínima obrigatória para ambiente de produção local:

- Snapshot automático diário do banco.
- Retenção mínima de **7 dias**.
- Backup obrigatório antes de qualquer atualização de versão.
- Processo de restore testável e documentado operacionalmente.

Sem essas garantias, o ambiente não atende ao requisito de confiabilidade comercial.

## 🧬 Versionamento de Esquema

Diretrizes obrigatórias de evolução de banco:

- Manter tabela `schema_version` para controle da versão aplicada.
- Executar migrations automaticamente ao iniciar o servidor (com logs de sucesso/falha).
- Bloquear atualização se não houver evidência de backup prévio válido.

Objetivo: garantir evolução segura do schema sem perda de dados e sem drift entre instalações.
