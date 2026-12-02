# Plano de Pesquisa — Modelos compactos locais no ADT Studio

| Campo | Definição |
| --- | --- |
| Projeto | NEES / LIP / ADT Studio |
| Versão | 0.1 — proposta para revisão conjunta |
| Data | 02/12/2026 |
| Entregável | Manuscrito científico destinado ao IAED |
| Meta interna | 31/01/2027 — manuscrito completo e revisado |
| Gestão | GitHub: documentação versionada, Issues, Milestones e Pull Requests |
| Estado | Planejamento; viabilidade e resultados ainda não demonstrados |

## 1. Contexto e motivação

O ADT Studio é uma ferramenta de conversão de PDFs em livros digitais acessíveis. Sua pipeline combina extração determinística de conteúdo, processamento semântico baseado em modelos de linguagem e estratégias de renderização determinísticas ou generativas.

A auditoria técnica de 16/11/2026 identificou suporte a modelos locais via Ollama e endpoints compatíveis com OpenAI, mas não executou inferências. Assim, a existência dessa integração não demonstra que modelos compactos consigam cumprir todos os contratos da pipeline, especialmente aqueles que exigem visão, saídas estruturadas e geração extensa de HTML.

No snapshot auditado, Page Sectioning pode solicitar até 16.384 tokens de saída e a renderização via LLM no Storyboard até 32.768 tokens por seção. Esses valores são limites máximos solicitados, não volumes obrigatórios de geração. A janela de contexto efetiva, a entrada textual/visual, o limite de saída, a arquitetura do modelo e os recursos de hardware devem ser considerados separadamente. A quantidade de parâmetros, isoladamente, não determina a capacidade de contexto nem a qualidade das saídas.

A motivação é investigar se modelos compactos executados localmente oferecem uma alternativa tecnicamente utilizável a modelos de nuvem em partes ou na totalidade do fluxo principal, identificando os compromissos entre qualidade, confiabilidade e eficiência. Redução de dependência de serviços externos é uma motivação, não um benefício já medido.

## 2. Problema e objetivo

**Problema:** não está estabelecido, para os modelos, tarefas e hardwares que serão avaliados, até que ponto modelos compactos locais conseguem atender às exigências do fluxo principal do ADT sem degradar significativamente seus artefatos.

**Objetivo geral:** avaliar experimentalmente a viabilidade funcional, a qualidade e os custos computacionais da execução de modelos compactos locais no fluxo Extract → Sectioning → Storyboard do ADT Studio, comparando-os a uma referência de nuvem e investigando o papel das estratégias determinísticas de renderização.

O estudo não tem como objetivo primário criar uma nova integração de SLMs. Deve reutilizar a infraestrutura existente e implementar apenas as adaptações necessárias, documentadas e verificadas. Resultados negativos, parciais e positivos são igualmente relevantes.

### Objetivos específicos

- Identificar quais chamadas e etapas habilitadas podem ser atendidas localmente e quais apresentam incompatibilidades ou falhas.
- Avaliar a qualidade dos artefatos intermediários e finais em relação ao PDF original e à referência de nuvem.
- Comparar a renderização por template com a geração de HTML por modelo, isolando a estratégia de renderização quando possível.
- Caracterizar latência, uso de RAM/VRAM, volume de geração, retries e limitações dos ambientes utilizados.
- Identificar gargalos e formular recomendações de uso por modelo, etapa e configuração, delimitadas às condições testadas.

## 3. Perguntas de pesquisa

| ID | Pergunta | Evidência necessária |
| --- | --- | --- |
| RQ1 — Viabilidade | Em quais etapas da pipeline do ADT modelos compactos locais conseguem produzir resultados tecnicamente válidos? | Sucesso/falha por chamada, página, seção e etapa; conclusão integrada; classificação das falhas. |
| RQ2 — Qualidade | Como a qualidade dos resultados produzidos por modelos locais se compara à dos modelos de referência em nuvem? | Fidelidade ao PDF, ordem de leitura, árvore semântica, HTML funcional, imagens e atividades quando habilitadas; avaliação dos erros. |
| RQ3 — Renderização | Como diferentes estratégias de renderização influenciam a viabilidade da utilização de modelos locais? | Comparação de template determinístico e HTML generativo, com entradas equivalentes e demais condições controladas. |
| RQ4 — Eficiência | Quais são os custos computacionais e as limitações da execução desses modelos em hardware de consumo? | Tempo, memória, tokens, truncamentos, offload, tentativas, falhas e condições efetivas de execução. |

RQ1–RQ3 constituem o núcleo do artigo. RQ4 caracteriza os recursos e limitações observados; não exige, nesta fase, um benchmark abrangente de plataformas de hardware.

## 4. Hipóteses de trabalho

As hipóteses são expectativas a investigar, não resultados nem hipóteses estatísticas já operacionalizadas.

| ID | Expectativa | Relação |
| --- | --- | --- |
| H1 | A viabilidade dos modelos compactos varia conforme a complexidade e modalidade das tarefas; sucesso em uma etapa não garante conclusão do fluxo integrado. | RQ1 |
| H2 | Modelos compactos podem apresentar mais erros semânticos, estruturais ou de preservação de conteúdo do que a referência em nuvem, sobretudo em páginas e saídas complexas. | RQ2 |
| H3 | Templates determinísticos podem reduzir a necessidade de inferências e os erros de geração HTML, ampliando a viabilidade de modelos menores; não eliminam erros de Sectioning nem garantem equivalência visual. | RQ3 |
| H4 | Saídas longas e entradas multimodais podem aumentar o custo de inferência e provocar truncamentos, timeouts ou falhas de memória. O efeito depende do modelo, arquitetura, quantização e ambiente, não apenas do número de parâmetros. | RQ4 |

As expectativas poderão ser contrariadas pelos resultados. A definição de testes estatísticos, se pertinentes, ocorrerá no protocolo de avaliação considerando a amostra e a unidade de análise.

## 5. Escopo do primeiro artigo

### 5.1 Núcleo obrigatório

| Etapa | Objeto da avaliação |
| --- | --- |
| Extract | Extração determinística preservada; inferências habilitadas, incluindo metadados, resumo, outline e análise de imagens conforme a configuração efetiva. |
| Sectioning | Estruturação semântica de páginas, geração estruturada, fidelidade textual, ordem de leitura e referências a imagens. |
| Storyboard | Renderização determinística e generativa; HTML, conteúdo, layout e atividades quando presentes e habilitadas. |
| Inspeção da saída | Validação estrutural e funcional, conferência com o PDF e verificações de acessibilidade pertinentes ao artefato. Empacotamento/preview poderá ser utilizado como mecanismo de inspeção, se necessário. |

Não serão omitidas dependências indispensáveis a uma configuração sem registrar a alteração. Uma etapa executada por template não será contabilizada como geração HTML pelo modelo.

### 5.2 Extensões condicionais

Filtros visuais adicionais, refinamento de Sectioning, `llm-overlay`, revisão visual e recursos posteriores, como image-captioning, quizzes, glossário, TOC e Easy Read, poderão ser avaliados se houver evidências e tempo suficientes. Não são exigências da bateria mínima. O protocolo v1.1 do colega será preservado como plano de expansão.

### 5.3 Fora do núcleo

Setup Recommender, treinamento/fine-tuning, tradução adicional de livros, tradução/geração de imagens, TTS e timestamps de áudio, agentes de autoria e automações de release. Estudos amplos de hardware, roteamento especializado entre modelos e conversão integralmente offline com fala ficam para investigação posterior.

**Limite da conclusão:** a pesquisa avalia o núcleo de conversão e propriedades de acessibilidade dos artefatos inspecionados. Não demonstrará, por esse recorte isoladamente, acessibilidade integral, conformidade completa com normas, eficácia pedagógica para estudantes ou suporte a todas as funcionalidades do ADT offline. Uma conversão local pode conservar MuPDF, templates, validadores e outras rotinas não generativas; local significa que as inferências exigidas pelo cenário são realizadas na máquina, sem fallback para nuvem.

## 6. Desenho experimental de alto nível

- **Corpus inicial:** três recortes existentes de 7–10 páginas, preferencialmente representando Storybook, Textbook com atividades e Reference com conteúdo denso. A seleção depende da inspeção dos arquivos, proveniência, licença e cobertura de elementos. O estudo com recortes não generaliza para livros longos; teste de outline multibloco é extensão separada.
- **Modelos:** o protocolo v1.1 lista 14 VLMs candidatos. A bateria mínima proposta inicia com três representantes de portes distintos (aproximadamente 2B, 4B e 8–9B), condicionados à compatibilidade, recursos e piloto. O limite de 9B deve usar parâmetros totais e distinguir parâmetros ativos quando aplicável; modelos, tags e quantizações exatos serão definidos no protocolo.
- **Referência:** configuração documentada com modelos de nuvem do ADT, executada nos mesmos materiais e nas condições correspondentes. A saída da nuvem é comparador, não ground truth. A fonte de conteúdo é o PDF, complementado por anotações humanas.
- **Ambiente:** fixar um commit do ADT, versões do runtime, prompts, schemas, configurações e parâmetros efetivos. O snapshot auditado é referência histórica, não uma escolha definitiva do commit experimental.

### 6.1 Experimentos isolados e integrados

| Fase | Finalidade |
| --- | --- |
| P0 — Piloto técnico | Verificar transporte de imagens, saída estruturada, validade de schema, recursos, coleta de logs e uma conversão curta. |
| E1 — Extract isolado | Avaliar inferências habilitadas com entradas de extração equivalentes. |
| E2 — Sectioning isolado | Comparar modelos usando as mesmas evidências de página, outline e imagens congeladas. |
| E3 — Storyboard isolado | Comparar modelos e estratégias com a mesma árvore semântica congelada. |
| E4 — Fluxo integrado | Avaliar a propagação de erros e a conclusão de Extract → Sectioning → Storyboard, sem intervenções humanas não registradas. |

A ordem prática sugerida é P0 → E2 → E3 → E1 → E4, podendo variar conforme dependências técnicas. As entradas congeladas permitem distinguir falha do modelo em uma tarefa de erro herdado de etapas anteriores.

### 6.2 Bateria mínima proposta

| Cenário | Extract (inferências habilitadas) | Sectioning | Storyboard |
| --- | --- | --- | --- |
| L-T | Local | Local | Template determinístico |
| L-G | Local | Local | HTML gerado pelo modelo local |
| N-T | Nuvem | Nuvem | Mesmo template determinístico |
| N-G | Nuvem | Nuvem | HTML gerado pelo modelo de referência |

L-T e L-G devem compartilhar as demais configurações; quando houver atividades generativas ou dependências adicionais, registrar e controlar sua influência. A comparação isolada de Storyboard usará a mesma árvore; a integrada permitirá árvores próprias de cada execução.

Com três modelos locais e três recortes, os cenários locais correspondem a 18 combinações integradas. Os dois cenários de nuvem em três recortes adicionam seis, totalizando **24 combinações iniciais**, antes de repetições, piloto e testes isolados. Não é compromisso de execução nem tamanho amostral definitivo: o protocolo será congelado após o piloto, com orçamento explícito de tempo, custo e avaliação humana.

As máquinas poderão dividir trabalho, mas diferenças de tempo entre modelos executados em máquinas diferentes não serão atribuídas somente ao modelo. Comparações diretas de desempenho exigem hardware comum ou condições explicitamente cruzadas; ao menos um modelo compartilhado entre máquinas é desejável para caracterizar portabilidade.

## 7. Princípios de avaliação

| Dimensão | Critério geral |
| --- | --- |
| Viabilidade | Taxas de sucesso por unidade elegível, conclusão por etapa, páginas/seções falhadas e conversões completas versus parciais. |
| Fidelidade | Preservação do texto, figuras, significado, relações e ordem de leitura em relação ao original. |
| Estrutura | Validade de schema, IDs e referências; coerência semântica e HTML funcional. |
| Acessibilidade | Verificações automáticas e inspeções humanas de aspectos pertinentes, sem confundir ausência de violações automatizadas com acessibilidade plena. |
| Eficiência | Latência por etapa e total, tokens de entrada/saída, picos de RAM/VRAM, offload, retries e falhas de recursos. |

A unidade de análise e os denominadores serão especificados em `03-evaluation-protocol.md`. Resultados de páginas do mesmo livro e execuções repetidas não serão tratados automaticamente como observações independentes. A avaliação de qualidade deve considerar a cobertura: páginas ausentes não podem desaparecer dos indicadores. A nuvem também pode falhar. Sempre registrar métricas ausentes como indisponíveis, e não como zero.

Separar: incompatibilidade do runtime/adapter, falha do modelo, falha de recurso, falha de validação e erro semântico. Execuções que utilizam Skip All podem produzir artefatos parciais, mas não contam como conversão integral bem-sucedida.

## 8. Contribuições pretendidas e ameaças à validade

**Contribuições pretendidas:** caracterização empírica por etapa; comparação controlada de estratégias de renderização; evidências de viabilidade e limites de modelos compactos nos ambientes avaliados; protocolo e artefatos de reprodução, respeitando licenças e permissões. A originalidade científica será verificada em revisão de literatura, não presumida a partir do mapeamento técnico.

| Ameaça | Controle proposto |
| --- | --- |
| Amostra pequena e seleção de recortes conhecidos | Declarar critérios de seleção, incluir diversidade de elementos e restringir generalização. |
| Confusão entre modelo, hardware, quantização e estratégia | Controlar condições, registrar ambiente efetivo e evitar atribuições causais indevidas. |
| Diferenças entre adaptadores e mudanças na pipeline | Verificar a revisão real do código, documentar patches e testar compatibilidade separadamente. Não contornar regras de JSON mode por aliases sem justificativa e controle. |
| Cache, retries, truncamentos e sobrevivência de páginas | Isolar runs, distinguir tentativas de sucessos, guardar falhas e relatar cobertura. |
| Avaliação subjetiva | Rubrica operacional, exemplos anotados, revisão cruzada e resolução de divergências; ocultar identificação do modelo quando possível. |
| Limites do conceito de acessibilidade | Combinar validação automática e inspeção funcional; não alegar acessibilidade integral nem eficácia pedagógica sem evidência. |
| Seleção após o piloto | Definir critérios de inclusão/exclusão previamente; preservar resultados negativos do piloto e separar dados piloto dos oficiais. |

## 9. Gestão e marcos

| Marco | Meta interna | Resultado esperado |
| --- | --- | --- |
| M1 — Planejamento | 07/12/2026 | Escopo, documentos-base, responsáveis e plano do piloto revisados. |
| M2a — Infraestrutura e piloto | 20/12/2026 | Compatibilidade e coleta de métricas verificadas; protocolo revisado e congelado antes da bateria oficial. |
| M2b — Bateria oficial | 12/01/2027 | Resultados e falhas rastreáveis, artefatos disponíveis para avaliação. |
| M3 — Análise e artigo | 31/01/2027 | Manuscrito completo, revisão conjunta, tabelas, limitações e materiais de reprodução. |

A redação de introdução, trabalhos relacionados e metodologia começa em dezembro. As datas são metas de planejamento, sujeitas aos resultados do piloto. A chamada, formato, elegibilidade e prazo oficial do IAED devem ser confirmados pela equipe; 31/01/2027 é a meta interna, não uma data oficial de submissão verificada.

O GitHub será a fonte de verdade: decisões metodológicas por PR, tarefas por Issue/Milestone, versão do protocolo e manifesto associados a cada run. PDFs e artefatos grandes ou com restrições de licença não devem ser publicados automaticamente; manter identificadores, hashes e referências a armazenamento autorizado.

## 10. Decisões pendentes antes dos experimentos oficiais

- [ ] Revisão e aprovação deste escopo e das RQs pelos dois pesquisadores.
- [ ] Confirmar commit experimental do ADT, diferenças em relação à auditoria e suporte efetivo de visão/saída estruturada no Ollama.
- [ ] Confirmar hardware real: protocolo v1.1 informa GTX 1650/4 GB VRAM/8 GB RAM e RTX 4060/8 GB VRAM/16 GB RAM; planejamento anterior informa 24 GB RAM para GTX 1650. Não assumir qual inventário é correto.
- [ ] Selecionar recortes, modelos, referência de nuvem, configurações efetivas e orçamento de recursos.
- [ ] Definir limites de contexto/saída, timeout, retries, política de cache, controles de falha e critérios de inclusão de modelos com base no piloto. Não impor 32K a todos sem medir compatibilidade.
- [ ] Definir rubrica, métricas, limiares de aceite, repetições e procedimento de avaliação; evitar escolher critérios após observar resultados oficiais.
- [ ] Confirmar divisão de tarefas e requisitos da chamada científica.

## 11. Documentos relacionados e fontes internas

- Auditoria técnica do uso de LLMs no ADT Studio, Codex, 16/11/2026 (`Texto colado(20261116-175523).txt`). Inspeção estática do [snapshot fc88adeb…](https://github.com/unicef/adt-studio/tree/fc88adeb53d59033370a4008f2dd31f1247e7700), sem chamadas de modelos. Não cobre integralmente os commits posteriores.
- `ADT_Studio_SLM_Local_Achados_e_Plano_Experimental.md` (17/11/2026): achados, hipóteses e planejamento inicial.
- `PROTOCOLO_EXPERIMENTO_LLMS_LOCAIS.md` (v1.1, 30/11/2026): proposta de 14 VLMs, cinco cenários, 210 combinações e avaliação ampliada. A bateria reduzida deste plano é uma proposta de priorização para o primeiro artigo, não uma rejeição do estudo amplo.

Documentos a produzir em seguida: `02-experimental-protocol.md`, `03-evaluation-protocol.md`, `04-infrastructure-pilot.md` e `05-roadmap.md`. Em caso de conflito, revisar e aprovar as decisões explicitamente; agentes não devem alterar silenciosamente o escopo científico.
