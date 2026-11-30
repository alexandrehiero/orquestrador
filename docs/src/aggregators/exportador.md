# Export da base final – `src/aggregators/exportador.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-08-10                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Dependências principais | `json`, `os`, `pathlib`, `collections.Counter`; `src.transformers.projecao` |

## Contexto e Motivação

Este módulo produz o artefato que sai do projeto, o arquivo que outro pesquisador vai importar no MongoDB ou abrir no pandas. A opção 4 do [`menu`](../../scripts/menu.md) o chama para a base de cada projeto, e o [`preparar_base_final`](../../scripts/preparar_base_final.md) usa `exportar_jsonl` para o banco dos faltantes. São 126 linhas e três decisões que só fazem sentido na escala em que ele opera.

**O streaming é obrigatório.** O consolidador antigo montava uma lista com todos os registros e chamava `json.dumps` sobre ela, e o custo era duplo, porque além dos objetos Python em memória o `json.dumps` monta **a string inteira** antes de escrever o primeiro byte. O processo precisava segurar a estrutura e a serialização ao mesmo tempo, e a operação não ficava lenta, simplesmente não terminava.

As outras duas são o **JSONL em vez do array JSON**, porque o `mongoimport` consome JSONL em streaming, e a **escrita atômica**, porque interromper no meio nunca pode deixar uma base truncada por cima da anterior.

## Decisões de Arquitetura

- **JSONL, não array JSON.** Um array só é válido depois do `]`, o que obriga o leitor a processar o arquivo inteiro antes de entregar o primeiro registro, enquanto cada linha do JSONL é um documento completo. Assim o `mongoimport` consome em streaming, `head`, `grep` e `wc -l` funcionam e a escrita é incremental.
- **`ensure_ascii=False`.** Os acentos ficam em UTF-8 em vez de escapes `\uXXXX`, e o arquivo sai menor e legível a olho nu, com o encoding já declarado na abertura.
- **A memória é constante, com uma exceção declarada.** O laço não acumula nada, porque `iter_exportaveis` é gerador, `projetar` é pura e o documento é descartado depois de escrito. Fica residente só o `mapa_filhos`, e a docstring diz isso em vez de fingir constância absoluta, já que para saber os filhos de um processo é preciso ter visto **todas** as arestas.
- **Os filhos são calculados agora, nunca lidos de um campo.** O banco guarda uma direção, do filho para o pai, e a outra é derivada no export a cada opção 4, e por isso o mapa não pode estar desatualizado nem existe janela entre gravar o pai e atualizar o filho.
- **A escrita é atômica, com `.tmp` e `os.replace`.** A troca é atômica dentro do mesmo sistema de arquivos, e por isso o `.tmp` fica no mesmo diretório. Sem ela, um `Ctrl+C` no meio deixaria um JSONL truncado **por cima** do anterior, que estava íntegro, e o truncado nem pareceria quebrado, porque as linhas que existem são JSON válido.
- **O `.tmp` é removido quando o export falha.** A base anterior já estava protegida pelo `os.replace`, e o que este bloco resolve é operacional, um `.tmp` de vários GB esquecido no disco depois de uma queda. Ele usa `BaseException`, e não `Exception`, porque o caso real é `KeyboardInterrupt`, e `raise` nu para re-levantar com o traceback intacto.
- **`erro_transitorio` fica de fora por construção, não por filtro.** Não há `if status != ...` neste módulo, porque a exclusão vem de `STATUS_EXPORTAVEIS`, em [`status`](../status.md), e mudar o que entra na base final é mudar o vocabulário num lugar só. O motivo de fundo é que `erro_transitorio` não é resultado, é item de fila.
- **O resumo é devolvido, não impresso.** O módulo calcula e o [`menu`](../../scripts/menu.md) apresenta, e é isso que permite passar `tqdm.write` como `log` para a mensagem não corromper a barra de progresso.
- **`com_filhos` e `pares_pai_sem_documento` contam populações diferentes, e o nome carrega a unidade.** `total`, `com_pai` e `com_filhos` falam de **documentos escritos**, e `pares_pai_sem_documento` fala de **pares `(pai, grau)` citados** que nenhum documento reivindicou. A chave antiga, `len(mapa_filhos)`, incluía pais citados e não coletados e era impressa ao lado de `com_pai`, convidando a uma subtração sem significado, e o nome anterior, `pais_citados_sem_registro`, descrevia com precisão **outra** coisa, os órfãos, que são números sem registro.
- **`escrever_lista_orfaos` usa o critério "não tem REGISTRO", não "não tem dados".** É o que faz o ciclo 4 → 3 → 4 **convergir**, porque um processo que o e-SAJ afirma não existir foi visitado e sai da lista de vez.
- **`orfaos.txt` tem uma coluna só.** O arquivo é lido de volta pela opção 3, e `ler_numeros` passa a **linha inteira** por `NumeroProcesso`, que aplica `so_digitos`, então uma linha `...\t1` viraria 21 dígitos, seria rejeitada e o órfão sairia da fila em silêncio. Não é preferência de formato, porque acrescentar qualquer coisa **quebra** o consumidor.
- **O diagnóstico vai para um arquivo separado.** `orfaos_diagnostico.txt` guarda `processo\tgraus_citados`, com aviso de que é leitura humana, e é o que faz o `GROUP_CONCAT` de `orfaos()` chegar ao disco em vez de ser calculado e descartado. É o insumo para reconhecer o pai que existe, mas só no outro grau.
- **Escrever só o número é a granularidade correta, não uma perda,** porque as quatro etapas do ciclo falam de números e `coletar_um` escolhe o grau sozinho pela origem do CNJ, e não há a quem entregar um grau.

## Alternativas Consideradas

| Alternativa | Motivo da rejeição |
|-------------|--------------------|
| Montar uma lista e chamar `json.dumps` sobre ela | É o modelo do consolidador anterior, com dezenas de GB em RAM **mais** a string inteira materializada antes do primeiro byte, e por isso não fica lento, não termina. |
| Array JSON (`[{...}, {...}]`) | Só é válido depois do `]`, o que obriga o leitor a processar tudo antes do primeiro registro e deixa 15 GB ilegíveis por qualquer ferramenta. |
| CSV | A estrutura tem aninhamento (partes por polo, movimentações, referências com número e grau), e achatá-la perderia a forma ou exigiria JSON dentro de CSV. |
| `ensure_ascii=True` (padrão do `json`) | Os acentos viram `\uXXXX` e o arquivo fica maior e ilegível, sem ganho, já que o encoding está declarado como UTF-8. |
| Escrever direto no arquivo final | Uma interrupção deixa a base truncada por cima da anterior, que estava íntegra, e o truncado não parece quebrado. |
| Gravar os filhos no banco e apenas ler aqui | Seriam duas fontes de verdade para a mesma aresta, com janela de divergência entre gravar o pai e atualizar o filho. |
| Filtrar `erro_transitorio` neste módulo | Espalharia a definição do que entra na base final, que vive em `STATUS_EXPORTAVEIS`, num lugar só. |
| Imprimir o resumo aqui | Amarraria o módulo ao console, enquanto o dicionário devolvido deixa quem chama decidir o formato e permite ao menu usar `tqdm.write`. |
| Calcular as contagens numa segunda passada | Exigiria reler o arquivo escrito, e os contadores acumulados no mesmo laço não custam nada. |
| Reportar `len(mapa_filhos)` como "pais com filhos" | Conta pais citados e não coletados, que não estão na base final, e ao lado de `com_pai` convidava a uma comparação sem significado. |
| `except Exception` na limpeza do `.tmp` | Não pega `KeyboardInterrupt`, que é justamente o caso real, o `Ctrl+C` no meio de um export longo. |
| Deixar o `.tmp` no disco para inspeção depois da falha | Seriam vários GB esquecidos sem aviso, num projeto que roda em notebook, e o traceback já diz o que falhou. |
| Gravar o grau na lista de órfãos | Além de não haver a quem entregá-lo, `ler_numeros` extrai dígitos da linha inteira, e o grau viraria um 21º dígito que tiraria o órfão da fila em silêncio. |
| Descartar `graus_citados` de vez | Perderia o único insumo para diagnosticar o pai que existe, mas só no outro grau. |
| Deixar o diagnóstico só no console | Some com a rolagem do terminal, enquanto o arquivo fica ao lado da base final e pode ser conferido depois. |

## Limitações Conhecidas

- **`mapa_filhos` cresce com o número de arestas.** É a única estrutura residente, e numa base em que a maioria dos processos tem vínculo ele se aproxima do tamanho da base.
- **`pares_pai_sem_documento` e `orfaos.txt` medem populações diferentes.** O nome novo torna a diferença legível, mas não a elimina, e quem comparar os dois precisa saber que a divergência é informativa, não erro.
- **`escrever_lista_orfaos` faz duas escritas de arquivo, e nenhuma é transação.** Os dois temporários ficam prontos antes da primeira troca, mas uma falha entre os dois `os.replace` deixa a lista atualizada e o diagnóstico velho, inconsistência que nenhum dos dois denuncia. O risco é baixo, mas não é zero.
- **O diagnóstico é regravado inteiro a cada opção 4.** Ele não guarda histórico, e comparar duas rodadas exige ter copiado o arquivo antes.
- **`por_grau` usa a chave `None` para grau indeterminado,** e o resumo sai como `{None: 12, 1: 340, 2: 88}`.
- **O export não registra quando foi feito.** O JSONL não tem cabeçalho nem metadados e `atualizado_em` não é projetado, então duas bases exportadas em momentos diferentes são indistinguíveis pelo conteúdo.
- **`escrever_lista_orfaos` não usa o `log` injetável,** o que hoje é irrelevante, porque a consulta é única e a escrita é curta.

## Exemplo de Uso

As duas funções são chamadas em sequência pela opção 4, que é inteiramente local e não usa a rede. A **ordem faz parte do contrato**, porque as duas leem as colunas de vínculo e quem as regrava é [`reprojetar_vinculos`](../store/sqlite_store.md), e exportar antes produziria um JSONL e uma lista de órfãos coerentes com a regra **antiga**, sem nenhum sinal.

```python
from src.aggregators.exportador import escrever_lista_orfaos, exportar_jsonl

store.reprojetar_vinculos(derivar_vinculo, INDEFINIDO, VERSAO_REGRA)   # PRIMEIRO
resumo = exportar_jsonl(store, JSONL, log=tqdm.write)
orfaos = escrever_lista_orfaos(store, ORFAOS)      # grava também orfaos_diagnostico.txt

# resumo = {'arquivo': ..., 'total': 9, 'por_status': {'coletado': 5, ...},
#           'por_grau': {None: 1, 1: 6, 2: 2}, 'com_pai': 3, 'com_filhos': 3,
#           'pares_pai_sem_documento': 0}
```

A lista vazia fecha o ciclo, porque todo processo citado no relacionamento tem registro.

## Testes e Validação

Não há suíte automatizada, e `scripts/checar_offline.py` **não alcança este módulo**, porque para no parser e no vínculo, sem tocar em banco nem em export. A validação em uso é o resumo impresso pela opção 4, em que `total` deve bater com a soma de `por_status` e com `wc -l base_final.jsonl`, o que só é possível **porque** a saída é JSONL e todo registro produz exatamente uma linha. O módulo é testável contra `SqliteStore(":memory:")` populado à mão, e as 11 invariantes estão no [backlog de testes](../../backlog_testes.md).

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-08-10 | @alexandrehiero | Criação e testes iniciais |
| 2026-08-11 | @alexandrehiero | Ponto em aberto resolvido pela mudança de critério em `orfaos()`; `com_filhos` e limpeza do `.tmp` documentados |
| 2026-08-11 | @alexandrehiero | `pares_pai_sem_documento`; `orfaos_diagnostico.txt`; `.tmp` protegido também em `escrever_lista_orfaos` |
| 2026-09-04 | @alexandrehiero | Reescrita enxuta (≤150 linhas): narrativa das 10 decisões virou lista de tópicos; código copiado removido; invariantes migradas para o backlog de testes |
| 2026-11-30 | @alexandrehiero | Texto revisado no padrão sem travessão, com o uso de `exportar_jsonl` pelo `preparar_base_final` e a janela entre os dois `os.replace` dos órfãos |
