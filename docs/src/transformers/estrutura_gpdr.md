# Estrutura do GPDR – `src/transformers/estrutura_gpdr.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-10-23                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Dependências principais | `re`, `src.transformers.monetario`, `src.transformers.nomes` e `src.status`, sem dependências externas |

## Contexto e Motivação

A base do GPDR (`Codigos_dados_GPDR`, v7) é o Data Lake da PGE no MongoDB do centro de pesquisa, e para que uma base do orquestrador se consulte pelos mesmos campos, cada documento do JSONL é projetado na forma dela. Este módulo é essa projeção e é função pura, como [`projecao`](projecao.md), de modo que mudar a estrutura é rodar de novo sobre o JSONL, sem requisição.

Fica de fora só `metadados`, que é o cadastro administrativo da PGE e não existe para um processo coletado pelo orquestrador.

## Decisões de Arquitetura

- **A v7 é a régua para nomes, aninhamento, ordem de chaves e convenções de valor.** A ordem `processo, tribunal, grau, orgaoJulgador, datas, partes, movimentos_tjsp, _id, movimentos_pge, origem_pge` é a medida na v7, para que um diff entre as bases seja legível, e `grau.nome` usa o sinal de grau (`1° Grau`, U+00B0), como lá. As datas saem em Extended JSON (`{"$date": ...}`), para que o `mongoimport` crie Date nativo, e o valor inteiro sai sem casa decimal, como o GPDR grava.
- **O que o GPDR não tem onde guardar entra no objeto a que pertence, sempre no fim.** `status` e `situacao` vão para `processo`, `juiz` para `orgaoJulgador` (no 2º grau, o relator), e `relacionamento` e `observacoes` ficam na raiz, depois de `origem_pge`, fechando o documento, de modo que as chaves comuns mantêm a ordem da v7. Sem `status`, um segredo de justiça e um processo inexistente seriam o mesmo documento vazio.
- **Campo sem dado é `null`, nunca ausente.** Na v7 `valorCorrigido` some quando não há valor, e aqui todo documento tem as mesmas chaves, pelo princípio de `projecao.esqueleto`. No Mongo, `{campo: null}` casa com as duas formas.
- **O polo só entra se tiver alguém,** como na v7, que não cria item para polo ausente.
- **O foro vem da tabela, nunca da capa.** O código `OOOO` do CNJ é a unidade de **origem** e é definicional, enquanto a capa mostra o foro **atual**, e o mesmo código `0385` aparece como Praia Grande, Peruíbe e Jacupiranga. `carregar_foros` lê `unidades_foro_tjsp.md` e confere o total que o próprio arquivo declara, e um código fora da tabela fica com `descricao: null` e o código observado.
- **`movimentos_pge` existe em todo status,** porque é dado da PGE, não do e-SAJ. Um segredo de justiça tem o conteúdo da capa suprimido porque a coleta nunca o viu, mas o Atos é outra fonte.
- **Os filhos chegam de fora,** de [`consolidacao.mapa_filhos`](../aggregators/consolidacao.md), recalculados sobre a base consolidada, porque o registro de um pai não sabe dos filhos acrescentados depois dele.
- **`projetar` conta o que fez no `Counter` recebido,** por status, foro atribuído ou fora da tabela, status do valor corrigido, filhos e blocos da PGE, e essas contagens vão para o `.meta.json` de [`preparar_base_final`](../../scripts/preparar_base_final.md).

| JSONL do orquestrador | Estrutura final |
|---|---|
| `processo` | `processo.numero` |
| `classe`, `assunto_principal` | `processo.classe.descricao`, `processo.assunto.descricao` |
| `valor_acao` (+ `valor_acao_moeda`, `data_distribuicao`) | `processo.valorAcao`, `processo.valorCorrigido` ([`monetario`](monetario.md)) |
| código `OOOO` do número | `processo.foro` `{codigo, descricao}` |
| constante | `tribunal` (TJSP) |
| `grau` | `grau` `{sigla, nome, numero}` ou `null` |
| `status`, `situacao` | `processo.status`, `processo.situacao` |
| `vara`, `juiz` | `orgaoJulgador.nome`, `orgaoJulgador.juiz` |
| `data_distribuicao` | `datas.ultimaDistribuicao` `{"$date"}` |
| `movimentacoes[0]` | `datas.ultimoMovimento` |
| `partes.autores` / `partes.reus` | `partes[]` com `polo` `ATIVO` / `PASSIVO` ([`nomes`](nomes.md)) |
| `movimentacoes[]` `{data, movimento}` | `movimentos_tjsp[]` `{descricao, dataHora}` |
| `_id` | `_id` (texto `processo__grau`, não ObjectId) |
| bloco do Atos da PGE | `movimentos_pge`, `origem_pge` ([`atos_pge`](../aggregators/atos_pge.md)) |
| `relacionamento`, `observacoes` | `relacionamento`, `observacoes` (últimas chaves do documento) |

## Alternativas Consideradas

| Alternativa | Motivo da rejeição |
|-------------|--------------------|
| Descartar o que a v7 não tem | `status` e o relacionamento são o que o orquestrador existe para produzir, e sem eles os documentos vazios ficam indistinguíveis. |
| Um bloco próprio (`coleta`) para tudo o que a v7 não tem | Foi a primeira versão, descartada em 2026-10-23, porque separava do processo dados que são dele, como status, situação e juiz. |
| Juiz como item de `partes` | O juiz não é parte, e `partes` continua só com os polos. |
| Gerar `ObjectId` no `_id` | É aleatório, e cada reimportação duplicaria a base, enquanto a chave do orquestrador é determinística. |
| Usar o foro da capa quando o código não está na tabela | A capa mostra o foro atual, não a unidade de origem. |
| Omitir campos sem dado, como a v7 | Quebraria a forma única dos documentos, e a contagem deixaria de fechar por inspeção. |

## Limitações Conhecidas

- **`tiposParte` sai sempre vazio,** porque o tipo de parte (Reqte, Exeqte…) fica no bruto do SQLite e o JSONL, que é a entrada, não o traz, como registra o [backlog](../../backlog.md).
- **`_id` em texto convive com ObjectId.** Numa mesma coleção do Mongo isso funciona, mas quem cruzar as bases pelo `_id` precisa saber disso, e a chave de junção é `processo.numero`.
- **Valor sem símbolo vira `R$` antes de chegar aqui** ([`limpeza.moeda_do_valor`](limpeza.md)). Num processo de 1994 sem símbolo, isso pode tratar como Real um valor em CR$, enquanto o GPDR só assumia Real a partir de 1995.

## Exemplo de Uso

O caminho real é [`preparar_base_final`](../../scripts/preparar_base_final.md), que chama `projetar` por meio de [`exportador_gpdr`](../aggregators/exportador_gpdr.md). `reg` é uma linha do JSONL, `filhos` é o conjunto de `(processo, grau)` que apontam para ele e `bloco_pge` é o bloco do Atos ou `None`.

```python
from collections import Counter
from pathlib import Path
from src.transformers import estrutura_gpdr, monetario

foros = estrutura_gpdr.carregar_foros(Path("data/unidades_foro_tjsp.md"))
ipca = monetario.carregar_ipca(Path("data/ipca_mensal.csv"))
doc = estrutura_gpdr.projetar(reg, foros, ipca, filhos, bloco_pge, Counter())
```

## Testes e Validação

Não há suíte automatizada. O módulo passou por um smoke test em 2.000 documentos de 2025 (`--amostra`) e por uma execução completa sobre os 368.722 de 2025, com a ordem de chaves conferida contra o censo da v7, e as peças portadas foram conferidas contra a v7 sem nenhuma diferença (ver [`monetario`](monetario.md) e [`nomes`](nomes.md)). O documento produzido aqui tem um esquema em JSON Schema, `docs/base_final.schema.json`, descrito campo a campo na [página inicial](../../index.md#a-base-final-em-json), e as amostras de 2022 e 2024 (4.000 documentos) passam nele sem erro.

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-10-23 | @alexandrehiero | Criação |
| 2026-10-23 | @alexandrehiero | Fim do bloco `coleta`: status e situação em `processo`, juiz em `orgaoJulgador`, relacionamento e observações no fim do documento |
| 2026-11-19 | @alexandrehiero | Esquema de validação da base final e dicionário de campos na página inicial |
| 2026-11-30 | @alexandrehiero | Texto revisado no padrão sem travessão, `relacionamento` e `observacoes` situados na raiz do documento e os contadores de `projetar` registrados |
