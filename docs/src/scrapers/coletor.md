# Coleta de um processo (máquina de estados) – `src/scrapers/coletor.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-08-10                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Dependências principais | `collections.namedtuple` e `re`, sem dependências externas |

## Contexto e Motivação

O [`EsajClient`](esaj_client.md) traz HTML, o [`page_state`](page_state.md) diz o que aquele HTML é e os [parsers](parser_base.md) extraem os campos, e o `coletor` decide o que tudo isso significa para **um** processo, que pode ter sido coletado, ser sigiloso, não existir ou não ter dado para saber.

A regra que governa o módulo é que **só um `NAO_ENCONTRADO` explícito autoriza avançar de grau**.

O cenário que a justifica explica a arquitetura do projeto inteiro. Um processo com origem diferente de `0000` e de `9xxx` tem `graus_a_tentar == (1, 2)`, e a consulta ao 1º grau cai porque o Wi-Fi oscilou. Um coletor ingênuo trata "não consegui" como "não achei" e tenta o 2º grau, que **responde**, porque processos sobem de instância e existe mesmo um registro daquele número no `cposg`, e o processo é gravado com `grau = 2`.

O resultado é um registro bem formado, com dados verdadeiros, sob o grau errado. Como a chave do banco é `(processo, grau)` e o relacionamento é construído sobre ela, o recurso passa a ocupar no grafo o lugar do processo originário, e nada detecta, porque a base fica internamente consistente e factualmente errada. Daí a regra de que **"não consegui perguntar" nunca pode ser confundido com "perguntei e não existe"**.

## Decisões de Arquitetura

- **`coletar_um` é uma função pura, que não grava e não conhece o banco.** Roda dentro das threads do pool e a gravação acontece na thread principal, separação que permite ao [`SqliteStore`](../store/sqlite_store.md) não precisar ser thread-safe.
- **O resultado é a tupla nomeada `ResultadoColeta(status, grau, bruto, motivo)`,** cujos quatro campos cobrem os quatro desfechos sem classes distintas nem exceções para controle de fluxo.
- **`EsajIndisponivelError` atravessa sem ser capturada.** Na busca e no detalhe o `except` pega `EsajRequisicaoError`, e nas movimentações pega `EsajError`, porque o próprio coletor levanta essa base para recusa e paginação sem fim, e em nenhum dos casos a exceção do disjuntor é pega, já que ela nem pertence à hierarquia (ver [`exceptions`](exceptions.md)). A queda do portal sobe até o menu e interrompe a submissão, em vez de virar mais um `erro_transitorio` numa fila que continuaria consumindo.
- **Uma única linha do módulo avança de grau, e ela é guardada.** Todos os demais caminhos terminam em `return`, e não existe queda para o grau seguinte por omissão, de modo que a estrutura torna o erro impossível em vez de depender de revisão.
- **`NAO_ENCONTRADO` depois de uma seleção resolvida não avança.** É o ponto em que a letra e o fundamento da regra se separam, e a correção escolheu o fundamento, porque a tela de seleção já provou que o processo existe naquele grau e um destino que responde "não existe" aponta para o destino (código de sessão expirado, link inválido), não para a ausência do processo.
- **Seleção irresolvível é erro, nunca "não existe",** porque a tela de seleção é prova de existência, e gravar `sem_dados`, que é terminal, trocaria falha recuperável por afirmação falsa e permanente.
- **Uma segunda tela de seleção tem motivo próprio.** O tratamento seria idêntico ao ramo final, mas o texto gravado diria "página não reconhecida" para uma página reconhecida, e quem lê o `motivo` é uma pessoa decidindo o que fazer, que perde tempo com um diagnóstico que aponta para o lugar errado.
- **A identidade é conferida antes de qualquer gravação.** `DIVERGE` reprova sempre, e `INDETERMINADO` só reprova quando a chegada à página também foi incerta (palpite na modal), porque numa busca direta quem resolveu o número foi o portal. Os CNJs achados entram na mensagem, para a auditoria registrar qual processo foi aberto por engano.
- **O grau observado acompanha o segredo de justiça,** porque o conteúdo é suprimido mas a instância em que o processo tramita não é sigilosa, já que foi o portal que respondeu naquele grau. `sem_dados` sai com grau indeterminado, porque nenhuma observação foi bem-sucedida.
- **O grau de uma falha vai na mensagem, não em coluna.** No resto do banco `grau` significa grau observado, e guardar tentativas frustradas na mesma coluna faria uma consulta como "quantos processos no grau 2" somar o que se sabe com o que só se tentou saber. O parâmetro `grau` de `_erro` é obrigatório, e esquecê-lo vira `TypeError` na hora.
- **`_capa_suspeita` trata capa sem partes como seletor quebrado.** A validação antiga exigia que os quatro blocos estivessem vazios, e uma quebra só no seletor de partes passava e gravava o processo sem autores nem réus. O falso positivo consome tentativas até o teto e vai para revisão manual, porque o desenho aceita retrabalho em troca de nunca gravar em silêncio uma capa incompleta.
- **`PARSER_POR_GRAU` é derivado do atributo `GRAU`, não escrito à mão.** `{1: ParserSegundoGrau}` é um dicionário válido, nada falha e o parser errado devolve campos plausíveis com `juiz: None`, enquanto derivado o erro não tem como ser escrito. É público de propósito, porque o spike importa deste dicionário para diagnosticar exatamente o caminho que a coleta percorre.
- **`_exibir_movimentacoes` clica em "Exibir" e em "Mais" até não haver cursor.** Desde set/2026 a capa traz só um botão e o código interno do processo num script (`_CODIGO_MOVIMENTACOES`), e as movimentações chegam por AJAX, 5 por vez (ver [`esaj_client`](esaj_client.md)). O critério de parada é a ausência de cursor, não o sumiço do botão, porque na última página o link vira "Recolher" e passa a só esconder e mostrar, e clicar até ele sumir nunca terminaria. As páginas são inseridas no contêiner da capa, como faz o JavaScript do portal, o [parser](parser_base.md) lê tudo de uma vez e a capa sem o código (layout antigo) segue intacta.
- **As movimentações vêm completas ou não vêm.** Recusa do e-SAJ em qualquer página, 1ª página sem tabela, cursor repetido ou `LIMITE_PAGINAS_MOVIMENTACOES` (1000) páginas atingido levantam `EsajError`, e o processo inteiro volta como `erro_transitorio`. Uma lista parcial é indistinguível de uma completa depois de virar JSONL, e as páginas perdidas seriam as mais antigas, onde está a movimentação de origem que o [`vinculo`](../transformers/vinculo.md) usa para achar o pai.
- **Processo do DEPRE (origem `0500`) é coletado no grau 1, pela Consulta de Requisitórios,** sem ramo próprio no coletor, porque a via vem do número (ver [`numero_processo`](numero_processo.md)) e chega pronta em `client.buscar` e em `client.abrir_detalhe`, que recebe o `np`. A máquina de estados, o parser e a chave `(processo, 1)` são os de qualquer capa do `cpopg`.
- **Processo do Colégio Recursal (origem `9xxx`) é coletado no grau 2, no `cposgcr`,** também sem ramo próprio, porque o número diz `graus_a_tentar == (2,)` e a instância, e `_exibir_movimentacoes` passa o `np` adiante para o "Exibir" e os "Mais" saírem no mesmo `cposgcr` que abriu a capa. O parser é o de 2º grau e a chave, `(processo, 2)`.
- **O vocabulário de status vem de fora.** O candidato natural seria o `sqlite_store`, que valida e grava os status, mas esta função não conhece o banco e importar de `store/` inverteria a dependência sem ganho (ver [`status`](../status.md)).

### A máquina de estados

O laço percorre `np.graus_a_tentar`, e o motivo importa porque é o texto que chega a `ultimo_erro` e ao `revisao_manual.txt`, lido por gente.

| Situação | Resultado | Avança de grau? |
|---|---|---|
| `EsajRequisicaoError` na busca | `erro_transitorio`, motivo `falha de rede no grau {g}` | Não |
| `LISTA_SELECAO` sem opção resolvível | `erro_transitorio`, motivo `seleção sem opção resolvível` | Não |
| `EsajRequisicaoError` ao abrir o detalhe | `erro_transitorio`, motivo `falha ao abrir detalhe` | Não |
| `LISTA_SELECAO` de novo, depois de abrir o detalhe | `erro_transitorio`, motivo `segunda tela de seleção` | Não |
| `SENHA_SEGREDO` | `segredo_justica`, com o grau observado | Terminal |
| `DADOS_CAPA` com identidade `DIVERGE` | `erro_transitorio`, motivo `identidade divergente` com os CNJs achados | Não |
| `DADOS_CAPA` com `INDETERMINADO` e escolha não verificada | `erro_transitorio`, motivo `escolha não verificada` | Não |
| `DADOS_CAPA` sem partes, com classe ou movimentações | `erro_transitorio`, motivo `capa sem partes (possível seletor quebrado)` | Não |
| `DADOS_CAPA` sem bloco nenhum | `erro_transitorio`, motivo `capa sem nenhum bloco extraído` | Não |
| `DADOS_CAPA` com falha de rede ou recusa numa página de movimentações | `erro_transitorio`, motivo `falha ao exibir movimentações (…)` | Não |
| `DADOS_CAPA` com 1ª página de movimentações sem tabela ou paginação sem fim | `erro_transitorio`, motivo `falha ao exibir movimentações (…)` | Não |
| `DADOS_CAPA` íntegra | `coletado`, com o grau observado e o `bruto` | Terminal |
| `NAO_ENCONTRADO` **depois** de uma seleção resolvida | `erro_transitorio`, motivo `destino provavelmente expirado` | Não |
| `NAO_ENCONTRADO` na busca direta | Nenhum, o laço segue | **Sim** |
| `DESCONHECIDO` | `erro_transitorio`, motivo `página não reconhecida` | Não |
| Todos os graus responderam `NAO_ENCONTRADO` | `sem_dados`, com grau indeterminado | Fim do laço |
| `EsajIndisponivelError` | Não é capturada e propaga | Interrompe |

`NAO_ENCONTRADO` aparece duas vezes com desfechos opostos, porque a mesma resposta do portal significa coisas diferentes conforme a procedência da navegação, que a variável `veio_de_selecao` carrega.

## Alternativas Consideradas

| Alternativa | Motivo da rejeição |
|-------------|--------------------|
| Tratar qualquer falha no 1º grau como "não está aqui" | É o cenário do Wi-Fi, em que o processo é encontrado no 2º grau e gravado com o grau errado, contaminando o grafo em silêncio. |
| Gravar `sem_dados` quando a seleção não é resolvível | A tela de seleção prova que o processo existe, e `sem_dados` é terminal, o que trocaria falha recuperável por afirmação falsa e permanente. |
| Manter o `continue` no `NAO_ENCONTRADO` após seleção resolvida | Seria coerente com a letra da regra e contrário ao seu fundamento, porque a seleção já provou que o processo existe neste grau. |
| Zerar o grau nos registros de segredo de justiça | O grau não é dado sigiloso, já que foi o portal que respondeu naquele grau, e zerá-lo perderia informação verdadeira e desequilibraria o grafo. |
| Deixar o coletor gravar no banco | Obrigaria o `SqliteStore` a ser thread-safe, com lock ou thread escritora dedicada, com mais código e mais risco. |
| Usar exceções para os desfechos (`ProcessoNaoEncontrado`, `ProcessoSigiloso`) | Seria fluxo de controle por exceção para casos esperados, quando a tupla nomeada expressa os quatro desfechos sem custo nem ambiguidade. |
| Capturar `EsajError` (a base) também na busca e no detalhe | Não mudaria o comportamento hoje, mas alargaria a captura para qualquer erro futuro derivado da base, enquanto nas movimentações a base é capturada de propósito, porque é o coletor que a levanta. |
| Só o clique em "Exibir movimentações" | Traz as 5 mais recentes (testado em 2026-09-21) e deixa de fora a de origem, usada pelo vínculo. |
| Movimentações do DataJud (API pública do CNJ) | Testado em 2026-09-21, teve 23 de 890 descrições idênticas (códigos TPU, não o texto do e-SAJ), datas divergentes num processo e 2 de 7 listas ausentes. |
| Parar a paginação quando o botão "Mais" sumir | Na última página o link vira "Recolher" e continua lá, e a paginação nunca terminaria. |
| Gravar as páginas obtidas até a falha | A lista parcial é indistinguível da completa e fica sem as mais antigas, onde está a movimentação de origem. |
| Validar a capa com um booleano `dados_ok` (AND de quatro condições) | Era o modelo anterior, em que a quebra de um seletor específico passava e o processo era gravado sem autores nem réus, invisível numa base grande. |
| Aceitar a capa sem partes por precaução, para não perder processos | Trocaria retrabalho por dado incompleto gravado em silêncio, e o teto de tentativas resolve o falso positivo sem abrir mão da verificação. |
| Conferir a identidade só quando a escolha veio de palpite | `DIVERGE` acontece também na busca direta (redirecionamentos, códigos reaproveitados), então a conferência é sempre feita e o que varia é a resposta ao `INDETERMINADO`. |
| Deixar a segunda tela de seleção cair no ramo de `DESCONHECIDO` | O tratamento seria o mesmo, mas o motivo diria "página não reconhecida" para uma página reconhecida, num relatório lido por gente. |
| Gravar o grau tentado numa coluna dos registros de erro | A coluna `grau` significa grau observado no resto do banco, e uma contagem por instância somaria o que se sabe com o que só se tentou saber. |
| Manter o default `grau=GRAU_INDETERMINADO` em `_erro` | Nunca era usado, e um default num parâmetro que só serve ao diagnóstico convida a omiti-lo, enquanto obrigatório a omissão vira `TypeError` imediato. |
| `PARSER_POR_GRAU` escrito à mão | `{1: ParserSegundoGrau}` é um dicionário válido, nada falha e o parser errado devolve campos plausíveis com `juiz: None`. |
| Manter o vocabulário de status declarado aqui | Eram três cópias que nada impedia de divergir, e a divergência era silenciosa, porque o valor não reconhecido caía no `else` da projeção e virava "erro persistente". |
| Mover o vocabulário para o `sqlite_store` | Faria uma função que não conhece o banco importar da camada de persistência, enquanto o módulo folha `src/status.py` serve os dois lados. |

## Limitações Conhecidas

- **`_capa_suspeita` reprova capas legítimas sem partes,** e o custo assumido é o processo ser tentado até o teto antes de ir para revisão manual, com cinco coletas gastas num caso que nunca vai passar.
- **O motivo do erro é string livre,** e agrupar falhas por causa exige ler a string, porque não há código de erro estruturado.
- **A página é classificada duas vezes quando há tela de seleção,** que é o custo de não confiar no que a seleção prometeu.
- **O `bruto` só existe para `coletado`.** `segredo_justica` e `sem_dados` voltam com `bruto=None`, e é por isso que o menu grava o vínculo padrão `INDEFINIDO` nesses casos.
- **Os motivos de `DESCONHECIDO` não se distinguem.** Layout novo, bloqueio, captcha e manutenção produzem o mesmo texto, e diagnosticar depende do HTML salvo pelo [`spike_seletores`](../../scripts/spike_seletores.md).
- **Processo sem nenhuma movimentação não foi observado no layout novo.** Se a 1ª página vier sem tabela, o processo gasta as tentativas e vai para revisão manual com o motivo "resposta de movimentações não reconhecida".
- **Uma falha na página N descarta as N−1 já obtidas,** retrabalho aceito em troca de nunca gravar lista parcial.
- **O custo cresce com o processo,** a cerca de 1 requisição a cada 5 movimentações, e um processo de 605 levou 123 requisições (10 s, com os "Mais" fora da cadência).

## Exemplo de Uso

```python
from src.scrapers.coletor import coletar_um
from src.scrapers.esaj_client import EsajClient
from src.scrapers.numero_processo import NumeroProcesso

r = coletar_um(NumeroProcesso("10008582420228260396"), EsajClient())
# ResultadoColeta(status='coletado', grau=1, bruto={...}, motivo=None)
```

Na coleta real, `coletar_um` roda nas threads do pool de `executar_coleta` (`scripts/menu.py`), e a thread principal grava o resultado, mandando `erro_transitorio` para `registrar_erro` e os demais status para `registrar_resultado`.

## Testes e Validação

Não há suíte automatizada. O [`spike_seletores`](../../scripts/spike_seletores.md) exercita as mesmas peças e importa daqui o `PARSER_POR_GRAU`, mas não chama `coletar_um`, porque consulta sempre os dois graus, o oposto do roteamento deste módulo. É o módulo com a melhor relação entre risco e facilidade de teste, já que `coletar_um` aceita um `client` dublê que devolve HTMLs de `data/spike/`, sem rede.

Foi assim que a paginação foi conferida em 2026-09-21, com um dublê em que 3 páginas saíram na ordem e sem a linha do cursor e em que recusa na 1ª e na 3ª página, resposta irreconhecível e cursor repetido viraram `erro_transitorio`. Ao vivo, as contagens bateram com a paginação manual (54, 35, 52 e 605).

Em 2026-10-09 a via de requisitórios foi conferida ao vivo, e `0023593-13.2023.8.26.0500` saiu `coletado` no grau 1 com 20 movimentações, uma seleção que abre página de senha saiu `segredo_justica` e um número `0500` inexistente, `sem_dados`. Em 2026-10-26 foi a vez do Colégio Recursal, com 5 processos `9xxx` (`9000`, `9006`, `9007`, `9013`, `9061`) saindo `coletado` no grau 2, com 27 a 52 movimentações, inclusive o `9000`, que passa pela tela de seleção e abre pelo código, e um `9xxx` inexistente saindo `sem_dados` com uma requisição. Na mesma execução, `0396`, `0000` e `0500` repetiram as contagens anteriores (54, 35 e 20). As 11 invariantes estão no [backlog de testes](../../backlog_testes.md).

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-08-10 | @alexandrehiero | Criação e testes iniciais |
| 2026-08-10 | @alexandrehiero | Status importado de `src/status.py`; `PARSER_POR_GRAU` derivado do atributo `GRAU`; motivo próprio para a segunda tela de seleção; `NAO_ENCONTRADO` após seleção resolvida vira `erro_transitorio` |
| 2026-08-10 | @alexandrehiero | `_erro` passa a exigir o `grau`; docstring registra por que o grau tentado não vira coluna |
| 2026-09-04 | @alexandrehiero | Reescrita enxuta (≤150 linhas): narrativa das 12 decisões virou lista de tópicos; código copiado removido; invariantes migradas para o backlog de testes |
| 2026-09-21 | @alexandrehiero | Layout novo do e-SAJ: `_exibir_movimentacoes` clica em "Exibir" e "Mais" até o fim; qualquer falha devolve o processo inteiro como `erro_transitorio` |
| 2026-10-09 | @alexandrehiero | Origem `0500` (DEPRE) pela Consulta de Requisitórios: `abrir_detalhe` recebe o `np`; máquina de estados inalterada |
| 2026-10-26 | @alexandrehiero | Origem `9xxx` (Colégio Recursal) no `cposgcr`: `_exibir_movimentacoes` e `carregar_movimentacoes` recebem o `np`; máquina de estados inalterada |
| 2026-11-30 | @alexandrehiero | Texto revisado no padrão sem travessão, máquina de estados sem travessão nas células e exemplo sem código copiado do menu |
