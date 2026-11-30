# Parser base da capa – `src/scrapers/parser_base.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-08-10                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Dependências principais | `beautifulsoup4`, `re`, `unicodedata` (biblioteca padrão) |

## Contexto e Motivação

Este módulo extrai os dados da capa, e a decisão que o define é sobre o que ele não faz, porque **devolve um dict bruto e não normaliza**.

Suponha que, três semanas depois de uma coleta terminar, alguém descubra que a limpeza da classe remove parênteses demais. Num parser que normaliza na hora, o texto original não existe mais em lugar nenhum, e a única forma de aplicar a regra nova é coletar tudo de novo, com semanas de requisições contra um portal público e toda a exposição a bloqueio que isso implica. Aqui o texto original está no SQLite, e corrigir a regra é rodar a opção 4 sem uma única requisição.

Por isso o parser guarda `"Cumprimento de Sentença contra a Fazenda Pública (0000010-31...)"` como veio e deixa a limpeza para [`limpeza`](../transformers/limpeza.md). O bruto é o registro do que o portal respondeu, e o JSONL é uma opinião sobre esse registro, que pode mudar.

## Decisões de Arquitetura

- **`parse()` devolve 12 chaves, e os campos de texto saem crus.** `valor` é a string `"R$ 3.724,16"`, não `float`, e `data_distribuicao` é `"09/01/2013 às 11:39 - Livre"`, não data ISO, porque a conversão acontece na projeção. As exceções são três, o `polo` de cada parte, já classificado, a `completude`, calculada, e o `processo_principal`, reduzido aos 20 dígitos.
- **`completude` diz quais blocos vieram, e não só se algo veio.** Um booleano único responde "extraí alguma coisa?", e a resposta é sim mesmo quando o bloco mais importante veio vazio. As três bandeiras (`tem_classe`, `tem_partes`, `tem_movimentacoes`) permitem a [`coletor._capa_suspeita`](coletor.md) reprovar a capa com classe e movimentações mas sem partes, que é seletor quebrado e não processo sem partes, e `tem_movimentacoes` usa o mesmo `SELETOR_MOVIMENTACOES` da extração, nos dois layouts.
- **As partes viram lista de dicts com o rótulo real preservado.** Cinco listas paralelas (`autores`, `reus`, `advogados_autores` e outras) obrigam a decidir o polo na extração e descartam a informação que permitiria revisar essa decisão, enquanto guardar `tipo_parte` (`Exeqte`, `Reqdo`) ao lado de `polo` preserva o rótulo original. É a lógica do bruto aplicada dentro do bruto, e foi por ela que a regra do requisitório entrou na projeção sem recoleta.
- **O polo é classificado por igualdade exata na célula de tipo,** que tem uma ou duas palavras, enquanto a linha inteira traz o nome da parte e os advogados, e procurar `"re"` na linha casaria com qualquer nome que contenha essas letras.
- **Há três correções de vocabulário jurídico frente ao pipeline anterior.** `credor/credora` foram para ATIVO, porque na execução o credor é quem executa, `interessado/interessada` saíram de PASSIVO por ser rótulo neutro, que vai para OUTRO, e entraram as flexões que faltavam e caíam em OUTRO em silêncio (apelada, recorrida, impetrada, suscitante/suscitado, devedor/devedora).
- **`Ent. Devedora` é PASSIVO,** porque é o rótulo da entidade pública que deve nos precatórios do DEPRE, com o outro polo vindo como `Reqte`. Sem ele no vocabulário, o precatório sairia com `reus` vazio no documento final e sem observação nenhuma, já que os autores estariam preenchidos.
- **`Sucessor`, `Favorecido`, `Cessionário` e `Invtante` não têm polo aqui.** O polo depende do contexto (o sucedido pode ser o réu e o favorecido pode ser um terceiro), e como o parser vê um rótulo por vez esses rótulos ficam em `OUTRO`, cabendo à [projeção](../transformers/projecao.md) pô-los em `autores` quando a capa é de requisitório.
- **`_rotulo_estrito` compara o texto direto por igualdade.** `find(string=True, recursive=False)` ignora o texto dos filhos, senão um `<div>` contêiner que envolve meia página "conteria" o rótulo e casaria, e a igualdade, em vez de `in`, impede `'Juizado Especial Cível'` de casar com `'Juiz'`.
- **`_juiz_valido` nunca devolve a Vara como juiz.** A lista de bloqueio `_BLOCK_JUIZ` (`vara`, `juizado`, `foro`, `camara`, `orgao` e outras) reprova o valor que parece nome de órgão, porque campo vazio é ausência honesta e campo com o nome da vara é dado errado que qualquer agregação por juiz consumiria sem perceber.
- **A comparação com a lista de bloqueio é por palavra inteira.** A versão por substring reprovava sobrenomes reais, já que `'Alvarado'` contém `vara` e `'Areal'` contém `area`, e o juiz virava `None` sem sintoma, disfarçado da política "na dúvida, ausente", sem bandeira de `completude` que distinguisse "não achei" de "achei e joguei fora".
- **O caso irredutível fica registrado.** Um juiz de sobrenome `'Câmara'` continua rejeitado, porque a palavra é igual à do órgão, e nenhum critério de vocabulário resolve isso, mas o bruto preservado torna a correção futura uma reprojeção.
- **`SELETORES_SITUACAO` teve dois dos quatro seletores confirmados em HTML real.** No spike de 2026-08-10, `.unj-tag` respondeu nos dois graus e `#situacaoProcesso` no 2º, enquanto `.unj-badge` e `.tag` seguem como rede de segurança nunca observada, e o código diz isso sem arredondar. Como `select_one` sobre o grupo devolve o primeiro elemento na ordem do documento, a ordem da tupla não é de precedência.
- **A ordem de `ROTULOS_DISTRIBUICAO` codifica o caso do incidente,** porque incidentes e cumprimentos não têm "Distribuição", têm "Recebido em". Os rótulos são tentados antes dos ids, e quando nada aparece o campo fica `None`, já que o parser **nunca infere de movimentação**, porque a mais antiga visível não é necessariamente a primeira e um campo inferido é indistinguível de um observado depois de virar JSONL.
- **`_extrair_processo_principal` usa só o link do topo, nunca a aba Apensos.** Apensamento é relação lateral, de processos que tramitam juntos por conveniência, e incidente é hierárquico, de um processo que nasceu de outro, e tratar apenso como pai criaria arestas falsas, propagadas para os dois lados pela inversão em `processos_filhos`.
- **A subclasse define o juiz, no padrão Template Method.** `_extrair_juiz` levanta `NotImplementedError` em vez de ter retorno padrão, para que uma terceira subclasse não herde em silêncio um comportamento que não vale para ela, e o atributo `GRAU` é lido, porque é dele que o coletor deriva o `PARSER_POR_GRAU`.
- **A base não é um denominador comum neutro.** `ParserPrimeiroGrau` sobrescreve um método e `ParserSegundoGrau` sobrescreve quatro e acrescenta três, e essa assimetria mostra que a classe foi escrita contra o HTML do `cpopg`, o que importa para quem for estendê-la a outro tribunal.
- **Cada movimentação guarda título e complemento numa string só.** Isso simplifica a busca textual, que é o uso principal do campo, ao custo de não permitir filtrar só pelo título, e é decisão registrada, não acidente de parsing.
- **`SELETOR_MOVIMENTACOES` cobre os dois layouts.** Inclui o antigo (`#tabelaTodasMovimentacoes`, tudo na capa) e o de set/2026, com `#tabelaPrimeiraPaginaMovimentacoes` no 1º grau, `#tabelaMovimentacoesAjax` no 2º e `#movimentacoesDemaisPaginas`, o `tbody` que o [`coletor`](coletor.md) monta com as páginas do "Mais". `_extrair_movimentacoes` lê todas as tabelas na ordem do documento, que é a do site, e ignora `#trCursorMovimentacoes` e `#metaPaginaMovimentacoes`, linhas ocultas que só carregam o cursor.
- **`cursor_movimentacoes` e `recusa_movimentacoes` moram aqui, não no coletor,** porque são leitura de HTML, que fica no parser, e o coletor só decide o que fazer com a resposta. O cursor tem quatro endereços conforme o grau e a página, um input oculto e uma linha oculta no 1º grau e o link "Mais" e uma linha meta (com `data-tem-mais-paginas`) no 2º.

## Alternativas Consideradas

| Alternativa | Motivo da rejeição |
|-------------|--------------------|
| Normalizar durante a coleta (converter data, `float`, limpar classe) | Destrói o texto original, e qualquer correção de regra passaria a exigir recoleta completa, com semanas de requisições contra o portal. |
| Guardar só o JSONL final, sem o bruto no banco | Tem a mesma consequência, porque o pipeline deixa de ser corrigível localmente. |
| Guardar o HTML inteiro em vez do dict bruto | Preservaria mais, mas multiplicaria o tamanho do banco por ordens de grandeza e adiaria todo o custo de parsing para a projeção. |
| `completude` como booleano único (`dados_ok`) | Foi o modelo anterior, em que um AND de quatro condições escondia a quebra de um seletor específico e o processo era gravado sem partes sem ninguém perceber. |
| Cinco listas paralelas (`autores`, `reus` e outras) | Descarta o rótulo original e congela a decisão de polo no momento da coleta, sem possibilidade de revisão posterior. |
| Classificar o polo procurando o rótulo na linha inteira | Padrões curtos como `'Ré'` casam dentro de nomes próprios e de qualquer outro texto da linha. |
| Manter `'credor'` no polo passivo | É erro de classificação jurídica, porque na execução o credor é quem executa, e inverte o polo de uma categoria inteira. |
| Manter `'interessado'` no polo passivo | É rótulo neutro (jurisdição voluntária, terceiros), e forçá-lo a um polo inventa informação que o portal não deu. |
| Buscar rótulos com `in` (`"Juiz" in texto`) | `'Juizado Especial'` casaria com `'Juiz'`, e daí o texto direto comparado por igualdade. |
| Devolver a Vara quando o juiz não for encontrado | Dado errado é pior que dado ausente, e uma agregação por juiz consumiria nomes de órgãos sem perceber. |
| Comparar `_BLOCK_JUIZ` por substring | Sobrenomes reais contêm as sequências bloqueadas, e o juiz virava `None` sem sintoma, disfarçado da política "na dúvida, ausente". |
| Inferir `data_distribuicao` da movimentação mais antiga | A mais antiga visível não é necessariamente a primeira, e depois de virar JSONL o campo inferido é indistinguível do observado. |
| Usar a aba Apensos como origem do vínculo | Apensamento é relação lateral, não hierárquica, e criaria arestas de paternidade falsas. |
| `_extrair_juiz` com implementação padrão na base | Uma subclasse futura herdaria em silêncio um comportamento que não vale para ela. |

## Limitações Conhecidas

- **O dict bruto ganha uma chave depois de sair daqui.** `parse()` não produz `observacoes`, mas `scripts/menu.py` a acrescenta antes de gravar, com o resultado de `derivar_vinculo`, de modo que o contrato do bruto é maior do que este arquivo revela.
- **`_extrair_movimentacoes` usa `tds[0]` e `tds[-1]`,** e se o e-SAJ acrescentar uma coluna intermediária ela é descartada sem aviso.
- **`#movimentacoesDemaisPaginas` é um contrato entre coletor e parser.** O id não existe no e-SAJ, e renomeá-lo de um lado só faz as páginas 2 em diante sumirem sem erro.
- **`_extrair_partes` cai para `tds[-1]` quando não acha `td.nomeParteEAdvogado`.** O fallback é razoável mas silencioso, e uma mudança de classe CSS degradaria a extração sem que `completude` acusasse, porque `tem_partes` continuaria verdadeiro.
- **A extração de representantes depende da estrutura de `<span>`,** e qualquer reorganização do HTML devolve lista vazia, também sem sinal em `completude`.
- **`_rotulo_estrito` varre todos os `span`, `td`, `dt`, `th`, `label` e `div`, até onze vezes por capa no 1º grau e dez no 2º.** A maioria das chamadas só ocorre quando o seletor por id falhou, mas a de distribuição tenta os três rótulos antes dos ids, então o custo depende de quanto o layout `unj` está em uso.
- **`SELETORES_SITUACAO` e `ROTULOS_DISTRIBUICAO` são listas fechadas,** e um selo ou rótulo novo produz campo vazio, não erro, sem disparar nenhuma das três bandeiras.
- **`_completude` recalcula `_extrair_classe()`,** já computado por `parse()` na mesma chamada. Hoje os dois sempre concordam e a duplicação é gratuita. Ver [backlog §2](../../backlog.md).
- **`_norm` é idêntico ao de `page_state.py`,** docstring incluída. Ver [backlog §1](../../backlog.md).

## Exemplo de Uso

O parser nunca é instanciado diretamente, porque quem escolhe a subclasse é o mapa derivado do atributo `GRAU`.

```python
from src.scrapers.coletor import PARSER_POR_GRAU

bruto = PARSER_POR_GRAU[grau](html).parse()
# {'classe': 'Cumprimento de Sentença ... (0000010-31...)',   <- cru, com parênteses
#  'valor': 'R$ 3.724,16',                                     <- cru, string
#  'partes': [{'tipo_parte': 'Exeqte', 'polo': 'ATIVO', ...}],
#  'completude': {'tem_classe': True, 'tem_partes': True, 'tem_movimentacoes': True}}
```

O parser só reporta, e quem decide a partir da `completude` é `_capa_suspeita`, no [`coletor`](coletor.md).

## Testes e Validação

Não há suíte automatizada. A validação em uso é o [`spike_seletores`](../../scripts/spike_seletores.md), que roda `parse()` sobre HTML real e imprime cada campo, a `completude` e todas as partes com `tipo_parte` e `polo`, para conferir a classificação de polo linha a linha contra a capa aberta no navegador. O módulo é puro sobre string, os HTMLs de `data/spike/` servem de fixture direta e o `scripts/checar_offline.py` já os reprocessa sem rede. As 6 invariantes estão no [backlog de testes](../../backlog_testes.md).

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-08-10 | @alexandrehiero | Criação e testes iniciais |
| 2026-08-10 | @alexandrehiero | `_juiz_valido` compara por palavra inteira; `SELETORES_SITUACAO` confirmado em HTML real pelo spike; `GRAU` passa a alimentar `PARSER_POR_GRAU` |
| 2026-09-04 | @alexandrehiero | Reescrita enxuta (≤150 linhas): narrativa das 12 decisões virou lista de tópicos; código copiado removido; "Pontos em aberto" migrou para o backlog e as invariantes para o backlog de testes |
| 2026-09-21 | @alexandrehiero | `SELETOR_MOVIMENTACOES` para o layout novo do e-SAJ; extração de todas as tabelas; `cursor_movimentacoes` e `recusa_movimentacoes` |
| 2026-10-09 | @alexandrehiero | `Ent. Devedora` (precatórios do DEPRE) entra em `_ROTULOS_PASSIVO` |
| 2026-10-29 | @alexandrehiero | `Sucessor`/`Sucessora` documentados como sem polo no parser; a regra do requisitório está na projeção |
| 2026-11-19 | @alexandrehiero | `Favorecido`, `Cessionário` e `Invtante` incluídos entre os rótulos sem polo no parser |
| 2026-11-30 | @alexandrehiero | Texto revisado no padrão sem travessão, com o polo, a `completude` e o `processo_principal` como campos já tratados e a contagem de `_rotulo_estrito` corrigida |
