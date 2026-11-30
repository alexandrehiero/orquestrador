# Spike de seletores – `scripts/spike_seletores.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-08-10                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Dependências principais | `beautifulsoup4` e os módulos de `src/scrapers/` |

## Contexto e Motivação

Um scraper depende de suposições sobre um HTML que ninguém do projeto controla. Vários seletores nasceram da inspeção visual das telas, e o próprio código registra os que ainda não foram confirmados, como a advertência de [`parser_segundo_grau`](../src/scrapers/parser_segundo_grau.md) de que é preciso *"confirmar num agravo real antes da coleta em massa"*.

Descobrir um seletor errado **durante** uma coleta de semanas custa duas vezes, porque gasta requisições contra um portal público e produz registros que precisarão ser refeitos. Este script antecipa a descoberta, e as suas três características são decisões, e não conveniências. Ele **não grava no banco**, para poder rodar sobre um projeto em produção sem contaminá-lo, **consulta os dois graus**, o oposto do que a coleta faz, e **salva o HTML**, o que transforma um diagnóstico pontual em fixture reutilizável.

## Decisões de Pipeline

- **O spike consulta sempre os dois graus, ao contrário da coleta.** O [`coletor`](../src/scrapers/coletor.md) para no primeiro grau que responde, e essa é a regra central do projeto, mas aqui o objetivo não é decidir onde o processo está, e sim comparar como as duas instâncias respondem ao mesmo número, que é a informação que a coleta descarta por construção. Diagnosticar o parser de 2º grau exige ver a capa de 2º grau mesmo quando o processo também existe no 1º, e o custo assumido é de dois slots do `Pacer` por número.
- **O roteamento de grau para parser é importado, e não redeclarado,** porque o valor do diagnóstico depende de exercitar o mesmo código da produção. Uma cópia local poderia divergir sem que nada acusasse, e o relatório passaria a descrever um pipeline que não existe.
- **O spike não grava no banco.** Nenhum `SqliteStore` é importado, então ele pode rodar a qualquer momento, inclusive durante uma coleta em andamento, e a única escrita é o HTML em `data/spike/`.
- **O HTML salvo é o subproduto mais valioso.** O nome do arquivo codifica número e grau, o que faz do diretório um conjunto de casos nomeados, e como `page_state` e os parsers são funções puras sobre string, esses arquivos são **fixtures prontas**, com as quais um teste do classificador não precisa de rede.
- **Cada relatório responde a uma pergunta em aberto.** Os relatórios de situação e de distribuição não imprimem só o que o parser extraiu, e sim **por que** ele extraiu ou deixou de extrair, e quando nenhum seletor responde o script procura o texto no documento e mostra em qual elemento ele está. É a diferença entre saber que há um problema e saber como corrigi-lo.
- **As listas auditadas são importadas do parser, e não copiadas.** `SELETORES_SITUACAO` e `ROTULOS_DISTRIBUICAO` vêm de `parser_base`, para que o relatório descreva a lista que a coleta realmente usa.
- **O relatório de seleção mostra a decisão, e não só os dados.** Além de listar os rádios encontrados, ele imprime **qual** o resolvedor escolheu, se o número foi conferido e por qual critério, que é o caminho que o pipeline anterior errava em silêncio.
- **O `except Exception` amplo é correto aqui.** O [`esaj_client`](../src/scrapers/esaj_client.md) restringe o dele justamente para que um bug não vire falha de rede disfarçada, mas no spike um `AttributeError` num número não pode impedir o diagnóstico dos demais. O erro é impresso com `!r`, preservando o tipo, e assim é relatado em vez de engolido, porque **a diferença está no propósito, e não no estilo**.

## Como Executar

```bash
uv run python scripts/spike_seletores.py 0000001-58.2013.8.26.0477   # números específicos
uv run python scripts/spike_seletores.py teste1                      # a lista de um projeto
uv run python scripts/spike_seletores.py teste1 > data/spike/relatorio.txt
```

Os argumentos são separados **pela forma, e não pela posição**. Todo argumento com exatamente 20 dígitos é tratado como número de processo, e o resto como nome de projeto, o que permite misturar as duas formas sem flags.

## Principais Parâmetros (constantes no código)

| Constante | Valor | Descrição |
|-----------|-------|-------------|
| `DIR_ENTRADA` | `data/entrada` | Listas por projeto, a mesma pasta usada pelo [`menu`](menu.md) |
| `SAIDA_HTML` | `data/spike` | HTMLs salvos como `<20 dígitos>_g<grau>.html`, ignorados pelo Git |
| `PARSER_POR_GRAU` | importado de `src.scrapers.coletor` | Roteamento de grau para parser, compartilhado com a coleta real |
| `SELETORES_SITUACAO` | importado de `src.scrapers.parser_base` | Lista auditada pelo relatório de situação |
| `ROTULOS_DISTRIBUICAO` | importado de `src.scrapers.parser_base` | Rótulos auditados pelo relatório de distribuição |

O `EsajClient` é criado sem argumentos e usa os padrões, isto é, cadência de 1,1 a 1,6 s, 3 tentativas e circuito aberto em 20 falhas consecutivas. Como o spike tem uma só thread, o cliente monta o próprio `Pacer` e o próprio `MonitorFalhas`.

## Logs e Monitoramento

O script usa `print()` direto, já que não há barra de progresso e portanto nenhuma razão para `tqdm.write`. **A saída é o produto**, e cada bloco é um relatório legível, delimitado por uma régua e pelo número do processo. Os prefixos entre colchetes marcam a seção, no espírito do [guia de logging](../guias/logging_padrao.md), e são `[identidade]`, `[situacao]`, `[data_distribuicao]`, `[seleção]` e `[parse]`.

O fechamento imprime `client.estatisticas()`, o que permite conferir requisições e falhas contra o número de processos diagnosticados. Não há arquivo de log, então para preservar um diagnóstico basta redirecionar a saída, e os HTMLs ficam salvos automaticamente.

## Falhas Conhecidas e Workarounds

- **O arquivo do projeto não existe.** O script mostra uma mensagem explícita com o caminho procurado, em vez de levantar exceção.
- **Um número da lista tem formato inválido.** `NumeroProcesso.tentar` devolve `None`, e o script relata e segue. Ao contrário do menu, o spike **não** valida DV nem tribunal, porque diagnostica o que for pedido.
- **Erro inesperado num número.** O erro é capturado e impresso com o tipo preservado, e os demais números continuam.
- **Processo sigiloso ou inexistente no grau consultado.** O script imprime só o estado, porque não há capa a diagnosticar.
- **O e-SAJ está fora do ar.** `EsajError` é capturada por grau e o script segue, mas se o circuito abrir, `EsajIndisponivelError`, que **não** é `EsajError`, cai no `except Exception` do laço principal e encerra o diagnóstico daquele número.
- **O projeto padrão é `processos`, que não existe no repositório,** já que o projeto de exemplo é `teste1.txt`, fora do Git como toda a pasta `data/`. Além disso, a docstring do módulo ainda documenta a forma antiga enquanto a de `main()` descreve a nova, o que é benigno, mas faz o arquivo dizer duas coisas sobre si mesmo, como registra o [backlog §5](../backlog.md).
- **No layout novo do e-SAJ (set/2026), `[parse]` mostra 0 movimentações.** O clique em "Exibir movimentações" fica em `coletar_um`, que o spike não chama, e a capa sozinha só traz o botão, então para conferir as movimentações é preciso usar a coleta, como registra o [backlog §5](../backlog.md).
- **Um nome de projeto com 20 dígitos seria lido como número.** `coleta_20240101_20241231_v2` cairia na lista de números, o que é improvável e fica visível na hora, mas a heurística não tem escape explícito, como registra o [backlog §5](../backlog.md).

## Decisões Futuras

- [x] Exercitar o fallback `_PADRAO_SECAO_1A` do `cposg`, feito em 2026-10-26. O atalho por `id` saiu do portal, e a varredura de seção achou o número em todas as capas reais do TJ e do Colégio Recursal que o têm, como mostra o [`parser_segundo_grau`](../src/scrapers/parser_segundo_grau.md).
- [ ] Converter os HTMLs de `data/spike/` em fixtures versionadas para uma suíte de `page_state` e dos parsers.
- [ ] Criar um modo que leia HTML já salvo em vez de consultar a rede, para reexecutar o diagnóstico depois de mudar um seletor sem gastar requisição.
- [ ] Gerar o relatório também em JSON, para comparar duas execuções e detectar regressão de seletor.

## Relação com Outros Artefatos

| Módulo | Usado para |
|---|---|
| [`coletor`](../src/scrapers/coletor.md) | `PARSER_POR_GRAU`, o mesmo roteamento da coleta real |
| [`esaj_client`](../src/scrapers/esaj_client.md) | `EsajClient` com os padrões e `estatisticas()` no fechamento |
| [`exceptions`](../src/scrapers/exceptions.md) | `EsajError` capturada por grau |
| [`numero_processo`](../src/scrapers/numero_processo.md) | `tentar`, o relatório de `origem`, `dv_valido`, `graus_a_tentar`, `requisitorio` e `colegio_recursal`, e `instancia(grau)` no título de cada grau |
| [`page_state`](../src/scrapers/page_state.md) | `ClassificadorPagina`, `escolher_na_selecao` e `verificar_identidade` |
| [`parser_base`](../src/scrapers/parser_base.md) | `SELETORES_SITUACAO` e `ROTULOS_DISTRIBUICAO`, auditados nos relatórios |

O spike não importa nada de `store/`, `transformers/` nem `aggregators/`, porque termina onde a coleta começaria a persistir, e compartilha com o [`menu`](menu.md) a convenção de projeto, mas nenhum estado.

**O spike não exercita `coletar_um`.** As peças da camada de scraping são diagnosticadas isoladamente, mas a máquina de estados que as encadeia continua sem cobertura de nenhuma espécie, o que é o item de maior risco no [backlog de testes](../backlog_testes.md), e o spike, apesar de ser a ferramenta mais próxima, deliberadamente não o cobre.

## Lições Aprendidas

- **Importar o roteamento em vez de recriá-lo é o que dá validade ao diagnóstico,** porque um spike que exercita um caminho parecido com o de produção informa sobre um pipeline que não existe.
- **Salvar o HTML transformou uma ferramenta descartável em ativo permanente.** Os arquivos de `data/spike/` são a base de qualquer suíte futura e vieram de graça, como subproduto.
- **Relatar o motivo da ausência vale mais que relatar a ausência.** Mostrar em que elemento o texto "Extinto" aparece é o que permite corrigir a lista, enquanto um `None` só informa que há um problema.
- **Uma ferramenta de diagnóstico tem regras diferentes das de produção,** e consultar os dois graus, contrariando a regra central, é o que torna o spike útil, já que a informação que a coleta descarta por segurança é exatamente a que o diagnóstico precisa.

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-08-11 | @alexandrehiero | Criação |
| 2026-09-04 | @alexandrehiero | Reescrita enxuta (≤150 linhas): narrativa das 8 decisões virou lista de tópicos; código copiado removido; "Pontos em aberto" migrou para o backlog |
| 2026-09-21 | @alexandrehiero | Cadência padrão 1,1–1,6 s; limitação do layout novo: o spike não clica em "Exibir movimentações" |
| 2026-10-09 | @alexandrehiero | Cabeçalho do diagnóstico informa `requisitório`; número de origem `0500` é consultado pela Consulta de Requisitórios, por `client.buscar` |
| 2026-10-26 | @alexandrehiero | Cabeçalho informa `colégio recursal` e cada grau mostra a instância consultada; número de origem `9xxx` tem o grau 2 consultado no `cposgcr`; fallback `_PADRAO_SECAO_1A` dado como exercitado |
| 2026-11-30 | @alexandrehiero | Texto revisado no padrão sem travessão, com as duas últimas lições unidas numa só |
