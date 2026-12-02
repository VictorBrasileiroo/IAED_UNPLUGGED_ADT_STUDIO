# Instruções para agentes no ADT Offline

## Governança científica

- Leia os documentos relevantes em [docs/planning](docs/planning/), as [decisões](docs/decisions.md) e a Issue antes de agir.
- Preserve RQ1–RQ4 e o escopo do primeiro artigo. Submeta mudanças de metodologia a PR com justificativa, impacto na comparação e revisão humana.
- Identifique fatos verificados, hipóteses, propostas e resultados experimentais pelo seu estado. Registre divergências, limitações, fontes ausentes e evidência de verificação.
- Não invente dados, resultados, referências, métricas, capacidades, tags ou versões. Não trate saídas de LLMs como evidência independente de qualidade. Use o PDF conferido e as anotações humanas como referência de conteúdo.

## Governança experimental

- Preserve resultados negativos, falhas, saídas parciais e bloqueios. Não exclua nem sobrescreva resultados. Vincule reexecuções a seus runs de origem por novos IDs.
- Isole estado, cache e diretórios das execuções independentes. Separe P0 dos experimentos oficiais e preserve o histórico de ambos.
- Registre versões, prompts, configurações, modelos, providers e parâmetros efetivamente usados, com desvios em relação ao planejado. Use valores indisponíveis explícitos.
- Páginas ou unidades obrigatórias puladas impedem sucesso integral. Preserve IDs, motivos, denominadores, falhas de cobertura e dependências bloqueadas.
- Impeça fallback silencioso para nuvem em cenários locais e verifique as chamadas efetivas. Obtenha autorização antes de chamadas pagas ou experimentos extensivos.
- Congele o protocolo antes da bateria oficial. Se houver necessidade de mudança após resultados observados, registre data, motivação, resultados afetados e nova versão em PR revisado. Preserve as versões e condições anteriores.

## Desenvolvimento

- Trabalhe incrementalmente em tarefas delimitadas, preferencialmente ligadas a Issues, com requisitos e critérios de aceite definidos antes da implementação.
- Priorize reaproveitar a pipeline, prompts, schemas e validadores do ADT Studio. Justifique reimplementações e inspecione a revisão real antes de afirmar que uma integração funciona.
- Teste os componentes relevantes nas entradas e contratos efetivos. Registre o que foi implementado, validado e ainda está pendente.
- Restrinja mudanças ao escopo. Preserve edições de outros pesquisadores e só toque seus arquivos quando a tarefa exigir.

## Segurança e versionamento

- Mantenha credenciais, tokens, arquivos `.env` reais, pesos e caches de inferência fora do Git. Revise logs e configurações antes de versionar.
- Publique PDFs protegidos ou derivados somente com autorização. Registre hash e referência a armazenamento autorizado de artefatos grandes ou restritos.
- Preserve histórico e alterações existentes. Não use operações destrutivas no Git nem `force push`. Confirme destino e autorização antes de publicar ou alterar a visibilidade de conteúdos.
