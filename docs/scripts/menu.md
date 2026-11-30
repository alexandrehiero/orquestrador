# Orquestrador interativo – `scripts/menu.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-08-10                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Dependências principais | `tqdm`, `concurrent.futures` e todos os módulos de `src/` |

## Contexto e Motivação

Este é o ponto de entrada da coleta. Os módulos de `src/` só fazem alguma coisa quando este script os encadeia, e o encadeamento foi pensado para quem vai operar uma coleta de dias sem ter escrito o código.

**Um projeto é uma lista, um banco e uma pasta de saída,** todos derivados do nome passado na linha de comando. Assim um pesquisador pode ter uma coleta do IAMSPE em andamento e começar outra, da PGE, sem que a segunda toque na primeira, mesmo que as listas compartilhem processos.

**O banco é a fonte da verdade, e os `.txt` são visões regeneradas a cada execução.** O modelo comum em scripts de coleta, em que o operador edita o arquivo de pendências e roda de novo, deixa com ele a tarefa de manter coerente um estado de milhares de linhas. Aqui os `.txt` são só saída, e apagar `falhas_pendentes.txt` não perde nada.

## Decisões de Pipeline

| Opção | O que faz | Rede |
|---|---|---|
| 1 | Coleta os números de `data/entrada/<projeto>.txt`, pulando o que já tem desfecho | Sim |
| 2 | Recoleta apenas os `erro_transitorio` | Sim |
| 3 | Coleta os órfãos listados em `orfaos.txt` | Sim |
| 4 | Reprojeta vínculos, exporta o JSONL e recalcula os órfãos | **Não** |
| 5 | Reabre, uma vez por banco, e recoleta os sem dado do Colégio Recursal (`9xxx`) e do DEPRE (`0500`) | Sim |
| 6 | Recoleta a base inteira numa rodada retomável, em que falha ou resposta pior mantém o registro anterior | Sim |
| 0 | Sai, fechando o banco | Não |

- **O fluxo é 1, 4, 3 e 4 de novo, e a instrução está dentro do próprio menu,** onde o operador a vê a cada iteração. A opção 4 aparece duas vezes porque exporta a base **e** recalcula os órfãos, então a primeira execução descobre os pais citados e nunca coletados, a 3 os coleta e a segunda 4 os incorpora ao grafo. O ciclo **converge** pelo critério de [`sqlite_store.orfaos`](../src/store/sqlite_store.md).
- **A reprojeção vem antes do export,** porque `orfaos()` e o mapa de filhos são calculados a partir das colunas de vínculo. Exportar antes produziria um JSONL coerente com a regra **antiga**, e só a execução seguinte o corrigiria, sem nada indicar a defasagem.
- **A reprojeção é guardada por versão de regra,** já que sem a guarda toda opção 4 releria o `bruto` da base inteira, que é o grosso do banco, mesmo sem mudança nenhuma.
- **Os workers fazem rede e parse, e a thread principal grava.** Como `coletar_um` é uma função pura que devolve um `ResultadoColeta`, os workers nunca tocam o banco, e o [`SqliteStore`](../src/store/sqlite_store.md) pode ser um objeto comum, sem lock nem thread escritora.
- **A submissão é limitada a `WORKERS * 2` tarefas em voo,** porque o `ThreadPoolExecutor` enfileira todo `submit`, e com 250 mil números a fila de futures estouraria a memória antes de a primeira requisição sair.
- **Mais workers não aceleram a coleta, e o código diz isso no ponto da tentação.** O `Pacer` e o `MonitorFalhas` são criados uma vez e compartilhados, então o teto continua em uma requisição a cada 1,1 a 1,6 s, o padrão do `Pacer`, que o cabeçalho do menu lê em vez de repetir. Só os "Mais" das movimentações ficam fora dele, como explica o [`esaj_client`](../src/scrapers/esaj_client.md), e os workers apenas evitam que um pico de latência deixe a fila ociosa. A fábrica de clientes só é construída quando a opção precisa de rede, e a opção 4 nunca cria cliente.
- **Há duas formas de parar, e nenhuma deixa registro pela metade.** O disjuntor (`EsajIndisponivelError`) para a submissão de trabalho novo e drena o que já está em execução, gravando cada resultado, porque cada um custou uma requisição a um portal público. O `Ctrl+C` encerra o laço na hora, cancela o que não começou e descarta os resultados ainda em voo, no máximo `WORKERS * 2`, que a próxima execução refaz.
- **Sem bruto, o vínculo é `indefinido`, e não `sem_vinculo`,** porque afirmar que não há pai exige ter olhado a capa, e em segredo de justiça ela foi negada. É a mesma disciplina que separa `sem_dados` de `erro_transitorio`.
- **A escrita também é atômica nos `.txt`.** Os arquivos são regeneráveis, mas um truncado é pior que um ausente, já que a opção 2 leria uma fila incompleta sem nenhum sinal.
- **A opção 5 conserta bases coletadas antes das rotas novas.** Antes do `cposgcr`, um número `9xxx` recebia "não existe" no `cpopg` e no `cposg` e virava `sem_dados`, resultado **final** que nenhuma opção voltava a tentar, e antes da Consulta de Requisitórios um `0500` recebia "sem acesso" até estourar o teto e parar em `revisao_manual.txt`. A opção 5 devolve esses registros à fila da opção 2 com as tentativas zeradas (`store.reabrir`) e recoleta os pendentes dessas origens, com o mesmo teto, os mesmos arquivos de falha e um relatório `relatorio_rotas_novas_<data>.txt`.
    - **A reabertura acontece uma vez por banco e por rota,** em `reabrir_rotas_novas`, que o [`preparar_base_final`](preparar_base_final.md) também chama no banco `faltantes_<ano>`, e a rota reaberta é registrada em `meta` (`rotas_reabertas`). Depois disso, um `sem_dados` dessas origens veio da rota certa e é legítimo, e reabrir de novo zeraria também as tentativas de quem falha de verdade, de modo que a fila nunca esvaziaria. As execuções seguintes só recoletam os pendentes, e uma rota nova acrescentada a `ROTAS_NOVAS` é a única reaberta na vez seguinte.
    - **A opção reabre antes de coletar, em vez de coletar direto,** para que uma interrupção deixe o resto na fila normal, visível em `falhas_pendentes.txt` e retomável pela 2 ou pela 5. Enquanto pendentes, esses números saem da base final, porque `erro_transitorio` não é exportado, e esse é o estado honesto, já que o `sem_dados` anterior era falso.
- **A opção 6 renova a base sem nunca piorá-la.** A rodada é uma fila no banco (tabela `atualizacao` do [`sqlite_store`](../src/store/sqlite_store.md)) com **todos** os números do banco, da lista e dos órfãos. Interromper e rodar a 6 de novo continua de onde parou, e uma rodada nova só começa quando a anterior não tem pendentes, com confirmação e a oferta de um backup do banco (`store.backup`).
    - **A falha não toca o registro.** Na coleta normal, a falha é gravada em `registro` como `erro_transitorio` de grau 0, o que na atualização apagaria um `sem_dados` ou conviveria com o `coletado` do mesmo número, e no teto os dois sairiam no JSONL. Aqui a falha só conta tentativa na fila da rodada, com o mesmo teto da opção 2, e no teto o número sai como `desistido` e o dado anterior fica.
    - **A resposta menos informativa não substitui a anterior.** Um `coletado` que volta como `sem_dados` ou `segredo_justica` é mantido (`INFORMATIVIDADE` em [`status`](../src/status.md)) e listado como `mantido`, com o motivo, em `atualizacao_nao_atualizados.txt`, porque decidir se o processo saiu do ar de fato é trabalho humano.
    - **A base final só muda na opção 4,** e a 3 entra se os vínculos novos citarem pais ainda sem registro, de modo que o fluxo é a 6 até concluir, depois 4, 3 e 4.
- **`executar_coleta` recebe o gravador,** para que o laço de workers, disjuntor e `Ctrl+C` seja um só. A opção 6 passa um `gravar` próprio, as demais usam o padrão, e o parâmetro é opcional para não mudar a chamada do [`preparar_base_final`](preparar_base_final.md).
- **A entrada é lida em `utf-8-sig`,** porque o Excel salva com BOM e o primeiro número chegaria com três caracteres invisíveis na frente, e com `utf-8` puro o operador veria "1 número inválido" sem entender por quê. A validação de DV e de tribunal acontece **antes** de qualquer requisição.

## Como Executar

```bash
uv run python scripts/menu.py iamspe_2026   # a partir da raiz, com o nome do projeto
uv run python scripts/menu.py               # sem argumento, o script pergunta o nome
```

Antes de rodar, coloque os números, um por linha, em `data/entrada/<nome>.txt`. O nome é sanitizado em `main()`, que troca por `_` todo caractere fora de letras, dígitos, `_`, `.` e `-`. Num notebook que já coletava antes de uma versão nova, siga a [sequência de comandos](../guias/atualizar_notebook.md), que em resumo é 5, depois 2 se houver falhas, 1 se a lista não terminou e por fim 4. Se o projeto estiver em pasta sincronizada, aponte `ORQUESTRADOR_DB_DIR` para um disco local, como mostra a [configuração do ambiente](../guias/configuracao_ambiente.md#variaveis-de-ambiente).

## Principais Parâmetros (constantes no código)

| Constante | Valor | Descrição |
|-----------|-------|-------------|
| `DIR_BANCOS` | `$ORQUESTRADOR_DB_DIR` ou `data/bancos` | Onde ficam os `.db`, e a variável existe para tirar o banco de pasta sincronizada |
| `WORKERS` | `$ORQUESTRADOR_WORKERS` ou `3` | Threads de coleta, que **não** aumentam a taxa de requisições |
| `ENTRADA` | `data/entrada/<nome>.txt` | Lista de números, um por linha, com `#` para comentário |
| `SAIDA` | `data/saida/<nome>/` | Pasta de saída do projeto |
| `JSONL` | `<SAIDA>/base_final.jsonl` | Base final exportada |
| `ORFAOS` | `<SAIDA>/orfaos.txt` | Entrada da opção 3, regenerada pela opção 4 |
| `FALHAS` | `<SAIDA>/falhas_pendentes.txt` | Visão da fila da opção 2 |
| `REVISAO` | `<SAIDA>/revisao_manual.txt` | Processos que estouraram o teto de tentativas |
| `INVALIDOS` | `<SAIDA>/numeros_invalidos.txt` | Números rejeitados na leitura, com o motivo |
| `NAO_ATUALIZADOS` | `<SAIDA>/atualizacao_nao_atualizados.txt` | Mantidos e desistidos da rodada da opção 6, com o motivo |
| `ROTAS_NOVAS` | `colegio_recursal` e `requisitorio` | Propriedades de `NumeroProcesso` cujas origens a opção 5 reabre |
| `BANCO` | `<DIR_BANCOS>/<nome>.db` | Checkpoint SQLite |

Todos os caminhos derivados são definidos por `configurar_projeto(nome)`, chamada no início de `main()`.

## Logs e Monitoramento

O script usa `print()` e `tqdm.write()`, e não o módulo `logging`, o que o [guia de logging](../guias/logging_padrao.md) admite em scripts existentes. A restrição própria é que **dentro do laço de coleta toda saída passa por `tqdm.write`**, senão a linha da barra de progresso é corrompida, e por isso a opção 4 injeta `log=tqdm.write` nas funções de `src/`, que têm `log=print` como padrão para não depender do `tqdm`.

Os prefixos entre colchetes usam o status como rótulo (`[coletado]`, `[segredo_justica]`, `[erro_transitorio]`, `[erro_persistente]`), e na opção 6 a situação na rodada (`[atualizado]`, `[mantido]`, `[falhou]`, `[desistido]`). O estado da coleta não é acompanhado por log, e sim pelos arquivos regenerados a cada execução e pelo resumo impresso no fim (`total()` e `contagem_por_status()`). As opções 2 e 5 gravam um relatório com carimbo de tempo (`relatorio_recoleta_<data>.txt` e `relatorio_rotas_novas_<data>.txt`), marcado no cabeçalho como **auditoria** para que ninguém tente editá-lo.

## Falhas Conhecidas e Workarounds

- **Banco em pasta sincronizada.** O script se recusa a abrir o banco e imprime o comando exato para as duas shells.
- **O e-SAJ cai ou bloqueia no meio da coleta.** O disjuntor interrompe, os resultados em voo são gravados e a mesma opção retoma de onde parou.
- **O operador interrompe com `Ctrl+C`.** Os resultados em voo são descartados, os arquivos de falha são regenerados e o banco é fechado no `finally`, e a mesma opção retoma de onde parou.
- **A opção 3 é escolhida antes de a 4 ter rodado.** O script mostra uma mensagem explícita, em vez de um erro de arquivo inexistente.
- **Números inválidos na lista.** Eles não interrompem a coleta e vão para `numeros_invalidos.txt` com o motivo (sem 20 dígitos, DV inválido ou fora do TJSP).
- **Metade das funções depende de globais preenchidos por `configurar_projeto()`.** `atualizar_arquivos_de_falha`, `escrever_relatorio` e `_mostrar` leem caminhos de globais, o que não falha hoje porque só `main()` as chama, mas impede reutilizá-las fora desse fluxo, como registra o [backlog §5](../backlog.md).
- **A opção 3 descarta os números inválidos sem registrá-los,** também registrado no [backlog §5](../backlog.md).
- **A rodada da opção 6 dura tanto quanto a coleta original,** porque cada número é uma consulta nova no mesmo ritmo do `Pacer`, mas sobrevive a interrupções, e o operador só precisa rodar a 6 de novo.

## Decisões Futuras

- [ ] Migrar `print()` e `tqdm.write()` para `logging` com `FileHandler`, porque hoje não há registro em arquivo de uma execução longa.
- [ ] Expor `store.backup(destino)` como opção própria do menu, já que hoje só a opção 6 o oferece.
- [ ] Permitir ajustar a cadência (`Pacer(minimo, maximo)`) por variável de ambiente.
- [ ] Criar opção para forçar a reprojeção (`forcar=True`) sem depender de a `VERSAO_REGRA` ter mudado.
- [ ] Testar o laço de coleta com um `client` dublê, como prevê o [backlog de testes](../backlog_testes.md).

## Relação com Outros Artefatos

| Módulo | Usado para |
|---|---|
| [`numero_processo`](../src/scrapers/numero_processo.md) | Validar e desduplicar a entrada antes de gastar requisição |
| [`esaj_client`](../src/scrapers/esaj_client.md) | `Pacer` e `MonitorFalhas` compartilhados, com um `EsajClient` por thread |
| [`coletor`](../src/scrapers/coletor.md) | `coletar_um`, a máquina de estados de um processo |
| [`exceptions`](../src/scrapers/exceptions.md) | `EsajIndisponivelError` como sinal de parada geral |
| [`status`](../src/status.md) | `ERRO_TRANSITORIO`, `ORIGEM_LISTA` e `ORIGEM_ORFAO` |
| [`sqlite_store`](../src/store/sqlite_store.md) | Checkpoint, filas e reprojeção de vínculos |
| [`vinculo`](../src/transformers/vinculo.md) | `derivar_vinculo`, `INDEFINIDO` e `VERSAO_REGRA` |
| [`exportador`](../src/aggregators/exportador.md) | `exportar_jsonl` e `escrever_lista_orfaos` |

Os parsers não são importados aqui, porque o coletor os alcança. Antes de uma coleta em massa, o [`spike_seletores`](spike_seletores.md) diagnostica os seletores contra HTML real, sem gravar no banco e sem compartilhar estado com este script, e o [`preparar_base_final`](preparar_base_final.md) reaproveita o laço de coleta para completar a base de um ano.

## Lições Aprendidas

- **Fazer do banco a única fonte da verdade eliminou uma classe inteira de erro de operação,** porque nenhum arquivo precisa ser editado à mão e nenhum arquivo apagado por engano perde trabalho.
- **Deixar a rede com os workers e a gravação com a thread principal saiu mais barato que sincronizar o banco,** sem lock, sem thread escritora e com o store como objeto comum.
- **Limitar a submissão a `WORKERS * 2` foi necessidade, e não otimização.**
- **A instrução de uso dentro do menu funciona melhor que documentada fora,** porque o fluxo está na tela que o operador vê a cada iteração.
- **Derivar tudo do nome do projeto tornou o isolamento automático.**
- **Uma coluna derivada precisa de um caminho de reprojeção,** senão mudar a regra exigiria recoletar e quebraria a promessa de que só o `bruto` é caro de obter.

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-08-11 | @alexandrehiero | Criação |
| 2026-09-04 | @alexandrehiero | Reescrita enxuta (≤150 linhas): narrativa das 10 decisões virou lista de tópicos; código copiado removido; "Pontos em aberto" migrou para o backlog |
| 2026-09-21 | @alexandrehiero | Cadência 1,1–1,6 s, lida do `Pacer` no cabeçalho do menu; os "Mais" das movimentações ficam fora dela |
| 2026-10-29 | @alexandrehiero | Opção 5 (reabre e recoleta os sem dado de `9xxx` e `0500`) e opção 6 (rodada retomável de atualização da base); `executar_coleta` recebe `gravar` opcional; a origem dos órfãos deixa de ser reclassificada na recoleta |
| 2026-11-30 | @alexandrehiero | Texto revisado no padrão sem travessão, o `Ctrl+C` descrito como o código faz (descarta o que está em voo) e o relatório da opção 2 citado ao lado do da opção 5 |
