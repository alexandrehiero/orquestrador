# Export da estrutura do GPDR – `src/aggregators/exportador_gpdr.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-10-23                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Dependências principais | `json`, `decimal`, `os`; `src.status`, `src.transformers.estrutura_gpdr` |

## Contexto e Motivação

Este é o último passo da base final, que lê o JSONL consolidado, projeta cada linha com [`estrutura_gpdr`](../transformers/estrutura_gpdr.md) e grava o resultado. É o par do [`exportador`](exportador.md) para a forma do GPDR, com o mesmo streaming, a mesma escrita atômica e outro formato de saída, e quem o chama é o [`preparar_base_final`](../../scripts/preparar_base_final.md), no passo 5.

## Decisões de Arquitetura

- **Array JSON, não JSONL.** É o formato de entrega da base do GPDR, e as duas se carregam pelo mesmo `mongoimport --jsonArray`. O [`exportador`](exportador.md) escolheu JSONL pelo motivo oposto, e aqui a régua é a compatibilidade com a base vizinha, com o JSONL continuando a existir ao lado.
- **Streaming e escrita atômica.** Um documento por vez vai para um `.tmp`, e só no fim acontece a troca de nome (`EscritorArrayJson`, portado do `io_stream` do GPDR), então um `Ctrl+C` nunca deixa uma base pela metade com nome de base boa. A memória fica no tamanho do mapa de filhos, porque os blocos da PGE são lidos do índice em disco, um por documento.
- **`Decimal` vira `int` ou `float`, e qualquer outro tipo é erro.** Com `default=str`, `620000` seria gravado como o texto `"620000.0"`, erro que já custou uma regeração inteira no GPDR. O GPDR ainda convertia tipos desconhecidos em texto, e aqui eles se denunciam com `TypeError`.
- **Cada documento é serializado com `json.dumps` e gravado numa escrita só,** porque `json.dump` direto no arquivo faz dezenas de escritas pequenas por documento.
- **Os filhos vêm do mapa recalculado sobre a base inteira** (`consolidacao.mapa_filhos`), procurados pela chave `(processo, grau)` do próprio registro, e não do `processos_filhos` gravado no JSONL.
- **`posicoes` existe por causa da amostra.** A amostra lê o JSONL sem consolidá-lo e precisa pular as linhas que perderam na desduplicação, e `limite` para depois de N documentos escritos. O script passa o mesmo filtro quando o JSONL não foi reescrito, caso em que ele contém todas as linhas, e depois de uma consolidação todas as linhas valem.

## Alternativas Consideradas

| Alternativa | Motivo da rejeição |
|-------------|--------------------|
| JSONL também na saída final | Quebraria o comando de carga comum com o GPDR. |
| `default=str` | Os números virariam texto no Mongo, em silêncio. |
| Capturar o erro por documento e seguir | A contagem final deixaria de fechar com a base, e um defeito de projeção deve parar o export, já que a escrita atômica protege a saída anterior. |

## Limitações Conhecidas

- **O array só é válido depois do `]`,** então um leitor precisa ir até o fim ou ler em streaming, como faz `atos_pge.ler_array_json`.
- **Os blocos da PGE dependem do índice aberto,** e exportar exige ter montado o `IndicePge` na mesma execução.
- **Os filhos são procurados pelo grau do próprio registro,** e um filho que declarou o pai no outro grau não aparece na lista do pai, como registra o [backlog](../../backlog.md).

## Exemplo de Uso

```python
from src.aggregators import atos_pge, exportador_gpdr

with atos_pge.IndicePge(caminho_indice) as indice:
    indice.montar(ATOS_PGE, set(mantidas))
    contagens = exportador_gpdr.exportar_estrutura_gpdr(
        jsonl, destino, foros, ipca, filhos, indice)
```

## Testes e Validação

A validação foi uma execução completa sobre 2025 e um smoke test de 2.000 documentos, e o script confere que os documentos escritos são exatamente os processos distintos da base consolidada, saindo com código 1 se a conta não fechar.

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-10-23 | @alexandrehiero | Criação |
| 2026-11-30 | @alexandrehiero | Texto revisado no padrão sem travessão, com a origem dos filhos, o `limite` da amostra e o filtro `posicoes` também no JSONL intacto |
