# Guia de execução

Este guia descreve o fluxo de trabalho que será usado após a implementação autorizada de M2a. Os contratos, os testes T01–T12 e os subcasos de P0 estão no [plano de infraestrutura e piloto](planning/04-infrastructure-pilot.md).

## Preparação

1. Revise a Issue e os protocolos. Fixe o SHA do ADT, registre ferramentas, hardware e patches aprovados. Verifique o código para identificar chamadas, providers, prompts, schemas, configurações e dependências.
2. Valide os manifestos de [PDFs](../datasets/README.md), [modelos](../models/README.md) e [máquinas](../hardware/README.md). Confirme permissões, origem, bytes, páginas e hashes. Congele as entradas de E1–E3 com identificadores, configuração e validação.
3. Estabeleça limites de tempo, memória e armazenamento com base no piloto. Proteja as credenciais e verifique destinos e fallback do perfil local. Mantenha N01 em perfil separado e obtenha autorização de custo antes de chamar a nuvem.
4. Use a validação e o dry-run previstos para conferir pré-requisitos, IDs, resolução de provider/modelo e destinos. A validação e o dry-run devem prescindir de inferência, download e gasto.

## Piloto e congelamento

Valide o adapter original com texto, visão e saída estruturada. Teste o template e o HTML generativo, perfis de contexto conforme necessidade, falhas controladas, isolamento e métricas. Comece com uma página e depois um recorte. Registre evidência, tempos, capacidade de avaliação e condição integrada reproduzível ou bloqueio no [relatório de piloto](../templates/pilot-report.md).

Congele o protocolo por PR com aprovação dos dois pesquisadores antes de E1–E4 oficiais. O PR vincula a versão do protocolo, condições admitidas, entradas, configurações efetivas, política de falhas, controles, limites, rubrica, repetições e orçamento. Use os gates dos [documentos 03](planning/03-evaluation-protocol.md#10-gate-de-congelamento) e [04](planning/04-infrastructure-pilot.md#10-gate-de-início-da-bateria-oficial). Se houver bloqueio, preserve a evidência e encaminhe a revisão do desenho.

## Registro de cada execução

- Gere ID exclusivo e persista o [manifesto](../templates/run-manifest.yaml) no diretório da fase antes de executar. Grave atualizações da própria execução e preserve os resultados anteriores. Reexecução tem novo ID e referência ao original.
- Registre configurações solicitadas e efetivas, início e fim com fuso, etapas, chamadas, tentativas, páginas e seções, logs e artefatos. Mantenha hash e referência de armazenamento autorizado quando necessário.
- Relate falhas, unidades puladas, dependências bloqueadas, métodos de medição e cobertura. Para métricas indisponíveis, use `null` e indique o motivo. Zero é um valor medido.
- Documente avaliações individuais e consenso conforme o [protocolo de avaliação](planning/03-evaluation-protocol.md). Preserve a correspondência entre artefatos anonimizados e runs com acesso controlado.
- Versione os registros elegíveis conforme a [política de resultados](../results/README.md). Vincule o [relatório de experimento](../templates/experiment-report.md) à Issue e ao commit do protocolo.
