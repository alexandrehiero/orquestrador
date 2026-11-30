# Movimentações do Atos da PGE – `src/aggregators/atos_pge.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-10-23                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Dependências principais | `json`, `codecs` e `sqlite3`, sem dependências externas |

## Contexto e Motivação

`data/processos_PGE.json` é o acervo do sistema Atos de toda a Procuradoria, um array JSON de 9 GB com 451.762 documentos. Na base final, cada processo recebe dele `movimentos_pge` e `origem_pge`, ou `null` explícito quando não tem par, que é o mesmo enxerto da v5 do GPDR, cujo bloco este módulo reproduz.

Um mesmo CNJ pode aparecer em vários documentos da origem, porque são incidentes (execuções, cumprimentos) com movimentos disjuntos. Cada caderno entra inteiro e contíguo, na ordem do arquivo, cada movimento leva o número do incidente e a ordem de cada caderno é invertida para "mais recente primeiro", como em `movimentos_tjsp`.

## Decisões de Arquitetura

- **O índice mora num SQLite temporário, não num dict.** Na lista de 2025 são 123 mil CNJ com par e 1,6 GiB de JSON, e se o GPDR coube em memória com 63 mil (0,9 GiB), um ano recente não cabe com folga numa máquina com 3 GiB livres. O arquivo é derivado, sem journal nem fsync, refeito a cada execução e apagado no fim (`IndicePge.fechar`), e a abertura apaga a sobra de uma execução interrompida.
- **A leitura usa `JSONDecoder.raw_decode`, não `ijson`.** O método decodifica um item a partir de uma posição e diz onde ele termina, o arquivo é lido em blocos de 1 MB e só um item vive em memória. O decodificador é o C da biblioteca padrão, a cerca de 110 a 150 MB/s (pouco mais de 1 min para os 9 GB), enquanto o `ijson` seria dependência nova e, sem o backend `yajl2_c` (que pode não ter roda para o Python do projeto), levaria horas.
- **O item que não terminou no bloco faz ler mais e tentar de novo.** A leitura cresce com o item (`max(bloco, pendente)`), para que um item grande não custe uma tentativa por megabyte. Um item sem fim depois de 256 MB é arquivo corrompido, já que o maior documento medido tem 0,16 MB, e o erro sai antes de trazer o resto dos 9 GB para a memória.
- **A barra mede bytes.** `ao_ler` recebe os bytes de cada bloco, e a decodificação incremental (`utf-8-sig`) não parte um caractere de vários bytes entre dois blocos.
- **Só os CNJ da base entram no índice,** porque guardar os outros 300 mil custaria disco para dado que ninguém vai ler. A gravação é em lotes de 2.000 CNJ (`_LOTE`), e o reencontro de um CNJ, raro (46 em 123 mil na lista de 2025), é o único caso em que o bloco é relido do índice.
- **`pastaIds`, `nucleos` e `incidentes` usam `dict.fromkeys`,** que remove a repetição preservando a ordem de primeira aparição, o que um `set` não garante entre execuções.
- **Os extremos de data são comparados como instante,** porque `…-02:00` é maior que `…-03:00` como texto e menor como instante, e o bloco guarda o dict original da data vencedora, não uma remontagem.

## Alternativas Consideradas

| Alternativa | Motivo da rejeição |
|-------------|--------------------|
| Índice em dict, como o GPDR | Seria 1,6 GiB de texto em 2025, numa máquina com 3 GiB livres. |
| `ijson` | É dependência nova e, sem `yajl2_c`, leva horas por passada. |
| Ler o arquivo linha a linha | Hoje cada documento ocupa uma linha, mas isso é formatação da origem, não contrato. |
| Manter o índice entre execuções | O conjunto de CNJ muda quando a base é completada, e um índice velho daria `null` errado. |

## Limitações Conhecidas

- **O Atos não tem registro antes de 2022-03-04** (medido no GPDR), então `movimentos_pge` não é histórico paralelo a `movimentos_tjsp`, e comparar contagens entre os dois não tem significado.
- **A passada pelos 9 GB se repete a cada execução,** mesmo sem nada novo na base, e leva pouco mais de 1 minuto, que é o preço de não manter um índice que poderia estar velho.

## Exemplo de Uso

```python
from src.aggregators import atos_pge

with atos_pge.IndicePge(DIR_BANCOS / "indice_pge_2025.db") as indice:
    contagens = indice.montar(Path("data/processos_PGE.json"), cnj_da_base)
    bloco = indice.obter("00000073620258260383")   # ou None, sem par
```

## Testes e Validação

- **`ler_array_json` foi conferido contra 120 combinações de formato** (compacto, indentado, uma linha por item, com e sem BOM, CRLF) e blocos de 1 byte a 1 MB, inclusive caracteres de 4 bytes partidos entre blocos, e contra 4 entradas malformadas, todas recusadas.
- **400 blocos reconstruídos de `processos_PGE.json` foram comparados** com `movimentos_pge` e `origem_pge` da v7 do GPDR, com **zero diferenças**.

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-10-23 | @alexandrehiero | Criação, com o bloco portado da v5 do GPDR |
| 2026-11-30 | @alexandrehiero | Texto revisado no padrão sem travessão, com o lote de gravação, o teto de 256 MB e a limpeza na abertura do índice |
