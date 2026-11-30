# Auditoria e consolidação do JSONL – `src/aggregators/consolidacao.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-10-23                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Dependências principais | `json`, `os`; `src.status`, `src.transformers.projecao` |

## Contexto e Motivação

A base de uma coleta chega como JSONL, copiada à mão para `data/estrutura_jsonl_final/`, e pode ter passado por mais de uma máquina ou execução. Antes de virar a estrutura do GPDR, ela é confrontada com a lista do ano para saber se falta algum processo, se algum aparece duas vezes e se, depois de acrescentar os que faltavam, o grafo de relacionamento continua fechando.

Este módulo responde às três perguntas e reescreve o JSONL quando é preciso, e quem o chama é o [`preparar_base_final`](../../scripts/preparar_base_final.md).

## Decisões de Arquitetura

- **Duplicado é número repetido, não `_id` repetido.** O orquestrador decide o grau sozinho, então um número tem um único registro, que é a premissa de `SqliteStore.numeros_finalizados`, e duas linhas do mesmo número são duas respostas à mesma pergunta.
- **Fica a resposta mais informativa,** na ordem `coletado`, `segredo_justica`, `sem_dados` e `erro_persistente` (`PRIORIDADE`), porque "perguntei e não existe" vale mais que "não consegui perguntar".
- **O empate entre a base e a coleta nova fica com a base, e o empate dentro da mesma fonte, com a última linha.** Só um desfecho melhor justifica reescrever gigabytes, e é isso que torna a segunda execução idempotente, enquanto dentro de um arquivo a linha acrescentada por último é a mais recente.
- **`preferir_coleta` inverte o empate entre as fontes, por número.** Ele serve à recoleta pedida (`--recoletar` do [`preparar_base_final`](../../scripts/preparar_base_final.md)), quando uma regra de extração mudou e a linha da base ficou velha. Só o empate muda, então uma coleta com status pior continua perdendo e uma falha nunca troca a capa da base.
- **Só o mínimo de cada registro fica em memória.** `Linha` guarda fonte, posição, número, grau, status, pai com o grau e filhos (`None` quando vazio), e o documento é descartado logo depois da leitura. Em 2025 eram 368 mil tuplas.
- **Filho que está na base vale pelo pai que declara, e filho fora da base fica como veio.** O registro de um pai não sabe dos filhos acrescentados agora, então os filhos internos são a inversão dos pais (`projecao.inverter_filhos`). Já um filho que o banco original conhecia e este JSONL não tem não pode ser conferido, e recalcular só sobre a base o apagaria, o que no teste com um recorte aconteceu com 6 de 7 "correções".
- **Leitura e escrita são em binário.** As linhas mantidas são copiadas sem `json.loads` nem `json.dumps` e chegam idênticas, inclusive o `\r\n`, e só o registro cujos filhos mudaram é decodificado e reescrito.
- **Nada é destruído.** A linha da base que perdeu vai, byte a byte, para `removidos_<carimbo>.jsonl`, e a base consolidada mais esse arquivo reconstituem a original. A linha da coleta nova que perdeu é só ignorada, porque a base já tinha resposta igual ou melhor.
- **A escrita é atômica nos dois arquivos, com `removidos` primeiro.** Se a execução cair entre as duas trocas de nome, sobra o registro das linhas removidas ao lado de uma base que ainda as tem, e nunca o contrário.
- **O órfão é decidido por número,** pelo mesmo critério de `SqliteStore.orfaos`, e um pai que existe só no outro grau não é órfão.

## Alternativas Consideradas

| Alternativa | Motivo da rejeição |
|-------------|--------------------|
| Desduplicar por `_id` | `X__0` (erro) e `X__1` (coletado) do mesmo número passariam como distintos. |
| Ficar sempre com a última linha | Uma tentativa nova que falhou apagaria uma coleta boa. |
| Recalcular os filhos só sobre a base | Apaga arestas verdadeiras para processos fora da base. |
| Reescrever o JSONL a cada execução | Seriam 6 GB regravados sem mudança, e o checksum deixaria de provar que nada mudou. |
| Backup integral antes de reescrever | Dobra o disco, e as linhas removidas são poucas e bastam para reconstituir a original. |
| Decodificar e recodificar todas as linhas | Mudaria bytes (ordem, espaçamento, fim de linha) de registros que não mudaram. |

## Limitações Conhecidas

- **O `removidos_*.jsonl` acumula um arquivo por consolidação,** porque é auditoria e nada o apaga.
- **Os órfãos de outro ano são a maioria numa base por ano** e não indicam falha, como explica o [`preparar_base_final`](../../scripts/preparar_base_final.md).
- **O mapa de filhos é chaveado por `(processo, grau)`.** Quando o filho declara o pai num grau e o pai está na base no outro, o filho aponta o pai, mas o pai não lista o filho (341 arestas em 2024), como registra o [backlog](../../backlog.md).
- **Duas linhas `coletado` do mesmo número em graus diferentes se resolvem pela última linha,** e o descarte vai para `duplicados.txt`. O orquestrador não as produz, mas uma junção manual de bases poderia.

## Exemplo de Uso

```python
from src.aggregators import consolidacao as c

linhas = list(c.ler_linhas(jsonl, c.FONTE_BASE))
linhas += c.ler_linhas(export_faltantes, c.FONTE_COLETA, apenas=set(a_coletar))
mantidas, descartadas = c.escolher(linhas)
filhos = c.mapa_filhos(mantidas)
c.consolidar([jsonl, export_faltantes], mantidas, filhos, jsonl, removidos)
```

## Testes e Validação

A conferência usou uma base sintética de 301 linhas reais de 2025, com 2 faltantes (um deles filho de um processo da base, que teve os filhos apagados), 1 `erro_persistente`, 1 duplicata exata e 1 cópia rebaixada a `sem_dados`. O resultado foi 3 coletados no e-SAJ, 3 acrescentados, 3 removidos, exatamente 1 filho corrigido e todos os `processos_filhos` iguais aos do JSONL original de 2025, e a segunda execução não usou a rede e deixou o JSONL com o mesmo checksum.

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-10-23 | @alexandrehiero | Criação |
| 2026-10-29 | @alexandrehiero | `escolher(..., preferir_coleta)` para a recoleta pedida |
| 2026-11-19 | @alexandrehiero | Limitação das arestas entre graus diferentes no mapa de filhos |
| 2026-11-30 | @alexandrehiero | Entrada em `data/estrutura_jsonl_final/`, link para `scripts/preparar_base_final.md` e texto revisado no padrão sem travessão |
