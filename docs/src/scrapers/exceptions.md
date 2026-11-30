# Exceções de domínio – `src/scrapers/exceptions.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-08-10                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Dependências principais | nenhuma, porque é um módulo folha sem imports |

## Contexto e Motivação

O [`NumeroProcesso`](numero_processo.md) (validação de entrada), o [`EsajClient`](esaj_client.md) (rede) e o [`coletor`](coletor.md) (decisão sobre a página) precisam falar dos mesmos erros, e o [`menu`](../../scripts/menu.md) e o [`spike_seletores`](../../scripts/spike_seletores.md) precisam capturá-los. Concentrar as exceções num módulo sem dependência nenhuma deixa cada camada importá-las sem importar as outras, o que evita imports circulares entre o value object, o cliente e quem lê a página.

O módulo carrega, porém, uma decisão maior que a organização de imports, porque **a hierarquia codifica quem pode ser capturado e quem tem de derrubar a execução**.

## Decisões de Arquitetura

- **`EsajError` é o guarda-chuva de "esta falha é deste processo, siga para o próximo".** Quem quer capturar tudo o que veio do e-SAJ usa a base, como o `spike_seletores`, que assim não aborta o diagnóstico num número que falhou, e quem quer ser específico captura a subclasse. O próprio `coletor` levanta a base em `_exibir_movimentacoes`, para recusa do e-SAJ, página sem tabela e paginação sem fim, e a captura logo em seguida.
- **`EsajRequisicaoError(EsajError)` é a falha de rede que sobreviveu às retentativas,** levantada só depois de esgotar `max_tentativas`, e `coletar_um` a converte em `erro_transitorio` sem tocar no grau seguinte.
- **`EsajIndisponivelError` não herda de `EsajError`, de propósito, e essa é a decisão central do módulo.** A herança é o mecanismo de controle, porque, fora da árvore de `EsajError`, a exceção passa por todo `except EsajError` do projeto por construção, e nenhum `except` bem-intencionado consegue engolir o disjuntor por descuido. Se ela fosse `EsajError`, uma queda do portal faria o script queimar ~12 s por número numa fila de centenas de milhares, marcando tudo como falha.
- **`NumeroProcessoInvalido` herda de `ValueError`, não de `EsajError`.** Número CNJ malformado é erro de entrada, que acontece antes de qualquer requisição, e herdar de `ValueError` mantém a semântica que se espera de um construtor que recebeu argumento inválido. Ficar fora de `EsajError` também importa, já que um número inválido não deve contar como falha de coleta nem alimentar o disjuntor.
- **Só o tamanho diferente de 20 levanta,** e o dígito verificador incorreto não vira exceção, porque quem decide o que fazer com ele é o chamador.
- **`_levantar_falha` sempre levanta uma das duas exceções e nunca retorna.** `_get` depende disso, já que não há `return` depois do laço de retentativa e um caminho que retornasse devolveria `None` como se fosse HTML. O contrato ficou no nome justamente porque antes vivia num comentário.

### A hierarquia, e o que cada ramo autoriza

| Exceção | Herda de | O que autoriza |
|---|---|---|
| `EsajError` | `Exception` | Falha deste processo, siga adiante |
| `EsajRequisicaoError` | `EsajError` | Falha de rede depois de esgotar as 3 tentativas |
| `EsajIndisponivelError` | `RuntimeError` | **Parada geral**, fora da árvore de `EsajError` |
| `NumeroProcessoInvalido` | `ValueError` | Erro de entrada, antes de qualquer requisição |

## Alternativas Consideradas

| Alternativa | Motivo da rejeição |
|-------------|--------------------|
| Uma única exceção com um campo `fatal=True/False` | O `except` deixaria de discriminar, e todo ponto de captura teria de lembrar de reerguer quando `fatal` fosse verdadeiro. Esquecer isso em **um** lugar reintroduz a falha que o disjuntor existe para evitar, enquanto a hierarquia faz o mecanismo de exceções trabalhar por nós. |
| `EsajIndisponivelError` herdando de `EsajError` | Seria capturada por todo `except EsajError` do projeto, e a queda do e-SAJ marcaria a fila inteira como falha ao custo de ~12 s por número. |
| Definir cada exceção no módulo que a levanta | Import circular entre `numero_processo`, `esaj_client` e quem lê a página. |
| `NumeroProcessoInvalido` herdando de `EsajError` | Confundiria erro de entrada com erro de rede, e um `.txt` com números malformados inflaria as métricas de falha e poderia contar para o disjuntor. |
| Levantar exceção também para DV inválido | Tiraria a decisão do chamador, que dá respostas diferentes ao mesmo fato, porque na entrada o número vai para `numeros_invalidos.txt` e num relacionamento vira observação e o vínculo é ignorado. |

## Limitações Conhecidas

- **Nenhuma exceção carrega contexto estruturado.** `EsajRequisicaoError` embute a URL na mensagem em vez de expor um atributo `url`, e agregar falhas por endpoint exige ler a string.
- **`EsajIndisponivelError` herda de `RuntimeError`, não de `BaseException`.** Um `except Exception` genérico ainda a captura, e a única barreira efetiva é não escrever `except Exception` no caminho de coleta. O `spike_seletores` usa esse padrão no laço de `main()`, o que é aceitável lá porque é diagnóstico e não grava nada.
- **Não há exceção para "página não reconhecida" nem para "seleção irresolvível".** `coletar_um` devolve esses casos como `ResultadoColeta` com status `erro_transitorio` e um `motivo` em texto, porque fluxo de controle por exceção para casos esperados foi rejeitado.

## Exemplo de Uso

```python
from src.scrapers.exceptions import (
    EsajError, EsajIndisponivelError, EsajRequisicaoError, NumeroProcessoInvalido,
)

issubclass(EsajRequisicaoError, EsajError)       # True  -> falha deste processo
issubclass(EsajIndisponivelError, EsajError)     # False -> atravessa todo except EsajError
issubclass(NumeroProcessoInvalido, ValueError)   # True  -> erro de entrada, antes da rede
```

As capturas reais estão em `coletar_um` (`src/scrapers/coletor.py`), que converte `EsajRequisicaoError` e `EsajError` em `erro_transitorio` sem avançar de grau, e em `executar_coleta` (`scripts/menu.py`), único ponto que captura `EsajIndisponivelError`, para de submeter e drena o que já está em voo, porque esses resultados foram pagos.

## Testes e Validação

Não há suíte automatizada. O módulo é puro, sem I/O e sem dependências, e é **o candidato mais barato a receber os primeiros testes do projeto**, já que basta afirmar que `issubclass(EsajIndisponivelError, EsajError)` é `False`, a invariante da qual todo o resto depende.

O comportamento de ponta a ponta se verifica desligando a rede durante a opção 1, e depois de 20 falhas seguidas a execução precisa parar e imprimir a mensagem de interrupção, em vez de continuar consumindo a fila. As 2 invariantes estão no [backlog de testes](../../backlog_testes.md).

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-08-10 | @alexandrehiero | Criação e testes iniciais |
| 2026-08-10 | @alexandrehiero | Correção: `_registrar_falha` → `_levantar_falha`; o exemplo tratava o retorno de `falha()` como booleano, quando hoje é `(abrir, falhas_seguidas)` |
| 2026-09-04 | @alexandrehiero | Reescrita enxuta (≤150 linhas): código copiado removido; a hierarquia virou diagrama; invariantes migradas para o backlog de testes |
| 2026-11-30 | @alexandrehiero | Texto revisado no padrão sem travessão, hierarquia em tabela, exemplo sem código copiado e `EsajError` levantada pelo próprio coletor nas movimentações |
