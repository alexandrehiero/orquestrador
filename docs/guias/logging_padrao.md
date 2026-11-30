# Padrão de Logging

Este guia define como os scripts de pipeline devem registrar o que fazem. Os scripts atuais ainda usam `print()`, o que o guia admite para o código existente, e o padrão abaixo vale para todo script novo ou refatorado.

Hoje o [`menu`](../scripts/menu.md) e o [`preparar_base_final`](../scripts/preparar_base_final.md) escrevem com `tqdm.write` dentro das barras de progresso, o [`spike_seletores`](../scripts/spike_seletores.md) imprime um relatório que **é** o produto do diagnóstico e o `checar_offline.py` reprocessa os HTMLs de `data/spike/` e imprime o resultado para leitura humana.

## Objetivos

- **Registrar progresso, falhas recuperáveis e erros de forma consistente,** com um prefixo entre colchetes que permita filtrar o log com `grep`.
- **Persistir o log em arquivo,** porque uma coleta longa precisa deixar registro do que aconteceu depois que o terminal fecha.
- **Não quebrar a barra de progresso,** que é a interface do operador durante a coleta.

## Estrutura recomendada

```python
import logging
from pathlib import Path

LOG_DIR = Path("logs")
LOG_DIR.mkdir(exist_ok=True)

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
    handlers=[
        logging.StreamHandler(),
        logging.FileHandler(LOG_DIR / f"{Path(__file__).stem}.log", encoding="utf-8"),
    ],
)
logger = logging.getLogger(__name__)
```

## Níveis e prefixos

| Nível | Quando usar | Exemplo |
|-------|-------------|---------|
| `INFO` | Progresso normal e sucesso | `logger.info("[coletado] %s (grau %s)", numero, grau)` |
| `WARNING` | Falha recuperável ou formato inesperado | `logger.warning("[erro_transitorio] %s %s", numero, motivo)` |
| `ERROR` | Exceção capturada, com o item ignorado | `logger.error("[ERRO] Processo %s %s", numero, exc)` |
| `DEBUG` | Detalhes de parsing, quando necessário | URLs e tamanho do HTML |

Na coleta, o prefixo é o próprio status (`[coletado]`, `[segredo_justica]`, `[erro_transitorio]`, `[erro_persistente]`), como o `menu` já faz, e nas demais mensagens vale `[AVISO]` ou `[ERRO]`. O prefixo fica no texto da mensagem, e não só no nível, para que o `grep` ache a linha no arquivo.

## Interrupção graciosa

Em scripts com checkpoint, trate `KeyboardInterrupt` como motivo de parada, registre que o que já foi gravado permanece e feche os recursos no `finally`, como faz o laço de `menu.executar_coleta`.

## Barra de progresso

Dentro de um laço com barra de progresso, `print()` corrompe a linha da barra, e por isso toda saída passa por `tqdm.write`. As funções de `src/` que reportam progresso recebem o escritor por parâmetro, com `log=print` como padrão para não depender do `tqdm`, e quem as chama de dentro de uma barra injeta `log=tqdm.write`, como a opção 4 do menu faz com `exportar_jsonl`.

Ao migrar para `logging`, vale o mesmo cuidado, porque um `StreamHandler` comum escreve direto no stderr e quebra a barra, e a solução é um handler que delegue a `tqdm.write`.

## Diretório `logs/`

Os logs ficam em `logs/<nome-do-script>.log`, na raiz do projeto. A pasta já está no `.gitignore` e é criada pelo próprio script, com `mkdir(exist_ok=True)`.

## Migração de `print()` para `logging`

| Antes (`print`) | Depois (`logging`) |
|-----------------|-------------------|
| `print(f"[coletado] ...")` | `logger.info("[coletado] ...")` |
| `print(f"[erro_transitorio] ...")` | `logger.warning("[erro_transitorio] ...")` |
| `print(f"[AVISO] ...")` | `logger.warning("[AVISO] ...")` |
| `print(f"[ERRO] ...")` | `logger.error("[ERRO] ...")` |

## Referências

- [Documentação do módulo `logging` do Python](https://docs.python.org/3/library/logging.html)
- [Template de script](../scripts/template_script.md), na seção Logs e Monitoramento
