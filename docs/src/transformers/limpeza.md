# Limpeza e normalização – `src/transformers/limpeza.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-08-10                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Dependências principais | `re`, `unicodedata` e `datetime`, sem imports do projeto |

## Contexto e Motivação

Os [parsers](../scrapers/parser_base.md) devolvem o texto como o portal escreveu, com a classe trazendo o número entre parênteses, a data como `'09/01/2013 às 11:39 - Livre'` e o valor como `'R$ 3.724,16'`, e este módulo é onde esse texto vira dado.

**A pureza não é preferência de estilo, é o que torna a arquitetura viável.** Se alguma função daqui tocasse a rede ou o disco, corrigir uma regra de limpeza deixaria de ser operação local, e como todas recebem e devolvem valores, a opção 4 reprojeta a base inteira a partir do que já está no banco.

O módulo também consolida as **quatro** implementações de data espalhadas pelo pipeline IAMSPE (`_chave_data`, `_iso_para_br`, `_br_para_iso` e a ausência de conversão no normalizador), que deixavam datas em três formatos na mesma base.

## Decisões de Arquitetura

- **`None` em vez de string vazia ou sentinela.** Sentinelas como `"NÃO INFORMADO"` parecem informativas até o consumo, porque no Mongo quebram `$avg` e `$sum` e no pandas forçam `dtype=object` e desligam as operações vetorizadas da coluna, e o pipeline anterior as convertia para `None` no fim de qualquer forma. A regra vale em todas as funções de valor, `moeda_do_valor` inclusive, para que a ausência tenha uma representação só.
- **`limpar_classe` remove todo conteúdo entre parênteses,** uma regra abrangente no lugar de três específicas. Os três casos reais, o número do próprio processo, sequenciais como `(06)` e referências legais como `(Lei nº 9.099/95)`, só têm em comum os parênteses, e três padrões podem falhar de três maneiras enquanto um falha de uma, de forma reversível, porque o texto original está no banco.
- **O laço trata parênteses aninhados e múltiplos.** `_PARENTESES` casa apenas parênteses sem aninhamento, então a substituição se repete até o texto parar de mudar, e o `strip(" -–—:;,")` final remove a pontuação que sobra quando o parêntese vinha depois de um travessão.
- **As datas saem em ISO,** porque em `AAAA-MM-DD` a ordem lexicográfica coincide com a cronológica, e ordenar, comparar e filtrar por intervalo funcionam sem converter para tipo de data, em SQL, no Mongo, no pandas ou numa planilha.
- **`data_para_iso` nunca inventa data.** Ela extrai do texto ou devolve `None`, sem inferir, completar ano de dois dígitos ou assumir dia 1, porque um `None` é filtrável e uma data inventada é indistinguível de uma observada.
- **A data é validada pelo calendário, não por faixa.** `1 <= mes <= 12` e `1 <= dia <= 31` aceitam `'31/02/2020'` e produzem `'2020-02-31'`, um ISO impecável que nenhum calendário resolve e que só falharia na importação, longe da causa. `datetime.date` troca "parece uma data" por "**é** uma data" e ainda acerta o ano bissexto.
- **A busca usa `finditer`, não `search`.** Com uma tentativa só, uma data impossível encerrava a busca e a função devolvia `None` mesmo havendo data boa adiante, trocando uma data falsa por um dado perdido, e o contrato é devolver a primeira data **válida** do texto.
- **A normalização serve para comparar, não para armazenar.** A forma sem acento e minúscula de `_chave_dedup` é usada **só** como chave de conjunto, e o que vai para a base é a grafia da primeira aparição, porque gravar a forma normalizada destruiria acentuação e caixa de nomes próprios sem possibilidade de reverter.
- **`dedup_nomes` preserva a ordem de aparição,** com uma lista e um `set` auxiliar em vez de devolver o `set`, porque a ordem em que o portal apresenta as partes carrega informação.
- **`dedup_movimentacoes` mantém a ordem do e-SAJ,** mais recente primeiro, inclusive dentro do mesmo dia. A versão anterior ordenava por data crescente com `sort` estável, o que invertia os dias mas não as movimentações de um mesmo dia, e a lista corria em duas direções. Em 1000858-24.2022, no dia 24/02/2023, a execução veio antes do arquivamento, e o JSON crescente listava o arquivamento primeiro. Sem reordenar, o JSON é a tela, e quem precisar da ordem cronológica inverte a lista inteira.
- **Só se juntam movimentações com data, título e complemento idênticos.** A chave é `(data ISO, descrição normalizada)`, e a descrição já traz título e complemento juntos (ver [`parser_base`](../scrapers/parser_base.md)), então mesma data e título com complementos diferentes ficam separados, e a movimentação sem descrição é descartada. Nas 183 movimentações de agosto conferidas, 2 foram juntadas, ambas repetições exatas.
- **`moeda_do_valor` separa o símbolo do número,** e `valor_para_float` continua devolvendo número. O símbolo sai do texto bruto pelo padrão `_MOEDA` (`R$`, `US$`, `€`, `£`, `$`), e quando a capa não o exibe, como a de 2º grau (`'1.000,00'`), vale `MOEDA_PADRAO = "R$"`, porque todo valor do TJSP é em reais. Sem valor, a função devolve `None`.
- **`valor_para_float` busca em dois passos, e a ordem dos passos é a decisão.** São duas correções empilhadas. A original apagava tudo que não fosse dígito ou vírgula, e `'R$ 3.724,16 - atualizado em 2024'` virava **`3724.162024`**, plausível e errado por três ordens de grandeza. A segunda usou uma alternação única, do formato mais específico ao menos, mas a alternação resolve pela posição **mais à esquerda** que casar com qualquer ramo, e a ordem só desempata candidatos que começam no mesmo ponto, de modo que em `'em 2024: R$ 3.724,16'` o ano vencia pelo ramo `\d+`. Com dois padrões, a preferência de formato vira preferência de **passo**, o primeiro varre a string inteira atrás de um valor com centavos e o ano deixa de competir.
- **`valor_para_float` aceita o que já é número,** o que a torna idempotente e permite reprojetar uma base já projetada.

| Passo | Casa | Exemplos |
|---|---|---|
| `_VALOR_COM_CENTAVOS` | milhar com centavos, centavos sem milhar | `540.000,00`, `678,00` |
| `_VALOR_SEM_CENTAVOS` | milhar sem centavos, inteiro simples | `1.234`, `1234` |

Dentro de cada passo a alternação continua ordenada do mais específico para o menos, porque sem `\d{1,3}(?:\.\d{3})+,\d{2}` vindo primeiro o texto `'3.724,16'` casaria `\d+,\d{2}` a partir do `724` e devolveria `724.16`.

## Alternativas Consideradas

| Alternativa | Motivo da rejeição |
|-------------|--------------------|
| Sentinela textual (`"NÃO INFORMADO"`) para ausência | Quebra `$avg` e `$sum` no Mongo e força `dtype=object` no pandas, e no pipeline anterior era convertida para `None` no fim de qualquer forma. |
| String vazia em vez de `None` | Seriam duas representações de ausência na mesma base, e `""` é um valor válido que passa em testes de existência. |
| Limpar a classe com padrões específicos por caso | Três padrões podem falhar de três maneiras, contra um que falha de uma, e a decisão é reversível porque o texto original está no banco. |
| Manter a data em `DD/MM/AAAA` | A ordem lexicográfica não coincide com a cronológica, e ordenar e filtrar exigiria converter em todo ponto de consumo. |
| Converter para `datetime` em vez de string ISO | O destino é JSON e depois `mongoimport`, e um `datetime` exigiria serialização própria. |
| Inferir data faltante (ano de dois dígitos, dia 1 do mês) | Depois de gravada, uma data inventada é indistinguível de uma observada, enquanto `None` é filtrável. |
| Validar a data por faixa (`mes<=12`, `dia<=31`) | `'31/02/2020'` passa nos dois testes e produz `'2020-02-31'`, ISO bem formada que não é data e que falharia só na importação. |
| Parar na primeira ocorrência do padrão de data | Uma data impossível encerraria a busca e perderia a data válida seguinte do mesmo texto. |
| Limpar a string inteira com `re.sub(r"[^\d,]", "", ...)` | Absorve qualquer outro número do campo, e `'R$ 3.724,16 - atualizado em 2024'` vira `3724.162024` sem erro e sem observação. |
| Um único padrão `\d[\d.]*,\d{2}` para o valor | Não casaria valores sem centavos (`'R$ 1.234'`), que o portal também exibe. |
| Uma alternação única, do formato mais específico ao menos | Foi a primeira tentativa e não resolve, porque a alternação escolhe a posição mais à esquerda que casar com qualquer ramo. |
| Ancorar o valor em `R$` | Perderia os campos que o portal exibe sem o símbolo, como `'678,00'`. |
| Gravar o nome normalizado (sem acento, minúsculo) | Destruiria acentuação e caixa de nomes próprios para resolver um problema de comparação, sem volta. |
| `dedup_nomes` devolvendo `set` | Perderia a ordem de aparição, que diz como o portal apresenta as partes. |
| Comparação difusa (`thefuzz`) para nomes | Uniria nomes distintos que se parecem, e a desduplicação é conservadora de propósito. |
| Ordenar as movimentações por data crescente (versão anterior) | Com `sort` estável, os dias se invertiam e as movimentações de um mesmo dia não, e a lista corria em duas direções. |
| Pôr o símbolo dentro de `valor_acao` (`"R$ 4.832,96"`) | O campo deixaria de ser número, e `$sum` e `$avg` no Mongo e as operações do pandas exigiriam converter antes. |
| `valor_acao_moeda: None` quando a capa não mostra o símbolo | Todo valor do TJSP é em reais e o 2º grau nunca exibe o símbolo, então o projeto decidiu assumir `R$`. |

## Limitações Conhecidas

- **A desduplicação não faz correspondência difusa, de propósito.** `'João da Silva'` e `'Joao da Silva'` colidem, mas `'João da Silva'` e `'J. da Silva'` não, porque unir demais cria partes que não existem e o efeito é irreversível na base final.
- **O nome do campo muda entre o bruto e a projeção.** O parser produz `{"data", "descricao"}` e `dedup_movimentacoes` devolve `{"data", "movimento"}`, e nada no código registra a correspondência.
- **`limpar_classe` remove parênteses legítimos.** Não há caso conhecido no TJSP, mas a regra é deliberadamente abrangente e não distingue.
- **Dentro de cada passo, quem decide ainda é a posição.** Os dois passos resolvem a competição entre *classes* de número, não dentro da mesma classe, e `'Custas 12,50 - Valor R$ 3.724,16'` devolve `12.5`. O campo de origem (`#valorAcaoProcesso`) hoje traz só o valor, então o caso não ocorre na prática.
- **`_DATA_BR` exige dia e mês com dois dígitos,** e uma data escrita `9/1/2013` não é reconhecida.
- **`valor_acao_moeda: "R$"` não distingue símbolo observado de padrão,** e na base final o `R$` lido na capa de 1º grau e o `R$` assumido no 2º grau são iguais.
- **A comparação de movimentações ignora maiúsculas, acentos e espaços,** e duas movimentações do mesmo dia que só diferissem nisso seriam juntadas, embora não haja caso observado.

## Exemplo de Uso

Todas as funções são puras e aplicadas pela [projeção](projecao.md) sobre o bruto guardado. Os valores abaixo foram conferidos no interpretador, e os três primeiros vêm de capas reais de `data/spike/`.

```python
from src.transformers.limpeza import data_para_iso, dedup_nomes, moeda_do_valor, valor_para_float

valor_para_float('R$ 4.832,96')                      # 4832.96
moeda_do_valor('R$ 4.832,96')                        # 'R$'     <- lido da capa (1º grau)
moeda_do_valor('1.000,00')                           # 'R$'     <- MOEDA_PADRAO (2º grau)
valor_para_float('em 2024: R$ 3.724,16')             # 3724.16  <- o ano não compete
valor_para_float('R$ 1.234')                         # 1234.0   <- 2º passo, sem centavos
data_para_iso('09/01/2013 às 11:39 - Livre')         # '2013-01-09'
data_para_iso('31/02/2020')                          # None     <- data impossível
data_para_iso('31/02/2020 e 01/03/2020')             # '2020-03-01'  <- a 1ª VÁLIDA
data_para_iso('29/02/2024'), data_para_iso('30/02/2024')   # '2024-02-29', None
dedup_nomes(['MICHELE DIAS', 'Michele  Dias'])       # ['MICHELE DIAS']  <- grafia da 1ª
```

## Testes e Validação

Não há suíte automatizada, e **este é o módulo em que essa ausência é mais fácil de resolver**, porque as funções são puras, sem I/O nem dependências do projeto, e os pares de entrada e saída já estão nas docstrings. `scripts/checar_offline.py` **não** o exercita, porque para no parser e no vínculo, antes da projeção, e o exemplo acima é uma conferência manual que nada reexecuta. As 7 invariantes estão no [backlog de testes](../../backlog_testes.md).

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-08-10 | @alexandrehiero | Criação e testes iniciais |
| 2026-08-11 | @alexandrehiero | Os dois pontos em aberto viraram correção de código; registrados como decisões |
| 2026-08-11 | @alexandrehiero | Busca do valor em dois passos: a alternação única resolvia pelo padrão mais à esquerda, não pelo mais específico |
| 2026-09-04 | @alexandrehiero | Reescrita enxuta (≤150 linhas): narrativa das 8 decisões virou lista de tópicos; a tabela de conferência manual virou o Exemplo de Uso; invariantes migradas para o backlog de testes |
| 2026-09-21 | @alexandrehiero | `dedup_movimentacoes` deixa de ordenar e mantém a ordem do e-SAJ; `moeda_do_valor` e `MOEDA_PADRAO` |
| 2026-11-30 | @alexandrehiero | Texto revisado no padrão sem travessão, com o descarte da movimentação sem descrição |
