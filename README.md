# ADT Offline

Pesquisa do NEES vinculada ao ADT Studio (UNICEF/NEES) sobre o uso de modelos compactos de linguagem e visão em hardware de consumo. O ADT Studio converte PDFs em livros digitais acessíveis. A pesquisa investiga em que condições a infraestrutura local existente pode atender à conversão, com quais compromissos de qualidade, confiabilidade e custo computacional.

**Estado atual.** Bootstrap concluído. Os cinco documentos de planejamento estão preservados e aguardam revisão conjunta. As condições experimentais são candidatas. O piloto e a bateria oficial ainda não foram executados.

## Perguntas de pesquisa

| ID | Pergunta |
| --- | --- |
| RQ1 — Viabilidade | Em quais etapas da pipeline do ADT modelos compactos locais conseguem produzir resultados tecnicamente válidos? |
| RQ2 — Qualidade | Como a qualidade dos resultados produzidos por modelos locais se compara à dos modelos de referência em nuvem? |
| RQ3 — Renderização | Como diferentes estratégias de renderização influenciam a viabilidade da utilização de modelos locais? |
| RQ4 — Eficiência | Quais são os custos computacionais e as limitações da execução desses modelos em hardware de consumo? |

RQ1–RQ3 são o núcleo do primeiro artigo. RQ4 caracteriza os ambientes e as condições observadas. As hipóteses H1–H4, as evidências previstas e os limites de generalização constam do [plano de pesquisa](docs/planning/01-research-plan.md).

## Escopo e abordagem

- **Extract** preserva a extração determinística e avalia as inferências habilitadas, como metadados, resumo, outline e análise de imagens.
- **Sectioning** avalia estruturação semântica, saídas estruturadas, fidelidade textual, ordem de leitura e referências a imagens.
- **Storyboard** compara template determinístico e HTML generativo. A inspeção abrange conteúdo, layout, atividades quando habilitadas e aspectos de acessibilidade pertinentes.

O recorte científico abrange o núcleo de conversão e a inspeção de seus artefatos. Recursos pós-Storyboard são extensões condicionais. Fine-tuning, TTS, tradução adicional, Setup Recommender e benchmark amplo de hardware ficam fora do núcleo.

O piloto P0 deve verificar compatibilidade, coleta e falhas antes do congelamento. A sequência candidata é P0 → E2 → E3 → E1 → E4. E1–E3 isolam etapas com entradas comuns congeladas. E4 investiga o fluxo integrado e a propagação de erros. A matriz proposta cruza três recortes de 7–10 páginas, três VLMs locais e uma configuração de nuvem, com template e HTML generativo. São 24 combinações integradas candidatas antes de repetições, piloto e testes isolados. A seleção final depende das evidências e do orçamento do piloto.

O PDF e as anotações humanas fundamentam a avaliação de conteúdo. A nuvem funciona como comparador. O perfil local exige inferência na própria máquina, sem fallback para nuvem. Consulte o [protocolo experimental](docs/planning/02-experimental-protocol.md) e o [protocolo de avaliação](docs/planning/03-evaluation-protocol.md).

## Documentação e organização

| Área | Conteúdo |
| --- | --- |
| [Planejamento](docs/planning/) | [01 Plano de pesquisa](docs/planning/01-research-plan.md), [02 Protocolo experimental](docs/planning/02-experimental-protocol.md), [03 Protocolo de avaliação](docs/planning/03-evaluation-protocol.md), [04 Infraestrutura e piloto](docs/planning/04-infrastructure-pilot.md) e [05 Roadmap](docs/planning/05-roadmap.md) |
| [Documentação operacional](docs/) | [Guia de execução](docs/execution-guide.md), [decisões](docs/decisions.md), [questões pendentes](docs/open-questions.md), [referências internas](docs/references/README.md) e [backlog](docs/backlog.md) |
| [Dados](datasets/README.md), [modelos](models/README.md) e [hardware](hardware/README.md) | Manifestos e instruções de preenchimento |
| [Configurações](configs/README.md), [scripts](scripts/README.md), [código](src/README.md) e [testes](tests/README.md) | Áreas reservadas para as tarefas futuras aprovadas |
| [Resultados](results/README.md) e [templates](templates/) | Trilhas de piloto, bateria oficial e análise, com modelos de registro |
| [Artigo](paper/README.md) | Estrutura preliminar e arquivo bibliográfico |

## Cronograma interno

| Marco | Meta | Entrega |
| --- | --- | --- |
| M1 — Planejamento e organização | 07/12/2026 | Revisão dos protocolos, corpus, candidatos, responsabilidades e plano do piloto |
| M2a — Infraestrutura e piloto | 20/12/2026 | Ambiente e contratos verificados, P0 documentado e decisão de congelamento ou revisão |
| M2b — Experimentos oficiais | 12/01/2027 | Bateria admitida encerrada, com cobertura, falhas e artefatos rastreáveis |
| M3 — Análise e artigo | 31/01/2027 | Manuscrito completo e revisado |

A meta de 31/01/2027 é interna. A chamada, a modalidade, os requisitos e o prazo oficial do IAED aguardam confirmação pela equipe.

## Como contribuir

Leia o [AGENTS.md](AGENTS.md) e os documentos da tarefa. Vincule o trabalho a uma Issue do [backlog](docs/backlog.md), defina escopo e critérios de aceite e encaminhe a mudança por branch e pull request para revisão humana. Registre mudanças metodológicas no [histórico de decisões](docs/decisions.md) e preserve a rastreabilidade de configurações, artefatos e falhas.

O passo imediato é revisar o bootstrap e concluir as decisões de M1. A primeira tarefa técnica de M2a é inventariar as máquinas e fixar uma revisão reproduzível do ADT, com as dependências indicadas em [INF-02](docs/backlog.md#inf-02--fixar-ambiente-e-hardware).
