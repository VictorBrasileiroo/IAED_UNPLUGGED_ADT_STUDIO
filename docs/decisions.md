# Registro de decisões

As decisões aceitas abaixo são organizacionais e foram tomadas no bootstrap. As propostas científicas continuam sujeitas a revisão conjunta. Use novos registros para aprovações e revisões, mantendo o histórico e vinculando o PR correspondente.

## DEC-001 — Preservar o planejamento em um único local

- **Data** 02/12/2026.
- **Contexto** Os cinco documentos-base estavam na raiz. O documento 04 também apresenta uma árvore preliminar.
- **Decisão** Mover os cinco arquivos para `docs/planning/` sem alterar seus bytes. Centralizar referências históricas em `docs/references/` e o fluxo previsto em `docs/execution-guide.md`.
- **Justificativa** Mantém a proveniência do planejamento e distingue as instruções de operação dos protocolos.
- **Alternativas consideradas** Manter os arquivos na raiz ou usar diretamente `docs/`, como na árvore preliminar do documento 04.
- **Consequências** Os caminhos citados como exemplos nos originais são históricos. O README aponta para a estrutura efetiva.
- **Status** Aceita no bootstrap.
- **Referência** [04 §2](planning/04-infrastructure-pilot.md#2-arquitetura-e-organização-proposta), [INF-01](backlog.md#inf-01--bootstrap-do-repositório).

## DEC-002 — Preservar trilhas e limitar o versionamento pelo conteúdo

- **Data** 02/12/2026.
- **Contexto** A pesquisa precisa manter evidências e falhas com rastreabilidade, incluindo artefatos grandes ou restritos.
- **Decisão** Usar `results/pilot/`, `results/official/` e `results/analysis/`. Manter no Git os registros elegíveis. Guardar dados grandes ou restritos externamente com hash e referência autorizada.
- **Justificativa** Permite auditar resultados brutos e derivados sem expor conteúdo restrito nem tornar o repositório impraticável.
- **Alternativas consideradas** Armazenar toda a saída no Git ou externalizar todos os resultados.
- **Consequências** Cada evidência externa exige um ponteiro recuperável e verificação de acesso. Arquivos brutos pesados, privados e caches têm caminhos locais ignorados.
- **Status** Aceita no bootstrap. Serviço, permissões e retenção aguardam definição.
- **Referência** [Política de resultados](../results/README.md), [04 §2](planning/04-infrastructure-pilot.md#2-arquitetura-e-organização-proposta).

## DEC-003 — Preparar o backlog para publicação autorizada

- **Data** 02/12/2026.
- **Contexto** O diretório inicial não tinha repositório Git nem destino remoto configurado.
- **Decisão** Inicializar o Git local e detalhar as chaves do roadmap em Markdown para futura criação de Issues e Milestones.
- **Justificativa** O trabalho pode ser revisado localmente e publicado depois em um destino aprovado.
- **Alternativas consideradas** Manter apenas a tabela do roadmap ou criar um destino remoto nesta etapa.
- **Consequências** Os IDs locais são chaves de planejamento. Responsáveis, revisores e eventual migração aguardam definição.
- **Status** Aceita no bootstrap.
- **Referência** [05 §§2–5](planning/05-roadmap.md), [backlog local](backlog.md).

## DEC-004 — Representar propostas e valores desconhecidos explicitamente

- **Data** 02/12/2026.
- **Contexto** O protocolo informa candidatos, mas o corpus, hardware e compatibilidade real aguardam verificação.
- **Decisão** Criar um CSV de dados somente com cabeçalho e indicar os IDs candidatos em sua documentação. Registrar candidatos nominais de modelo e hardware com estado explícito, mantendo em `null` os campos efetivos desconhecidos. Preservar informações documentais divergentes como relatos.
- **Justificativa** Os manifestos fornecem estrutura para rastreabilidade sem transformar informação de planejamento em inventário comprovado.
- **Alternativas consideradas** Deixar os três manifestos sem entradas ou preencher configurações a partir de suposições.
- **Consequências** As futuras tarefas preencherão os inventários com evidência e registrarão versões. O esquema do bootstrap é uma base para revisão durante M2a.
- **Status** Aceita no bootstrap.
- **Referência** [02 §§3–4](planning/02-experimental-protocol.md), [questões pendentes](open-questions.md).

## DEC-005 — Adiar a estratégia de integração do ADT

- **Data** 02/12/2026.
- **Contexto** O SHA experimental, os contratos atuais e a forma de fixar o checkout ainda precisam ser verificados.
- **Decisão** Reservar diretórios para código, scripts, testes e configurações. Definir a integração nas tarefas INF-02 e INF-03. Criar uma área de patches se houver adaptação aprovada que a exija.
- **Justificativa** O caminho de execução depende do código e das permissões do checkout selecionado.
- **Alternativas consideradas** Checkout externo fixado por SHA, submódulo ou fork, como previsto no documento 04.
- **Consequências** O bootstrap entrega a organização e os contratos de registro. A escolha da integração e sua implementação ficam para M2a.
- **Status** Adiamento aceito no bootstrap. Estratégia pendente.
- **Referência** [04 §§2–4](planning/04-infrastructure-pilot.md), [INF-02](backlog.md#inf-02--fixar-ambiente-e-hardware) e [INF-03](backlog.md#inf-03--verificar-contratos-da-revisão-do-adt).
