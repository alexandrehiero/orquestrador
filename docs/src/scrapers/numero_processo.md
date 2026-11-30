# Número Único CNJ – `src/scrapers/numero_processo.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-08-10                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Dependências principais | `re` e, do projeto, só `src/scrapers/exceptions.py` |

## Contexto e Motivação

O número de processo é o identificador em torno do qual gira o pipeline inteiro, porque é a entrada do `.txt`, a chave do banco, o parâmetro da busca no e-SAJ, o alvo da conferência de identidade e o `_id` do documento final. Tratado como `str`, cada camada precisaria saber recortar posições, remontar a máscara e recalcular o dígito verificador, e cada uma faria isso de um jeito um pouco diferente.

Este módulo transforma o número num **value object**, imutável na prática, que nasce validado e responde tudo o que o pipeline pergunta. A estrutura vem da Resolução CNJ 65/2008, `NNNNNNN-DD.AAAA.J.TR.OOOO`, com 20 dígitos.

Há uma segunda motivação, já que o e-SAJ organiza a consulta por **instância** (`cpopg`, `cposg`, `cposgcr`) e o domínio fala em **grau**. O resto do projeto passa `grau=1` ou `grau=2`, e a tradução acontece num lugar só.

## Decisões de Arquitetura

- **É um value object, não uma string com funções auxiliares.** `NumeroProcesso("...")` falha na construção ou é um número de 20 dígitos, de modo que não circula instância inválida, e as propriedades recortam cada parte uma vez só, sem que ninguém precise lembrar que o tribunal são os dígitos 14 e 15.
- **`__slots__ = ("_d",)` elimina o `__dict__` por instância** e impede que alguém acrescente um atributo por engano, porque `np.grau = 2` levanta `AttributeError` em vez de criar em silêncio um estado que o resto do código não conhece.
- **O grau não é atributo do número,** porque o mesmo número pode existir em 1º e 2º grau, e é por isso que a chave do banco é o par `(processo, grau)`.
- **Só o tamanho diferente de 20 é erro duro, e DV inválido não levanta exceção.** O mesmo fato tem duas respostas legítimas conforme onde aparece, já que na entrada o número vai para `numeros_invalidos.txt` e num vínculo vira observação e a aresta é descartada. O value object não tem como saber qual é o caso, então expõe `dv_valido` e `dv_esperado` e deixa a política para quem chamou.
- **`tentar()` é um construtor alternativo que devolve `None`,** para laços que não podem quebrar. Todos os chamadores usam essa forma, o `menu` (em `ler_numeros`, `executar_coleta` e `rota_nova`), o `spike_seletores` e o `checar_offline`, nenhum precisa de `try/except`, e um número podre no meio de um arquivo de milhares de linhas não derruba a execução.
- **`instancia_do_grau` é o ponto único de tradução do domínio para o e-SAJ,** e grau desconhecido vira `ValueError` com o valor recebido, em vez de um `KeyError` cru.
- **`params_busca(grau)` concentra a query string do `search.do`,** porque os dois formulários usam nomes diferentes para a mesma coisa (`dadosConsulta.valorConsultaNuUnificado` no `cpopg`, `dePesquisaNuUnificado` no `cposg` e no `cposgcr`). Espalhar isso pelo cliente HTTP significaria dois blocos de `if instancia == "cpopg"` em lugares distintos, e assim há um único ponto a ajustar se o e-SAJ mudar.
- **O roteamento de grau é derivado da estrutura do número.** A origem `0000` indica processo autuado originariamente no 2º grau (Res. 65/2008, art. 1º §1º-A), como agravo de instrumento e ação rescisória, e `graus_a_tentar` devolve `(2,)` nesses casos e `(1, 2)` nos demais, o que economiza uma requisição por agravo sem heurística nenhuma.
- **A via de consulta também é derivada do número.** A origem `0500` é o DEPRE (precatórios), cujos processos respondem "Usuário sem acesso ao processo." na consulta comum do 1º grau e só abrem pela Consulta de Requisitórios, que é o **mesmo** `cpopg/search.do` com `consultaDeRequisitorios=true`. `requisitorio` diz se o número é desse foro e `params_via(grau)` devolve o parâmetro, que `params_busca` embute na busca e o [`esaj_client`](esaj_client.md) repete ao abrir o detalhe pelo código. `graus_a_tentar` não muda, e o 2º grau só é consultado se a via de requisitórios disser `NAO_ENCONTRADO`.
- **A instância também é derivada do número.** A origem `9xxx` é um Colégio Recursal, o 2º grau dos Juizados Especiais, cujos processos respondem "Não existem informações disponíveis" no `cpopg` e no `cposg` e viravam `sem_dados` em silêncio, porque só abrem no `cposgcr`, que tem o **mesmo** formulário e a **mesma** capa do `cposg`. `colegio_recursal` diz se o número é de lá, `graus_a_tentar` devolve `(2,)`, como na origem `0000`, por ser processo autuado na instância recursal, e `instancia(grau)` devolve `cposgcr` no 2º grau. Busca, detalhe e movimentações pedem a instância ao número, e o grau gravado é 2, de modo que parser, banco, vínculo e JSONL são os de qualquer capa de 2º grau. O teste é pelo prefixo `PREFIXO_COLEGIO_RECURSAL`, não por lista, porque a tabela de foros de 2008 vai até `9059` e o `9061` já existe e abre no `cposgcr` (conferido ao vivo em 2026-10-29, e na base de 2025 são 7.484 dos 7.500 `9xxx`).
- **`do_tjsp` valida o alvo antes de gastar requisição,** conferindo o segmento `8` (Justiça Estadual) e o tribunal `26` (São Paulo). Com a cadência de uma requisição a cada 1,1 a 1,6 s, descartar na leitura do arquivo é muito mais barato do que descobrir na rede.
- **`__eq__` e `__hash__` operam sobre os dígitos,** então dois números escritos de formas diferentes (com máscara, sem máscara, com ponto no lugar do hífen) são iguais e colidem no mesmo `hash`, porque `so_digitos` normaliza tudo na construção.

## Alternativas Consideradas

| Alternativa | Motivo da rejeição |
|-------------|--------------------|
| Passar o número como `str` e usar funções soltas | Cada camada teria de lembrar de validar antes de usar, enquanto receber um `NumeroProcesso` já garante os 20 dígitos. |
| Levantar exceção também quando o DV não fecha | Tiraria do chamador uma decisão que tem duas respostas certas conforme o contexto. |
| Guardar o `grau` dentro do `NumeroProcesso` | O mesmo número existe em 1º e 2º grau, e amarrar o grau ao número reproduziria a colisão de chave que embaralhou o relacionamento no pipeline anterior. |
| Falar em `'cpopg'`/`'cposg'` no domínio inteiro | O vocabulário do e-SAJ vazaria para o coletor, o banco e a base final, e uma mudança de nome no portal teria de ser rastreada em toda parte. |
| Montar a query string dentro do `EsajClient` | O cliente passaria a conhecer a estrutura do CNJ, e como os dois formulários usam nomes distintos o `if` de instância apareceria duas vezes, em módulos diferentes. |
| Tentar sempre os dois graus, na ordem 1 e depois 2 | Desperdiçaria uma requisição em todo processo originário do 2º grau, que por definição nunca existiu em 1ª instância. |
| Consultar o 1º grau comum e, no "sem acesso", repetir com o parâmetro de requisitórios | Seriam duas requisições por processo num foro com cerca de 221 mil números, e a página "sem acesso" teria de virar um estado reconhecido só para servir de gatilho, quando a origem `0500` já diz a via antes da primeira requisição. |
| Mandar `consultaDeRequisitorios=true` em toda busca do 1º grau | Testado em 2026-10-09, num processo comum o e-SAJ responde "Não existem informações disponíveis", e todo o 1º grau viraria `NAO_ENCONTRADO`. |
| Gravar o Colégio Recursal num grau próprio (`3`) | Banco, `projecao`, `estrutura_gpdr` e `vinculo` só conhecem 1 e 2, e a capa é a do `cposg`, enquanto a origem `9xxx` no próprio número já distingue o Colégio Recursal do TJ, sem coluna nova. |
| Tentar o `cposg` e, no "não existe", o `cposgcr` | Perderia uma requisição por processo, e o `NAO_ENCONTRADO` do `cposg` deixaria de ser prova de ausência no 2º grau, quando a origem já diz a instância antes da primeira requisição. |
| `NumeroProcesso` mutável, sem `__slots__` | Permitiria anexar estado por fora (`np.grau`, `np.status`) e criar duas fontes de verdade para a mesma informação. |

## Limitações Conhecidas

- **`dv_valido` não é consultado na construção.** Um `NumeroProcesso` com 20 dígitos e DV incorreto pode circular, por decisão e não por descuido, e cada ponto de entrada precisa lembrar de checar. `ler_numeros` checa, e a lista de órfãos passa pelo mesmo `ler_numeros`.
- **`do_tjsp` cobre apenas segmento e tribunal,** e um número de São Paulo com origem inexistente passa na validação e só é descoberto quando o e-SAJ responde `NAO_ENCONTRADO`.
- **Só a origem `0500` é roteada para a Consulta de Requisitórios.** Outra origem que responda "sem acesso" na consulta comum continua em `DESCONHECIDO` e vira `erro_transitorio`, e nenhuma foi observada.
- **Só a origem `9xxx` é roteada para o `cposgcr`.** O recurso inominado mantém o número do Juizado (como `1018616-22.2015.8.26.0053`, conferido em 2026-10-26) e só existe no `cposgcr`, mas pela origem é buscado no `cpopg`, onde o processo do Juizado responde, e a coleta para no grau 1, como já acontece com a apelação no TJ. Um incidente do Colégio Recursal que o cite como pai, como o Pedido de Uniformização, fica com a referência `(número, 2)`, e o casamento de órfãos por número a dá como resolvida assim que o processo do Juizado é coletado no grau 1, embora o nó citado não esteja na base, que é a limitação assumida de `orfaos` no [`sqlite_store`](../store/sqlite_store.md).
- **`__eq__` e `__hash__` não são exercitados por nenhum caminho atual,** porque a desduplicação em `ler_numeros` é feita sobre `np.digitos` (strings). Existem para quando alguém quiser usar o objeto como chave.
- **Números anteriores ao padrão CNJ não são representáveis,** e um `'26747/2005'` é rejeitado no construtor. O projeto lida com isso fora daqui, já que o [`parser_segundo_grau`](parser_segundo_grau.md) guarda a string original e o [`vinculo`](../transformers/vinculo.md) a transforma em observação.
- **`so_digitos` é reimplementado em outros cinco lugares.** Ver [backlog §1](../../backlog.md).

## Exemplo de Uso

```python
from src.scrapers.numero_processo import NumeroProcesso, instancia_do_grau

np = NumeroProcesso("1000858-24.2022.8.26.0396")   # aceita com ou sem máscara
np.digitos                    # '10008582420228260396'
np.dv_valido, np.dv_esperado  # (True, '24')
np.do_tjsp                    # True  -> segmento 8, tribunal 26
np.graus_a_tentar             # (1, 2)

NumeroProcesso("3000004-25.2019.8.26.0000").graus_a_tentar   # (2,)  <- origem '0000'
NumeroProcesso("0023593-13.2023.8.26.0500").params_via(1)    # {'consultaDeRequisitorios': 'true'}  <- origem '0500'
NumeroProcesso("3000001-89.2022.8.26.9013").graus_a_tentar   # (2,)  <- origem '9xxx'
NumeroProcesso("3000001-89.2022.8.26.9013").instancia(2)     # 'cposgcr'
NumeroProcesso.tentar("lixo")                                 # None <- não levanta
instancia_do_grau(1)                                          # 'cpopg'
```

`NumeroProcesso("123")` levanta `NumeroProcessoInvalido`, porque o tamanho é o único erro duro.

## Testes e Validação

Não há suíte automatizada. A validação em uso é a inspeção manual pelo [`spike_seletores`](../../scripts/spike_seletores.md), que mostra `digitos`, `origem`, `dv_valido`, `graus_a_tentar`, `requisitorio` e `colegio_recursal` antes de qualquer requisição e a instância consultada em cada grau, e o `numeros_invalidos.txt` gerado pela opção 1, que registra cada número rejeitado com o motivo.

**Este é o módulo mais barato de cobrir do projeto inteiro,** porque é puro, não faz I/O e todas as respostas se derivam de um número conhecido. As 6 invariantes estão no [backlog de testes](../../backlog_testes.md).

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-08-10 | @alexandrehiero | Criação e testes iniciais |
| 2026-09-04 | @alexandrehiero | Reescrita enxuta (≤150 linhas): código copiado removido; invariantes migradas para o backlog de testes |
| 2026-09-21 | @alexandrehiero | Cadência citada atualizada para 1,1–1,6 s |
| 2026-10-09 | @alexandrehiero | Origem `0500` (DEPRE): `requisitorio` e `params_via`; `params_busca(1)` leva `consultaDeRequisitorios=true` |
| 2026-10-26 | @alexandrehiero | Origem `9xxx` (Colégio Recursal): `colegio_recursal` e `instancia(grau)`; `graus_a_tentar == (2,)` e o 2º grau vai ao `cposgcr` |
| 2026-11-30 | @alexandrehiero | Texto revisado no padrão sem travessão e chamadores de `tentar()` atualizados para `menu`, `spike_seletores` e `checar_offline` |
