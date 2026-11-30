# Projeção do documento final – `src/transformers/projecao.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-08-10                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Dependências principais | `src.transformers.limpeza` e `src.status`, sem dependências externas |

## Contexto e Motivação

Esta é a última transformação antes de o dado sair do projeto. `projetar` recebe uma linha do SQLite, com o dict bruto do parser dentro, e devolve o documento que vira uma linha do JSONL.

É aqui que a decisão registrada em [`parser_base`](../scrapers/parser_base.md) se paga, porque o parser guardou o texto como veio e este módulo é a **opinião** sobre aquele texto. Trocar a opinião, seja renomeando um campo, mudando a estrutura de partes ou aplicando outra regra de limpeza, é rodar a opção 4 de novo, sem nenhuma requisição nem semana de recoleta.

O nome é literal no sentido de banco de dados, já que uma projeção é uma vista derivada de dados que continuam existindo em outro lugar, e aqui o SQLite é a fonte e o JSONL é a vista.

## Decisões de Arquitetura

- **`esqueleto` dá a todo registro os mesmos campos.** O documento nasce completo, com tudo em `None` ou vazio, e só depois é preenchido conforme o status permitir, de modo que um sigiloso, um inexistente e um coletado têm a mesma forma e mudam só os valores. Assim **a contagem fecha**, porque cada número da entrada produz uma linha e `wc -l` é comparável com a lista original, e o consumo fica barato, já que no Mongo conjuntos de chaves diferentes tornam qualquer agregação condicional e no pandas colunas ausentes viram `NaN` com dtypes inconsistentes.
- **O `_id` explícito torna a reimportação idempotente.** Sem ele, cada `mongoimport` insere documentos com identificadores aleatórios, e reimportar depois de uma reprojeção **duplica a base inteira** em silêncio. `chave` usa o separador `__` para codificar num escalar o par que no SQLite é chave composta.
- **O segredo de justiça suprime conteúdo, não topologia.** O bloco de relacionamento é preenchido **antes** do `if` que ramifica por status, de propósito, porque o sigilo protege partes, valor e movimentações, mas não o fato de outro processo apontar para este. O argumento decisivo é que **os filhos foram calculados a partir de outros registros**, e se A é sigiloso e B declara A como pai, essa informação está em B, que não é sigiloso. Zerar `processos_filhos` em A não esconderia nada e produziria um grafo assimétrico, em que quem percorre pelos filhos vê uma topologia diferente da de quem percorre pelos pais.
- **Os filhos são sempre derivados, nunca gravados.** O banco guarda uma direção só, e como não existe passo que atualize os filhos, eles não podem divergir dos pais, que é o defeito que o reconciliador anterior podia produzir. `inverter_filhos` usa `set` para desduplicar, e `sorted(filhos)` garante que dois exports do mesmo banco produzam bytes idênticos.
- **`_ref` mantém número e grau separados, nunca concatenados.** Gravar `"0000010-31.2013.8.26.0477 (grau 1)"` impediria consultar todos os filhos de 1º grau sem parsing, enquanto como objeto cada referência é filtrável e ligável ao `_id` correspondente.
- **O `else` se denuncia na própria base.** Antes, o ramo final tratava qualquer status não reconhecido como `erro_persistente`, e o registro saía com uma frase plausível e uma afirmação falsa. Agora ele recebe a observação "Status não reconhecido pela projeção", porque num export que roda uma vez e produz milhões de linhas não há log a consultar, mas há a base final, que é onde alguém vai olhar. É a mesma lógica do `DESCONHECIDO` em [`page_state`](../scrapers/page_state.md).
- **O grau `0` volta a ser `null`,** porque o `0` é convenção interna do banco, necessária já que o SQLite aceita `NULL` em chave primária, e no Judiciário não existe grau zero.
- **A base final tem só dois polos.** `_grupo` descarta quem não está no polo pedido e não há grupo para `OUTRO`. A supressão é decisão de projeto, já que o recorte da pesquisa são os polos, e interage com uma escolha do parser, que **removeu** `'interessado'` do passivo por ser rótulo neutro e o fez cair em `OUTRO`, de modo que o parser preserva a categoria e a projeção a suprime.
- **`_polo` põe quem recebe entre os autores no requisitório.** O parser classifica cada rótulo sozinho, e `Sucessora`/`Sucessor`, `Favorecido`/`Favorecida`, `Cessionário(a)` e `Invtante` (o inventariante, abreviado na Consulta de Requisitórios) ficam em `OUTRO`, porque fora do precatório o sucedido pode ser o réu e o favorecido pode ser um terceiro. Numa capa com `Ent. Devedora`, porém, a entidade é a única parte passiva e todos esses são quem recebe, então vão para `autores` (`_ROTULOS_CREDOR_REQUISITORIO`). A regra mora aqui, onde as partes são vistas juntas, e vale para o bruto já coletado na próxima opção 4, sem recoleta. Quando a regra cobria só a sucessora, ainda saíam com apenas a devedora 39 precatórios de 2024, 14 de 2025 e 68 de 2022.
- **Uma observação avisa quando a supressão esvazia o documento.** No caso extremo em que **todas** as partes caem em `OUTRO`, o documento sairia com autores e réus vazios, idêntico a uma capa sem partes, embora `completude["tem_partes"]` fosse verdadeiro e `_capa_suspeita` tivesse aprovado a página justamente por haver partes. A observação não desfaz a supressão, mas impede que o documento **minta por omissão** e dá uma população recortável para auditar o classificador de polo.
- **`valor_acao_moeda` fica ao lado de `valor_acao`, e o número continua número.** O símbolo ganhou campo próprio em vez de voltar para dentro do valor, que perderia `$sum` no Mongo e as operações numéricas do pandas. A chave nasce no `esqueleto`, para todos os status terem os mesmos campos, e só é preenchida quando há valor, de modo que sem `valor_acao` a moeda também é `null`. A regra do símbolo mora em [`limpeza.moeda_do_valor`](limpeza.md).
- **As movimentações saem na ordem do e-SAJ,** mais recente primeiro, inclusive dentro do mesmo dia, e a projeção só remove repetições exatas (ver [`limpeza`](limpeza.md)).
- **As observações são desduplicadas com a ordem preservada.** Elas vêm de duas origens, as de [`vinculo`](vinculo.md), anexadas ao bruto na coleta, e as que a projeção acrescenta por status, e podem repetir. Cada uma passa por `limpar_texto`, e o filtro aproveita que `set.add` devolve `None` para testar e registrar numa expressão só.

## Alternativas Consideradas

| Alternativa | Motivo da rejeição |
|-------------|--------------------|
| Omitir campos sem valor, produzindo documentos esparsos | Agregações no Mongo precisariam de condicional, no pandas colunas ausentes viram `NaN` com dtypes inconsistentes, e a contagem deixaria de fechar por inspeção. |
| Deixar o Mongo gerar `_id` | Cada reimportação duplicaria a base inteira sem erro, e a reprojeção é operação frequente por design. |
| `_id` só com o número do processo | Colidiria os registros de 1º e 2º grau do mesmo número, que é a colisão que a chave composta existe para evitar. |
| Zerar o relacionamento em registros sigilosos | Não esconderia nada, porque a aresta está no registro do filho, que não é sigiloso, e produziria um grafo assimétrico conforme a direção percorrida. |
| Gravar os filhos no banco, atualizando a cada coleta | Seriam duas fontes de verdade para a mesma aresta, que era como o reconciliador anterior podia divergir do estado real. |
| Referência a outro processo como string concatenada | Impossibilitaria filtrar por grau sem parsing e quebraria a ligação com o `_id`. |
| `else` genérico rotulando status desconhecido como `erro_persistente` | Era o comportamento anterior, em que o dado saía plausível e errado, sem sinal em lugar nenhum. |
| Levantar exceção no `else` | Abortaria o export inteiro por causa de um registro, enquanto a observação preserva o restante da base e ainda denuncia o caso. |
| Manter `grau: 0` na base final | Exporia uma convenção interna do SQLite como se fosse dado do domínio. |
| Projetar `tipo_parte` (Exeqte, Reqdo…) na base final | O projeto decidiu que o polo é o que interessa para análise, e o rótulo original continua recuperável no bruto. |
| Criar um terceiro grupo `outros` nas partes | Mudaria o recorte da pesquisa para acomodar um caso que a observação já denuncia. |
| Suprimir o polo `OUTRO` sem observação nenhuma | O documento sairia com autores e réus vazios, indistinguível de capa sem partes, apesar de ter sido aprovado por haver partes. |

## Limitações Conhecidas

- **Vários campos são renomeados entre o bruto e a base final,** sem que nada registre a correspondência.

  | Bruto (parser) | Base final (JSONL) |
  |---|---|
  | `assunto` | `assunto_principal` |
  | `valor` | `valor_acao` (número) + `valor_acao_moeda` (símbolo) |
  | `movimentacoes[].descricao` | `movimentacoes[].movimento` |

- **`completude` não é projetado.** As três bandeiras ficam no bruto, e a qualidade da extração só é auditável consultando o SQLite, não a partir do JSONL.
- **`origem` e `atualizado_em` são lidos do banco e descartados,** e a base final não registra se o processo veio da lista de entrada ou foi descoberto como órfão, nem quando foi coletado.
- **`movimentacoes` só é preenchido para `coletado`.** Para os demais a lista fica vazia, o que é correto mas torna `movimentacoes: []` ambíguo entre "não há o que listar" e "capa sem movimentações".
- **`tipo_vinculo` é copiado sem validação.** `projetar` faz `reg.get("tipo_vinculo")` direto, e um valor fora dos quatro do vocabulário sairia na base final sem sinal, ao contrário do `status`, que tem o ramo `else` para se denunciar, como registra o [backlog §2](../../backlog.md).

## Exemplo de Uso

A função é pura e não precisa de banco, e os casos podem ser construídos escrevendo à mão o dicionário que `iter_exportaveis` devolveria.

```python
from src.transformers.projecao import inverter_filhos, projetar

mapa = inverter_filhos(store.vinculos())          # {(pai, grau) -> {(filho, grau), ...}}
doc = projetar(reg, mapa.get((reg["processo"], reg["grau"]), set()))

# {'_id': '10110499020188260066__1', 'processo': '10110499020188260066',
#  'grau': 1, 'status': 'segredo_justica',
#  'classe': None, 'partes': {'autores': {...}, 'reus': {...}},   <- conteúdo suprimido
#  'relacionamento': {'tipo': 'indefinido', 'processo_pai': None,
#                     'processos_filhos': [{'processo': '30000042520198260000',
#                                           'grau': 2}]},          <- topologia preservada
#  'observacoes': ['Processo em segredo de justiça: requer senha ...']}
```

O caso acima é real e está em `data/saida/teste1/base_final.jsonl`.

## Testes e Validação

Não há suíte automatizada. O módulo é puro e não precisa de banco, e `scripts/checar_offline.py` **não** o alcança, porque para no parser e no vínculo. A invariante de maior valor, a de que um `segredo_justica` com filhos preserva `processos_filhos`, é observável em dado real no JSONL do projeto `teste1`, e as 9 invariantes estão no [backlog de testes](../../backlog_testes.md).

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-08-10 | @alexandrehiero | Criação e testes iniciais |
| 2026-08-11 | @alexandrehiero | Os dois pontos em aberto resolvidos: polo `OUTRO` virou decisão documentada, `ultimo_erro` corrigido no store |
| 2026-08-11 | @alexandrehiero | Limitação do `tipo` não reprojetável reescrita: `reprojetar_vinculos` roda antes do export |
| 2026-09-04 | @alexandrehiero | Reescrita enxuta (≤150 linhas): narrativa das 9 decisões virou lista de tópicos; código copiado removido; invariantes migradas para o backlog de testes |
| 2026-09-21 | @alexandrehiero | Campo `valor_acao_moeda`; movimentações na ordem do e-SAJ |
| 2026-10-29 | @alexandrehiero | `_polo`: `Sucessora`/`Sucessor` vai para `autores` em capa com `Ent. Devedora` |
| 2026-11-16 | @alexandrehiero | `_polo`: `Favorecido(a)`, `Cessionário(a)` e `Invtante` também vão para `autores` no requisitório |
| 2026-11-30 | @alexandrehiero | Texto revisado no padrão sem travessão |
