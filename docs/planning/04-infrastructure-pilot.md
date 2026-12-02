# Infraestrutura Experimental e Piloto — Modelos compactos locais no ADT Studio

| Campo | Definição |
| --- | --- |
| Versão | 0.1 — especificação de planejamento |
| Data | 02/12/2026 |
| Dependências | `01-research-plan.md`, `02-experimental-protocol.md` v1.2, `03-evaluation-protocol.md` |
| Marco | M2a — até 20/12/2026 (meta interna) |
| Estado | Não implementado; testes e critérios de aceite propostos |

## 1. Objetivo

Preparar uma infraestrutura reproduzível para executar o ADT real com modelos compactos locais e referência de nuvem, medir comportamento por etapa e preservar resultados. O piloto P0 valida a instrumentação, as dependências e a viabilidade operacional antes de congelar a bateria oficial. Não é uma demonstração de qualidade suficiente para o artigo, nem uma reimplementação do ADT.

Princípios: reutilizar prompts, schemas, validadores e funções da pipeline; alterações mínimas, versionadas e testadas; preservar a implementação oficial; distinguir falhas de integração, runtime, recursos e conteúdo; impedir execução acidental em nuvem; não alterar metodologia sem revisão humana. Uma declaração de capacidade do provider não substitui teste de comportamento.

## 2. Arquitetura e organização proposta

O bootstrap do Codex deverá organizar o repositório de pesquisa sem implementar antecipadamente todas as tarefas. A forma exata de incorporar o ADT (checkout externo fixado por SHA ou submódulo/fork) deve ser decidida depois de examinar o workspace, permissões e dependências. Não aninhar um repositório Git inadvertidamente. Não modificar upstream nem enviar commits ao repositório oficial sem autorização.

```text
adt-slm-research/
├── README.md
├── AGENTS.md
├── .gitignore
├── docs/
│   ├── 01-research-plan.md
│   ├── 02-experimental-protocol.md
│   ├── 03-evaluation-protocol.md
│   ├── 04-infrastructure-pilot.md
│   ├── 05-roadmap.md
│   ├── decisions.md
│   ├── execution.md
│   └── references/              # auditoria e protocolo v1.1, se autorizado
├── datasets/
│   ├── manifest.csv
│   └── annotations/
├── models/manifest.yaml
├── hardware/manifest.yaml
├── configs/                    # candidatos e condições congeladas
├── patches/                    # adaptações mínimas do ADT, se necessárias
├── scripts/                    # preparação, execução, coleta e análise
├── tests/                      # unidades, fixtures e integração
├── results/
│   ├── pilot/
│   └── official/
└── paper/outline.md
```

Fluxo lógico: manifesto + configuração efetiva → executor da pipeline real → adapter do ADT → Ollama ou referência autorizada → logs e artefatos → validadores, métricas e inspeção → relatório. E1/E2/E3 devem aceitar entradas congeladas sem criar pipeline paralela; E4 utiliza o fluxo integrado real. Preferir API ou CLI existente que preserve o comportamento escolhido, após verificar diferenças. Se necessário, criar harness que chame funções existentes diretamente e provar equivalência da tarefa. O bootstrap deve registrar escolhas, arquivos faltantes e pendências; não inventar outputs.

Dados pesados/restritos ficam em armazenamento autorizado com identificador, hash e referência. Não versionar pesos, caches, dependências, PDFs sem licença/permissão, credenciais, prompts sensíveis ou logs sem revisão. Manter `.env.example` sem valores reais. Não publicar material ou alterar visibilidade remota sem aprovação. Configurar retenção e acesso aos dados antes de compartilhar artefatos; preservar manifests e métricas não sensíveis.

## 3. Tarefas da infraestrutura e critérios de aceite

| ID | Entrega | Critério de aceite |
| --- | --- | --- |
| INF-01 | Bootstrap e documentação | Estrutura mínima, docs preservados, AGENTS.md, manifests vazios com campos e TODO, decisões abertas; sem execução/gastos/patch não aprovado |
| INF-02 | Ambiente reproduzível | SHA imutável do ADT, instruções para cada SO, versão runtime/driver/dependências, build/testes existentes pertinentes, inventário real das máquinas |
| INF-03 | Auditoria da revisão escolhida | Mapa de chamadas, providers e resolução efetiva, schemas, prompts, timeouts, cache, retries, fluxo de erro, contratos de execução e configuração com arquivo/linha/SHA |
| INF-04 | Compatibilidade local | Texto, visão e saída estruturada testados via adapter real; patches mínimos somente com evidência e aprovação; testes de regressão |
| INF-05 | Executor experimental | Seleciona livro, cenário, modelo, máquina, repetição e fase; executa tarefas isoladas/integradas com IDs exclusivos e estado persistido; dry-run sem inferência |
| INF-06 | Instrumentação | Logs de run, etapa, chamada e tentativa, tokens e recursos; falhas, bloqueios, cache, configurações efetivas; sem segredos; métricas conferidas em fixtures |
| INF-07 | Validação e avaliação | Artefatos localizáveis, correspondência página/seção, validação estrutural, preview e exportação de métricas/rubrica de 03 |
| INF-08 | Piloto e congelamento | Relatório P0 com evidências, limites, tempos, orçamento, falhas e decisão explícita sobre condições admitidas; PR de congelamento aprovado |

O Codex deve implementar em tarefas pequenas com diffs revisáveis e testes pertinentes, sem aceitar exclusivamente resultados de outro agente como validação. As tarefas dependem das decisões do protocolo; bootstrap não autoriza automaticamente downloads, inferências pagas ou acesso remoto.

## 4. Verificação da implementação real do ADT

A auditoria de 16/11/2026 refere-se a `fc88adeb53d59033370a4008f2dd31f1247e7700`. O v1.1 descreve uma revisão posterior da `develop`. Antes de qualquer patch, registrar diferenças relevantes na revisão selecionada:

- Qual função realiza cada inferência em Extract, Sectioning e Storyboard; entrada textual/visual e formato da saída, chamadas obrigatórias e condicionais.
- Como resolver provider/modelo por etapa; overrides de configuração, modelos auxiliares, fallbacks e limites de saída/contexto efetivos. Verificar se `default_model` é suficiente ou se outras chaves precisam ser configuradas.
- Se o adapter Ollama realmente transmite imagens e como valida JSON; confirmar `imageInput` e eventual `JSON_MODE_UNRELIABLE_PATTERN`. Não renomear modelo para burlar heurísticas. Se houver limitação, comparar modo nativo e adaptação explícita em P0, com justificativa e testes.
- Como congelar entradas de E1/E2/E3 e executar o caminho real; dependências da DAG, como evitar reextração indevida, disponibilidade de template determinístico e eventual uso de LLM em atividades.
- Resolução de timeout e retries (número de tentativas totais versus adicionais), cache, eventos e política de skip. Confirmar contrato SSE/API antes de automatizar `decision-required`; não assumir suporte a `pageErrorPolicy: skip`.
- Como preservar artefatos, recuperar erros e obter preview sem acionar etapas fora do escopo. Se empacotamento exigir dependências adicionais, registrar e revisar o perfil.

Entregável: nota de verificação com localização no código, hipótese testada, teste correspondente, estado confirmado/refutado/pendente e impacto no protocolo. Nenhuma das afirmações sobre revisão atual deve ser tomada como comprovada apenas pelo planejamento.

## 5. Configuração e operação

Registrar em manifests: versão/digest do modelo, origem, licença, quantização, projetor visual quando aplicável, modo de raciocínio, runtime e parâmetros; CPU, GPU, VRAM, RAM total/disponível, SO, drivers, armazenamento, alimentação e condições de medição; PDF, origem, hash e páginas. Resolver divergência GTX 1650 com 8 versus 24 GB de RAM medindo a máquina real. Não assumir que qualquer candidato caiba no hardware.

O executor deve expor conceitualmente `validate-config`, `dry-run`, `run`, `collect`, `summarize` (nomes e linguagem a definir após auditoria). Dry-run lista etapas, chamadas esperadas quando estimáveis, provider efetivo, configurações e destinos; não faz download/inferência/gasto. Validação rejeita identificadores repetidos, PDF/hash divergente, pré-requisito ausente, modelo não identificado ou condição não autorizada. Falhas de preparação não são contabilizadas como sucesso.

Perfil local: uma inferência por vez e um modelo carregado, quando verificável; cache frio de inferência, política de carregamento registrada, parâmetros efetivos e isolamento por run. Testar 8K/16K/32K no P0 conforme necessidade real, respeitando orçamento; não impor 32K nem reduzir entradas para beneficiar determinado modelo. Verificar Flash Attention, quantização de KV cache e offload se considerados; opções do v1.1 são candidatas, não obrigatórias antes da compatibilidade. Se houver timeout/limite, documentar valor efetivo e contabilizar falha. Definir limites de armazenamento, memória e tempo antes do run; interromper com segurança em OOM ou instabilidade, sem loops de retry ilimitados. Evitar alterações de driver/SO ou ajustes invasivos sem autorização.

Para comprovar execução local, pré-baixar assets necessários sob autorização, remover credenciais de nuvem do perfil local e verificar destinos de chamadas; se possível, controlar saída de rede durante inferência, sem bloquear indevidamente serviços locais. Não confundir ausência de credenciais com prova suficiente de offline. Registrar qualquer dependência externa. Perfil N01 separado, credenciais fora do repositório, teto de gastos aprovado, custo acumulado monitorado; nenhuma chamada paga antes de autorização.

## 6. Contrato de execução e dados

IDs conforme documento 02, ex. `pilot__B02__L-G__M02__A__r01`; `official` separado de `pilot`. Um diretório por run com manifesto inicial persistido antes da execução, status final ou interrupção, config efetiva e hashes, logs estruturados e ponteiros para artefatos. Não sobrescrever nem apagar histórico; reexecução de falha externa gera novo ID e vínculo com original. Estado terminal deve distinguir complete/partial_skipped/failed/blocked; not_started/not_admitted pertencem ao manifesto da fila. Etapas desabilitadas não são falhas; dependências bloqueadas não contam como sucesso. Registrar páginas esperadas, tentadas, válidas e puladas com IDs, seções e correspondências.

Contratos de métricas do documento 03 são referência: `runs.jsonl`, `steps.jsonl`, `calls.jsonl`, `pages.csv`, `ratings.csv`, `resource-samples.csv` ou equivalentes documentados. Logar tempo de parede e de inferência separadamente; IDs de tentativa, erros, modo de resposta, tokens, limites, stop reason, cache e provider real. Para campos não expostos pelo runtime, registrar null e razão; não inferir números a partir de silêncio. Capturar RAM/VRAM com método, escopo e intervalo, baseline pré-run, picos e amostras brutas; registrar carga do sistema e condições cold/warm. Não alegar energia medida sem instrumento adequado.

Saídas de P0 e E1–E4 devem preservar árvores, JSON, HTML e referências a assets; snapshots de prompt/config quando permitido, screenshots quando úteis, resultados de validação e erros. O executor não corrige silenciosamente saídas do modelo nem pula páginas sem registro. Se implementar Skip All, validar envio da decisão e timeout do listener com teste controlado, manter mesma política entre comparadores, registrar cada página pulada e não avançar dependência inválida. A fila pode continuar para o próximo run independente.

## 7. Plano de testes técnicos

| Teste | Procedimento | Evidência de aceite |
| --- | --- | --- |
| T01 — Ambiente | Build e testes pertinentes do ADT fixado; registrar versões | Resultado real, logs, comando reproduzível |
| T02 — Texto | Chamada curta via adapter com resposta conhecida | Resposta registrada e modelo efetivo confirmado |
| T03 — Visão | Duas imagens sintéticas diferentes, mesmo prompt textual, pergunta cuja resposta depende da imagem | Payload verificado sem segredo e resposta sensível à imagem; repetir se ambíguo |
| T04 — Estrutura | Schema pequeno com fixture conhecida e schema real do ADT | Validação pelo contrato real; erro e retry rastreáveis; não exigir perfeição semântica |
| T05 — Entradas congeladas | Carregar fixture de página/outline e árvore de E2/E3 | Hashes iguais entre condições e chamada da implementação real |
| T06 — Contexto/saída | Aumentar contexto dentro de limite seguro, observar entrada multimodal e geração real | Config efetiva, tokens/tempo, status de término e falhas de memória; sem inventar valores |
| T07 — Falha controlada | Stub/fault injection para JSON inválido, timeout, etapa bloqueada e página pulada | Status e contagem corretos, sem chamar nuvem nem corromper outro run |
| T08 — Isolamento | Repetir ID (deve recusar) e rodar IDs distintos, verificar cache | Histórico preservado, política de cache conhecida |
| T09 — Métricas | Fixtures de cálculo de 03 e conferência manual de um run | Resultados esperados, null quando indisponível, logs correspondentes |
| T10 — Localidade | Inspecionar destinos no perfil local; testar tentativa de fallback controlada | Nenhuma chamada externa de inferência autorizada nesse perfil; falha registrada |
| T11 — HTML/preview | Executar template e caminho generativo real com árvore comum | Validação, preview/artefato ou falha explicada; identificar chamadas auxiliares |
| T12 — Nuvem | Validar configuração N01 e, se autorizado, chamada mínima e comparação | Provider efetivo, artefatos e custo registrados; se sem orçamento, declarar bloqueio |

Usar mocks para testar instrumentação e erros, não para demonstrar capacidade do modelo. T02–T06 e T11 requerem inferência real onde aplicável. Preservar resultados negativos; caso teste de compatibilidade falhe, investigar antes de modificar produção. Uma alteração no adapter exige teste de regressão para não quebrar o caminho textual existente e, quando viável, teste de outros providers sem gasto real.

## 8. Sequência do piloto P0

| Fase | Escopo | Decisão de saída |
| --- | --- | --- |
| P0.1 | Inventário, SHA, modelo M02 candidato e preparação de uma página representativa | Ambiente identificado; validação de config, permissões e segurança operacional |
| P0.2 | T02–T04: texto, visão, schema real; adapter original antes de patch | Compatibilidade demonstrada ou incompatibilidade localizada |
| P0.3 | E2/E3 em uma página (exploratório), entradas comuns; template e HTML generativo | Artefatos ou falhas rastreáveis; conferir métricas e tamanho efetivo da saída |
| P0.4 | Perfis de contexto 8K/16K/32K conforme necessidade e recursos; incluir M04 e M09 candidatos quando viáveis | Identificar perfil comum ou perfis distintos; registrar candidatos não admitidos e motivos |
| P0.5 | Um recorte de 7–10 páginas com Extract → Sectioning → Storyboard; começar por caminho template, testar generativo; N01 se autorizado | Ao menos um caminho local integrado reproduzível ou bloqueio explicitamente documentado |
| P0.6 | Repetição de um caso bem identificado e cruzamento M02 nas máquinas quando possível; calibração da rubrica | Confiabilidade da coleta, carga humana e tempo por máquina estimados; não alegar estabilidade geral |
| P0.7 | Relatório do piloto e decisão conjunta | Protocolo oficial congelado, revisado/reduzido ou bloqueado |

Selecionar página e recorte conforme documento 02; preferir material separado do corpus oficial se disponível. Caso reutilize os recortes, declarar e não ajustar prompts para favorecê-los. Nenhum resultado P0 entra silenciosamente na análise oficial. Não exigir que os três modelos produzam HTML de boa qualidade para admitir um candidato; o objetivo é medir falhas reais. Admissão exige identificação, compatibilidade mínima comprovada, operação segura e coleta adequada. Um modelo que falha semanticamente continua informativo; um modelo não carregável deve ter seu motivo registrado. Só iniciar escala com evidência de caminho integrado e instrumentação verificável.

## 9. Relatório do piloto e orçamento

Criar `results/pilot/report.md` (ou equivalente) com: ambiente e SHA; condições realmente testadas; tabela de sucesso/falha por teste; logs/artefatos; tokens/contexto/tempo/memória; patches e justificativas; limitações; referência N01 e custos; critérios de qualidade calibrados; estimativa da carga para E1–E4. Estimar por máquina a soma de duração das condições atribuídas incluindo retries e falhas, mais overhead de carregamento e margem. Estimar separadamente preparação de referências, avaliação humana e redação. O total de 24 combinações integradas (48 se duas rodadas) não inclui pilotos nem testes isolados. Usar medições do P0, não assumir que todos os runs têm duração semelhante.

Se o orçamento até 12/01 não comportar o desenho, reduzir repetições/modelos de forma documentada antes de congelar; manter tipos de documento e comparadores quando viável. Se todos os caminhos locais falharem, não executar 210 runs nem apresentar benchmark como validado: registrar gargalos, propor teste focalizado e revisar escopo científico com orientação.

## 10. Gate de início da bateria oficial

- [ ] SHA, patches, runtime, manifestações de hardware/modelos/PDF e configurações efetivas identificados.
- [ ] Transporte visual e saída estruturada testados; falhas e cache observáveis; ao menos um caminho integrado local reproduzível.
- [ ] Entradas congeladas e IDs de página/seção conferidos; validação e logs comparáveis, incluindo teste de falha.
- [ ] Métricas verificadas com fixtures e logs reais; rubrica calibrada e amostragem aprovada.
- [ ] Perfil local verificado sem fallback; referência N01 definida e custo autorizado ou limitação aprovada.
- [ ] Contexto, saída, timeout, retries, ordem, repetições, limites de recursos e orçamento fixados; condições não admitidas justificadas.
- [ ] PR de congelamento com commit/tag de protocolo aprovado pelos dois pesquisadores; responsáveis e cronograma definidos.

Este documento é uma especificação para implementação futura, não comprovação de compatibilidade. Patches, comandos, versões e ferramentas concretas deverão ser validados no checkout escolhido. Mudanças que afetem metodologia exigem PR e registro em `docs/decisions.md`.
