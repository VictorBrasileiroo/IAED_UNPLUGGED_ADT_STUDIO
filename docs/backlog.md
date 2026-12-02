# Backlog local

Backlog preparado a partir do [roadmap](planning/05-roadmap.md#5-backlog-inicial-para-issues). As chaves identificam tarefas locais. Responsáveis e revisores serão confirmados em M1. As janelas seguem o cronograma interno e ficam sujeitas às dependências, à disponibilidade e à chamada oficial. Antes de publicar, use um destino autorizado e busque as chaves no GitHub para reaproveitar marcos e Issues existentes.

## Milestones

| Chave | Meta interna | Encerramento verificável |
| --- | --- | --- |
| M1 — Planejamento e organização | 07/12/2026 | Docs 01–05 revisados, repositório organizado, corpus e candidatos identificados e responsabilidades, chamada e plano do piloto registrados |
| M2a — Infraestrutura e piloto | 20/12/2026 | Ambiente e contratos verificados, instrumentação testada, P0 documentado, rubrica calibrada e decisão de congelamento ou revisão |
| M2b — Experimentos oficiais | 12/01/2027 | Condições admitidas executadas com falhas e casos não iniciados contabilizados, resultados íntegros e avaliação em andamento |
| M3 — Análise e artigo | 31/01/2027 | Avaliação encerrada, cálculos revisados, manuscrito completo e materiais de reprodução documentados |

Use os estados Backlog, Em andamento, Em revisão e Concluído acordados no roadmap. A primeira publicação deve vincular cada Issue ao marco de sua entrega inicial, quando a tarefa atravessar marcos. EVAL-02 começa em M2b e tem fechamento em M3.

## Issues

### PLAN-01 — Revisar e aprovar os documentos 01–05

- **Marco e janela-alvo** M1, 02–07/12/2026.
- **Prioridade** P0, conforme núcleo do roadmap.
- **Contexto** Os cinco documentos descrevem propostas para revisão conjunta.
- **Objetivo** Estabelecer o escopo de trabalho e os encaminhamentos das pendências.
- **Escopo** Revisar RQs, hipóteses, recorte, protocolos, plano de piloto e divergências.
- **Fora do escopo** Medições, validação de compatibilidade e congelamento oficial.
- **Dependências** Sem dependência de outra Issue.
- **Entregáveis** PR de revisão e registro das pendências remanescentes.
- **Critérios de aceite** Os dois pesquisadores revisaram as propostas, e escopo e pendências estão explícitos e rastreáveis.
- **Referências** [Plano de pesquisa](planning/01-research-plan.md), [Protocolo experimental](planning/02-experimental-protocol.md), [Protocolo de avaliação](planning/03-evaluation-protocol.md), [Infraestrutura e piloto](planning/04-infrastructure-pilot.md), [Roadmap](planning/05-roadmap.md).

### PLAN-02 — Verificar a chamada do IAED e organizar o manuscrito

- **Marco e janela-alvo** M1, 02–07/12/2026.
- **Prioridade** P0, conforme núcleo do roadmap.
- **Contexto** 31/01/2027 é a meta interna de manuscrito.
- **Objetivo** Identificar a chamada aplicável e os requisitos de submissão.
- **Escopo** Verificar fonte oficial, prazos, modalidade, formato, idioma, extensão, elegibilidade e anonimização. Revisar o outline à luz do que for confirmado.
- **Fora do escopo** Submissão, definição de requisitos por conjectura e redação de resultados.
- **Dependências** Sem dependência de outra Issue.
- **Entregáveis** Registro das fontes e requisitos verificados, pendências e outline revisado.
- **Critérios de aceite** O outline está disponível. Cada requisito confirmado aponta para uma fonte oficial e os itens sem confirmação estão identificados.
- **Referências** [Plano de pesquisa](planning/01-research-plan.md), [Roadmap](planning/05-roadmap.md).

### INF-01 — Bootstrap do repositório

- **Marco e janela-alvo** M1, 02–07/12/2026.
- **Prioridade** P0, conforme núcleo do roadmap. Bootstrap executado localmente, aguardando revisão.
- **Contexto** A organização precisa preservar os documentos de planejamento e a rastreabilidade.
- **Objetivo** Entregar a base documental e de versionamento para revisão.
- **Escopo** Organizar documentos, manifestos, templates, governança, backlog e esqueleto do artigo.
- **Fora do escopo** Infraestrutura de execução, patches, inferências e publicação remota.
- **Dependências** [PLAN-01](#plan-01--revisar-e-aprovar-os-documentos-0105) (versões candidatas).
- **Entregáveis** Repositório local organizado com links, formatos e política de artefatos verificados.
- **Critérios de aceite** Os cinco originais estão preservados, os registros estão disponíveis e a estrutura pode ser revisada antes de M2a.
- **Referências** [Infraestrutura e piloto](planning/04-infrastructure-pilot.md), [Roadmap](planning/05-roadmap.md).

### DATA-01 — Selecionar recortes e manifestos

- **Marco e janela-alvo** M1, 02–07/12/2026.
- **Prioridade** P0, conforme núcleo do roadmap.
- **Contexto** O protocolo propõe B01–B03 e casos isolados escolhidos com base no PDF.
- **Objetivo** Definir corpus curto e páginas candidatas com proveniência.
- **Escopo** Inspecionar recortes existentes, atividades, visuais, páginas físicas, capa, hashes e direitos. Propor páginas representativas/complexas e caso piloto.
- **Fora do escopo** Execuções com modelos, publicação de PDFs e seleção baseada em resultados.
- **Dependências** [PLAN-01](#plan-01--revisar-e-aprovar-os-documentos-0105).
- **Entregáveis** Manifesto B01–B03, mapeamento de páginas e registros de licença/permissão.
- **Critérios de aceite** Cada recorte tem ID, categoria, origem, páginas, hash, características observadas e condições de uso documentadas.
- **Referências** [Protocolo experimental](planning/02-experimental-protocol.md), [Protocolo de avaliação](planning/03-evaluation-protocol.md).

### PLAN-03 — Confirmar candidatos, baseline, orçamento e divisão

- **Marco e janela-alvo** M1, 02–07/12/2026.
- **Prioridade** P0, conforme núcleo do roadmap.
- **Contexto** A bateria candidata depende de pessoas, máquinas, disponibilidade de modelos e orçamento.
- **Objetivo** Preparar as condições preliminares e a divisão de trabalho.
- **Escopo** Revisar candidatos locais, inventário preliminar, N01, custo, responsáveis, revisão e disponibilidade.
- **Fora do escopo** Rodadas de piloto, gastos sem autorização e congelamento antes de P0.
- **Dependências** [PLAN-01](#plan-01--revisar-e-aprovar-os-documentos-0105).
- **Entregáveis** Registro de propostas e decisões preliminares, com responsáveis aprovados quando definidos.
- **Critérios de aceite** Candidatos, inventário preliminar e responsabilidades foram revisados. O teto de custo consta como autorizado ou pendente.
- **Referências** [Protocolo experimental](planning/02-experimental-protocol.md), [Roadmap](planning/05-roadmap.md).

### INF-02 — Fixar ambiente e hardware

- **Marco e janela-alvo** M2a, 08–13/12/2026.
- **Prioridade** P0, conforme núcleo do roadmap.
- **Contexto** A revisão experimental ainda não foi fixada e a RAM declarada para a GTX 1650 diverge.
- **Objetivo** Identificar ambiente reproduzível para o piloto.
- **Escopo** Inventariar as duas máquinas, reconciliar especificações, selecionar e registrar SHA imutável e estratégia de checkout, fixar versões e conferir build/testes pertinentes.
- **Fora do escopo** Patches, executor, validação multimodal por inferência e bateria oficial.
- **Dependências** [INF-01](#inf-01--bootstrap-do-repositório), [PLAN-03](#plan-03--confirmar-candidatos-baseline-orçamento-e-divisão).
- **Entregáveis** Inventário verificado, instruções por SO e evidências de versão, build e testes pertinentes.
- **Critérios de aceite** As duas máquinas e o SHA estão identificados com evidência reproduzível. Divergências e limitações são explícitas.
- **Referências** [Protocolo experimental](planning/02-experimental-protocol.md), [Infraestrutura e piloto](planning/04-infrastructure-pilot.md), [Roadmap](planning/05-roadmap.md).

### INF-03 — Verificar contratos da revisão do ADT

- **Marco e janela-alvo** M2a, 08–13/12/2026.
- **Prioridade** P0, conforme núcleo do roadmap.
- **Contexto** O snapshot da auditoria e a revisão experimental podem divergir.
- **Objetivo** Mapear os caminhos de execução reais e suas implicações.
- **Escopo** Inspecionar tarefas, providers e overrides, prompts, schemas, visão, JSON, limites, timeouts, retries, cache, SSE/skip, entradas congeladas e template/atividades.
- **Fora do escopo** Patches e teste de inferência como substituto da inspeção do código.
- **Dependências** [INF-02](#inf-02--fixar-ambiente-e-hardware).
- **Entregáveis** Nota técnica de hipóteses, localizações, testes planejados e impacto metodológico.
- **Critérios de aceite** Cada contrato está ligado a arquivo/linha/SHA, com estado confirmado, refutado ou pendente e hipótese de teste.
- **Referências** [Protocolo experimental](planning/02-experimental-protocol.md), [Infraestrutura e piloto](planning/04-infrastructure-pilot.md).

### INF-04 — Validar adapter local para texto, visão e JSON

- **Marco e janela-alvo** M2a, 08–13/12/2026.
- **Prioridade** P0, conforme núcleo do roadmap.
- **Contexto** Configuração nominal e transporte efetivo são propriedades distintas.
- **Objetivo** Demonstrar compatibilidade mínima ou isolar o bloqueio.
- **Escopo** Verificar o comportamento original com texto, controle multimodal e schema pequeno/real. Registrar modo, reparos e modelo efetivo. Submeter eventual patch mínimo à revisão.
- **Fora do escopo** Benchmark em escala, aliases para contornar heurísticas e mudanças upstream não autorizadas.
- **Dependências** [INF-03](#inf-03--verificar-contratos-da-revisão-do-adt).
- **Entregáveis** Evidências T02–T04, classificação das falhas e testes de regressão quando houver patch.
- **Critérios de aceite** A compatibilidade ou incompatibilidade está demonstrada com evidência do adapter real. Uma adaptação, se necessária, tem aprovação e regressão verificável.
- **Referências** [Protocolo experimental](planning/02-experimental-protocol.md), [Infraestrutura e piloto](planning/04-infrastructure-pilot.md).

### INF-05 — Implementar executor experimental

- **Marco e janela-alvo** M2a, 14–20/12/2026.
- **Prioridade** P0, conforme núcleo do roadmap.
- **Contexto** Os experimentos precisam reutilizar as entradas reais e isolar estado por run.
- **Objetivo** Executar as tarefas isoladas e integradas pelo ADT escolhido.
- **Escopo** Implementar validação, dry-run e seleção de livro, cenário, modelo, máquina, repetição e fase, com IDs únicos, pré-requisitos e estado persistido.
- **Fora do escopo** Análise científica, benchmark oficial antecipado e pipeline paralela.
- **Dependências** [INF-03](#inf-03--verificar-contratos-da-revisão-do-adt).
- **Entregáveis** Executor com testes de contrato, dry-run e isolamento.
- **Critérios de aceite** O dry-run resolve condições sem download, inferência ou gasto. IDs repetidos são recusados, e caminhos E1–E4 preservam pré-requisitos e evidências.
- **Referências** [Protocolo experimental](planning/02-experimental-protocol.md), [Infraestrutura e piloto](planning/04-infrastructure-pilot.md).

### INF-06 — Instrumentar métricas e falhas

- **Marco e janela-alvo** M2a, 14–20/12/2026.
- **Prioridade** P0, conforme núcleo do roadmap.
- **Contexto** Cobertura, parâmetros e falhas precisam ser observáveis por unidade.
- **Objetivo** Coletar métricas auditáveis do executor.
- **Escopo** Registrar runs, etapas, chamadas, tentativas, páginas, recursos, parâmetros efetivos, cache, estado de falhas e bloqueios, com proteção de segredos.
- **Fora do escopo** Alteração de rubrica, inferência de valores ausentes e divulgação de logs privados.
- **Dependências** [INF-05](#inf-05--implementar-executor-experimental).
- **Entregáveis** Logs estruturados e fixtures de cálculo, com método, unidades e referência aos dados de origem.
- **Critérios de aceite** Fixtures cobrem falhas e ausências. Pelo menos um run é conferido manualmente contra seus logs e métricas.
- **Referências** [Protocolo de avaliação](planning/03-evaluation-protocol.md), [Infraestrutura e piloto](planning/04-infrastructure-pilot.md).

### INF-07 — Preparar validadores e avaliação

- **Marco e janela-alvo** M2a, 14–20/12/2026.
- **Prioridade** P0, conforme núcleo do roadmap.
- **Contexto** Os artefatos precisam ser localizáveis e comparáveis à referência de conteúdo.
- **Objetivo** Validar estrutura e preparar avaliação rastreável.
- **Escopo** Implementar validações, mapa página–seção, preview quando pertinente e exportação para a rubrica, com escopo do avaliador automático confirmado.
- **Fora do escopo** Certificação de acessibilidade, redefinição da rubrica e julgamento automático como substituto da avaliação humana.
- **Dependências** [DATA-01](#data-01--selecionar-recortes-e-manifestos), [INF-05](#inf-05--implementar-executor-experimental).
- **Entregáveis** Validadores, referências de saída, exportação e testes pertinentes.
- **Critérios de aceite** A árvore e o HTML podem ser inspecionados. IDs, cobertura, relatórios, referência e exportação obedecem ao protocolo de avaliação.
- **Referências** [Protocolo de avaliação](planning/03-evaluation-protocol.md), [Infraestrutura e piloto](planning/04-infrastructure-pilot.md).

### EVAL-01 — Anotar páginas e calibrar rubrica

- **Marco e janela-alvo** M2a, 14–20/12/2026.
- **Prioridade** P0, conforme núcleo do roadmap.
- **Contexto** E2/E3 exigem evidências comuns. A rubrica depende de calibração com casos piloto.
- **Objetivo** Preparar referência e critérios aplicáveis à avaliação oficial.
- **Escopo** Anotar páginas preselecionadas, conferir entradas congeladas e calibrar independentemente as dimensões, notas, NA e adjudicação em exemplos piloto conforme forem produzidos.
- **Fora do escopo** Ajustar critérios após observar resultados oficiais e usar nuvem como referência sem conferência.
- **Dependências** [DATA-01](#data-01--selecionar-recortes-e-manifestos).
- **Entregáveis** Anotações, versões/hashes, notas de calibração e plano de amostragem.
- **Critérios de aceite** Referência conferida com o PDF, dimensões essenciais e regras aprovadas pelos pesquisadores antes de FREEZE-01.
- **Referências** [Protocolo experimental](planning/02-experimental-protocol.md), [Protocolo de avaliação](planning/03-evaluation-protocol.md), [Infraestrutura e piloto](planning/04-infrastructure-pilot.md).

### INF-08 — Executar P0 e relatar

- **Marco e janela-alvo** M2a, 14–20/12/2026.
- **Prioridade** P0, conforme núcleo do roadmap.
- **Contexto** O piloto condiciona a admissão de modelos e a escala da bateria.
- **Objetivo** Medir compatibilidade, coleta, recursos, carga e bloqueios.
- **Escopo** Executar P0.1–P0.7 e os testes pertinentes, começando por página e recorte. Coordenar os casos de calibração com EVAL-01. Relatar admissões, estimativas e decisão proposta.
- **Fora do escopo** Contabilizar P0 no oficial ou executar em massa antes de FREEZE-01.
- **Dependências** [INF-04](#inf-04--validar-adapter-local-para-texto-visão-e-json), [INF-05](#inf-05--implementar-executor-experimental), [INF-06](#inf-06--instrumentar-métricas-e-falhas), [INF-07](#inf-07--preparar-validadores-e-avaliação) e anotações de [EVAL-01](#eval-01--anotar-páginas-e-calibrar-rubrica) para iniciar os casos que as exigem. A calibração em EVAL-01 acompanha os casos piloto e deve estar concluída para fechar o relatório.
- **Entregáveis** Relatório de P0, manifestos, evidências, falhas e estimativas de carga.
- **Critérios de aceite** O relatório identifica um caminho local integrado verificável ou o bloqueio. Recursos, falhas, métricas e recomendação de prosseguir/revisar estão documentados.
- **Referências** [Protocolo de avaliação](planning/03-evaluation-protocol.md), [Infraestrutura e piloto](planning/04-infrastructure-pilot.md), [Roadmap](planning/05-roadmap.md).

### FREEZE-01 — Congelar protocolo e matriz

- **Marco e janela-alvo** M2a, até 20/12/2026.
- **Prioridade** P0, conforme núcleo do roadmap.
- **Contexto** A bateria oficial depende dos gates de P0, avaliação e aprovação.
- **Objetivo** Fixar condições e regras antes de E1–E4 ou documentar bloqueio.
- **Escopo** Revisar cenário, entradas, SHA, parâmetros, N01, repetições, ordem, orçamento, rubrica, priorização e janela de execução. Registrar alterações metodológicas.
- **Fora do escopo** Execução oficial antes da aprovação e escolha de repetições com base em qualidade observada.
- **Dependências** [INF-08](#inf-08--executar-p0-e-relatar).
- **Entregáveis** PR de congelamento com commit/tag do protocolo, ou decisão fundamentada de revisão/bloqueio.
- **Critérios de aceite** A decisão foi aprovada pelos dois pesquisadores. Se autorizada, a bateria tem versões, condições, critérios, responsáveis e limites rastreáveis.
- **Referências** [Protocolo experimental](planning/02-experimental-protocol.md), [Protocolo de avaliação](planning/03-evaluation-protocol.md), [Infraestrutura e piloto](planning/04-infrastructure-pilot.md), [Roadmap](planning/05-roadmap.md).

### EXP-02 — Executar E2 (Sectioning)

- **Marco e janela-alvo** M2b, a partir de 21/12/2026, após congelamento.
- **Prioridade** P0, conforme núcleo do roadmap.
- **Contexto** Sectioning isolado usa evidências de página, outline e imagens comuns.
- **Objetivo** Medir validade, fidelidade semântica e recursos de E2.
- **Escopo** Executar entradas congeladas com os modelos/providers admitidos e coletar árvore, logs, validações e falhas.
- **Fora do escopo** Reanotar entradas por modelo e reparar saídas oficiais.
- **Dependências** [FREEZE-01](#freeze-01--congelar-protocolo-e-matriz).
- **Entregáveis** Registros E2 por condição e por entrada, com artefatos e hashes.
- **Critérios de aceite** Os hashes de entrada são comparáveis, a saída ou falha tem evidência e os resultados podem ser ligados a RQ1, RQ2 e RQ4.
- **Referências** [Protocolo experimental](planning/02-experimental-protocol.md), [Protocolo de avaliação](planning/03-evaluation-protocol.md).

### EXP-03 — Executar E3 (Storyboard)

- **Marco e janela-alvo** M2b, a partir de 21/12/2026, após congelamento.
- **Prioridade** P0, conforme núcleo do roadmap.
- **Contexto** A comparação isolada precisa da mesma árvore para template e HTML generativo.
- **Objetivo** Medir o efeito da estratégia com entradas equivalentes.
- **Escopo** Executar T/G com árvore congelada, registrar chamadas auxiliares e validar HTML, assets e preview quando previsto. Documentar controle determinístico compartilhado se comprovado.
- **Fora do escopo** Atribuir saída determinística replicada a modelos individuais e alterar árvores por condição.
- **Dependências** [FREEZE-01](#freeze-01--congelar-protocolo-e-matriz).
- **Entregáveis** Artefatos HTML ou falhas, validações, tempos e comparação emparelhada.
- **Critérios de aceite** O hash da árvore comum está registrado, a comparação é rastreável e os limites de controle estão explícitos.
- **Referências** [Protocolo experimental](planning/02-experimental-protocol.md), [Protocolo de avaliação](planning/03-evaluation-protocol.md), [Infraestrutura e piloto](planning/04-infrastructure-pilot.md).

### EXP-01 — Executar E1 (Extract)

- **Marco e janela-alvo** M2b, 21/12/2026 a 12/01/2027, conforme dependências.
- **Prioridade** P0, conforme núcleo do roadmap.
- **Contexto** O isolamento requer a mesma extração determinística de cada recorte.
- **Objetivo** Avaliar as inferências habilitadas de Extract.
- **Escopo** Executar metadados, resumo, outline e análise de imagens quando habilitados, com controle do material e métricas por tarefa.
- **Fora do escopo** Modificar a extração determinística ou exigir informação ausente do recorte.
- **Dependências** [FREEZE-01](#freeze-01--congelar-protocolo-e-matriz).
- **Entregáveis** Resultados ou falhas, saídas e métricas por tarefa e condição.
- **Critérios de aceite** Entradas comuns e tarefas habilitadas estão documentadas. Cada saída ou falha pode ser inspecionada com o PDF do recorte.
- **Referências** [Protocolo experimental](planning/02-experimental-protocol.md), [Protocolo de avaliação](planning/03-evaluation-protocol.md).

### EXP-04 — Executar E4 (fluxo integrado)

- **Marco e janela-alvo** M2b, 28/12/2026 a 12/01/2027, conforme dependências.
- **Prioridade** P0, conforme núcleo do roadmap.
- **Contexto** Os runs integrados medem propagação e conclusão sob a matriz admitida.
- **Objetivo** Executar Extract → Sectioning → Storyboard e preservar as saídas próprias de cada condição.
- **Escopo** Executar e repetir conforme plano congelado, controlar ordem/isolamento, manter páginas ausentes, falhas, estado da fila e modelos não admitidos.
- **Fora do escopo** Reparos manuais, reuso de outputs de outro provider e expansão motivada por resultados.
- **Dependências** [FREEZE-01](#freeze-01--congelar-protocolo-e-matriz), pré-requisitos técnicos de artefatos, configuração e entradas do fluxo.
- **Entregáveis** Resultados E4 e inventário de condições e execuções, com evidências de falhas e cobertura.
- **Critérios de aceite** Completos, parciais, falhos, bloqueados, não iniciados e não admitidos estão contabilizados conforme os contratos aprovados.
- **Referências** [Protocolo experimental](planning/02-experimental-protocol.md), [Protocolo de avaliação](planning/03-evaluation-protocol.md), [Infraestrutura e piloto](planning/04-infrastructure-pilot.md).

### EVAL-02 — Avaliar artefatos oficiais

- **Marco e janela-alvo** M2b/M3, a partir dos primeiros runs oficiais, fechamento em 13–19/01/2027.
- **Prioridade** P0, conforme núcleo do roadmap.
- **Contexto** A avaliação oficial precisa do PDF, cobertura e notas independentes.
- **Objetivo** Avaliar o conjunto aprovado e preservar anotações e divergências.
- **Escopo** Anonimizar artefatos quando possível, randomizar ordem, avaliar com a rubrica e registrar consenso/adjudicação, evidências e cobertura.
- **Fora do escopo** Selecionar pares por qualidade observada e substituir avaliações individuais por consenso.
- **Dependências** runs oficiais disponíveis, [EVAL-01](#eval-01--anotar-páginas-e-calibrar-rubrica).
- **Entregáveis** Notas independentes, registros de consenso, estados inconclusivos e evidência de cobertura.
- **Critérios de aceite** Cada nota tem critério, rubrica, evidência e identificação pseudonimizada. Desacordos e limites de cegamento estão documentados.
- **Referências** [Protocolo de avaliação](planning/03-evaluation-protocol.md), [Roadmap](planning/05-roadmap.md).

### ANALYSIS-01 — Consolidar dados e verificar métricas

- **Marco e janela-alvo** M3, 13–19/01/2027, com conferência em 20–26/01.
- **Prioridade** P0, conforme núcleo do roadmap.
- **Contexto** O fechamento de dados precisa preservar a unidade de análise e os denominadores.
- **Objetivo** Consolidar resultados auditáveis por RQ.
- **Escopo** Verificar contagens brutas, cobertura, pares comparáveis, recursos, acordo e casos indisponíveis. Revisar scripts e cálculos com exemplos conhecidos.
- **Fora do escopo** Misturar P0 a E1–E4, tratar páginas como livros independentes ou extrapolar além da amostra.
- **Dependências** [EXP-01](#exp-01--executar-e1-extract), [EXP-02](#exp-02--executar-e2-sectioning), [EXP-03](#exp-03--executar-e3-storyboard), [EXP-04](#exp-04--executar-e4-fluxo-integrado), [EVAL-02](#eval-02--avaliar-artefatos-oficiais).
- **Entregáveis** Tabelas, gráficos, scripts e referências aos dados usados.
- **Critérios de aceite** Outra pessoa confere cálculos e denominadores. Cada tabela pode ser rastreada a versões, run IDs e evidência.
- **Referências** [Plano de pesquisa](planning/01-research-plan.md), [Protocolo de avaliação](planning/03-evaluation-protocol.md), [Roadmap](planning/05-roadmap.md).

### PAPER-01 — Redigir introdução e trabalhos relacionados

- **Marco e janela-alvo** M2a, 08–20/12/2026.
- **Prioridade** P0, conforme núcleo do roadmap.
- **Contexto** Introdução e revisão podem começar em dezembro.
- **Objetivo** Produzir texto inicial fundamentado sobre problema e literatura.
- **Escopo** Registrar busca, fontes primárias, critérios de seleção e lacuna de pesquisa a verificar.
- **Fora do escopo** Afirmar originalidade sem evidência e redigir descobertas antes dos dados.
- **Dependências** [PLAN-02](#plan-02--verificar-a-chamada-do-iaed-e-organizar-o-manuscrito).
- **Entregáveis** Rascunho inicial e entradas verificadas em references.bib.
- **Critérios de aceite** Afirmações de contexto têm referências verificadas, e a lacuna está fundamentada com o alcance da busca.
- **Referências** [Plano de pesquisa](planning/01-research-plan.md), [Roadmap](planning/05-roadmap.md).

### PAPER-02 — Redigir metodologia e ambiente

- **Marco e janela-alvo** M2b, 21/12/2026 a 12/01/2027.
- **Prioridade** P0, conforme núcleo do roadmap.
- **Contexto** A descrição precisa refletir o protocolo congelado e os runs efetivos.
- **Objetivo** Relatar corpus, setup, configuração, controles e avaliação.
- **Escopo** Descrever SHA, modelos, baseline, hardware, cenários, dados, métricas, rubrica e desvios com referências aos registros.
- **Fora do escopo** Adotar parâmetros presumidos e editar retrospectivamente a metodologia para acomodar achados.
- **Dependências** [FREEZE-01](#freeze-01--congelar-protocolo-e-matriz).
- **Entregáveis** Rascunho da metodologia e tabelas de setup rastreáveis.
- **Critérios de aceite** As condições efetivas e as alterações documentadas podem ser conferidas nos manifestos e PRs.
- **Referências** [Protocolo experimental](planning/02-experimental-protocol.md), [Protocolo de avaliação](planning/03-evaluation-protocol.md), [Roadmap](planning/05-roadmap.md).

### PAPER-03 — Redigir resultados, discussão e limitações

- **Marco e janela-alvo** M3, 20–26/01/2027.
- **Prioridade** P0, conforme núcleo do roadmap.
- **Contexto** Cada resposta às RQs depende das análises e dos limites do estudo.
- **Objetivo** Redigir resultados por RQ, discussão, ameaças à validade e conclusão sustentada.
- **Escopo** Usar tabelas/cálculos verificados, explicar falhas, cobertura, diferenças T/G e condições dos ambientes.
- **Fora do escopo** Alegar eficácia pedagógica, acessibilidade integral, generalização ou causalidade sem desenho adequado.
- **Dependências** [ANALYSIS-01](#analysis-01--consolidar-dados-e-verificar-métricas).
- **Entregáveis** Rascunho das seções empíricas, discussão, ameaças e conclusão.
- **Critérios de aceite** Cada afirmação empírica aponta a evidência, e resultados negativos e restrições estão registrados.
- **Referências** [Plano de pesquisa](planning/01-research-plan.md), [Protocolo de avaliação](planning/03-evaluation-protocol.md), [Roadmap](planning/05-roadmap.md).

### PAPER-04 — Revisar e fechar o manuscrito

- **Marco e janela-alvo** M3, 27–31/01/2027.
- **Prioridade** P0, conforme núcleo do roadmap.
- **Contexto** A meta interna exige manuscrito completo, revisão conjunta e materiais adequados.
- **Objetivo** Fechar o manuscrito conforme os requisitos oficiais verificados.
- **Escopo** Revisar texto, resumo, referências, anonimização quando exigida, material de reprodução e restrições de compartilhamento.
- **Fora do escopo** Submeter ou publicar sem autorização e ampliar experimentos na revisão final.
- **Dependências** [PAPER-01](#paper-01--redigir-introdução-e-trabalhos-relacionados), [PAPER-02](#paper-02--redigir-metodologia-e-ambiente), [PAPER-03](#paper-03--redigir-resultados-discussão-e-limitações).
- **Entregáveis** Manuscrito revisado e documentação dos materiais de reprodução.
- **Critérios de aceite** A revisão conjunta está registrada. Checklist de formato, limitações, permissões e evidências foi conferido.
- **Referências** [Plano de pesquisa](planning/01-research-plan.md), [Roadmap](planning/05-roadmap.md).
