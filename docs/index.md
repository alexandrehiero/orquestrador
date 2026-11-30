# Orquestrador de Coleta TJSP / e-SAJ

O orquestrador coleta processos judiciais do Tribunal de Justiça de São Paulo no portal [e-SAJ](https://esaj.tjsp.jus.br) e entrega, para cada ano da lista da PGE, uma base em JSON na mesma estrutura do GPDR, pronta para ser carregada no MongoDB do centro de pesquisa. É um projeto de Iniciação Científica (FAPESP) do **CeMEPI-PGE / FEA-RP-USP**.

Esta página reúne o que é preciso para usar a base e reproduzir a coleta, isto é, o conteúdo do arquivo final com o significado e o tipo de cada campo, o esquema de validação, as pastas que ficam fora do GitHub e o caminho de leitura do código. As demais páginas seguem o formato de ADR (*Architecture Decision Record*) e registram por que cada decisão foi tomada, qual alternativa foi descartada e o que ainda está em aberto.

## O problema

Coletar centenas de milhares de processos de um portal público é difícil menos pelo volume e mais porque os erros são silenciosos. Um processo aberto por engano produz um registro completo sob o número errado, uma falha de rede lida como "não encontrei" grava o processo no grau errado e um seletor quebrado grava capas sem partes, sem que nada levante exceção. Por isso o projeto inteiro é construído em torno de uma regra.

> **"Não consegui perguntar" nunca pode ser confundido com "perguntei e não existe".**

Ela aparece na taxonomia de status, na decisão de avançar de grau, na conferência de identidade, na classificação de página e na derivação de vínculo, sempre com o mesmo efeito, porque quando o pipeline não sabe ele **diz que não sabe** em vez de produzir um dado plausível.

## Como funciona

A coleta roda por um menu interativo de seis operações, e o fluxo recomendado é 1, 4, 3 (opcional) e 4 de novo.

```
data/entrada/<projeto>.txt
        │
        │  ┌─────────────── opções 1, 2 e 3 (usam rede) ───────────────┐
        ▼  │                                                            │
  NumeroProcesso ─→ EsajClient ─→ ClassificadorPagina ─→ Parser ─→ derivar_vinculo
   valida CNJ       cadência       que página é esta?     capa       tipo + pai
   antes da rede    global                                bruta
        │                                                            │
        └────────────────────────────→ SqliteStore ←─────────────────┘
                                       checkpoint ACID
                                       chave (processo, grau)
                                             │
        ┌──────────── opção 4 (local, sem rede) ────────────┐
        ▼                                                    ▼
  reprojetar_vinculos ─→ projetar (limpeza) ─→ base_final.jsonl
                                             └→ orfaos.txt ──→ volta para a opção 3
```

| Opção | O que faz | Rede? |
|---|---|---|
| 1 | Coleta os números da lista, pulando o que já tem desfecho | Sim |
| 2 | Recoleta apenas os que falharam por motivo transitório | Sim |
| 3 | Coleta os processos citados como pai que ainda não têm registro | Sim |
| 4 | Reprojeta vínculos, exporta o JSONL e recalcula os órfãos | **Não** |
| 5 | Recoleta os sem dado do Colégio Recursal (`9xxx`) e do DEPRE (`0500`) gravados antes dessas rotas | Sim |
| 6 | Recoleta a base inteira sem nunca trocar um registro por uma resposta pior | Sim |

O ciclo das opções 4, 3 e 4 fecha o grafo de relacionamento e **converge**, porque um processo que o e-SAJ afirma não existir sai da lista de órfãos para sempre. A operação está detalhada em [`menu`](scripts/menu.md), e a [atualização de um notebook](guias/atualizar_notebook.md) mostra como levar à versão nova um computador que já coletava.

Terminada a coleta de um ano, o JSONL vai para `data/estrutura_jsonl_final/` e o [`preparar_base_final`](scripts/preparar_base_final.md) fecha o ciclo, confrontando a base com a lista do ano, coletando pelo próprio orquestrador o que falta, removendo duplicados e gravando a base na estrutura do GPDR com as movimentações do Atos da PGE. Os diagramas abaixo mostram o caminho do dado nas quatro operações originais do menu, já que as opções 5 e 6 são recoletas que seguem o mesmo caminho.

![Lista de entrada, validação do número CNJ e requisição ao e-SAJ](<Diagrama 1.png>)

![Leitura da página, gravação no SQLite e exportação do JSONL](<Diagrama 2.png>)

![Ciclo opcional das opções 3 e 4 e resumo das operações do menu](<Diagrama 3.png>)

## A base final em JSON

Cada ano gera `data/estrutura_json_final/base_final_<ano>.json`, um array JSON com um documento por processo, gravado um por linha para que o arquivo possa ser lido em streaming. A carga no MongoDB usa o mesmo comando da base do GPDR.

```bash
mongoimport --db <banco> --collection <colecao> --jsonArray --file base_final_<ano>.json
```

Todo documento tem as mesmas chaves, na ordem da tabela abaixo, qualquer que seja o status, e o campo sem dado vale `null` em vez de ficar ausente. As datas seguem o Extended JSON, como `{"$date": "2024-12-19T00:00:00.000Z"}`, que o `mongoimport` converte em `Date`, e o `_id` é texto em vez de `ObjectId` para que reimportar o arquivo não duplique a base. Ao lado fica `base_final_<ano>.meta.json`, com a data de geração, os arquivos usados, uma descrição da base e as contagens da execução, como documentos por status, valores convertidos, processos com movimentos da PGE, órfãos e códigos de foro fora da tabela.

### Campos

Na coluna Tipo, `número` é um valor numérico gravado sem casas decimais quando é inteiro (como no GPDR), `data` é o objeto `{"$date": string}` e `null` marca o campo sem dado.

| Campo | Tipo | Conteúdo |
|---|---|---|
| `processo.numero` | `string` | Número CNJ com 20 dígitos, sem máscara |
| `processo.classe.descricao` | `string` ou `null` | Classe processual exibida na capa |
| `processo.assunto.descricao` | `string` ou `null` | Assunto principal |
| `processo.valorAcao` | `número` ou `null` | Valor da ação como aparece na capa, na moeda original |
| `processo.valorCorrigido` | objeto ou `null` | Valor em reais corrigido pelo IPCA, descrito na tabela seguinte e presente só quando há `valorAcao` |
| `processo.foro.codigo` | `string` | Os quatro últimos dígitos do número CNJ, que identificam a unidade de origem |
| `processo.foro.descricao` | `string` ou `null` | Nome da unidade pela Resolução TJSP nº 65/2008, nulo para código que a tabela não traz |
| `processo.status` | `string` | Desfecho da coleta, conforme os vocabulários abaixo |
| `processo.situacao` | `string` ou `null` | Situação exibida na capa, como "Em andamento" ou "Extinto" |
| `tribunal` | objeto | Constante, com `sigla` TJSP, `nome`, `segmento` JUSTICA_ESTADUAL e `jtr` 826 |
| `grau` | objeto ou `null` | `sigla` (`G1` ou `G2`), `nome` (`1° Grau` ou `2° Grau`) e `numero` (`1` ou `2`), nulo quando o processo não foi localizado ou a coleta falhou |
| `orgaoJulgador.nome` | `string` ou `null` | Vara no 1º grau ou órgão julgador no 2º grau |
| `orgaoJulgador.juiz` | `string` ou `null` | Juiz no 1º grau e relator no 2º grau |
| `datas.ultimaDistribuicao` | `data` ou `null` | Data de distribuição exibida na capa |
| `datas.ultimoMovimento` | objeto ou `null` | Cópia do primeiro item de `movimentos_tjsp`, que é o mais recente |
| `partes[]` | lista de objetos | Um item por polo que tem alguém, no máximo dois |
| `partes[].polo` | `string` | `ATIVO` para os autores e `PASSIVO` para os réus |
| `partes[].tiposParte` | lista | Sempre vazia nesta base, como explica a seção sobre o que falta |
| `partes[].pessoas` | lista de `string` | Nomes formatados, com os entes públicos unificados como no GPDR |
| `partes[].representantes` | lista de `string` | Advogados do polo |
| `movimentos_tjsp[]` | lista de objetos | Movimentações do e-SAJ, da mais recente para a mais antiga, cada uma com `descricao` (`string`) e `dataHora` (`data`) |
| `_id` | `string` | Número e grau unidos por dois sublinhados, como `00000030920248260294__1`, com grau `0` quando indeterminado |
| `movimentos_pge[]` | lista de objetos ou `null` | Movimentos do sistema Atos da PGE, descritos mais abaixo, e nulo quando o processo não está no Atos |
| `origem_pge` | objeto ou `null` | Resumo da origem desses movimentos, nulo nas mesmas condições |
| `relacionamento.tipo` | `string` | Vínculo com o processo pai, conforme os vocabulários abaixo |
| `relacionamento.processo_pai` | objeto ou `null` | Processo de que este deriva, com `processo` (`string`) e `grau` (`int` ou `null`) |
| `relacionamento.processos_filhos[]` | lista de objetos | Cada processo que aponta este como pai, com `processo` e `grau` |
| `observacoes[]` | lista de `string` | Avisos da coleta, como "Processo não localizado no e-SAJ." |

O bloco `processo.valorCorrigido` segue a regra do GPDR, que primeiro converte a moeda histórica para reais e depois corrige pelo IPCA, e guarda os dois números-índice para que a conta se refaça sem o código (`brlAtualizado = brlNominal × indiceReferencia ÷ indiceOrigem`).

| Campo | Tipo | Conteúdo |
|---|---|---|
| `moedaOriginal` | `string` | Símbolo lido na capa, como `R$`, `Cr$` ou `$` |
| `brlNominal` | `número` ou `null` | Valor convertido para reais sem correção, nulo quando a moeda não foi identificada |
| `brlAtualizado` | `número` ou `null` | Valor em reais de junho de 2026 com duas casas, nulo quando a conversão ou a correção não foi possível |
| `competencia` | `string` | Mês de origem da correção, no formato `AAAA-MM` |
| `fonteCompetencia` | `string` | `ultimaDistribuicao` quando o mês vem da distribuição, ou `ano_cnj` quando a distribuição é de outro ano e vale junho do ano do número CNJ |
| `referencia` | `string` | Mês de destino, fixo em `2026-06` como no GPDR |
| `indice` | `string` | Sempre `IPCA-1737`, a tabela 1737 do SIDRA |
| `indiceOrigem` | `float` ou `null` | Número-índice do IPCA na competência |
| `indiceReferencia` | `float` | Número-índice do IPCA na referência |
| `status` | `string` | `convertido`, `fora_da_serie_ipca` (competência anterior a dezembro de 1979 ou ainda não publicada) ou `moeda_nao_identificada` |

Os movimentos do Atos vêm de `data/processos_PGE.json` sem alteração, do mais recente para o mais antigo, com o acréscimo de `incidente`.

| Campo | Tipo | Conteúdo |
|---|---|---|
| `movimentos_pge[].id` | `int` | Identificador do ato no Atos |
| `movimentos_pge[].descricao` | `string` | Tipo do ato |
| `movimentos_pge[].complemento` | `string` ou `null` | Texto livre do ato, nulo na maioria dos casos |
| `movimentos_pge[].dataHora` | `data` | Instante do ato, com fuso horário |
| `movimentos_pge[].usuario` | `string` | Pseudônimo de 64 caracteres hexadecimais, nunca o nome |
| `movimentos_pge[].cargo` e `.nucleo` | `string` | Cargo de quem registrou o ato e núcleo da PGE responsável |
| `movimentos_pge[].origem` | `string` | Como o ato entrou no Atos, como `AUTOS_JUDICIARIO` ou `INTEGRACAO_JUDICIARIO` |
| `movimentos_pge[].incidente` | `int` ou `null` | Caderno de origem, quando o mesmo número CNJ tem vários no Atos |
| `movimentos_pge[].idsColapsados` | lista de `int` | Opcional e raro, copiado da origem como está |
| `origem_pge.pastaIds` e `.nucleos` | lista de `string` | Pastas e núcleos do Atos em que o processo aparece |
| `origem_pge.incidentes` | lista de `int` ou `null` | Cadernos juntados, na ordem do arquivo de origem |
| `origem_pge.documentosOrigem` | `int` | Quantos documentos do Atos foram juntados |
| `origem_pge.totalMovimentos` | `int` | Tamanho de `movimentos_pge` |
| `origem_pge.primeiroMovimento` e `.ultimoMovimento` | `data` | Primeiro e último ato registrados no Atos |

### Vocabulários

| Campo | Valor | Significado |
|---|---|---|
| `processo.status` | `coletado` | A capa foi lida, e os campos trazem o que o e-SAJ exibe |
| | `segredo_justica` | O e-SAJ pediu senha, então o grau é conhecido e o conteúdo fica vazio |
| | `sem_dados` | O e-SAJ afirmou que o processo não existe, e o `grau` fica nulo |
| | `erro_persistente` | A coleta falhou em todas as tentativas, e a observação traz o último erro |
| `relacionamento.tipo` | `incidente` | Deriva de outro processo do mesmo grau, apontado na capa ou na movimentação de origem |
| | `recurso` | Capa de 2º grau que declara o número de 1ª instância, que passa a ser o pai |
| | `sem_vinculo` | A capa foi lida e não traz nenhum sinal de pai |
| | `indefinido` | Há indício de vínculo com número inválido, ou não houve capa para decidir (segredo, sem dados ou erro) |

### Esquema de validação

O arquivo [`base_final.schema.json`](base_final.schema.json) descreve um documento em JSON Schema (draft 2020-12), com os tipos, os vocabulários, os formatos do número CNJ, do `_id` e das datas, e duas regras de coerência, a de que `valorCorrigido` só existe quando há `valorAcao` e a de que `movimentos_pge` e `origem_pge` são nulos juntos. As amostras de 2022 e 2024 (4.000 documentos) passam sem nenhum erro. Como a base de um ano ocupa alguns GB, a validação lê um documento por linha, e o pacote `jsonschema` precisa ser instalado à parte, porque não é dependência do projeto.

```python
import json
from jsonschema import Draft202012Validator

esquema = json.load(open("docs/base_final.schema.json", encoding="utf-8"))
validador = Draft202012Validator({**esquema["$defs"]["documento"], "$defs": esquema["$defs"]})
with open("data/estrutura_json_final/base_final_2021.json", encoding="utf-8") as base:
    for linha in base:
        linha = linha.strip().rstrip(",")
        if linha not in ("[", "]", ""):
            for erro in validador.iter_errors(json.loads(linha)):
                print(erro.json_path, erro.message)
```

### O que ainda falta

- **`tiposParte` sai sempre vazio,** porque o tipo de parte (Reqte, Exeqte e outros) fica no banco da coleta e não chega ao JSONL.
- **Partes de polo neutro não aparecem em `partes`,** como Interessado, Terceiro e o inventariante (`Invtante`) fora de precatório, que ficam só no banco da coleta. No precatório, sucessor, favorecido, cessionário e inventariante entram em `autores`.
- **Foros criados depois de 2008 ficam sem descrição,** como os Núcleos 4.0 e o código `0968` (141 processos em 2021), e esses códigos são listados no `.meta.json`.
- **A moeda `$` isolada não é convertida.** Na Consulta de Requisitórios do DEPRE, alguns precatórios recentes trazem a moeda digitada como `Rs$` ou `Cr$`, que a leitura reduz a `$`, e esses valores ficam como `moeda_nao_identificada`, sem valor em reais (10 em 2021, 16 em 2022, 33 em 2023, 29 em 2024 e 10 em 2025). Tratá-los como reais é decisão ainda em aberto.
- **A aresta entre pai e filho de graus diferentes fica pela metade,** porque quando o filho declara o pai num grau e o pai está na base no outro, o filho aponta o pai, mas o pai não lista o filho (341 casos em 2024).
- **O pai pode estar em outra base,** já que `processo_pai` costuma apontar um processo distribuído em outro ano, que está na base daquele ano.
- **O Atos da PGE só tem registros a partir de 4 de março de 2022,** então as bases de anos anteriores têm poucos processos com `movimentos_pge` (2.199 de 334.500 em 2021).
- **Não existe o bloco `metadados`,** que na base do GPDR guarda o cadastro administrativo da PGE.

## Pastas fora do GitHub

O repositório guarda só código e documentação. Todos os dados ficam em `data/`, que está no `.gitignore` e precisa existir em cada máquina, e o `.venv/` é recriado pelo `uv sync`. O código cria sozinho tudo o que é gerado, e o resto precisa ser copiado. A tabela segue a ordem em que os dados aparecem, das entradas à base final.

| Caminho | Conteúdo | Origem |
|---|---|---|
| `data/por_ano/` | `processos_tjsp_<ano>.txt` de 2014 a 2025, as faixas `1913_2007`, `2008_2011` e `2012_2013`, `ano_atipico`, `invalidos` e um resumo em CSV | Lista da PGE dividida por ano |
| `data/por_ano_originais/` | As listas de 1913 a 2013 antes da união em faixas | Cópia de segurança, que o código não lê |
| `data/processos_PGE.json` | Movimentos do Atos da PGE, com cerca de 9 GB | O `processos.json` do GPDR |
| `data/ipca_mensal.csv` | IPCA número-índice, tabela 1737 do SIDRA | O mesmo arquivo do GPDR |
| `data/unidades_foro_tjsp.md` | Código e nome de cada foro (Resolução TJSP nº 65/2008) | Copiado de `Codigos_dados_GPDR/data/` |
| `data/entrada/<projeto>.txt` | Números CNJ do projeto, um por linha, com `#` para comentário | Criado à mão a partir da lista da PGE, exceto os `faltantes_<ano>.txt`, gerados pelo `preparar_base_final` |
| `data/bancos/` | Banco SQLite de cada projeto, que é a fonte da verdade da coleta, e o índice temporário da PGE | Gerado, e pode ficar em outra pasta com `ORQUESTRADOR_DB_DIR` |
| `data/saida/<projeto>/` | `base_final.jsonl` e as listas de órfãos, falhas e números inválidos | Gerado pelo menu a cada execução |
| `data/spike/` | HTMLs reais do e-SAJ salvos pelo diagnóstico de seletores | Gerado pelo `spike_seletores` |
| `data/estrutura_jsonl_final/` | `base_final_<ano>.jsonl`, a base do ano em JSONL | Copiado à mão de `data/saida/<projeto>/` e completado pelo `preparar_base_final` |
| `data/estrutura_json_final/` | `base_final_<ano>.json` e `.meta.json`, que formam a entrega | Gerado pelo `preparar_base_final` |
| `data/auditoria_final/<ano>/` | Relatórios da conferência com a lista do ano e as linhas removidas da base | Gerado, com as listas de `--recoletar` criadas à mão |
| `data/_amostra_final/` | Saída do teste com `--amostra` | Gerado pelo `preparar_base_final` |

A descrição arquivo a arquivo de `data/saida/` e de `data/auditoria_final/` está na [configuração do ambiente](guias/configuracao_ambiente.md#dados-locais).

## As decisões que sustentam o projeto

| Decisão | Por quê | Página |
|---|---|---|
| **Checkpoint em SQLite**, não em shards JSON | Garante ACID numa coleta de semanas e retomada indexada, sem varrer centenas de milhares de arquivos | [`sqlite_store`](src/store/sqlite_store.md) |
| **Chave `(processo, grau)`** | O mesmo número existe em 1º e 2º grau, e chavear só pelo número embaralha o relacionamento | [`sqlite_store`](src/store/sqlite_store.md) |
| **Só um `NAO_ENCONTRADO` explícito avança de grau** | Um erro de rede que fizesse descer para o 2º grau gravaria o processo no grau errado, em silêncio | [`coletor`](src/scrapers/coletor.md) |
| **Invariante de identidade** | Entrar no processo errado grava os dados de um sob o número de outro, e nada detecta | [`page_state`](src/scrapers/page_state.md) |
| **Taxonomia de status** | Distinguir "sei que não existe" de "não consegui perguntar" é o que faz a fila de falhas esvaziar | [`status`](src/status.md) |
| **O bruto é gravado e o JSONL é uma projeção dele** | Corrigir uma regra de limpeza é reprojetar localmente, sem recoletar nada | [`parser_base`](src/scrapers/parser_base.md) |
| **Pacer global** | A cadência é o intervalo *entre* requisições, então mais workers não aumentam a taxa vista pelo e-SAJ, e só os "Mais" das movimentações de um processo ficam fora dela | [`esaj_client`](src/scrapers/esaj_client.md) |
| **Movimentações completas ou nenhuma** | O e-SAJ entrega 5 por clique, e uma falha em qualquer página devolve o processo à fila, porque uma lista parcial é indistinguível de uma completa | [`coletor`](src/scrapers/coletor.md) |
| **O `tipo` do vínculo tem um único escritor** | O vocabulário é fechado e atribuído só com evidência, já que dois donos faziam o segundo desfazer o primeiro | [`vinculo`](src/transformers/vinculo.md) |
| **Segredo de justiça suprime conteúdo, não topologia** | A aresta está no registro do outro processo, que não é sigiloso | [`projecao`](src/transformers/projecao.md) |
| **Saída em JSONL, com `_id` explícito** | Permite streaming com memória constante e `mongoimport` nativo, e reimportar não duplica a base | [`exportador`](src/aggregators/exportador.md) |
| **Um projeto é um banco e uma saída** | Bases diferentes com processos em comum não interferem uma na outra | [`menu`](scripts/menu.md) |
| **A base final segue a estrutura do GPDR** | As duas bases se carregam no mesmo MongoDB e se consultam pelos mesmos campos | [`estrutura_gpdr`](src/transformers/estrutura_gpdr.md) |

## Por onde começar

1. A **[configuração do ambiente](guias/configuracao_ambiente.md)** instala o `uv` e as dependências e mostra onde ficam os dados.
2. O **[`spike_seletores`](scripts/spike_seletores.md)** diagnostica os seletores contra HTML real e deve rodar antes de qualquer coleta em massa.
3. O **[`menu`](scripts/menu.md)** é o orquestrador propriamente dito.
4. O **[`preparar_base_final`](scripts/preparar_base_final.md)** transforma a coleta de um ano na base final descrita acima.

Para entender o pipeline lendo o código, comece por [`status`](src/status.md) e [`numero_processo`](src/scrapers/numero_processo.md), que não dependem de nada.

## Mapa da documentação

| Camada | Módulo | Responsabilidade |
|---|---|---|
| `src` | [`status`](src/status.md) | Vocabulário de status, fonte única e sem imports |
| `scrapers` | [`exceptions`](src/scrapers/exceptions.md) | Hierarquia de erros, com o disjuntor fora dela de propósito |
| `scrapers` | [`numero_processo`](src/scrapers/numero_processo.md) | Value object do CNJ, com o roteamento de grau e de via |
| `scrapers` | [`esaj_client`](src/scrapers/esaj_client.md) | Único ponto que toca a rede, com cadência e circuito |
| `scrapers` | [`page_state`](src/scrapers/page_state.md) | Que página é esta, e se ela é do processo pedido |
| `scrapers` | [`parser_base`](src/scrapers/parser_base.md) | Extração da capa num dict **bruto** |
| `scrapers` | [`parser_primeiro_grau`](src/scrapers/parser_primeiro_grau.md) | Especialização de `cpopg`, que lê o juiz |
| `scrapers` | [`parser_segundo_grau`](src/scrapers/parser_segundo_grau.md) | Especialização de `cposg` e `cposgcr`, que lê o relator e a 1ª instância |
| `scrapers` | [`coletor`](src/scrapers/coletor.md) | Máquina de estados de **um** processo |
| `store` | [`sqlite_store`](src/store/sqlite_store.md) | Checkpoint, filas e consultas de grafo |
| `transformers` | [`limpeza`](src/transformers/limpeza.md) | Texto bruto → dado utilizável, num módulo puro |
| `transformers` | [`vinculo`](src/transformers/vinculo.md) | Derivação do relacionamento |
| `transformers` | [`projecao`](src/transformers/projecao.md) | Registro do banco → linha do JSONL |
| `transformers` | [`monetario`](src/transformers/monetario.md) | Moedas históricas e IPCA, com a mesma regra do GPDR |
| `transformers` | [`nomes`](src/transformers/nomes.md) | Formatação e unificação de nomes, como no GPDR |
| `transformers` | [`estrutura_gpdr`](src/transformers/estrutura_gpdr.md) | Linha do JSONL → documento na estrutura do GPDR |
| `aggregators` | [`exportador`](src/aggregators/exportador.md) | SQLite → JSONL, em streaming |
| `aggregators` | [`consolidacao`](src/aggregators/consolidacao.md) | Faltantes, duplicados e filhos da base de um ano |
| `aggregators` | [`atos_pge`](src/aggregators/atos_pge.md) | Movimentações do Atos da PGE, num índice em disco |
| `aggregators` | [`exportador_gpdr`](src/aggregators/exportador_gpdr.md) | JSONL consolidado → array JSON, em streaming |
| `scripts` | [`menu`](scripts/menu.md) | Ponto de entrada da coleta |
| `scripts` | [`spike_seletores`](scripts/spike_seletores.md) | Diagnóstico de seletores, sem gravar nada |
| `scripts` | [`preparar_base_final`](scripts/preparar_base_final.md) | Base de um ano na estrutura do GPDR |

Os guias tratam da [configuração do ambiente](guias/configuracao_ambiente.md), da [atualização de um notebook](guias/atualizar_notebook.md), do [padrão de logging](guias/logging_padrao.md) e de [como documentar](guias/como_documentar.md). O backlog separa as [dívidas em aberto](backlog.md), as [invariantes de teste](backlog_testes.md) e os [itens encerrados](backlog_encerrado.md).

## Estado atual

Não há suíte de testes automatizados. O [backlog de testes](backlog_testes.md) lista as 106 invariantes que valeria fixar, na ordem sugerida por risco e custo, e os HTMLs de `data/spike/` já servem de fixtures, porque são páginas reais do e-SAJ e a maior parte da camada de scraping é feita de funções puras sobre string. A base final já conta com o esquema de validação descrito acima.
