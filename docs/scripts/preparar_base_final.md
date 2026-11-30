# Base final de um ano – `scripts/preparar_base_final.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-10-23                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Dependências principais | `tqdm`, o [`menu`](menu.md) e os módulos `consolidacao`, `atos_pge`, `exportador_gpdr` e `estrutura_gpdr` |

## Contexto e Motivação

O [`menu`](menu.md) termina numa base JSONL por projeto, que ainda precisa de duas conferências e de uma mudança de forma antes de virar base de pesquisa. As conferências dizem se a coleta pegou tudo o que a lista do ano pedia e se algum processo aparece duas vezes, e a forma é a da base do GPDR (`Codigos_dados_GPDR`, v7), para que as duas se carreguem no mesmo MongoDB e se consultem pelos mesmos campos.

Este script faz as três coisas num comando. O operador copia o JSONL para `data/estrutura_jsonl_final/base_final_<ano>.jsonl` e roda o ano, e se faltar processo o script **usa o próprio orquestrador** para buscá-lo, acrescenta o resultado ao JSONL, remove os duplicados e grava a estrutura final.

## Decisões de Pipeline

| Passo | O que faz | Rede |
|---|---|---|
| 1 auditoria | Confronta o JSONL com `data/por_ano/processos_tjsp_<ano>.txt` | Não |
| 2 coleta | Busca no e-SAJ os faltantes, os `erro_persistente` e os `sem_dados` de `9xxx` e `0500` | **Sim** |
| 3 consolidação | Acrescenta a coleta ao JSONL e remove os duplicados | Não |
| 4 índice PGE | Separa do `processos_PGE.json` os blocos dos processos da base | Não |
| 5 estrutura | Grava `data/estrutura_json_final/base_final_<ano>.json` e o `.meta.json` | Não |

- **A coleta é um projeto do menu, chamado `faltantes_<ano>`.** A lista vai para `data/entrada/`, o banco para `ORQUESTRADOR_DB_DIR` e a saída para `data/saida/`, e o laço é o `executar_coleta` do menu, com o mesmo `Pacer` e o mesmo disjuntor. Não existe coleta paralela ao orquestrador, e o que ficar pendente o operador continua por `menu.py faltantes_<ano>`.
- **`erro_persistente` volta para a coleta,** porque está na base mas significa "não consegui perguntar". Se a nova tentativa responder, a resposta substitui o erro, e se falhar de novo o número fica como `erro_persistente` no banco dos faltantes e a execução seguinte não insiste.
- **`sem_dados` de rota nova volta para a coleta.** Antes do `cposgcr`, todo processo do Colégio Recursal (`9xxx`) virava `sem_dados`, e na base de 2025 eram 7.498, nenhum `9xxx` com dado. A auditoria separa os `sem_dados` dessas origens (`menu.rota_nova`) em `rotas_novas.txt` e os manda para a coleta, tirados da base inteira e não só da lista, porque o erro está no dado. Se a rota certa confirmar que o processo não existe, o empate fica com a base e o JSONL não muda.
- **O banco dos faltantes também é reaberto.** Antes de montar a fila, `menu.reabrir_rotas_novas` aplica a reabertura da opção 5, porque um `faltantes_<ano>` anterior às rotas novas guarda esses números como `sem_dados` ou `erro_persistente`, e `numeros_finalizados()` os pularia.
- **`--recoletar` serve para quando a base tem a linha velha.** Os números do arquivo vão para a coleta mesmo com desfecho, na base ou no banco dos faltantes, e com status igual fica a coleta nova (`preferir_coleta` em [`consolidacao`](../src/aggregators/consolidacao.md)). O argumento existe porque o JSONL não guarda o bruto, e assim uma regra de extração corrigida depois, como a de quem recebe no precatório, não alcança a base do ano pela opção 4. O uso é pontual, já que repetir o argumento recoleta tudo de novo, e a lista usada fica em `data/auditoria_final/<ano>/recoletar_requisitorios.txt`.
- **A recoleta da opção 2 roda sozinha logo depois,** em rodadas até o teto de tentativas, e sempre termina, porque cada falha soma uma tentativa.
- **Coleta interrompida não consolida.** O disjuntor e o `Ctrl+C` encerram com código 1, o banco guarda o que já foi pago e rodar de novo retoma de onde parou.
- **A desduplicação é por número e fica o status mais informativo,** com a base vencendo o empate, como detalha [`consolidacao`](../src/aggregators/consolidacao.md).
- **O JSONL só é reescrito quando algo entra ou sai,** e as linhas removidas vão, byte a byte, para `data/auditoria_final/<ano>/removidos_<carimbo>.jsonl`. Com a base completa, o script não usa a rede nem toca no JSONL, e a segunda execução é idempotente (conferido por checksum).
- **Os filhos são recalculados sobre a base consolidada,** porque o registro de um pai não sabe dos filhos acrescentados agora.
- **A amostra não escreve nada com nome de base.** Com `--amostra N`, o script não coleta, não reescreve o JSONL e grava em `data/_amostra_final/`.

## Como Executar

```bash
uv run python scripts/preparar_base_final.py 2025                        # fluxo completo
uv run python scripts/preparar_base_final.py 2025 --sem-coleta           # sem rede
uv run python scripts/preparar_base_final.py 2025 --amostra 2000         # teste rápido
uv run python scripts/preparar_base_final.py 2025 --recoletar lista.txt  # recoleta pontual
```

O argumento é o sufixo do arquivo em `data/por_ano/`, como `2025`, `1913_2007`, `2008_2011`, `2012_2013` ou `ano_atipico`.

## Principais Parâmetros (constantes no código)

| Constante | Valor | Descrição |
|-----------|-------|-------------|
| `DIR_JSONL` | `data/estrutura_jsonl_final/` | Entrada, com o `base_final_<ano>.jsonl` copiado à mão |
| lista | `data/por_ano/processos_tjsp_<ano>.txt` | O que devia ter sido coletado |
| `DIR_JSON` | `data/estrutura_json_final/` | Saída, com o array JSON (`mongoimport --jsonArray`) e o `.meta.json`, descritos na [página inicial](../index.md#a-base-final-em-json) |
| `DIR_AUDITORIA` | `data/auditoria_final/<ano>/` | Relatórios da conferência, descritos na [configuração do ambiente](../guias/configuracao_ambiente.md#dados-locais) |
| `DIR_AMOSTRA` | `data/_amostra_final/` | Saída do teste com `--amostra` |
| `ATOS_PGE` | `data/processos_PGE.json` | Movimentações do Atos da PGE, o `processos.json` do GPDR |
| `IPCA` | `data/ipca_mensal.csv` | Tabela 1737 do SIDRA, a mesma do GPDR |
| `FOROS` | `data/unidades_foro_tjsp.md` | Resolução TJSP nº 65/2008, a mesma do GPDR |
| índice | `<ORQUESTRADOR_DB_DIR>/indice_pge_<ano>.db` | SQLite temporário, apagado no fim |

## Logs e Monitoramento

O script usa `print()` e `tqdm.write()`, como o [`menu`](menu.md), e as barras medem **bytes lidos**, porque o JSONL e o Atos não declaram quantos documentos têm. O `.meta.json` guarda todas as contagens da execução, no molde do `_v{N}.meta.json` do GPDR, e acrescenta `foros_fora_da_tabela`. No fim, o script confere se os documentos escritos são exatamente os processos distintos e sai com código 1 se a conta não fechar.

## Falhas Conhecidas e Workarounds

- **e-SAJ fora do ar ou bloqueio durante a coleta.** Nada é consolidado, e rodar o mesmo comando retoma a coleta.
- **"Pais fora da base" na casa das dezenas de milhares.** É esperado numa base por ano, porque o pai de um processo de 2025 costuma ser de 2023 ou 2024 e está na base daquele ano. O número que importa é o dos anos da lista.
- **Foro sem descrição.** A Resolução 65/2008 não traz as unidades criadas depois, como os Núcleos 4.0 e o `9061`, e a capa não serve de substituta porque mostra o foro atual. Os códigos saem no `.meta.json`.
- **Os `sem_dados` legítimos de `9xxx` e `0500` voltam à fila em toda execução,** mas sem usar a rede, porque o banco dos faltantes já os respondeu e o empate mantém a base. O custo é só a passada local.
- **`tiposParte` sai vazio,** porque o JSONL não traz o tipo de parte, como explica [`estrutura_gpdr`](../src/transformers/estrutura_gpdr.md).

## Decisões Futuras

- [ ] Coletar automaticamente os órfãos **dos anos da lista** (opção 3), que hoje só são listados.
- [ ] Atualizar `unidades_foro_tjsp.md` com os códigos posteriores a 2008.
- [ ] Levar `tipo_parte` à projeção do JSONL, para preencher `tiposParte`.

## Relação com Outros Artefatos

| Artefato | Usado para |
|---|---|
| [`menu`](menu.md) | `ler_numeros`, `configurar_projeto`, `executar_coleta`, `atualizar_arquivos_de_falha`, `rota_nova` e `reabrir_rotas_novas` |
| [`exportador`](../src/aggregators/exportador.md) | Export do banco dos faltantes, depois de `reprojetar_vinculos` |
| [`consolidacao`](../src/aggregators/consolidacao.md) | Auditoria, desduplicação, filhos e reescrita do JSONL |
| [`atos_pge`](../src/aggregators/atos_pge.md) | Índice dos blocos `movimentos_pge` e `origem_pge` |
| [`exportador_gpdr`](../src/aggregators/exportador_gpdr.md) | Array JSON final, em streaming |

## Lições Aprendidas

- **Recalcular os filhos só sobre a base apaga arestas verdadeiras.** No teste com um recorte da base, 6 de 7 "correções" removiam filhos que estavam fora do recorte, e por isso o filho fora da base agora fica como veio.
- **O GPDR é a régua.** Valor corrigido, nomes e blocos da PGE foram conferidos contra a v7 em 3.003 valores, 5.003 nomes e 400 blocos, sem nenhuma diferença.

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-10-23 | @alexandrehiero | Criação |
| 2026-10-29 | @alexandrehiero | `sem_dados` de `9xxx`/`0500` voltam para a coleta (`rotas_novas.txt`); o banco `faltantes_<ano>` é reaberto antes da fila |
| 2026-10-29 | @alexandrehiero | `--recoletar`: recoleta pontual que vence o empate; usado nos 44 precatórios de 2025 sem autor |
| 2026-11-16 | @alexandrehiero | Listas de 1913 a 2013 unidas em três faixas: `1913_2007`, `2008_2011`, `2012_2013` |
| 2026-11-19 | @alexandrehiero | `--recoletar` com a lista `recoletar_requisitorios.txt` dos precatórios sem autor; estrutura da saída descrita na página inicial |
| 2026-11-30 | @alexandrehiero | Script movido de `scripts_final/` para `scripts/`, pastas de `data_final/` levadas para `data/` com nomes novos e texto revisado no padrão sem travessão |
