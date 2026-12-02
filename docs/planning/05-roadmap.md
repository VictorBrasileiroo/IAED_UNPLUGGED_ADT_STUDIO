# Roadmap — Pesquisa de modelos compactos locais no ADT Studio

| Campo | Definição |
| --- | --- |
| Versão | 0.1 — proposta de organização para aprovação conjunta |
| Data | 02/12/2026 |
| Projeto | NEES / LIP / ADT Studio |
| Entregável | Manuscrito científico destinado ao IAED |
| Meta interna | 31/01/2027 |
| Gestão | GitHub: Issues, Milestones, PRs, commits e documentação versionada |
| Dependências | Documentos 01–04; auditoria e protocolo v1.1 como referências históricas |

## 1. Objetivo e prioridades

Concluir uma investigação experimental defensável sobre a viabilidade, qualidade e eficiência de modelos compactos locais no fluxo Extract → Sectioning → Storyboard e ter um manuscrito completo e revisado até 31/01/2027. A meta é interna: confirmar imediatamente a chamada oficial do IAED, modalidade de artigo, elegibilidade, prazos, formato, idioma, limite de páginas e política de anonimização. Se houver prazo oficial anterior, antecipar ou reduzir escopo com aprovação conjunta. Não confundir artigo concluído com submissão ou aceitação.

Prioridade P0 (indispensável): planejamento, referência de nuvem autorizada, corpus curto, integração e instrumentação validadas, comparação por etapa e renderização, evidência integrada, avaliação e escrita. Prioridade P1 (se couber): repetições adicionais, cruzamento de hardware, casos longos observados, revisão de limitações. Prioridade P2 (expansão): demais modelos e cinco cenários do v1.1, filtros/refinamentos adicionais, documentos longos e funcionalidades pós-Storyboard. Não ampliar escopo enquanto houver risco para P0. O cruzamento de pelo menos um modelo nas duas máquinas é desejável conforme protocolo; se inviável, limitar conclusões de RQ4.

## 2. Organização no GitHub

O repositório de pesquisa é fonte de verdade. Criar os marcos M1, M2a, M2b e M3. Usar quatro estados de acompanhamento (Backlog, Em andamento, Em revisão, Concluído) por GitHub Projects se disponível ou labels/Issues simples. Uma Issue deve indicar responsável, revisor, dependências, prioridade, data-alvo, critérios de aceite e link para evidência. Evitar duplicar status em vários sistemas.

Sugestão de labels: `planning`, `infra`, `pilot`, `experiment`, `evaluation`, `paper`, `blocked`, `priority:P0/P1/P2`. Não criar repositório remoto, Projects, Issues ou permissões automaticamente sem verificar autenticação, destino e autorização. Se indisponível, o Codex pode gerar backlog local para criação posterior.

Fluxo: Issue → branch de trabalho → PR → revisão humana → merge. PR metodológico descreve mudança, motivo, impacto nas RQs, comparabilidade e runs afetados; decisões importantes em `docs/decisions.md`. Cada execução tem run ID, versão do protocolo, commit do ADT, config e manifesto. Não sobrescrever resultados. Tag/commit de congelamento após P0, e novo registro para mudança posterior. Não versionar segredos, pesos, PDFs restritos ou artefatos sensíveis sem permissão.

## 3. Marcos e critérios de encerramento

| Marco | Data-alvo | Entregável verificável |
| --- | --- | --- |
| M1 — Planejamento | 07/12/2026 | Docs 01–05 revisados; repositório organizado; corpus e candidatos identificados; responsabilidades, chamada do IAED e plano do piloto definidos |
| M2a — Infraestrutura e piloto | 20/12/2026 | Ambiente e contratos verificados; instrumentação testada; P0 documentado; referências e rubrica calibradas; PR de congelamento ou decisão de revisão |
| M2b — Bateria oficial | 12/01/2027 | E1–E4 planejados e executados nas condições admitidas, com falhas e casos não executados contabilizados; dataset de resultados íntegro e avaliação em andamento |
| M3 — Análise e artigo | 31/01/2027 | Avaliação encerrada, análise revisada, manuscrito completo, ameaças à validade e artefatos de reprodução documentados |

M2a e M2b subdividem o marco de infraestrutura/experimentos dos documentos anteriores. As metas não são garantias de execução. Reservar tempo real de revisão e descanso; estimar disponibilidade dos dois pesquisadores antes de distribuir trabalho. Dezembro inclui período de festas; não assumir trabalho diário ou capacidade integral.

## 4. Cronograma semanal

| Período | Frente técnica/experimental | Frente científica e artigo | Saída esperada |
| --- | --- | --- | --- |
| 02–07/12 | Bootstrap, manifestos candidatos, escolha de checkout e planejamento das tarefas INF | Aprovar docs, confirmar chamada, definir RQs, corpus e estratégia de busca bibliográfica | M1 encerrado |
| 08–13/12 | INF-02/03/04: ambiente, auditoria da revisão, texto, visão e JSON | Trabalhos relacionados; anotação de páginas; primeira versão da introdução e metodologia | Compatibilidade identificada, bloqueios registrados |
| 14–20/12 | INF-05/06/07/08: executor, coleta, testes e P0 em página e recorte; medir carga | Calibrar rubrica; revisar protocolo; estimar tempo, custo e avaliação; decidir desenho oficial | M2a e PR de congelamento |
| 21–27/12 | Iniciar E2/E3 oficiais (entradas congeladas), E1 conforme dependências | Avaliar primeiros artefatos, conferência de logs e referências | Primeiros resultados rastreáveis |
| 28/12–03/01 | Continuar isolados e iniciar E4; respeitar disponibilidade de fim de ano | Atualizar metodologia com condições congeladas; iniciar tabelas | Execuções prioritárias em andamento |
| 04–10/01 | Completar matriz E4 prioritária e repetições previstas; resolver falhas externas autorizadas | Avaliação independente e cruzada; consolidação dos resultados | Maioria da bateria encerrada; sem expansão não planejada |
| 11–12/01 | Encerrar fila principal e conferir integridade, status e cobertura | Definir data de corte dos dados e inventário de pendências | M2b encerrado ou desvios explicitamente documentados |
| 13–19/01 | Apenas verificações essenciais e correções documentadas de coleta | Fechar avaliação, adjudicação e análise por RQ; gerar tabelas/gráficos | Resultados consolidados |
| 20–26/01 | Verificação reproduzível dos cálculos e artefatos | Redigir resultados, discussão, limitações, conclusão e revisar referências | Manuscrito completo em rascunho |
| 27–31/01 | Buffer para problemas críticos, não para expansão | Revisão conjunta/orientador, formatação, anonimização se exigida, checklist final | M3: manuscrito pronto |

Se a chamada oficial exigir entrega anterior, prevalece o prazo verificado. Não esperar janeiro para começar a escrever.

## 5. Backlog inicial para Issues

Os identificadores abaixo são chaves de planejamento, não números reais de Issues. Codex pode criar as Issues a partir desta tabela após autorização; títulos e critérios devem permanecer rastreáveis aos documentos. Responsabilidades A/B são propostas funcionais, não associação definitiva a nome ou máquina. Confirmar responsáveis em M1.

| Chave | Entrega | Marco | Dependências | Responsável sugerido | Aceite |
| --- | --- | --- | --- | --- | --- | --- |
| PLAN-01 | Revisar e aprovar docs 01–05 | M1 | — | Ambos | PR revisado; escopo e pendências explícitos |
| PLAN-02 | Verificar chamada IAED e organizar manuscrito | M1 | — | A | Fonte oficial e requisitos documentados; outline criado |
| INF-01 | Bootstrap do repositório | M1 | PLAN-01 (versões candidatas) | B | Estrutura e templates de 04; histórico preservado |
| DATA-01 | Selecionar recortes e manifestos | M1 | PLAN-01 | A | IDs B01–B03, páginas, origem, hashes, permissões e características |
| PLAN-03 | Confirmar candidatos, baseline, orçamento e divisão | M1 | PLAN-01 | Ambos | Inventário preliminar e responsáveis aprovados; teto de custo pendente ou autorizado |
| INF-02 | Fixar ambiente e hardware | M2a | INF-01, PLAN-03 | B | Inventário real das duas máquinas, SHA e versões reproduzíveis |
| INF-03 | Verificar contratos da revisão do ADT | M2a | INF-02 | B | Nota técnica com código, hipóteses e testes |
| INF-04 | Validar adapter local (texto/visão/JSON) | M2a | INF-03 | B | Compatibilidade comprovada ou bloqueio rastreável; patches aprovados se necessários |
| INF-05 | Implementar executor experimental | M2a | INF-03 | B | Dry-run, IDs exclusivos, tarefas isoladas/integradas |
| INF-06 | Instrumentar métricas e falhas | M2a | INF-05 | A | Fixtures e conferência de run; segurança e logs |
| INF-07 | Preparar validadores e avaliação | M2a | DATA-01, INF-05 | A | Referências, validação e exportação conforme 03 |
| EVAL-01 | Anotar páginas e calibrar rubrica | M2a | DATA-01 | Ambos | Entradas comuns, rubrica e critérios aprovados |
| INF-08 | Executar P0 e relatar | M2a | INF-04–07, EVAL-01 | Ambos | Relatório de 04; carga medida; falhas preservadas |
| FREEZE-01 | Congelar protocolo e matriz | M2a | INF-08 | Ambos | PR/tag; configurações, repetições, orçamento e critérios definidos |
| EXP-02 | Executar E2 (Sectioning) | M2b | FREEZE-01 | Ambos | Entradas congeladas; logs e outputs por condição |
| EXP-03 | Executar E3 (Storyboard) | M2b | FREEZE-01 | Ambos | Árvore comum; comparação T/G; artefatos rastreáveis |
| EXP-01 | Executar E1 (Extract) | M2b | FREEZE-01 | Ambos | Inferências habilitadas e métricas por tarefa |
| EXP-04 | Executar E4 (integrado) | M2b | FREEZE-01, pré-requisitos técnicos | Ambos | Matriz admitida; completos/parciais/falhas/bloqueios contabilizados |
| EVAL-02 | Avaliar artefatos oficiais | M2b/M3 | Runs disponíveis, EVAL-01 | Ambos | Notas independentes, evidências, consenso e cobertura |
| ANALYSIS-01 | Consolidar dados e verificar métricas | M3 | EXP-01–04, EVAL-02 | A | Tabelas por RQ, denominadores, scripts e conferência independente |
| PAPER-01 | Introdução e trabalhos relacionados | M2a | PLAN-02 | A | Texto inicial com referências primárias verificadas |
| PAPER-02 | Metodologia e ambiente | M2b | FREEZE-01 | B | Relato fiel às condições efetivas e alterações |
| PAPER-03 | Resultados, discussão e limitações | M3 | ANALYSIS-01 | Ambos | RQs respondidas conforme evidências, sem extrapolação |
| PAPER-04 | Revisão e manuscrito final | M3 | PAPER-01–03 | Ambos | Formato oficial verificado, revisão conjunta, material de reprodução e versão final |

A = responsável principal de planejamento/avaliação e análise, B = responsável principal de infraestrutura. Ambos revisam decisões científicas, executam nas respectivas máquinas e avaliam artefatos. Confirmar carga e ajustar a distribuição; não concentrar toda a revisão humana em uma pessoa. Manter um responsável por tarefa mesmo quando ambos participam. Codex é executor auxiliar, não responsável por aprovação científica.

## 6. Orçamento e regras de decisão

O desenho candidato contempla 24 combinações integradas (18 locais + 6 de referência); com duas execuções por combinação seriam 48, além de P0 e E1–E3. Antes de congelar, usar tempos medidos para calcular carga total por máquina, custos de nuvem, espaço de armazenamento, horas de anotação e capacidade humana. A decisão de reduzir repetições/modelos ou usar segunda rodada balanceada deve preceder os resultados oficiais. Preservar condições não admitidas e seus motivos. Não substituir falhas por novos runs selecionados por qualidade.

| Risco/gatilho | Ação |
| --- | --- |
| Até 07/12 não há chamada/formatos confirmados | Consultar fonte oficial e orientador; manter objetivo de manuscrito, sem presumir submissão |
| Visão/JSON incompatível | Localizar causa no runtime/adapter; patch mínimo e teste; se não resolvido, registrar incompatibilidade e rever escopo |
| OOM, truncamento ou tempo proibitivo | Registrar limite real; testar perfil seguro no piloto; reduzir condição antes de congelar, sem mascarar falha |
| Até 20/12 não há caminho integrado validado | Não disparar bateria em massa; revisar desenho com orientador, considerar estudo por etapa com limitações explícitas |
| Baseline de nuvem indisponível ou sem orçamento | Não usar comparação inventada; aprovar alternativa ou delimitar RQ2 e conclusões |
| Tempo de avaliação maior que orçamento | Reduzir matriz ou definir amostragem balanceada antes da execução oficial; preservar cobertura automática e avaliação humana mínima |
| Atraso em janeiro | Priorizar condições obrigatórias e fechamento de dados; cancelar P2; registrar runs não iniciados |
| Mudança após congelamento | PR com justificativa, versão nova e identificação de resultados afetados; não misturar condições |
| Resultados negativos | Preservar e discutir; verificar se evidência sustenta conclusão focalizada, não forçar sucesso ou publicação |

## 7. Estrutura preliminar do artigo

Criar `paper/outline.md` desde M1, usando modelo oficial apenas quando confirmado. Estrutura candidata: título provisório; resumo (finalizado após resultados); introdução e problema; trabalhos relacionados; contexto ADT e modelos locais; metodologia (RQs, corpus, modelos, hardware, cenários, métricas); resultados por RQ; discussão e implicações para o ADT; ameaças à validade; conclusão; referências e disponibilidade dos artefatos. Ajustar se houver trilha/formato específico.

Tabela de evidências: para cada afirmação empírica, referenciar run IDs, versão e tabela/script correspondente. Para afirmações externas, usar literatura e fontes primárias verificadas; registrar busca, data e critérios de seleção. Não apresentar originalidade como estabelecida sem revisão da literatura. Não inserir referências fabricadas, números previstos como resultados, eficácia pedagógica não avaliada ou promessa de acessibilidade integral. Preservar anonimização e direitos de uso conforme regras da chamada.

## 8. Acompanhamento e conclusão

Fazer revisão conjunta curta ao menos semanalmente, preferencialmente no GitHub: entregas concluídas com links, próximos itens, bloqueios e decisões necessárias; comparar capacidade restante com metas. Informar orientador em pontos-chave (escopo, piloto e resultados preliminares), conforme acordado pela equipe. Atualizar este roadmap por PR quando houver mudança material, sem perder histórico.

Checklist final: RQs respondidas ou limitações declaradas; resultados brutos e derivados rastreáveis; comparação com referência dentro dos controles; métricas revisadas com exemplos conhecidos; avaliações humanas e desacordos preservados; restrições de hardware/dataset e amostragem descritas; manuscrito revisado; conformidade com requisitos oficiais confirmada; artefatos compartilhados apenas com autorização.

## 9. Próxima ação imediata

1. Revisar os cinco documentos em conjunto e aprovar versão inicial, deixando pendências técnicas explícitas.
2. Entregar ao Codex os docs 01–05, auditoria histórica, relatório inicial e protocolo v1.1; executar apenas o bootstrap com instruções próprias.
3. Revisar a estrutura resultante e abrir tarefas de infraestrutura, sem iniciar bateria oficial.
4. Validar P0, congelar protocolo e só então iniciar os experimentos oficiais.

Este roadmap não cria Issues nem modifica repositório. Datas, divisão A/B e priorização são propostas para aprovação, derivadas dos marcos dos documentos 01–04. A chamada oficial não foi consultada nesta elaboração e a disponibilidade real da equipe ainda precisa ser confirmada.
