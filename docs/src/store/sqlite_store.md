# Checkpoint em SQLite – `src/store/sqlite_store.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-08-10                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Dependências principais | `sqlite3`, `json`, `pathlib` (biblioteca padrão) |

## Contexto e Motivação

Uma coleta de centenas de milhares de processos, a uma requisição a cada 1,1 a 1,6 s, não é uma execução, é uma **campanha** que atravessa dias, quedas de energia, suspensões do notebook e `Ctrl+C`, e o que decide se ela termina é a qualidade do checkpoint, não a velocidade.

Este módulo é a **fonte de verdade** do orquestrador, e os `.txt` que o [`menu`](../../scripts/menu.md) produz são vistas regeneradas a cada execução, de modo que apagar um deles não perde nada. O SQLite ficou no lugar de arquivos soltos por três motivos. A transação desfaz uma gravação interrompida, a retomada usa chave indexada em vez de varrer um diretório de centenas de milhares de entradas, e as consultas de grafo, como saber quais pais citados não têm registro, viram um `LEFT JOIN` em vez de um algoritmo em memória.

## Decisões de Arquitetura

- **A chave primária é `(processo, grau)`,** porque o mesmo número existe nos dois graus. Chaveado só pelo número, o segundo registro sobrescreveria o primeiro e se perderia uma **aresta**, já que origem e recurso ocupariam a mesma chave, e foi essa colisão que embaralhou o relacionamento no pipeline anterior.
- **O grau indeterminado é `0`, nunca `NULL`.** O SQLite aceita `NULL` em chave primária e `NULL != NULL`, então a chave deixaria de barrar duplicatas justamente nos registros sem observação, que são os mais reprocessados. A [projeção](../transformers/projecao.md) devolve `null` no JSONL.
- **O vocabulário de status vem de [`src/status.py`](../status.md),** que diz quais são os estados, e este módulo diz o que cada um autoriza a fazer com o banco.
- **`registrar_resultado` e `registrar_atualizacao` recusam status fora de `STATUS_TERMINAIS`.** Gravar `erro_transitorio` por eles é erro de programação, não condição de execução, e levanta `ValueError`. São os dois únicos pontos que validam o status gravado.
- **A linha de grau 0 é removida na mesma transação.** A tentativa que falhou grava `(N, 0, erro)` e a recoleta que acerta grava `(N, 1, coletado)`, e sem o `DELETE` as duas coexistiriam e virariam duas linhas no JSONL quando a de grau 0 chegasse a `erro_persistente`.
- **O erro é gravado sempre em grau 0, porque tentativa não é observação.** O coletor sabe em que grau falhou e o store descarta isso de propósito, já que gravar `(N, 1, erro)` afirmaria uma existência de 1º grau que ninguém observou. O grau tentado fica só no texto de `ultimo_erro`.
- **A promoção a `erro_persistente` é o que esvazia a fila.** `registrar_erro` soma uma tentativa a cada falha e promove ao atingir `TETO_TENTATIVAS_PADRAO` (5), porque sem teto uma falha permanente voltaria à fila indefinidamente e o arquivo de falhas, que é a única métrica de conclusão, nunca chegaria a zero.
- **`reprojetar_vinculos` devolve a coluna derivada ao domínio do reprocessável.** `tipo_vinculo` e `processo_pai` vivem em coluna porque `orfaos()` e `vinculos()` são SQL sobre eles, e sem esta função corrigir uma regra exigiria **recoletar**. O caso é real, porque depois da mudança do padrão sem bruto para `INDEFINIDO` os `segredo_justica` já gravados continuavam com `sem_vinculo`, e recoletá-los não traria conteúdo nenhum.
    - **Sem bruto, o tipo é o que o chamador disser.** `derivar` e `tipo_sem_bruto` são parâmetros, e a persistência não importa `transformers.vinculo`, pela mesma disciplina que mantém `status.py` neutro.
    - **A guarda é por versão da regra.** Se `versao_regra_vinculo` em `meta` já for a `versao` pedida e `forcar` for falso, a função devolve `{"vistos": 0, "alterados": 0, "pulado": True}` sem ler nada, porque do contrário toda opção 4 releria o `bruto` da base inteira à toa. A marca só é gravada no fim, e uma varredura interrompida recomeça na execução seguinte.
    - **A paginação é por chave, não por `OFFSET`.** `OFFSET n` produz e descarta `n` linhas a cada lote e torna a varredura quadrática, enquanto `(processo, grau) > (último lido)` usa o índice, com o cursor começando em `("", -1)`.
    - **O lote é lido antes da escrita,** porque `UPDATE` na tabela que um `SELECT` ainda itera tem comportamento indefinido no SQLite, e o `.fetchall()` de 500 linhas elimina a questão.
    - **Só grava o que mudou,** o que preserva o sentido de `atualizado_em`. Quando grava, reescreve também `bruto["observacoes"]`, senão o tipo novo conviveria com as observações da regra antiga.
    - **A reprojeção vem antes do export,** porque `orfaos()` e o mapa de filhos leem as colunas, e exportar antes produziria uma base coerente com a regra **antiga**.
- **O banco usa WAL com `synchronous = FULL`.** A escolha inverte o trade-off usual porque não há o que ganhar com menos durabilidade, já que o gargalo é a rede, o `fsync` some numa espera de segundos e cada commit perdido é uma requisição a refazer.
- **A transação é explícita, com `BEGIN IMMEDIATE` em `_transacao()`.** Com `isolation_level=None` o `sqlite3` não abre transação sozinho, **nem** dentro de `with self.con:`, que só chama `commit()` no fim. Até 2026-10-29 o módulo usava esse `with` e cada comando era gravado isolado, de modo que uma queda entre o `INSERT` e o `DELETE` de `registrar_resultado` deixava as duas linhas do número. `IMMEDIATE` pega o lock de escrita já no `BEGIN`, qualquer `BaseException`, `Ctrl+C` inclusive, provoca `ROLLBACK`, e a transação não aninha, porque nenhum método que a usa chama outro que também a use.
- **A origem é do número, não de quem o recoleta.** `_gravar_terminal` reaproveita a `origem` de uma linha anterior do mesmo número, como `registrar_erro` já fazia, e sem isso um órfão que falhou e foi recoletado pela opção 2, 5 ou 6 nasceria numa linha nova com a origem de quem chamou.
- **`reabrir` devolve à fila um desfecho obtido pela rota errada.** A linha de grau 0 volta a `erro_transitorio` com as tentativas zeradas e o motivo em `ultimo_erro`, porque as falhas anteriores foram da rota e não do processo. Só o grau 0 é tocado, então um número já coletado nunca é reaberto, e quem escolhe **quais** números é o [`menu`](../../scripts/menu.md) (opção 5, a partir de `numeros_sem_observacao()`), que conhece o `NumeroProcesso`, enquanto o store não conhece rotas.
- **A atualização (opção 6) tem tabela própria, `atualizacao`,** com `processo`, `situacao`, `tentativas`, `ultimo_erro` e `atualizado_em`. Ela fica fora de `registro` porque a falha de uma atualização não pode tocar o dado já coletado, e gravada como `erro_transitorio` de grau 0 apagaria um `sem_dados` ou conviveria com o `coletado` do número, e no teto os dois sairiam no JSONL. As linhas ficam depois de concluídas, para o relatório, `iniciar_atualizacao` põe todo número do banco na fila e descarta a rodada anterior, e bancos antigos ganham a tabela vazia pelo `CREATE TABLE IF NOT EXISTS`.
    - **`registrar_atualizacao` substitui todas as linhas do número,** não só a de grau 0, porque se a recoleta observar o processo noutro grau a linha velha sobraria. Resultado e fila mudam na mesma transação.
    - **Nunca troca por resultado menos informativo.** `INFORMATIVIDADE`, em [`status`](../status.md), ordena `coletado > segredo_justica > sem_dados > erros`, e abaixo do anterior o registro fica e a fila marca `mantido`, com o motivo.
    - **`registrar_falha_atualizacao` só conta tentativa,** e no teto (`TETO_TENTATIVAS_PADRAO`) a situação vira `desistido`, pela mesma razão do `erro_persistente`, já que a rodada precisa poder terminar.
- **A ausência de `FOREIGN KEY` é decisão, não esquecimento.** Uma FK rejeitaria todo filho cujo pai ainda não foi coletado, que é a definição de órfão, e o ciclo 4 → 3 → 4 não teria como começar, porque a referência pendente é o **insumo** da etapa seguinte.
- **O store recusa banco em pasta sincronizada.** OneDrive e similares copiam o `.db` e o `-wal` em momentos diferentes e produzem banco incoerente **sem erro**. A checagem procura nomes como `onedrive`, `dropbox` e `google drive` nas partes do caminho (`_PASTAS_SINCRONIZADAS`), é heurística e tem escape em `permitir_pasta_sincronizada=True`.
- **`iter_exportaveis` é gerador, não lista,** porque materializar 500 mil registros foi o que inviabilizou o consolidador anterior. O `SELECT` inclui `ultimo_erro` porque a projeção o consome, e sem a coluna a causa da falha nunca chegava ao JSONL, apesar de estar no banco.
- **`orfaos()` procura pai sem registro, não pai sem dados.** `sem_dados` é visita concluída e sai da lista para sempre, e é isso que faz o ciclo 4 → 3 → 4 **convergir**.
- **O órfão é casado pelo número, não pelo par.** `coletar_um` recebe um número e decide o grau sozinho, então "colete `N` no grau 1" é instrução que ele não sabe obedecer, e assim as três etapas do ciclo operam na mesma granularidade.
- **`vinculos()` devolve uma direção só, de filho para pai.** Os filhos são a inversão disto, calculada no export, e gravar as duas direções criaria duas fontes de verdade para a mesma aresta, que era como o reconciliador antigo divergia.

## Alternativas Consideradas

| Alternativa | Motivo da rejeição |
|-------------|--------------------|
| Um arquivo JSON por processo, ou shards | A retomada exigiria listar centenas de milhares de arquivos a cada execução, e sem transação uma interrupção deixaria arquivo truncado. |
| CSV incremental com append | Não tem chave, índice nem transação, descobrir o que já foi feito exige ler o arquivo inteiro e uma linha parcial no fim corrompe a leitura. |
| Postgres ou outro banco servidor | Exigiria instalação e um serviço rodando num projeto que precisa ser reproduzível num notebook, e o SQLite é só um arquivo. |
| Chave primária só no número do processo | O mesmo número existe em 1º e 2º grau, o segundo sobrescreveria o primeiro e a aresta entre origem e recurso apontaria para o lugar errado. |
| `NULL` para grau desconhecido | O SQLite aceita `NULL` em PRIMARY KEY e `NULL != NULL`, então a chave pararia de barrar duplicatas nos registros mais reprocessados. |
| `synchronous = NORMAL` ou `OFF` | Trocaria durabilidade por uma velocidade que não se converte em nada, já que o gargalo é a rede e cada commit perdido é uma requisição a refazer. |
| Gravar o erro no grau em que a tentativa falhou | Afirmaria uma existência que não foi observada, porque falhar ao consultar um grau não é observar aquele grau. |
| Sem teto de tentativas | A fila da opção 2 nunca esvaziaria, as falhas permanentes girariam sem fim e o pesquisador perderia a métrica de conclusão. |
| Gravar também a aresta pai → filho | Seriam duas fontes de verdade para a mesma relação, a reconciliar, enquanto a inversão no export é derivada e não pode divergir. |
| Casar órfãos pelo par `(processo, grau)` | Todo número coletado num grau e citado como pai no outro seria órfão para sempre, a opção 3 o descartaria e a 4 voltaria a listá-lo. |
| Uniformizar as três etapas no **par** | Não resolveria, porque `coletar_um` recebe um número e decide o grau sozinho, e a granularidade pedida não existe na coleta. |
| Declarar `FOREIGN KEY (processo_pai)` | Rejeitaria a gravação de todo filho cujo pai ainda não foi coletado, que é a definição de órfão, e o ciclo 4 → 3 → 4 não começaria. |
| Manter o `PRAGMA foreign_keys = ON` | Sem FK no esquema, o pragma só sugeria uma garantia inexistente a quem lesse o código. |
| `with self.con:` como transação | Com `isolation_level=None` não abre transação nenhuma, e cada comando era gravado sozinho. |
| Atualização gravando a falha em `registro`, como a coleta | Apagaria um `sem_dados` ou duplicaria um `coletado` no JSONL ao chegar ao teto. |
| Atualização marcada por `atualizado_em` mais novo que o início da rodada | A reprojeção também escreve `atualizado_em`, então uma opção 4 no meio da rodada marcaria tudo como atualizado, e não haveria onde contar as tentativas. |
| Atualização sempre substituindo pelo resultado novo | Um tropeço do e-SAJ que respondesse "não existe" apagaria a capa coletada semanas antes. |
| `iter_exportaveis` devolvendo lista | Materializar todos os registros em memória foi o que inviabilizou o consolidador anterior. |
| Omitir `ultimo_erro` do `SELECT` de export | A projeção consome a chave, e sem ela todo `erro_persistente` sairia da base final só com a frase genérica, sem a causa que está no banco. |
| Deixar o vínculo só na coleta e recoletar quando a regra mudar | Gastaria requisições para reprocessar dado que já está no banco, e para `segredo_justica` a recoleta nem traria conteúdo novo. |
| Derivar o vínculo na projeção, sem coluna | `orfaos()` e `vinculos()` deixariam de ser SQL, e descobrir órfãos exigiria carregar e derivar a base inteira em memória. |
| Reprojetar em toda opção 4, sem guarda de versão | Pagaria a leitura do `bruto` da base inteira mesmo sem mudança de regra, dobrando o tempo do export local. |
| `LIMIT/OFFSET` para paginar a reprojeção | O SQLite produz e descarta as `n` linhas anteriores a cada lote, e a varredura completa vira quadrática. |
| `UPDATE` dentro do laço que itera o `SELECT` da mesma tabela | O comportamento é indefinido, e a linha alterada pode reaparecer, sumir ou ser visitada duas vezes conforme o plano de consulta. |
| Atualizar só as colunas de vínculo na reprojeção | O tipo novo conviveria com as observações da regra antiga, gravadas dentro do `bruto` pela coleta. |
| Regravar todas as linhas na reprojeção | Reescreveria a base inteira para mudar poucos registros e destruiria o significado de `atualizado_em`. |
| `SqliteStore` importar `derivar_vinculo` | Faria a persistência depender das regras de derivação, e por isso `derivar` e `tipo_sem_bruto` entram como parâmetros. |
| Store thread-safe, com lock de escrita | Seria mais código e mais risco para o mesmo resultado, já que os workers fazem rede e só a thread principal grava. |
| Apenas avisar sobre pasta sincronizada, sem bloquear | O modo de falha é silencioso e o custo é a coleta inteira, e o bloqueio com escape força uma decisão consciente. |

## Limitações Conhecidas

- **Não é thread-safe, por decisão.** A conexão é criada numa thread e usada só por ela, e o [`menu`](../../scripts/menu.md) garante que apenas a thread principal grava.
- **`bruto` é JSON numa coluna TEXT,** e consultar por conteúdo exige `json_extract`, que é o preço de guardar um dict de estrutura variável sem impor esquema.
- **`ultimo_erro` é truncado em 500 caracteres,** e tracebacks encadeados e listas de CNJs perdem o final.
- **`contagem_por_grau` não fecha com `total()`,** porque conta só `coletado` e `segredo_justica`, os únicos com grau observado, como a docstring declara.
- **`numeros_finalizados()` devolve números, não pares,** que é a granularidade escolhida para o ciclo, já que a coleta não sabe operar por par.
- **Um pai que existe só no outro grau vira referência a um nó ausente.** O JSONL fica com um `processo_pai` que nenhum `_id` resolve, e o diagnóstico sai em `orfaos_diagnostico.txt`, com `graus_citados`.
- **A primeira reprojeção altera registros de erro já publicados.** Linhas com `bruto` nulo recebem `tipo_sem_bruto`, então `tipo_vinculo` passa de `NULL` a `indefinido`, e `erro_persistente` é exportável.
- **`backup()` só é chamado pela opção 6,** antes de uma rodada nova e se o operador aceitar. Ele usa `VACUUM INTO` e ocupa o mesmo espaço do banco.
- **O esquema não tem versionamento nem migração,** porque `CREATE TABLE IF NOT EXISTS` cria o que falta mas não altera o que existe.

## Exemplo de Uso

O caminho real está em `executar_coleta` e `opcao_4`, no [`menu`](../../scripts/menu.md).

```python
from src.store.sqlite_store import SqliteStore
from src.transformers.vinculo import INDEFINIDO, VERSAO_REGRA, derivar_vinculo

with SqliteStore("C:/dados_coleta/projeto.db") as store:   # levanta PastaSincronizadaError
    feitos = store.numeros_finalizados()                   # retomada
    fila = [n for n in validos if n not in feitos]
    store.registrar_erro(numero, motivo)                   # -> erro_transitorio | erro_persistente
    store.registrar_resultado(numero, grau, status, bruto=bruto, tipo_vinculo=v["tipo"],
                              processo_pai=v["processo_pai"], processo_pai_grau=v["processo_pai_grau"])

    rep = store.reprojetar_vinculos(derivar_vinculo, INDEFINIDO, VERSAO_REGRA)
    print(rep)                          # {'vistos': 9, 'alterados': 0, 'pulado': False}
    for reg in store.iter_exportaveis():                   # streaming, memória constante
        ...
```

## Testes e Validação

Não há suíte automatizada, e a validação em uso é operacional, porque o `menu` imprime `total()` e `contagem_por_status()` ao fim de cada execução. O módulo é testável sem rede e sem arquivo com `SqliteStore(":memory:")`, e as 22 invariantes que valeria fixar estão no [backlog de testes](../../backlog_testes.md).

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-08-10 | @alexandrehiero | Criação e testes iniciais |
| 2026-08-11 | @alexandrehiero | Os quatro pontos em aberto viraram correção de código; registrados como decisões |
| 2026-08-11 | @alexandrehiero | `reprojetar_vinculos`: a coluna de vínculo deixa de exigir recoleta para ser corrigida |
| 2026-09-04 | @alexandrehiero | Reescrita enxuta (≤150 linhas). Corrigidas três afirmações que o código já contradizia: a reprojeção **tem** guarda por versão, **reescreve** `bruto["observacoes"]`, e sua assinatura inclui `versao` e `forcar` |
| 2026-09-21 | @alexandrehiero | Cadência citada atualizada para 1,1–1,6 s |
| 2026-10-29 | @alexandrehiero | `_transacao()`: o `with self.con:` não abria transação em autocommit. Origem preservada na recoleta; `reabrir` (opção 5); tabela `atualizacao` e seus métodos (opção 6) |
| 2026-11-30 | @alexandrehiero | Texto revisado no padrão sem travessão, `registrar_atualizacao` registrada como segundo ponto que valida o status e exemplo que lê `numeros_finalizados()` uma vez só |
