# Estrutura preliminar do manuscrito

**Título provisório** Viabilidade de modelos compactos locais no fluxo de conversão do ADT Studio.

As seções seguem uma estrutura de trabalho. Ordem, idioma, formatação e extensão dependem da chamada oficial do IAED. O [plano de pesquisa](../docs/planning/01-research-plan.md) define RQ1–RQ4.

| Seção | Objetivo | Redação possível agora | Evidências necessárias | Dependências experimentais | Pendências |
| --- | --- | --- | --- | --- | --- |
| 1. Abstract | Sintetizar problema, método, achados e limites | Identificar os elementos que o resumo deverá cobrir | Resultados revisados por RQ e limites sustentados | Avaliação oficial e análise encerradas | Idioma e limite de palavras |
| 2. Introduction | Apresentar conversão de PDFs, motivação, problema e contribuições | Desenvolver o contexto do ADT, o problema e o objetivo | Fontes primárias de contexto e confirmação das contribuições demonstradas | Revisar o parágrafo de contribuições após análise | Trilha e alcance das contribuições |
| 3. Background and Related Work | Situar SLMs/VLMs, saídas estruturadas, documentos digitais acessíveis e avaliação local | Preparar busca bibliográfica e organizar temas | Literatura primária verificada, data e critérios de busca | Auditoria da revisão para descrever o ADT com precisão | Cobertura da revisão, lacuna e originalidade |
| 4. Research Questions | Explicitar RQ1–RQ4 e hipóteses H1–H4 | Adaptar o [plano](../docs/planning/01-research-plan.md#3-perguntas-de-pesquisa) em texto | Protocolo aprovado e justificativa do recorte | Aprovação conjunta e eventual revisão após P0 | Alcance de RQ2 e RQ4 caso faltem baseline ou cruzamento |
| 5. Methodology | Explicar unidades, controles, execução e avaliação | Esboçar desenho P0/E1–E4, rubrica e tratamento de falhas | PR de congelamento, rubrica calibrada, permissões, amostra e regras de análise | P0, EVAL-01 e FREEZE-01 | Repetições, denominadores, dimensões essenciais e amostragem |
| 6. Experimental Setup | Descrever as condições efetivas de reprodução | Definir estrutura de tabelas para corpus, modelo, provider, hardware, commits, configs e cenários | Manifestos, logs, hashes, revisão do ADT, versões e condições controladas | INF-02–08, FREEZE-01 e registros oficiais | SHA, baseline, modelos admitidos, parâmetros e patches |
| 7. Results | Apresentar observações técnicas, qualidade e eficiência por RQ | Planejar as tabelas listadas abaixo | Status, falhas, cobertura, métricas, avaliações e cálculos auditáveis | E1–E4, EVAL-02 e ANALYSIS-01 | Análises suportadas pelas condições e repetições |
| 8. Discussion | Interpretar os achados, contrastes e implicações para o ADT | Preparar questões sobre propagação de erros e dependências de renderização | Resultados por RQ, comparações pareadas e literatura relacionada | Análise oficial e comparação dos isolados com E4 | Implicações sustentadas e explicações alternativas |
| 9. Threats to Validity | Delimitar vieses, controles e validade | Estruturar riscos de amostra, hardware, adaptação, avaliação e acessibilidade | Desvios, desacordos, cobertura, cruzamentos e condições não admitidas | P0, bateria e avaliação efetiva | Confundimentos residuais e alcance das conclusões |
| 10. Conclusion | Responder às RQs dentro das condições observadas | Organizar a síntese e oportunidades de pesquisa futura | Resultados e limitações revisados pela equipe | Fechamento das análises de RQ1–RQ4 | Questões respondidas com evidência e questões que permanecerem abertas |
| 11. References | Sustentar afirmações externas com fontes rastreáveis | Preparar o arquivo bibliográfico e os critérios de busca | Fontes primárias conferidas e metadados bibliográficos | Citar as versões efetivamente usadas no setup | Estilo e requisitos de anonimização |

## Evidências para a seção de resultados

| RQ | Experimentos | Evidência e apresentação planejadas |
| --- | --- | --- |
| RQ1 | E1–E4 | Matriz por etapa e tarefa, status técnico, cobertura, retries, conclusão integrada, bloqueios e incompatibilidades |
| RQ2 | E1–E4 | Comparações local/nuvem por PDF com fidelidade ao original, distribuição da rubrica humana e cobertura ou limitação aprovada |
| RQ3 | E3 e E4 | Comparação emparelhada template/HTML generativo com árvore comum em E3 e propagação de diferenças em E4 |
| RQ4 | E1–E4 | Latência, RAM/VRAM, tokens, limites, falhas, configuração e cruzamento M02 se viável |

Vincule cada afirmação empírica a run IDs, versão do protocolo, tabela ou script e evidência autorizada. Registre materiais de reprodução, direitos de distribuição e restrições de acesso conforme o [roadmap](../docs/planning/05-roadmap.md#7-estrutura-preliminar-do-artigo).
