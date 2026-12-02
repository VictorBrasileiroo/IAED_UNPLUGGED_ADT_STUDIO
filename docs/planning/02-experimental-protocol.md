# Protocolo Experimental — Modelos compactos locais no ADT Studio

| Campo | Definição |
| --- | --- |
| Projeto | NEES / LIP / ADT Studio |
| Versão | 1.2 — proposta revisada para aprovação conjunta |
| Data | 02/12/2026 |
| Documento principal | `01-research-plan.md` |
| Origem | Revisão do `PROTOCOLO_EXPERIMENTO_LLMS_LOCAIS.md` v1.1 (30/11/2026) |
| Meta interna | Bateria principal até 12/01/2027; manuscrito até 31/01/2027 |
| Estado | Pré-piloto; condições candidatas, sem resultados experimentais |

## 1. Objetivo e decisões de escopo

Avaliar em quais condições modelos multimodais compactos locais conseguem executar o fluxo **Extract → Sectioning → Storyboard** do ADT Studio, com qualidade e confiabilidade comparáveis a uma referência de nuvem e custos computacionais caracterizados. A integração existente é o ponto de partida; alterações técnicas serão feitas apenas quando necessárias e registradas.

Este protocolo operacionaliza RQ1 (viabilidade), RQ2 (qualidade), RQ3 (estratégia de renderização) e RQ4 (eficiência) do Plano de Pesquisa. Ele reduz a bateria de 210 combinações proposta no v1.1 para um núcleo inicial de 24 combinações integradas, complementado por piloto, testes isolados e repetições. Os 14 candidatos e cinco cenários originais continuam disponíveis no documento histórico como plano de expansão, não como compromisso para janeiro.

O estudo não pretende provar que um modelo local substitui todos os serviços do ADT. Ficam fora da bateria obrigatória: Setup Recommender, TTS, timestamps de áudio, tradução/geração de imagens, tradução adicional, agentes de autoria, fine-tuning e benchmark amplo de hardware. Quizzes, legendas/alt-text, glossário, Easy Read, TOC adicional, `llm-overlay`, segmentação/recorte avançados e revisão visual são extensões condicionais. Dependências realmente exigidas pela execução não devem ser desabilitadas silenciosamente. Empacotamento/preview pode ser utilizado para inspecionar a saída, sem alegar acessibilidade integral.

## 2. Condições e unidades experimentais

| Fator | Níveis propostos | Observação |
| --- | --- | --- |
| Modelo/provider | 3 VLMs locais + 1 configuração de referência em nuvem | Fixar versão, digest/tag, quantização e resolução efetiva por etapa. |
| Documento | 3 recortes de 7–10 páginas | Mesmos bytes e ordem para todas as condições. |
| Renderização | Template determinístico × HTML generativo | Manter demais configurações constantes. |
| Ambiente | Máquinas disponíveis | Registrar como fator de execução; não confundir máquina com modelo. |
| Repetição | Run primário + repetições planejadas | Definir número final após medir duração no piloto e antes da bateria oficial. |

Uma combinação é `(documento, configuração de modelo/provider, estratégia)`. Um run é uma execução independente daquela combinação com identificador próprio. Chamadas, páginas, seções e etapas são unidades subordinadas ao run. A unidade de comparação integrada é a combinação emparelhada pelo documento; páginas e retries não são novos livros independentes. No teste isolado a unidade é a entrada congelada de uma tarefa.

## 3. Corpus experimental

Usar os recortes existentes no Drive, sem selecionar arquivos novos de 20–40 páginas para a primeira bateria. A seleção final depende de acesso aos arquivos e inspeção humana; não foi realizada neste documento.

| ID provisório | Tipo | Cobertura desejada | Candidato, não confirmado |
| --- | --- | --- | --- |
| B01 | Storybook | Narrativa linear, ilustrações e relações texto–imagem | Hyena and Raven |
| B02 | Textbook | Títulos, instruções, atividades e figuras | Práticas de Alfabetização e de Matemática |
| B03 | Reference | Texto denso, hierarquia, colunas e/ou figuras compostas | Um recorte de referência existente no Drive |

Registrar em `datasets/manifest.csv`: `book_id`, título, idioma, tipo, origem, licença/permissão, páginas físicas do original e do recorte, tratamento da capa, SHA-256 do PDF original (quando disponível) e do recorte, número de páginas, características observadas e referência ao armazenamento autorizado. Evitar publicar arquivos protegidos no GitHub. A identificação das páginas e sua correspondência com o original devem ser inequívocas.

Antes do piloto, inventariar as páginas e identificar uma página representativa de cada livro e, se distinta, uma página complexa de cada livro (até seis no total): imagens, atividades, colunas ou estrutura densa. Esta seleção deve depender do PDF, não dos resultados dos modelos. Usar os mesmos casos nos testes isolados. Escolher o PDF piloto pela cobertura de elementos e facilidade de inspeção; começar por uma página, depois executar o recorte completo. Preferir um caso piloto separado se disponível; caso contrário, declarar a reutilização do corpus e não ajustar prompts especificamente para essas páginas.

**Limitação:** recortes podem alterar metadados, resumo e outline. Avaliar esses elementos em relação ao recorte e ao contexto disponibilizado, não exigir reconstrução de conteúdo ausente do livro original. Livros curtos não exercitam adequadamente processamento global multibloco; o teste com mais de 24 páginas do v1.1 fica como extensão, após validação do comportamento no commit experimental.

## 4. Modelos e ambientes

### 4.1 Bateria candidata

| ID | Modelo candidato | Porte | Papel |
| --- | --- | --- | --- |
| M02 | Qwen3.5 2B | ~2B | Viabilidade em recursos limitados |
| M04 | Qwen3.5 4B | ~4B | Intermediário |
| M09 | Qwen3.5 9B | ~9B | Referência local de maior porte |
| N01 | Configuração de nuvem do ADT no commit escolhido | Não presumido | Comparador de qualidade e confiabilidade |

A série Qwen3.5 está na lista do v1.1. Escolher inicialmente uma família reduz parte da heterogeneidade entre modelos, mas não permite atribuir diferenças exclusivamente ao número de parâmetros (arquitetura, treinamento e quantização também podem mudar). As variantes, tags, suporte visual, tamanho total dos parâmetros, modo de raciocínio e quantizações ainda precisam ser confirmados no runtime real. Não se afirma que os candidatos executam nos notebooks nem que todas as tarefas são suportadas.

Preferir `Q4_K_M` para os modelos locais, se disponível e compatível. Registrar a quantização efetiva; qualquer exceção é uma condição experimental diferente. Manter a variante instruct e a política de raciocínio comparáveis quando suportadas. Não substituir silenciosamente modelos. Se um candidato não for admitido no piloto, registrar a falha e motivo; selecionar substituto de porte próximo dentre os candidatos do v1.1, após revisão conjunta e antes do congelamento. Alternativamente, reduzir a bateria, mantendo os resultados de incompatibilidade. Modelos menores que 1B e outras famílias podem ser adicionados após o núcleo.

A referência N01 deve usar o(s) modelo(s) real(is) configurado(s) no ADT, com resolução por chamada e custo autorizados. O modelo default da auditoria histórica não deve ser assumido como a versão atual. Se N01 utilizar modelos especializados por etapa, descrever como baseline de sistema, não como comparação entre dois modelos individuais. A referência de nuvem não é ground truth; o PDF e a avaliação humana são a referência de conteúdo.

### 4.2 Hardware

O v1.1 informa GTX 1650 (4 GB VRAM, 8 GB RAM) e RTX 4060 (8 GB VRAM, 16 GB RAM). O plano anterior informa 24 GB de RAM para a GTX 1650. **Confirmar inventário antes de executar**: CPU, GPU/VRAM, RAM total/disponível, SO, driver, runtime, alimentação e armazenamento. Registrar em `hardware/manifest.yaml`.

Preferir uma máquina comum para a comparação dos três modelos locais se todos forem executáveis. Rodar M02 nas duas máquinas, com o mesmo documento, cenário, configuração e repetições previstas, para caracterizar portabilidade. Se M09 precisar de CPU/offload ou de outra máquina, registrar a condição e não comparar diretamente sua latência como efeito exclusivo do modelo. O contraste entre execução local e nuvem mede sistemas completos, incluindo transporte/rede, não a velocidade intrínseca dos modelos. Não extrapolar os resultados para todo hardware de consumo.

## 5. Matriz principal

| ID | Extract: inferências habilitadas | Sectioning | Storyboard |
| --- | --- | --- | --- |
| L-T | Local | Local | Template determinístico |
| L-G | Local | Local | HTML generativo local |
| N-T | Nuvem | Nuvem | Mesmo template determinístico |
| N-G | Nuvem | Nuvem | HTML generativo da referência |

Todas as condições devem usar a mesma extração determinística, mesmo `page_sectioning.mode: dynamic` se disponível, mesmos filtros de imagem, agrupamento, idiomas, refinamento e conteúdo de entrada quando aplicável. No integrado, artefatos gerados podem divergir naturalmente. L-T e L-G devem diferir apenas na estratégia de renderização e nas dependências intrínsecas que ela exige; N-T e N-G seguem o mesmo princípio.

Configuração comum candidata (não é YAML pronto para executar):

| Configuração | Proposta inicial | Justificativa |
| --- | --- | --- |
| Sectioning | `dynamic`, sem refinamento adicional | Exercitar estruturação sem introduzir ciclos extras |
| Storyboard T | `two_column` ou template equivalente suportado | Comparador HTML determinístico; confirmar adequação aos três recortes |
| Storyboard G | `llm` | Exercitar geração HTML longa |
| Atividades | Política idêntica em T/G, preferindo template comum se compatível | Evitar confundir renderização principal com conversão de atividades |
| Filtros de imagem | Uma política comum, inicialmente triagem simples; segmentação/recorte avançados desligados se opcionais | Isolar efeito da renderização; registrar dependências |
| Revisão visual | Desligada | Evitar custo adicional e confundimento |
| Pós-Storyboard | Não obrigatório; preview/empacotamento se necessário | Preservar núcleo do artigo |
| Idiomas | Preservar idioma do documento, sem tradução adicional | Evitar efeitos de tradução |
| Agrupamento | Fixar por PDF antes dos runs | Respeitar organização do original sem variar entre modelos |

Validar a política efetiva no código. Se o Storyboard T ainda acionar chamadas generativas para atividades ou dependências, registrar essas chamadas. Se não for possível igualar as atividades, escolher uma política comum que preserve seu conteúdo e desative geração interativa quando opcional, registrando a limitação; ou separar casos de atividades como experimento complementar. Não alegar equivalência de interatividade. Se o template for inadequado a um livro, registrar limitação da estratégia ou selecionar antes da execução um template por livro, igual entre providers. A interpretação será de estratégias/configurações aplicáveis, não de um renderizador universal.

### 5.1 Volume e orçamento

- Locais: 3 modelos × 3 PDFs × 2 estratégias = 18 combinações.
- Nuvem: 1 configuração × 3 PDFs × 2 estratégias = 6 combinações.
- Total: **24 combinações integradas**, antes de repetições, piloto e experimentos isolados.

Uma passagem completa corresponde a 24 runs. Duas passagens independentes correspondem a 48; três, a 72. O modelo compartilhado nas duas máquinas pode adicionar runs ao total, sem duplicar condições já executadas na máquina de referência. Testes isolados e piloto são contabilizados separadamente.

Proposta de priorização: executar todas as combinações admitidas ao menos uma vez; preferir duas repetições totais por combinação (48 runs no desenho completo) se o orçamento permitir. Se isso não couber, definir antes da bateria oficial um subconjunto balanceado para segunda execução, por exemplo um mesmo PDF representativo em todas as condições (8 runs adicionais). Neste caso, só discutir estabilidade no subconjunto repetido. Não decidir quais combinações repetir porque a primeira saída pareceu boa ou ruim. Falha é observação, não motivo para apagar o run.

Usar o piloto para estimar horas de máquina por condição (incluindo falhas e retries), custo de nuvem, tempo de avaliação humana e capacidade de armazenamento. Para cada máquina, somar duração estimada dos runs atribuídos; trabalho paralelo não elimina a carga de avaliação. Reservar margem para reexecuções autorizadas e interromper expansão se comprometer o fechamento dos dados até 12/01/2027. Se o núcleo não couber, reduzir formalmente modelos ou repetições antes do congelamento, mantendo os três tipos de documento e os comparadores sempre que viável. Não apresentar 24 combinações como tamanho amostral suficiente para generalização estatística.

## 6. Sequência de experimentos

| ID | Entrada | Execução e saída | Questão |
| --- | --- | --- | --- |
| P0 | Uma página → um recorte | Smoke test multimodal, JSON, HTML, instrumentação, integração e recursos | Pré-requisito técnico |
| E2 | Evidências de página, outline e imagens congeladas | Page Sectioning real de todos os modelos admitidos e N01; árvore semântica e logs | RQ1, RQ2, RQ4 |
| E3 | Árvore semântica validada e congelada | Storyboard por template e por modelo; HTML, assets e logs | RQ1–RQ4 |
| E1 | Extração determinística congelada do recorte | Metadados, resumo, outline e análise de imagens habilitada; artefatos e logs | RQ1, RQ2, RQ4 |
| E4 | PDFs originais dos recortes | Matriz integrada da seção 5, sem reparar resultados manualmente | RQ1–RQ4 |

A ordem é P0 → E2 → E3 → E1 → E4, salvo dependências técnicas documentadas. Os testes isolados oficiais usam as páginas preselecionadas na seção 3 e as tarefas globais usam os três recortes. P0 pode usar resultados preliminares para preparar entradas; testes oficiais só começam depois do congelamento do protocolo.

**Entradas congeladas:** preservar o artefato de extração, prompt/template, imagens, outline, árvore de Sectioning, versões e hashes relevantes. Para E2, utilizar outline e evidências comuns; para E3, utilizar a mesma árvore por página/seção para todos os modelos. As árvores de referência podem ser geradas pelo ADT em nuvem, mas devem ser conferidas com o PDF e eventuais correções humanas devem ser versionadas. Nenhuma referência deve favorecer apenas um modelo. Não utilizar correções humanas nos runs integrados. Não contar a latência da geração da referência congelada como inferência do modelo avaliado; informar os custos de preparação separadamente.

No E3, a renderização genuinamente determinística de uma mesma árvore com mesmos parâmetros pode ser executada uma vez por entrada como controle compartilhado, se for demonstrada a ausência de chamadas dependentes do modelo. Não fabricar resultados por modelo para uma operação idêntica. No E4 cada condição deve produzir seus próprios artefatos e executar as chamadas necessárias; não reutilizar outputs de outro provider.

## 7. Controles de execução e compatibilidade

### 7.1 Revisão do ADT

Fixar SHA imutável do ADT (branch `develop` é referência, não versão reproduzível), versão do Ollama, dependências, configuração efetiva, prompts/schemas e patches experimentais. A auditoria de 16/11/2026 refere-se ao commit `fc88adeb53d59033370a4008f2dd31f1247e7700`; o v1.1 descreve uma revisão posterior da `develop`. Não assumir identidade entre os dois snapshots.

O Codex deverá confirmar no código escolhido os caminhos de execução, flags, parâmetros, resolução de providers, contagem de retries, limites de tokens, comportamento de cache e eventos de erro. Registrar arquivo/linha/commit e teste que demonstre cada hipótese técnica relevante. Não reimplementar a pipeline em um benchmark paralelo.

### 7.2 Ollama, visão e JSON

O v1.1 relata `imageInput: false` no provider Ollama e uma regra `JSON_MODE_UNRELIABLE_PATTERN` para algumas tags. Ambos devem ser revalidados. Alterar a declaração de visão não prova que imagens chegam ao modelo: testar transporte, formato e resposta dependente da imagem em uma entrada de controle com texto idêntico e imagens distintas. Verificar saídas estruturadas reais e validação pelo schema do ADT.

Começar pelo comportamento original do adapter. Não renomear modelos para contornar heurísticas de confiabilidade. Se JSON mode versus parse-repair precisar ser estudado, criar controle explícito e documentado, registrar modo efetivo, usar mesmas entradas e comparar as condições no piloto. Alterações aprovadas entram num patch versionado, testado e aplicado de maneira consistente. Incompatibilidade do provider não é prova de incapacidade semântica do modelo.

### 7.3 Parâmetros candidatos

| Parâmetro | Proposta inicial | Controle |
| --- | --- | --- |
| Concorrência | 1 chamada por vez; um modelo carregado | Medir custo previsível; verificar comportamento efetivo |
| Temperatura | 0,1 quando suportado | Registrar overrides por etapa e limitações do provider |
| Contexto local | Testar 8K → 16K → 32K no piloto conforme entrada real | Congelar a menor condição comum adequada, ou declarar perfis distintos |
| Limite de saída | Preservar contrato do ADT sempre que viável | Registrar solicitado e efetivo, não confundir com janela de contexto |
| Retries | Proposta de até 3 novas tentativas por chamada, se suportado | Confirmar semântica real de `max_retries` e esforços; registrar tentativas |
| Timeout | Definir por tarefa com base na duração piloto; teto operacional comum quando comparável | Registrar valor efetivo e classificar timeout como falha sob a política |
| Cache | Isolado ou desativado para inferências oficiais | Registrar hits e misses; não contabilizar cache como inferência |
| Seed e sampling | Fixar e registrar se suportados | Temperatura baixa não garante determinismo |
| Offload / KV cache | Mesma política no perfil comparável | Testar compatibilidade de flash attention e quantização KV no hardware |

A auditoria histórica registra máximos de saída de 16.384 tokens no Sectioning e 32.768 no Storyboard, não uma exigência de gerar esse volume a cada chamada. Confirmar limites no commit experimental. Uma janela total de 32K pode não comportar entrada textual/visual mais 32K de saída; nunca interpretar truncamento por contexto como evidência de incapacidade semântica. Registrar prompt tokens, saída, término, tamanho efetivo do contexto e truncamentos quando observáveis. Não reduzir prompts, omitir imagens ou dividir HTML apenas para um modelo na bateria principal. Caso seja necessário ajustar o contexto por modelo, reportar como comparação de configurações operacionais, com perfil comum adicional se viável. Se 32K ou saídas longas forem inviáveis por memória ou tempo, registrar esse limite e manter o teste de estresse separado do perfil principal. Não equiparar tokenizações de famílias distintas a tamanhos semânticos idênticos.

### 7.4 Isolamento e ordem

Cada run recebe diretório/label exclusivo, por exemplo `official__B02__L-G__M02__A__r01`, sem sobrescrever runs. O v1.1 relata restrições à reextração na `develop`; confirmar e respeitar. Executar com cache frio de inferência (ou declarar explicitamente qualquer reutilização determinística); guardar política de carregamento do modelo, tempos cold/warm e condições do sistema. Agrupar por modelo para reduzir recargas, alternando ordem de T/G e dos PDFs de forma predefinida; registrar a ordem. Não rodar inferências concorrentes durante medição de uma máquina.

Configurar ambiente local para impedir fallback para APIs de nuvem, inclusive nas dependências habilitadas. Verificar chamadas/rotas efetivas por etapa, com credenciais de nuvem ausentes no perfil local ou bloqueio de saída compatível com o ambiente; pré-baixar modelos/assets necessários. Um cenário que usou nuvem não pode ser contado como 100% local. Registrar qualquer dependência externa e distinguir instalação online de inferência offline.

## 8. Política de falhas, admissão e congelamento

| Evento | Registro e ação |
| --- | --- |
| Modelo não carrega / OOM | Registrar ambiente e parâmetros; encerrar condição de forma segura, sem retry ilimitado |
| Visão ou schema incompatível | Classificar incompatibilidade de runtime/adapter; investigar no piloto e retestar separadamente |
| Timeout ou truncamento | Guardar resposta parcial e motivo; aplicar política definida sem estender silenciosamente prazo |
| JSON/HTML inválido | Usar validação e reparos nativos previstos; registrar falhas e tentativas |
| Erro de conteúdo | Preservar artefato, marcar para avaliação; não corrigir saída oficial |
| Erro global de etapa | Registrar falha; etapas dependentes ficam bloqueadas/não executadas |
| Página/seção pulada | Registrar ID e motivo; considerar conversão parcial, mesmo que empacote |
| Falha externa de infraestrutura | Guardar run original; nova execução com identificador e justificativa, sem apagar histórico |

A política Skip All do v1.1 é útil para exploração e coleta de saídas parciais. Se implementada, validar o contrato SSE/API no commit escolhido; não supor que `pageErrorPolicy: skip` existe. Usar a mesma política para todos os comparadores. Não permitir avanço de etapas sem pré-requisitos válidos. Falhas e unidades bloqueadas devem permanecer nas métricas de cobertura e conclusão, com denominadores documentados.

Critérios de admissão ao benchmark: versão identificável, carregamento seguro, execução de chamada de texto e transmissão de imagem comprovadas, orçamento de memória/tempo operacional e logging suficiente. Não exigir qualidade alta nem sucesso semântico para admitir um modelo: erros válidos experimentalmente são resultados. Se não houver integração funcional ou segurança operacional, registrar candidato não admitido e causa; não extrapolar. O piloto deve demonstrar pelo menos um caminho integrado reproduzível, validação de falhas e comparação de artefatos, antes da execução em escala. Se nenhum caminho local for completo, tratar como resultado piloto e revisar o desenho para analisar gargalos, sem fingir que a bateria integrada foi validada.

Antes de E1–E4 oficiais, abrir PR de congelamento: commit, manifesto, condições, lista de entradas, baseline, patches, parâmetros, limites, repetições, orçamento, avaliação e responsáveis. Usar tag/commit de protocolo. Após congelar, mudanças exigem justificativa, nova versão e distinção entre dados coletados sob condições diferentes. Piloto não é misturado silenciosamente aos resultados oficiais.

## 9. Coleta e avaliação

A operacionalização de métricas e rubrica pertence a `03-evaluation-protocol.md`; aqui definimos o que a infraestrutura deve preservar. Registrar no mínimo:

| Nível | Dados |
| --- | --- |
| Run | ID, fase, livro/hash, cenário, modelo/provider resolvido, máquina, commits, versões, configuração/hash, início/fim, duração, status e motivo |
| Etapa | Duração, estado (sucesso, parcial, falha, bloqueada, desabilitada), unidades esperadas/executadas/válidas, arquivos produzidos |
| Chamada | Tarefa, página/seção, número da tentativa, modelo efetivo, modo de resposta, tokens de entrada/saída, limite solicitado/efetivo, término, latência, cache, erro |
| Recursos | Picos de RAM/VRAM, método e intervalo de amostragem, offload, tokens/s quando disponíveis, tempos de carregamento |
| Qualidade | Árvore/JSON, HTML e assets, IDs e referências, screenshots/preview quando necessário, validações, avaliações cegas quando possível e divergências |
| Custos | Tokens e custo faturado/estimado da nuvem, fonte e data da tarifa se utilizado; energia local somente se medida adequadamente |

Guardar logs e outputs brutos (com segredos removidos e respeitando licença/privacidade). Métrica ausente é `null`/indisponível, nunca zero artificial. Separar falhas técnicas de conteúdo; sucesso de schema não é prova de correção. Relatar cobertura de todas as páginas e qualidade condicional das saídas disponíveis, sem esconder páginas ausentes. `axe-core` complementa avaliação humana e não demonstra acessibilidade plena. Os critérios quantitativos, unidade de avaliação, limiares e procedimentos de adjudicação serão fechados no próximo documento, antes do benchmark oficial.

## 10. Artefatos, execução e fechamento

Estrutura sugerida (o bootstrap poderá adaptar nomes sem alterar a metodologia):

```text
configs/             # condições versionadas e configurações efetivas
models/manifest.yaml
hardware/manifest.yaml
datasets/manifest.csv
scripts/             # execução, coleta e validação
results/pilot/       # dados e relatórios separados
results/official/    # manifestos e resultados de cada run
```

Os dados grandes podem ficar em armazenamento autorizado com hash e referência; não versionar pesos, caches, PDFs restritos nem credenciais. Cada experimento deve ter Issue, responsável, critério de conclusão e evidência vinculada a commit/run. Repositório GitHub é fonte de verdade. `04-infrastructure-pilot.md` especificará testes de implementação e instrumentação; este documento não autoriza automaticamente patches, downloads ou gastos com APIs.

### Marcos e critérios de encerramento

- Até 07/12: escopo, protocolo candidato, corpus, manifestos iniciais, avaliação e responsabilidades revisados.
- Até 20/12: piloto documentado, estimativa de carga, condições admitidas e protocolo congelado por PR. Se inviável, plano reduzido com registro das falhas.
- Até 12/01: runs principais encerrados, falhas registradas, artefatos e avaliações em andamento. Não iniciar expansão que comprometa o manuscrito.
- Até 31/01: resultados avaliados, tabelas, ameaças à validade, limitações e manuscrito revisado. A chamada do IAED e seu prazo oficial devem ser confirmados; são metas internas.

Expansões após o núcleo, por ordem sugerida de valor: repetir condições para estabilidade; incluir casos de HTML longo observados/preselecionados; testar outra família ou modelo menor; comparar filtros/refinamentos e recursos pós-Storyboard de forma isolada; teste de documento longo; configurações C1–C5 completas do v1.1. Nenhuma expansão é necessária para declarar conclusão do núcleo se as RQs forem respondidas com evidência e limitações explícitas.

## 11. Decisões pendentes e revisão conjunta

- [ ] Confirmar três PDFs de 7–10 páginas, IDs, características, proveniência e páginas dos testes isolados.
- [ ] Conferir especificações das máquinas e disponibilidade/licença dos modelos; resolver divergência 8/24 GB de RAM.
- [ ] Selecionar SHA do ADT, runtime, baseline N01, resolução por etapa e orçamento de nuvem.
- [ ] Confirmar suporte de visão, JSON, template, política de atividades, filtros e execução efetiva.
- [ ] Fixar contexto, limite de saída, timeout, retries, cache, configuração de recursos e ordem dos runs com evidência do piloto.
- [ ] Definir repetições, critérios de avaliação e carga de anotação; aprovar protocolo de avaliação.
- [ ] Aprovar responsáveis e disponibilidade até janeiro; congelar a bateria oficial por PR.

## 12. Fontes internas e alterações em relação ao v1.1

- `01-research-plan.md` v0.1: RQs, escopo, 24 combinações candidatas e sequência de experimentos.
- `PROTOCOLO_EXPERIMENTO_LLMS_LOCAIS.md` v1.1: inventário de candidatos, configurações de Ollama, cinco cenários, política Skip All, coleta e rubrica preliminar. Manter como histórico e plano de expansão.
- Auditoria técnica do uso de LLMs no ADT Studio (Codex, 16/11/2026, `Texto colado(20261116-175523).txt`) e `ADT_Studio_SLM_Local_Achados_e_Plano_Experimental.md`: motivação, contratos, chamadas e gargalos no snapshot auditado.

Principais alterações propostas: três recortes existentes em vez de livros de 20–40 páginas; três candidatos iniciais em vez de 14 obrigatórios; dois regimes principais com baseline de nuvem; testes isolados com entradas congeladas; controles de hardware e JSON; contexto definido com evidência do piloto; repetições e orçamento explícitos; expansão condicionada ao cronograma. São decisões de desenho para revisão conjunta, não constatações de execução. Nenhum modelo foi baixado, nenhum código do ADT foi alterado e nenhum experimento foi executado durante a elaboração deste documento.
