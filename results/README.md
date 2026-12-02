# Resultados e artefatos

| Área | Conteúdo esperado |
| --- | --- |
| [pilot](pilot/) | Evidências de P0, manifestos por run e relatório do piloto |
| [official](official/) | Bateria oficial, manifestos, métricas, resultados e falhas após congelamento |
| [analysis](analysis/) | Dados derivados, tabelas e referências a scripts e às evidências de origem |

Crie um diretório por execução e preserve estados iniciais e finais, falhas, páginas puladas e vínculos de reexecução. Versione manifestos, métricas consolidadas, relatórios, configurações sanitizadas e artefatos pequenos e autorizados de que a reprodução precise. Preserve a relação entre análise e evidência por run ID, versão de protocolo e revisão dos cálculos.

## Armazenamento autorizado

1. Deposite artefatos grandes ou restritos em armazenamento aprovado pela equipe, com acesso e retenção definidos antes de compartilhar. Os subdiretórios locais `large/`, `private/`, `raw/` e `cache/` em resultados ficam fora do Git. Preserve os originais relevantes de `raw/` no armazenamento autorizado.
2. Para cada artefato externo, anote no [manifesto de execução](../templates/run-manifest.yaml) ou inventário associado um ID, tipo, fase, run ID, referência estável, SHA-256, tamanho em bytes e condição de acesso/distribuição. Registre versões e derivados separadamente.
3. Confira integridade e recuperação com acesso autorizado. Evite tokens, URLs assinadas, dados identificáveis e material restrito nos ponteiros compartilhados. Sanitize os logs e versione apenas a parcela necessária e autorizada, em formato estruturado quando aplicável.
