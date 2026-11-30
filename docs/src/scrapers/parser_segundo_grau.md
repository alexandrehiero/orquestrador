# Parser de 2º grau – `src/scrapers/parser_segundo_grau.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-08-10                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Dependências principais | `re` e a herança de `src/scrapers/parser_base.py` |

## Contexto e Motivação

A capa do `cposg` não é variação cosmética da do `cpopg`, porque tem uma seção que não existe no 1º grau, "Números de 1ª Instância", e é essa seção que carrega a informação mais delicada do módulo.

**Um recurso e um incidente são vínculos de naturezas diferentes, e a mesma capa pode exibir os dois.** Gravados no mesmo campo, o grafo passaria a misturar "este processo subiu de instância" com "este processo nasceu de outro", e por isso o parser não decide qual vale, mantém os dois separados e deixa a decisão para o [`vinculo`](../transformers/vinculo.md), único escritor do tipo de relacionamento.

O próprio código adverte que *"os seletores de cposg variam mais que os de cpopg. Confirmar num agravo real antes da coleta em massa."*

A capa do Colégio Recursal (`cposgcr`, origem `9xxx`) tem o mesmo layout e passa por este parser sem ramo próprio, com o relator, a seção "Números de 1ª Instância" (que aponta o processo do Juizado) e as partes saindo dos mesmos seletores. Quem escolhe a instância é o [`numero_processo`](numero_processo.md).

## Decisões de Arquitetura

- **O relator ocupa o campo `juiz`.** `_extrair_juiz` segue a mesma cascata de três passos do [1º grau](parser_primeiro_grau.md), com `#relatorProcesso`, os rótulos `"Relator"` e `"Relator(a)"`, que o portal usa, e a mesma desistência explícita no fim. Reaproveitar o campo mantém uma coluna só na base final, então quem analisar processos por magistrado não precisa unir dois campos nem saber o grau de antemão, e quem quiser separar tem o campo `grau` ao lado.
- **`_extrair_foro` e `_extrair_vara` perdem o fallback por rótulo, de propósito.** É a decisão mais fácil de reverter por engano e a mais cara, porque a tabela "Números de 1ª Instância" tem colunas com os cabeçalhos `Foro`, `Vara` e `Juiz`, e o `_rotulo_estrito` da base os encontraria e devolveria o foro do processo de origem como se fosse o do recurso. Não seria campo vazio nem erro, seria dado plausível e errado.
- **A seção é varrida a partir do título, não localizada por uma tabela.** A abordagem natural, achar a tabela cujo cabeçalho contém Foro e Vara, falha em silêncio contra o HTML real, porque o e-SAJ quebra a seção em duas tabelas, uma só com o cabeçalho e uma linha vazia e outra com os dados, e a busca natural encontra a primeira.
- **A varredura para no próximo título, e é só isso que a delimita.** Sem o `break`, `find_all_next` alcançaria a tabela de movimentações, onde despachos citam números de origem em prosa (*"Anote-se que os autos de origem possuem o nº…"*), e um número mencionado de passagem viraria vínculo de recurso. **Uma aresta falsa é pior que uma ausente,** porque nada a distingue de uma verdadeira depois de gravada.
- **Qualquer número localiza a célula, e o filtro de CNJ fica no `parse()`.** O filtro anterior (`_cnj_de_texto`) parecia uma segunda linha de defesa, mas era redundante com a parada no próximo título e destrutivo, já que `_celula_1a_instancia` só devolvia texto que já continha CNJ e a condição `celula and not cnj` nunca podia ser satisfeita. `processo_1a_instancia_bruto` era inalcançável, e com ele o ramo de observação, de modo que um número como `'26747/2005'`, que existe porque processos anteriores ao padrão CNJ ainda tramitam, era descartado em silêncio.
- **O atalho por id usa o mesmo critério da varredura (`\d{4,}`).** Manter o filtro de CNJ só no atalho parecia inofensivo, porque um valor rejeitado cairia para a varredura, mas o fallback só funciona quando existe o que varrer, e numa capa que exponha o número apenas pelo id o número antigo se perderia, descartado pelo caminho que acabara de encontrá-lo. **Filtro de formato em quem localiza produz descarte silencioso.**
- **O cabeçalho é procurado com prioridade e por texto direto.** `_cabecalho_secao_1a` prioriza `h2`, `h3` e `h4` e só depois cai para outros elementos, exigindo texto direto, porque um `<div>` que envolve meia página "contém" o título e, aceito como cabeçalho, faria `find_all_next` começar de um ponto arbitrário e anularia a guarda do próximo título.
- **O cabeçalho da tabela usa `<td class="label">`, não `<th>`,** e uma varredura que supusesse HTML semântico leria a linha de cabeçalho como dado.
- **Números em formato antigo viram observação, não vínculo,** porque não há como representá-los como aresta e descartá-los perderia a informação de que existe um vínculo.
- **`parse()` estende a base em vez de substituí-la.** Os doze campos vêm da base e esta subclasse acrescenta `processo_1a_instancia` e `processo_1a_instancia_bruto`, de modo que o dict bruto do 2º grau é um superconjunto do de 1º e a [projeção](../transformers/projecao.md) lê os campos comuns sem precisar saber o grau.

## Alternativas Consideradas

| Alternativa | Motivo da rejeição |
|-------------|--------------------|
| Gravar o número de 1ª instância no mesmo campo que `processo_principal` | Misturaria recurso (lateral) com incidente (hierárquico) num grafo em que a distinção é o dado principal, e os dois podem coexistir na mesma capa. |
| Criar um campo `relator` separado de `juiz` | Duplicaria a coluna e obrigaria qualquer análise por magistrado a unir dois campos, sabendo o grau de antemão. |
| Herdar `_extrair_foro` e `_extrair_vara` com o fallback por rótulo | O fallback encontraria os cabeçalhos `Foro` e `Vara` da tabela de 1ª instância e atribuiria ao recurso a localização do processo de origem. |
| Localizar a seção pela tabela cujo cabeçalho contém `Foro` e `Vara` | O e-SAJ quebra a seção em duas tabelas, e essa busca encontra a que só tem o cabeçalho. |
| Varrer o documento inteiro atrás de um CNJ de 1ª instância | As movimentações citam números de origem em prosa, e um número de passagem viraria vínculo de recurso. |
| Aceitar qualquer elemento cujo texto contenha o título da seção | Um `<div>` contêiner casaria e a varredura começaria num ponto arbitrário, anulando a guarda do próximo título. |
| Supor `<th>` no cabeçalho da tabela | O portal usa `<td class="label">`, e a linha de cabeçalho seria lida como dado. |
| Descartar números em formato antigo | Perderia a informação de que existe um vínculo, ainda que não representável como aresta. |
| Forçar o número antigo a virar aresta | Criaria aresta apontando para um processo que não existe sob aquele número no padrão CNJ. |
| Exigir CNJ válido na varredura da seção | Seria redundante com a parada no próximo título e destrutivo, porque `celula and not cnj` nunca era verdadeiro e `processo_1a_instancia_bruto` ficava inalcançável. |
| Manter o filtro de CNJ só no atalho por id | O fallback só existe se houver seção a varrer, e numa capa que exponha o número apenas pelo id o formato antigo era descartado pelo caminho que o encontrou. |
| Deixar a docstring dizendo "CNJ válido" | O resumo afirmava o oposto do critério implementado, e sem testes a docstring é o contrato que o próximo leitor assume. |

## Limitações Conhecidas

- **Só o primeiro número de 1ª instância é capturado.** A varredura devolve a primeira célula com número e `_cnj_de_texto` usa `search()`, e como a seção se chama "Números", no plural, um recurso com mais de um processo de origem registra só um vínculo e os demais se perdem sem observação.
- **O resto da linha de 1ª instância é descartado.** A varredura lê só a primeira célula, e foro, vara e juiz de origem, que estão nas colunas seguintes da mesma linha, ficam fora do dict, assim como o texto da célula quando o CNJ é extraído, o que destoa da filosofia do [`parser_base`](parser_base.md) de guardar o bruto e projetar depois.
- **O atalho por `#numeroProcessoPrimeiraInstancia` não existe mais no portal, e a varredura de seção é o caminho único.** Conferido em 2026-10-26, nenhuma das 7 capas reais de 2º grau (2 do TJ em `data/spike/` e 5 do `cposgcr`) tem o id, e a varredura por `_PADRAO_SECAO_1A` achou o número nas 6 que o têm e devolveu `None` na que diz "Não há números de 1ª instância para este processo." O risco antigo, de fallback nunca exercitado, se inverteu, porque se o título da seção mudar não há segundo caminho, e como `completude` não cobre o campo um `processo_1a_instancia: null` sistemático não dispara nada. `#relatorProcesso` continua presente.

## Exemplo de Uso

O parser é escolhido pelo mapa derivado do atributo `GRAU`, nunca instanciado direto.

```python
from src.scrapers.coletor import PARSER_POR_GRAU

bruto = PARSER_POR_GRAU[2](html).parse()      # ParserSegundoGrau

bruto["juiz"]                      # 'JARBAS GOMES'          <- o relator ocupa o campo
bruto["processo_1a_instancia"]     # '10110499020188260066'  <- CNJ válido -> vira vínculo
bruto["processo_1a_instancia_bruto"]  # None
bruto["processo_principal"]        # None  <- se houvesse, seria INCIDENTE, campo distinto

# Numa capa com número anterior ao padrão CNJ, os dois trocam de papel
#   processo_1a_instancia       -> None
#   processo_1a_instancia_bruto -> '26747/2005'   <- vira observação, nunca aresta
```

## Testes e Validação

Não há suíte automatizada, e este é o módulo em que a ausência mais pesa, porque o próprio código declara que os seletores variam mais que os do `cpopg`. A validação prevista é o [`spike_seletores`](../../scripts/spike_seletores.md), que consulta sempre os dois graus para cada número, salva o HTML em `data/spike/<numero>_g2.html` e imprime `processo_1a_instancia` ao lado do bruto, e rodá-lo sobre um agravo de instrumento real é o passo que a docstring pede antes da coleta em massa. Para um número `9xxx`, o grau 2 do spike já é o `cposgcr`, e o `scripts/checar_offline.py` reprocessa esses HTMLs sem rede. As 5 invariantes estão no [backlog de testes](../../backlog_testes.md).

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-08-10 | @alexandrehiero | Criação e testes iniciais |
| 2026-08-10 | @alexandrehiero | `_varrer_secao_1a_instancia` aceita qualquer número (`\d{4,}`) em vez de exigir CNJ válido, tornando `processo_1a_instancia_bruto` alcançável |
| 2026-08-10 | @alexandrehiero | Docstring alinhada ao corpo; atalho por `#numeroProcessoPrimeiraInstancia` passa a usar o mesmo critério `\d{4,}` |
| 2026-09-04 | @alexandrehiero | Reescrita enxuta (≤150 linhas): narrativa das 10 decisões virou lista de tópicos; código copiado removido. A limitação "seletores nunca confirmados" foi atualizada para o estado de 2026-08-11, em que `checar_offline.py` os observou preenchidos nas duas capas reais |
| 2026-10-26 | @alexandrehiero | Capa do Colégio Recursal (`cposgcr`) atendida por este parser; limitação reescrita: o `id` de 1ª instância saiu do portal e a varredura de seção é o caminho único |
| 2026-11-30 | @alexandrehiero | Texto revisado no padrão sem travessão e foro, vara e juiz de origem situados nas colunas seguintes da linha, não na mesma célula |
