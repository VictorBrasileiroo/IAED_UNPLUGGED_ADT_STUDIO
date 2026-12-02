# Corpus e anotações

O [manifesto](manifest.csv) está pronto para preenchimento após acesso, inspeção e confirmação dos recortes. O [protocolo experimental](../docs/planning/02-experimental-protocol.md#3-corpus-experimental) propõe os IDs abaixo.

| ID provisório | Categoria pretendida | Candidato documental |
| --- | --- | --- |
| B01 | Storybook | Hyena and Raven |
| B02 | Textbook | Práticas de Alfabetização e de Matemática |
| B03 | Reference | Um recorte de referência existente no Drive |

Use uma linha por recorte verificado. Registre páginas físicas do original e do recorte, tratamento da capa e referência ao mapa que liga as duas numerações. Liste páginas em ordem, com campos CSV entre aspas se contiverem vírgulas. Preencha o SHA-256 do recorte e, quando disponível, o do original. Campos vazios indicam informação pendente. Em `has_activities`, use `true` ou `false` apenas após inspeção. Registre a validação e as características observadas, inclusive para casos dos testes isolados.

Guarde PDFs locais em `datasets/local/` e use referências ao armazenamento autorizado. Evite caminhos privados absolutos em registros compartilhados. Quando houver anotações, armazene-as em `datasets/annotations/` com versão, hash e permissão conferida, conforme o [protocolo de avaliação](../docs/planning/03-evaluation-protocol.md#3-construção-da-referência).
