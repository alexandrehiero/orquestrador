# Vocabulário de status – `src/status.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-08-10                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Dependências principais | nenhuma, porque é um módulo folha sem imports do projeto |

## Contexto e Motivação

Este módulo não executa nada, já que guarda apenas as constantes do vocabulário de status e a docstring que explica por que elas precisam morar num lugar só.

Antes existiam **três declarações independentes** das mesmas strings, em `coletor`, `sqlite_store` e `projecao`, e o modo de falha dessas cópias é característico do projeto inteiro. Enquanto concordam nada quebra, e no dia em que uma muda nenhum import falha, nenhuma exceção sobe e nenhum teste acusa. O coletor gravaria `"segredo_justica"`, o store aceitaria porque a string está na sua própria lista, e a projeção, com a terceira cópia já divergente, cairia no `else` e escreveria no JSONL que o processo deu erro persistente.

O resultado seria um registro plausível, internamente consistente e factualmente errado, a mesma classe de falha que a [regra central do coletor](scrapers/coletor.md) impede na camada de roteamento. Hoje, além da fonte única, a [`projecao`](transformers/projecao.md) denuncia um status desconhecido com a observação `Status não reconhecido pela projeção`, em vez de rotulá-lo como erro.

## Decisões de Arquitetura

- **O módulo é neutro e não importa nada do projeto.** Se o vocabulário morasse no `sqlite_store`, o `scrapers/coletor` passaria a depender da camada de persistência, que ele não deve conhecer por ser uma função pura que não grava nada.
- **São cinco status, e os comentários descrevem a consequência operacional, não o significado.** A distinção de mais peso é entre `sem_dados` e `erro_transitorio`, que é a diferença entre "perguntei e não existe" e "não consegui perguntar". `sem_dados` sai da fila automática e `erro_transitorio` volta a ela, de modo que trocar um pelo outro grava uma afirmação falsa e permanente. Um `sem_dados` só volta à fila por decisão explícita, na reabertura das rotas novas (`menu.reabrir_rotas_novas`, opção 5) ou na atualização da base (opção 6).
- **`segredo_justica` é terminal mas não é ausência de dado,** porque o grau observado acompanha o registro e a instância em que o processo tramita não é informação sigilosa.
- **`STATUS_TERMINAIS` e `STATUS_EXPORTAVEIS` têm nomes diferentes porque respondem a perguntas diferentes,** "isto sai da fila?" e "isto vira linha do JSONL?". Coincidem hoje porque `erro_transitorio` é o único status que não é resultado de nada, e sim fila de trabalho, sem o que exportar.
- **`TETO_TENTATIVAS_PADRAO` (5) mora aqui e não no `sqlite_store`.** É a única constante que não é string de status, e a exceção se justifica porque o número define quando `erro_transitorio` vira `erro_persistente`, de modo que sem ele o vocabulário teria os dois estados e não a aresta entre eles. Que a transição seja um `UPDATE` no SQLite é detalhe de implementação, e a regra é de domínio. É também o que fecha o ciclo das decisões conservadoras do pipeline, já que `_capa_suspeita` reprova capas legítimas de propósito e isso só é sustentável porque o falso positivo sai da fila em cinco tentativas.
- **`GRAU_INDETERMINADO` vale `0`, nunca `NULL`.** O SQLite aceita `NULL` em PRIMARY KEY e, como `NULL != NULL`, a chave `(processo, grau)` deixaria de barrar duplicatas justamente nos registros sem observação, que são os mais reprocessados. O sentinela `0` compara, indexa e colide como qualquer outro valor.
- **`INFORMATIVIDADE` ordena o que cada status diz sobre o processo,** com `coletado` (3) acima de `segredo_justica` (2), de `sem_dados` (1) e dos dois erros (0). A atualização da base (opção 6 do [`menu`](../scripts/menu.md)) nunca troca um resultado por outro abaixo dele, porque um `coletado` que volta como `sem_dados` é mais provavelmente tropeço do e-SAJ do que processo que deixou de existir. Mora aqui pela razão do teto, por ser regra de transição entre status.
- **As situações da rodada de atualização são vocabulário à parte.** `ATUALIZACAO_PENDENTE`, `ATUALIZACAO_FEITA`, `ATUALIZACAO_MANTIDA` e `ATUALIZACAO_DESISTIDA` valem `pendente`, `atualizado`, `mantido` e `desistido` e vivem na tabela `atualizacao` do [`sqlite_store`](store/sqlite_store.md), porque a falha de uma atualização gravada como status em `registro` apagaria ou duplicaria o dado que a atualização veio renovar.
- **Há duas origens, `lista` e `orfao`,** para o número que veio do arquivo de entrada e para o que foi descoberto na coleta como alvo de um vínculo fora da lista, o que permite separar a base pedida da base descoberta.

### Os cinco status, e o que cada um autoriza

| Status | Significado | Volta à fila? | Exportável? | Grau |
|---|---|---|---|---|
| `coletado` | A capa foi lida e analisada | Não | Sim | Observado |
| `segredo_justica` | O e-SAJ exigiu senha, e o grau é conhecido mas o conteúdo não | Não | Sim | Observado |
| `sem_dados` | O e-SAJ afirmou explicitamente que o processo não existe | Não | Sim | `0` |
| `erro_transitorio` | Não foi possível perguntar, por rede, layout ou seleção irresolvível | **Sim** | **Não** | `0` |
| `erro_persistente` | Estourou o teto e saiu da fila automática para revisão manual | Não | Sim | `0` |

### Quem consome o quê

| Módulo | Constantes importadas |
|---|---|
| `scrapers/coletor.py` | `COLETADO`, `ERRO_TRANSITORIO`, `GRAU_INDETERMINADO`, `SEGREDO_JUSTICA`, `SEM_DADOS` |
| `store/sqlite_store.py` | `COLETADO`, `ERRO_TRANSITORIO`, `ERRO_PERSISTENTE`, `GRAU_INDETERMINADO`, `SEGREDO_JUSTICA`, `ORIGEM_LISTA`, `STATUS_EXPORTAVEIS`, `STATUS_TERMINAIS`, `TETO_TENTATIVAS_PADRAO`, `INFORMATIVIDADE` e os quatro `ATUALIZACAO_*` |
| `transformers/projecao.py` e `aggregators/consolidacao.py` | `COLETADO`, `ERRO_PERSISTENTE`, `GRAU_INDETERMINADO`, `SEGREDO_JUSTICA`, `SEM_DADOS` |
| `transformers/estrutura_gpdr.py` e `aggregators/exportador_gpdr.py` | `GRAU_INDETERMINADO` |
| `scripts/menu.py` | `ERRO_TRANSITORIO`, `ORIGEM_LISTA`, `ORIGEM_ORFAO` e os quatro `ATUALIZACAO_*` |
| `scripts/preparar_base_final.py` | `ERRO_PERSISTENTE`, `ORIGEM_LISTA`, `SEM_DADOS`, `TETO_TENTATIVAS_PADRAO` |

`coletor`, `sqlite_store` e `projecao` são os módulos que antes mantinham cópias, o `menu` é o script que os orquestra e os demais vieram com a base final na estrutura do GPDR.

## Alternativas Consideradas

| Alternativa | Motivo da rejeição |
|-------------|--------------------|
| Manter as três declarações independentes | Nada as amarrava, e a divergência não levantava erro em lugar nenhum, porque o valor não reconhecido caía no `else` da projeção e virava "erro persistente" em silêncio. |
| Colocar o vocabulário no `store/sqlite_store.py` | É onde os status são validados, mas faria `scrapers/coletor` importar da camada de persistência, que ele não deve conhecer. |
| Colocar o vocabulário no `scrapers/coletor.py` | Inverteria o problema, porque `store` e `transformers` passariam a depender do scraper para ler o próprio banco. |
| Usar `enum.Enum` em vez de constantes de string | Os valores vão direto para colunas TEXT e para o JSONL, e um `Enum` exigiria `.value` em cada gravação e comparação sem ganhar validação onde ela importa, que é a leitura do banco, onde a string já chega solta. |
| Deixar `TETO_TENTATIVAS_PADRAO` no `sqlite_store` | O número é a regra de transição entre dois status, não detalhe de armazenamento, e separá-lo deixaria documentados os dois estados sem a aresta entre eles. |
| `NULL` para grau desconhecido, em vez de `0` | O SQLite aceita `NULL` em PRIMARY KEY e `NULL != NULL`, então a chave pararia de barrar duplicatas nos registros sem observação. |
| Manter uma constante `TODOS`, como documentação executável | Nenhum módulo a importava, e numa base recém-criada constante sem consumidor é dívida nova a não contrair. |
| `scripts/menu.py` obter `ERRO_TRANSITORIO` pelo reexport do `coletor` | Funciona, mas o mesmo arquivo mostraria duas procedências para o mesmo vocabulário, sugerindo dois donos onde há um. |

## Limitações Conhecidas

- **`STATUS_EXPORTAVEIS` é o mesmo objeto que `STATUS_TERMINAIS`, não uma cópia.** São tuplas, então não há risco de mutação compartilhada, mas os dois nomes não podem divergir, nem por acidente nem por intenção, sem alterar essa linha.
- **Só dois pontos validam o status gravado.** `registrar_resultado` e `registrar_atualizacao`, do `sqlite_store`, levantam `ValueError` para status fora de `STATUS_TERMINAIS`, e fora deles uma string arbitrária entraria sem reclamação, porque a fonte única elimina a divergência entre módulos sem introduzir checagem de tipo. Também não há tupla com o vocabulário completo, já que `STATUS_TERMINAIS` cobre quatro dos cinco. Ver [backlog §2](../backlog.md).
- **O módulo documenta os nomes, não a máquina.** Que `erro_transitorio` vire `erro_persistente` em `registrar_erro` e que `sem_dados` só volte à fila por reabertura explícita são fatos que vivem no `sqlite_store`, no `coletor` e no `menu`, e quem ler só este arquivo conhece o vocabulário sem conhecer as transições.
- **`GRAU_INDETERMINADO` é usado como grau e como sentinela de "sem observação".** As duas leituras coincidem hoje, mas um grau 0 legítimo tornaria o valor ambíguo, o que é uma aposta sobre o domínio e não uma garantia estrutural.

## Exemplo de Uso

```python
from src.status import (
    ERRO_TRANSITORIO, SEM_DADOS, STATUS_TERMINAIS, TETO_TENTATIVAS_PADRAO,
)

SEM_DADOS in STATUS_TERMINAIS          # True  -> sai da fila automática
ERRO_TRANSITORIO in STATUS_TERMINAIS   # False -> volta à fila da opção 2
TETO_TENTATIVAS_PADRAO                 # 5     -> depois disso, revisão manual
```

## Testes e Validação

O módulo não tem comportamento a exercitar, porque são atribuições de constantes, e sua correção se confere por leitura. A conferência que substitui um teste é buscar em `src/` e `scripts/` as cinco strings entre aspas (`"coletado"`, `"segredo_justica"`, `"sem_dados"`, `"erro_transitorio"` e `"erro_persistente"`), que hoje só aparecem em `src/status.py`. Qualquer ocorrência nova fora daqui é uma quarta cópia nascendo, e é esse o sinal que este módulo existe para tornar visível. As 3 invariantes estão no [backlog de testes](../backlog_testes.md).

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-08-10 | @alexandrehiero | Criação: extração do vocabulário antes duplicado em `coletor`, `sqlite_store` e `projecao` |
| 2026-08-10 | @alexandrehiero | `TODOS` removido (constante sem consumidor); `scripts/menu.py` passa a importar `ERRO_TRANSITORIO` daqui, não reexportado pelo `coletor` |
| 2026-09-04 | @alexandrehiero | Reescrita enxuta (≤150 linhas): narrativa das 7 decisões virou lista de tópicos; os cinco status viraram tabela; invariantes migradas para o backlog de testes |
| 2026-10-29 | @alexandrehiero | `INFORMATIVIDADE` e as situações `ATUALIZACAO_*` da rodada de atualização (opção 6) |
| 2026-11-30 | @alexandrehiero | Texto revisado no padrão sem travessão, consumidores atualizados com a base final, `registrar_atualizacao` como segundo ponto de validação e reabertura explícita de `sem_dados` |
