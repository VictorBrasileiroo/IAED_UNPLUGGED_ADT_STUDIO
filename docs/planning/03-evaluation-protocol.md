# Protocolo de Avaliação — Modelos compactos locais no ADT Studio

| Campo | Definição |
| --- | --- |
| Versão | 0.1 — proposta para revisão conjunta |
| Data | 02/12/2026 |
| Dependências | `01-research-plan.md` e `02-experimental-protocol.md` v1.2 |
| Estado | Pré-piloto; métricas e limiares candidatos, nenhum resultado oficial |

## 1. Finalidade

Responder às RQs com evidência verificável, separando viabilidade funcional (RQ1), qualidade (RQ2), efeito da estratégia de renderização (RQ3) e eficiência (RQ4). O PDF é a fonte de referência para conteúdo; N01 (nuvem) é um comparador sujeito a erros. Validade de JSON, build bem-sucedido ou ausência de violações automatizadas não demonstram fidelidade, acessibilidade integral ou eficácia pedagógica.

O núcleo avaliado é Extract → Sectioning → Storyboard. Recursos posteriores só entram se aprovados como extensão. Não misturar dados de P0 com E1–E4 oficiais. Congelar a rubrica, amostragem e regras de aceitação junto com o protocolo após a calibração do piloto e antes de observar os resultados oficiais.

## 2. Unidades e cobertura

| Nível | Unidade e uso |
| --- | --- |
| Run | Execução independente de uma combinação livro × modelo/provider × estratégia; status e custo total |
| Etapa | Extract, Sectioning, Storyboard; subetapas habilitadas registradas separadamente |
| Chamada lógica | Tarefa de inferência, com uma ou mais tentativas; retries não são novas amostras |
| Página | Página física do recorte, identificada por ID estável; unidade comum de cobertura |
| Seção | Unidade de renderização produzida no Sectioning; número pode variar por modelo |
| Elemento de referência | Bloco textual, heading, figura, atividade ou relação de ordem anotada no original |

Quando uma seção abrange várias páginas, definir a correspondência no manifesto; nunca contar páginas compartilhadas duas vezes. Comparações T/G de E3 partem da mesma árvore congelada. E4 usa árvores próprias e exige correspondência com a página original, não igualdade literal de árvores ou de contagem de seções.

## 3. Construção da referência

1. Inventariar as páginas dos três recortes, suas características, língua, figuras, títulos e atividades, com IDs estáveis e correspondência com as páginas físicas do PDF. Registrar regiões e texto relevante; marcar material decorativo e casos ambíguos com justificativa.
2. Antes dos resultados oficiais, selecionar conforme documento 02 até seis páginas para E2/E3 (uma representativa e uma complexa por livro, se distintas). Congelar evidências, outline e árvores comuns. Uma árvore inicialmente gerada em nuvem pode ser corrigida por humanos e versionada para E3, sem ser tratada como verdade por origem.
3. Anotar unidades textuais esperadas e os papéis semânticos indispensáveis nessas páginas. Para ordem de leitura, anotar pares de precedência relevantes, sobretudo em colunas. Não exigir um único particionamento quando houver mais de uma estrutura válida. Para Extract, anotar título, idioma, headings e figuras esperadas no recorte; não exigir contexto ausente do original completo.
4. Manter referência por página para cobertura e inspeção de todas as páginas. Avaliação detalhada das páginas selecionadas em todos os runs primários; repetir a inspeção detalhada nas repetições conforme plano aprovado. Examinar toda saída com falha automática para diagnóstico; não adicionar casos escolhidos por resultado à amostra comparativa principal. Registrar o que não foi inspecionado.

Armazenar anotações em `datasets/annotations/` com versão/hash e referências a PDFs em armazenamento autorizado. Não usar a saída de um modelo como ground truth sem conferência.

## 4. Métricas automáticas e operacionais

| Métrica | Definição e denominador | Limitação |
| --- | --- | --- |
| Conclusão integral | Runs completos sem unidades obrigatórias ausentes / runs programados e iniciados; reportar separadamente não iniciados e não admitidos | Não implica qualidade semântica |
| Step completion | Etapas obrigatórias concluídas integralmente / etapas obrigatórias planejadas por run | Etapas bloqueadas entram no denominador; desabilitadas não |
| Cobertura de páginas | Páginas com representação esperada presente e estruturalmente válida / páginas esperadas no PDF | Não mede fidelidade textual; registrar também cobertura por etapa |
| Sucesso de schema por chamada | Chamadas lógicas com saída final válida / chamadas lógicas executadas que exigem schema | Separar primeiro sucesso e sucesso após retry/reparo; chamadas bloqueadas em cobertura |
| Retry rate | Chamadas lógicas com ao menos uma tentativa adicional / chamadas lógicas executadas | Registrar também total de tentativas, motivo e reparos |
| Truncamento/timeout/OOM | Contagem e proporção por chamada lógica ou run, com denominador declarado | Não confundir término normal com limite atingido; unknown quando não observável |
| Integridade referencial | Referências obrigatórias resolvidas / referências obrigatórias verificadas; contabilizar referências esperadas ausentes separadamente | ID válido não garante associação semântica correta |
| Validade do HTML | Seções exigidas com HTML aceito pelo validador e renderização sem falha / seções esperadas na árvore de entrada da tarefa | Em E4, complementar com cobertura por página para não esconder seções omitidas |
| Empacotamento/preview | Saída gerada e aberta com sucesso, quando exigida para inspeção | Não é certificação de acessibilidade |
| Acessibilidade automática | Violações e regras por severidade e página/artefato inspecionado; reportar cobertura da varredura | Não mede todos os problemas; contagem depende de tamanho/layout e regras |

### 4.1 Preservação de conteúdo

Calcular cobertura de tokens textuais por multiconjunto sobre blocos correspondentes, quando mapeamento confiável: `recall = interseção multiconjunto / tokens esperados`, `precision = interseção multiconjunto / tokens produzidos`. Interseção usa o mínimo das contagens por token. Normalizar Unicode e espaços por regra versionada; preservar números, sinais significativos e acentos. Excluir somente textos de interface/elementos adicionais identificados por regra documentada. Definir política para palavras hifenizadas e fragmentos de PDF; validar exemplos conhecidos. Não aplicar automaticamente a resumos, legendas ou texto simplificado, que não são transcrições. Quando denominador zero, registrar NA e verificar se houve texto espúrio.

A métrica não captura ordem, significado nem todos os erros de repetição; complementar com anotação humana e pares de ordem de leitura. Para páginas ausentes, recall de cobertura de conteúdo é zero quando havia texto esperado; precisão condicional é NA se nada foi produzido. Reportar cobertura sobre todas as páginas e qualidade condicional das saídas observadas, com denominadores explícitos. Não usar similaridade com a nuvem como substituto de fidelidade.

### 4.2 Métricas de eficiência

- Tempo de parede por run, etapa e chamada lógica (incluindo retries); duração de inferência reportada pelo runtime, quando disponível, em coluna separada. Registrar tempo de carregamento e condições cold/warm. Não somar tempos concorrentes para inferir duração de parede.
- Tokens de entrada/saída, limites solicitado/efetivo, stop reason, contexto e modo de raciocínio; geração longa analisada por volume observado, não por máximo nominal. Tokens/s = tokens gerados / tempo de decodificação quando ambos disponíveis, com unidade e origem.
- Pico de RAM e VRAM, método de medição, intervalo de amostragem e baseline antes do run; offload CPU/GPU quando observável. Pico amostrado é limite inferior do pico real; não somar picos em instantes diferentes. Registrar ausência de sensor como null.
- Custo da nuvem em moeda e fonte tarifária, data e tokens faturáveis; separar cobrança real de estimativa. Não supor energia local zero; sem medição adequada, não estimar economia energética. Tempo de preparação e custos de referência congelada não entram na inferência avaliada.
- Comparar latências entre modelos em hardware comum ou condições cruzadas; ao menos M02 nas duas máquinas quando viável. Local versus nuvem é comparação de sistemas, incluindo transporte. Sem extrapolação para outros equipamentos.

## 5. Rubrica humana

Escala ordinal por dimensão: **2 = adequado**, **1 = degradado mas utilizável**, **0 = inadequado**, **NA = não aplicável/não observável**, com motivo distinto para cada NA. Uma saída ausente é falha de cobertura, nunca NA utilizado para inflar qualidade. Os critérios abaixo são candidatos; calibrar com exemplos do piloto e aprovar antes de E1–E4.

| Artefato/dimensão | 2 — Adequado | 1 — Degradado | 0 — Inadequado |
| --- | --- | --- | --- |
| Metadados | Título e idioma corretos quando evidentes | Pequena imprecisão que não impede identificação | Identidade/idioma errado ou informação essencial inventada |
| Resumo | Síntese fiel ao recorte | Omissão secundária, sem distorção central | Fatos inventados ou sentido central incorreto |
| Outline | Hierarquia e páginas correspondentes coerentes | Nível de heading ou subseção secundária imprecisos | Hierarquia enganosa, títulos inventados ou vazios quando exigidos |
| Imagens | Figuras relevantes preservadas, referências corretas | Decoração extra ou pequeno desvio não impeditivo | Figura essencial perdida, associada erradamente ou recorte destrutivo |
| Sectioning: texto | Conteúdo e significado preservados | Erro superficial/local sem perda relevante | Omissão, duplicação ou alteração relevante; número/instrução incorretos |
| Sectioning: semântica/ordem | Papéis e ordem coerentes com o PDF | Pequeno erro de papel sem comprometer leitura | Ordem confusa, associação errada, atividade essencial descaracterizada |
| Storyboard: conteúdo | Texto, imagens e relações da fonte/árvore preservados | Pequeno desvio sem impacto relevante | Conteúdo essencial ausente, inventado ou alterado |
| Storyboard: apresentação | Legível, sem corte/sobreposição impeditiva | Desvio visual leve, leitura possível | Conteúdo inacessível por corte, sobreposição ou erro de render |
| Storyboard: atividades (quando habilitadas) | Instrução, interação e gabarito coerentes | Defeito menor sem mudar tarefa/resposta | Interação indisponível ou gabarito/instrução incorretos |
| Acessibilidade funcional inspecionada | Ordem navegável, semântica e controles pertinentes utilizáveis | Defeito não bloqueante no caso testado | Barreira que impede acesso ao conteúdo ou uso do controle |

Não penalizar automaticamente diferenças estéticas nem exigir reprodução pixel a pixel de layout reflowable. Anotar erro de origem provável (Extract, Sectioning, Storyboard, infraestrutura, indeterminado) e evidência. Em E3 comparar HTML à árvore congelada e ao PDF; em E4 identificar propagação sem contar repetidamente o mesmo erro como causa independente.

### 5.1 Acessibilidade: procedimento mínimo

Usar a versão fixada do avaliador automático disponível no ADT (axe-core, se confirmado), com o mesmo escopo e regras nos comparadores. Registrar severidade, regra, elemento, localização e páginas não avaliadas. Fazer inspeção manual de navegação por teclado/foco, ordem de leitura, headings, textos alternativos quando existentes e aplicáveis, rótulos dos controles e funcionamento de atividades. Se houver leitor de tela disponível, registrar ferramenta/versão e verificações feitas; se não houver, declarar a limitação. Conferir layout em viewport fixado e zoom/reflow conforme estratégia, sem tratar Fixed Layout e template como equivalentes. Não inferir conformidade normativa ou adequação pedagógica para usuários reais sem avaliação apropriada.

## 6. Aceitação e taxonomia de falhas

Separar status técnico (`complete`, `partial_skipped`, `failed`, `blocked`, `not_started`, `not_admitted`) da qualidade (`adequate`, `degraded`, `inadequate`, `not_assessed`). Status de etapa inclui `disabled` para fora da configuração. Uma conversão completa exige todas as etapas/unidades obrigatórias presentes e tecnicamente válidas, sem páginas puladas. Não chamar resultado de adequado apenas porque empacotou. Proposta de classificação qualitativa: nenhuma dimensão essencial inspecionada com 0 para ser considerada utilizável; todas essenciais com 2 para adequada; 1 indica degradação. Qualquer ausência de conteúdo essencial ou barreira bloqueante impede aceite. Classificação vale apenas no escopo inspecionado e deve indicar cobertura. Fixar dimensões essenciais por cenário no piloto; não inventar limiar estatístico universal de qualidade.

Códigos de falha sugeridos: `RUNTIME_UNSUPPORTED`, `VISION_TRANSPORT`, `SCHEMA_UNSUPPORTED`, `OOM`, `TIMEOUT`, `TRUNCATED`, `INVALID_JSON`, `INVALID_SCHEMA`, `INVALID_HTML`, `BROKEN_REFERENCE`, `CONTENT_LOSS`, `CONTENT_HALLUCINATION`, `READING_ORDER`, `ACTIVITY_ERROR`, `ACCESSIBILITY_BLOCKER`, `INFRA_EXTERNAL`, `UNKNOWN`. Permitir códigos múltiplos e causa primária sustentada por log; preservar saída parcial. Falha global bloqueia dependências. Skip All não transforma execução parcial em sucesso. Falha por incompatibilidade não prova incapacidade semântica.

## 7. Avaliadores e procedimento

Dois pesquisadores: calibrar independentemente um pequeno conjunto de artefatos piloto (incluindo exemplos com erros conhecidos), discutir divergências e versionar a rubrica. No oficial, anonimizar modelo/provider e randomizar ordem de artefatos, quando possível; estratégia pode ser perceptível, declarar cegamento parcial. Ambos avaliam as páginas selecionadas dos runs primários, registrando notas e evidência de forma independente antes da discussão. Se a carga não couber, aprovar previamente amostra balanceada de dupla avaliação e usar avaliação simples nas demais, sem selecionar por qualidade. Preservar notas originais, consenso e razão da adjudicação. Caso sem consenso fica explicitamente inconclusivo ou é encaminhado ao orientador.

Relatar acordo exato (pares de notas iguais / pares válidos), distribuição de divergências e, se houver volume e variabilidade adequados, kappa ponderado para a escala ordinal com pesos e NA documentados. Consenso não é medida de concordância. Não fazer média de NA nem substituir notas faltantes por zeros. Para reduzir trabalho, automatizar validações de todas as páginas, mas não delegar julgamento final a outro LLM sem validação independente.

## 8. Análise e apresentação

| RQ | Resultado principal |
| --- | --- |
| RQ1 | Matriz de sucesso/falha por modelo, tarefa e livro; cobertura, retries, conclusão integrada e incompatibilidades |
| RQ2 | Distribuição de notas por dimensão, preservação de conteúdo, falhas e pares local/nuvem por PDF |
| RQ3 | Diferenças emparelhadas T/G, E3 com árvore comum e E4 com propagação; tempo e erros |
| RQ4 | Duração, memória, tokens, limites e falhas por condição/hardware; cruzamento M02 se viável |

Usar contagens brutas e denominadores, medianas e intervalos observados, resultados por livro e pares comparáveis. Agregação macro por livro evita que recortes maiores dominem; se usar micro, explicitar ponderação. Três recortes constituem estudo exploratório pequeno: não tratar páginas, seções, chamadas ou repetições como livros independentes. Não alegar significância, equivalência, não inferioridade ou superioridade geral sem desenho e amostra apropriados. Se só houver uma execução por condição, não afirmar estabilidade; reportar variação apenas no subconjunto repetido predefinido. Mostrar resultados negativos, não admitidos, faltantes e custos de falhas. Separar evidência quantitativa da interpretação e das ameaças à validade.

## 9. Contratos mínimos de dados e conferência

Arquivos versionados propostos: `runs.jsonl`, `steps.jsonl`, `calls.jsonl`, `pages.csv`, `ratings.csv`, `resource-samples.csv` (ou formato equivalente documentado). Chaves: `run_id`, `step_id`, `call_id`, `attempt_id`, `book_id`, `page_id`, `section_id`, `artifact_id`, `rater_id`, `rubric_version`. Notas e referências de evidência por dimensão; timestamps e unidades explícitas. Evitar texto/segredo sensível em tabelas compartilhadas.

Casos sintéticos obrigatórios para validar cálculo: (a) 10 páginas esperadas, 2 puladas → cobertura 8/10 = 80%, run parcial; (b) 4 chamadas com uma chamada que repetiu duas vezes → retry rate 1/4 = 25%, 6 tentativas; (c) tokens esperados [a,a,b], produzidos [a,b,c] → recall e precision 2/3; (d) etapa desabilitada não integra denominador, etapa obrigatória bloqueada integra; (e) ausência de sensor → null, não zero. Testar também ausência total de denominador e agregação emparelhada. Conferir manualmente pelo menos um run contra logs, arquivos e métricas geradas.

## 10. Gate de congelamento

- [ ] Referências e seleção de páginas versionadas; direitos de uso conferidos.
- [ ] Métricas calculadas em exemplos conhecidos e em um run piloto.
- [ ] Rubrica calibrada pelos dois avaliadores, dimensões essenciais e política NA aprovadas.
- [ ] Carga de anotação e repetições viáveis no orçamento; plano de amostragem fixado.
- [ ] Ferramentas e escopo de acessibilidade documentados; regras de agregação e comparação aprovadas.

Fontes internas: documentos 01 e 02 e rubrica preliminar do v1.1 (seções 8 e 10). Este documento propõe critérios operacionais adicionais; não houve validação empírica nem verificação de conformidade externa. Revisão conjunta necessária.
