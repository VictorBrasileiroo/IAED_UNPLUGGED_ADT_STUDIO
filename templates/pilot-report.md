# Relatório do piloto P0

Template a preencher após o piloto, conforme o [plano de infraestrutura e piloto](../docs/planning/04-infrastructure-pilot.md).

## Ambiente e condições efetivas

- SHA do ADT, versões, hardware, drivers e configurações
- Modelos, tags/digests, licenças, quantizações, permissões e parâmetros efetivos
- Página e recorte testados, hashes, caso piloto separado ou reutilização declarada
- Patches, justificativa, evidência de regressão e desvios

## Casos executados e evidências

| Caso P0/T | Run ID | Condição e entrada | Status e falhas | Evidência |
| --- | --- | --- | --- | --- |

- Texto e visão pelo adapter real. Registrar transporte e resposta dependente da imagem.
- JSON estruturado e validação do schema real. Registrar modo, reparos e tentativas.
- HTML por template e por geração. Registrar validade, preview, artefatos e chamadas auxiliares.
- Contexto, saída solicitada e efetiva, truncamento, timeout, offload e consumo de RAM/VRAM.
- Métricas de tempo e tokens, incluindo método de coleta e indisponibilidades.
- Falhas controladas, isolamento, cache, cobertura, bloqueios e evidência da localidade.
- Situação de N01, autorização, parâmetros, custo medido ou limitação.

## Carga, rubrica e alterações necessárias

- Estimativa por máquina incluindo retries, falhas, carregamento e margem
- Orçamento de nuvem, armazenamento, preparação de referências e horas humanas
- Calibração da rubrica, desacordos, cobertura e desenho proposto
- Incompatibilidades, condições não admitidas e alterações propostas

## Critérios de aceite e decisão

| Critério do gate | Estado | Evidência ou pendência |
| --- | --- | --- |

Registre o caminho integrado reproduzível ou bloqueio, a decisão conjunta de prosseguir ou revisar/reduzir o protocolo e o vínculo ao PR correspondente.
