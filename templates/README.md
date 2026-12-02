# Templates experimentais

- [Manifesto de execução](run-manifest.yaml) para P0 e E1–E4. Registre a configuração efetiva e os motivos para métricas indisponíveis. A resolução de IDs, a persistência e o formato de logs serão tratados em INF-05 e INF-06.
- [Relatório de experimento](experiment-report.md) para interpretar evidências por pergunta de pesquisa.
- [Relatório do piloto](pilot-report.md) para documentar P0 e decidir sobre o congelamento.
- [Formulário de avaliação](evaluation-form.csv) conforme os [documentos de avaliação](../docs/planning/03-evaluation-protocol.md).

## Preenchimento do formulário

Use uma linha por artefato anonimizado, unidade, critério e registro de avaliação. Preencha `page_id` ou `section_id` conforme aplicável. Registre a dimensão e o critério aplicável na versão da rubrica em `rubric_version`. Os critérios de metadados, resumo, outline, imagens, Sectioning, Storyboard e acessibilidade constam da [rubrica humana](../docs/planning/03-evaluation-protocol.md#5-rubrica-humana).

A escala existente é `2` (adequado), `1` (degradado mas utilizável), `0` (inadequado) e `NA` (não aplicável ou não observável, com motivo em `na_reason`). Saída ausente entra nas métricas de cobertura. Registre evidência e, quando possível, a origem provável do erro nas observações. Deixe o vínculo entre `artifact_id` e a condição experimental em arquivo de acesso controlado.

Preserve as notas com `record_type=individual` e ID pseudonimizado em `rater_id`. Acrescente registros `consensus` ou `adjudication` com sua própria identificação, estado, justificativa e referências aos `rating_id` das avaliações originais em `source_rating_ids`. Se permanecer inconclusivo, registre o estado e deixe a nota de consenso em branco. Conserve as notas independentes para medir concordância.
