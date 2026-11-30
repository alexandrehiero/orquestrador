# Estado da página e identidade – `src/scrapers/page_state.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-08-10                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Dependências principais | `beautifulsoup4`, `re`, `unicodedata` |

## Contexto e Motivação

O [`EsajClient`](esaj_client.md) devolve HTML e nada mais, porque o e-SAJ responde HTTP 200 para "encontrei", "não existe" e "é sigiloso" indistintamente, e é este módulo que converte o texto em significado.

Ele carrega, porém, uma responsabilidade maior que classificar páginas, que é **conferir se a página aberta é a do processo pedido**. Um erro de rede aparece no log e um seletor quebrado produz campos vazios, mas entrar no processo errado gera um registro perfeito, com classe, partes e movimentações válidas, todas do processo errado e arquivadas sob o número pedido. O relacionamento é montado em cima disso, e numa base de centenas de milhares de linhas esse erro é invisível, por isso este módulo existe para torná-lo impossível.

## Decisões de Arquitetura

- **Há cinco estados explícitos em `EstadoPagina`, incluindo `DESCONHECIDO`.** É o estado que dá ao coletor a opção de não gravar, enquanto a alternativa comum, tratar "não reconheci" como "capa vazia", grava um registro sem dados como se fosse resultado legítimo. Layout novo, manutenção, bloqueio e captcha caem todos aqui e voltam para a fila.
- **A ordem da classificação é parte da lógica,** porque os testes não são mutuamente exclusivos e uma página pode satisfazer mais de um. `classificar` testa primeiro "não encontrado" e "seleção", depois segredo, que só vale sem dados de capa, e a capa por último.
- **`_e_segredo` exige a "senha do processo" e a ausência de capa.** O detector óbvio, procurar um campo de senha, classificaria toda página como sigilosa, porque o formulário "Identificar-se" está em todas, e a conjunção cobre também a capa normal em que o aviso se refere a um documento específico.
- **Detector e resolvedor leem os mesmos seletores, em `_SELETORES_LINK_SELECAO`.** Antes o detector conhecia só `a.linkProcesso` e o resolvedor tinha um fallback a mais, e como o resolvedor só roda depois de o detector aprovar, uma página que usasse apenas a segunda forma nunca chegava a ele e caía em `DESCONHECIDO`. O erro de fundo era dois lugares responderem "o que é um link de seleção?" com listas diferentes.
- **`escolher_na_selecao` concatena os dois seletores, em vez de usar `or`.** `select(A) or select(B)` supõe que "existe link do tipo A" equivale a "o número está em algum link do tipo A", e se A existisse sem casar o número B nunca seria consultado, degradando em silêncio para o palpite do primeiro rádio. A ordem dos seletores continua sendo a de preferência, porque o laço percorre a lista concatenada.
- **`_e_selecao` recua diante de uma capa.** A capa de um processo com incidentes exibe links iguais aos de uma tela de seleção, e sem a guarda os dados do incidente seriam gravados sob o número do principal. A guarda usa o mesmo critério de `_e_capa` (tabela de partes ou movimentações, ou `#numeroProcesso`), o que torna as duas classificações mutuamente exclusivas por construção, não pela ordem dos testes.
- **As frases de "não encontrado" falham para o lado seguro.** `_FRASES_NAO_ENCONTRADO` dispara duas ações irreversíveis, gravar `sem_dados` e avançar de grau, e uma mudança de redação degrada para `DESCONHECIDO` e daí para `erro_transitorio`, que volta à fila, de modo que **o modo de falha é ruído, nunca dado errado**. Inferir "não encontrado" pela ausência de capa inverteria isso, e toda quebra de seletor viraria "este processo não existe".
- **`verificar_identidade` devolve três valores, não um booleano.** `DIVERGE` é evidência positiva de erro, porque a página traz números e nenhum é o pedido, e leva sempre a abortar. `INDETERMINADO` é ausência de evidência, que pode ser layout diferente ou seletor desatualizado, e o [`coletor`](coletor.md) combina esse valor com a procedência da navegação e só rejeita quando a chegada à página também foi incerta.
- **A comparação é de pertinência a um conjunto, não de igualdade de string,** porque em incidentes o número vem dentro da classe, entre parênteses (`'Cumprimento de Sentença ... (0000010-31...)'`), e não isolado em `#numeroProcesso`.
- **`escolher_na_selecao` nunca chuta em silêncio.** O código antigo pegava `radios[0]` supondo que o principal é a primeira opção, e quando não era os dados do incidente iam para o número do principal, enquanto hoje a degradação é declarada no campo `verificada` de `EscolhaSelecao`.
- **`cnjs_no_texto` devolve um `set`,** porque deduplica de graça e toda pergunta feita sobre o resultado é de pertinência.
- **O texto é normalizado uma vez no construtor,** em minúsculas, sem acento e com espaços colapsados, o que permite escrever as frases de busca sem acento e casar com qualquer grafia ou espaçamento. A máscara `_MASCARA_CNJ` aceita `-` ou `.` após o sequencial, porque números antigos usam ponto.

### A degradação de `escolher_na_selecao`, do mais seguro ao menos

| Passo | Critério | `verificada` | `motivo` |
|---|---|---|---|
| 1 | Link cujo texto contém o número exato | `True` | `"link com número exato"` |
| 2 | Rádio cuja **linha** (`<tr>`) contém o número exato | `True` | `"rádio com número exato"` |
| 3 | Primeiro rádio disponível | `False` | `"PALPITE: primeiro rádio; número não conferido na modal"` |
| Fim | Nada resolvível | `False` | `"nenhuma opção resolvível na seleção"` |

O passo 3 continua existindo, mas se declara palpite, e quem chama fica obrigado a tratá-lo como tal. A última linha devolve `destino=None`, que o coletor converte em `erro_transitorio`, nunca em `sem_dados`.

## Alternativas Consideradas

| Alternativa | Motivo da rejeição |
|-------------|--------------------|
| Confiar que abrir o link da seleção leva ao processo certo | Quando não leva, o resultado é um registro completo e válido do processo errado, sob o número pedido, e nenhuma etapa posterior detecta. |
| `verificar_identidade` devolvendo booleano | Colapsaria `DIVERGE` (evidência de erro) e `INDETERMINADO` (ausência de evidência), que exigem respostas diferentes. |
| Comparar o número por igualdade com `#numeroProcesso` | Em incidentes o número vem dentro da classe, entre parênteses, e a busca precisa ser por pertinência num conjunto de CNJs extraídos. |
| `radios[0]` como escolha padrão silenciosa (pipeline anterior) | Supõe que o processo principal é a primeira opção, e quando não é grava o incidente sob o número do principal. |
| Remover o passo 3 (palpite) e falhar sempre | Perderia processos recuperáveis, e por isso o palpite fica, marcado, com a decisão transferida para a conferência de identidade da página aberta. |
| Detectar segredo por `input[type="password"]` | O formulário "Identificar-se" existe em toda página do portal e marcaria a base inteira como sigilosa. |
| Detectar seleção antes de checar dados de capa | A capa lista incidentes com links parecidos com os da seleção, e uma capa legítima cairia no caminho do palpite. |
| Detector e resolvedor com listas próprias de seletores | O resolvedor só roda depois de o detector aprovar, então um seletor que só ele conhecesse era código inalcançável e a página caía em `DESCONHECIDO`. |
| `select(A) or select(B)` para os links da seleção | O `or` confunde "existe link do tipo A" com "o número está em algum link do tipo A", e a escolha degradava para o palpite do primeiro rádio. |
| Inferir "não encontrado" pela ausência de dados de capa | Toda quebra de seletor viraria `sem_dados`, que é terminal e autoriza avançar de grau, falhando para o lado errado. |
| Não ter estado `DESCONHECIDO`, tratando o resto como capa vazia | Gravaria registro vazio como resultado legítimo, em vez de devolver o caso à fila. |
| `cnjs_no_texto` devolvendo `list` | Exigiria dedup manual, e todas as perguntas sobre o resultado são de pertinência. |

## Limitações Conhecidas

- **`_FRASES_NAO_ENCONTRADO` é uma lista fechada de três frases.** Se a redação mudar, todo processo inexistente vira `DESCONHECIDO`, depois `erro_transitorio` e por fim `erro_persistente`, e a base não fica errada, mas a fila de falhas cresce sem explicação óbvia, o que faz desta lista o primeiro lugar a olhar se a taxa de `erro_persistente` disparar.
- **A invariante de identidade admite uma exceção deliberada.** Na busca direta o coletor assume `verificada = True`, então uma capa `INDETERMINADO` é gravada, porque quem resolveu o número foi o próprio portal. O risco residual fica confinado a páginas em que nenhum dos três seletores produz um CNJ, o mesmo sintoma que faria os seletores de capa falharem.
- **`verificar_identidade` só olha três seletores** (`_SELETORES_IDENTIDADE`), e uma capa com layout diferente devolve `INDETERMINADO` mesmo exibindo o número em outro lugar. A busca não é feita no texto inteiro de propósito, porque as movimentações citam números de outros processos e uma varredura global encontraria o alvo em páginas que não são dele.
- **A classificação lê o texto completo da página,** um custo pago uma vez por página, e o coletor classifica duas vezes quando passa pela tela de seleção.
- **Bloqueio, captcha, manutenção e layout novo não se distinguem.** Os quatro caem em `DESCONHECIDO`, com motivo genérico, e diagnosticar exige olhar o HTML salvo pelo spike.
- **`_e_capa` aceita `#numeroProcesso` sozinho.** Uma página com o número e nenhuma tabela é classificada como `DADOS_CAPA` e segue para o parser, e a rede de segurança fica na etapa seguinte. Ver [backlog §2](../../backlog.md).
- **`_tem_dados_capa` ainda procura `#tabelaTodasMovimentacoes`,** que no layout novo não está na capa, então a classificação depende das tabelas de partes. Ver [backlog §2](../../backlog.md).

## Exemplo de Uso

```python
from src.scrapers.page_state import (
    ClassificadorPagina, EstadoPagina, Identidade,
    escolher_na_selecao, verificar_identidade,
)

estado = ClassificadorPagina(html).classificar()      # 'DADOS_CAPA' | 'LISTA_SELECAO' | ...

if estado == EstadoPagina.LISTA_SELECAO:
    escolha = escolher_na_selecao(html, np)           # np é um NumeroProcesso
    # EscolhaSelecao(destino='1H000AX8O0000', verificada=True, motivo='rádio com número exato')

if estado == EstadoPagina.DADOS_CAPA:
    identidade, achados = verificar_identidade(html, np)
    if identidade == Identidade.DIVERGE:              # a página traz CNJs, nenhum é o alvo
        ...                                           # não gravar, e `achados` vai no motivo
```

## Testes e Validação

Não há suíte automatizada. A validação em uso é o [`spike_seletores`](../../scripts/spike_seletores.md), que salva o HTML recebido em `data/spike/`, imprime o estado classificado e detalha a escolha, a identidade e os CNJs encontrados, e o `scripts/checar_offline.py`, que reprocessa esses HTMLs sem nenhuma requisição. **Este é o candidato mais forte do projeto a testes automatizados,** porque o spike já produz os fixtures e todas as funções daqui são puras sobre string. As 5 invariantes estão no [backlog de testes](../../backlog_testes.md).

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-08-10 | @alexandrehiero | Criação e testes iniciais |
| 2026-08-10 | @alexandrehiero | Seletores de seleção compartilhados entre detector e resolvedor; `#numeroProcesso` na guarda de capa de `_e_selecao`; `or` trocado por concatenação em `escolher_na_selecao` |
| 2026-09-04 | @alexandrehiero | Reescrita enxuta (≤150 linhas): narrativa das 11 decisões virou lista de tópicos; código copiado removido; invariantes migradas para o backlog de testes |
| 2026-11-30 | @alexandrehiero | Texto revisado no padrão sem travessão, com o `checar_offline` na validação e o seletor de movimentações do layout antigo em `_tem_dados_capa` |
