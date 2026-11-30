# Derivação do vínculo – `src/transformers/vinculo.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-08-10                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Dependências principais | `re` (biblioteca padrão), sem imports do projeto |

## Contexto e Motivação

Este módulo responde a uma pergunta só, **de onde este processo nasceu?**, e a resposta vira duas colunas no SQLite (`processo_pai`, `processo_pai_grau`) mais o rótulo `tipo_vinculo`, que sustentam todo o grafo de relacionamento da pesquisa.

`derivar_vinculo` é o **único escritor** de `tipo`, o que corrige o pipeline IAMSPE, em que o campo tinha dois donos, o normalizador e `vincular_pais`, e o segundo desfazia o primeiro. Dois escritores para o mesmo campo são uma condição de corrida sem concorrência, porque basta executar as etapas na ordem errada para que o valor final dependa do histórico de execução e não do dado, e como ambos gravavam valores plausíveis a divergência não aparecia como erro.

## Decisões de Arquitetura

- **O vocabulário é fechado, com quatro valores atribuídos só com evidência.** `incidente` vem do link "Processo principal" no topo ou da movimentação de origem, `recurso` da capa de 2º grau que declara o número de 1ª instância, `indefinido` de um indício cujo número é inválido ou antigo, e `sem_vinculo` da ausência de sinal de pai.
- **O grau do pai é inferido do tipo, não observado.** O incidente corre na mesma instância, logo `pai_grau = grau`, e o recurso vem da 1ª instância por definição, logo `pai_grau = 1`. São inferências do domínio jurídico e por isso ficam explícitas num lugar só.
- **O rótulo `'Ação de Conhecimento (Pai)'` foi removido,** porque afirmava duas coisas não verificadas, que o processo é ação de conhecimento, o que a `classe` já responde e podia contradizer, e que ele é pai. Ser pai não é observável na capa do próprio processo, e só se sabe quando **outro** aponta para ele, o que [`projecao.inverter_filhos`](projecao.md) calcula no export.
- **A ordem em que os candidatos entram na lista é a prioridade,** com o link do topo antes da movimentação de origem e esta antes do número de 1ª instância, sem sorteio nem heurística.
- **O incidente vence o recurso,** porque é o pai **direto**, já que um agravo que também é incidente de outro processo nasceu do incidente e só depois subiu de instância.
- **O vínculo perdedor vira observação e nunca é descartado.** O modelo guarda um pai por processo, e a informação sobre os demais fica em texto, recuperável por quem precisar.
- **Entre movimentações, vence a de data mais antiga,** porque é a que registra a origem e as posteriores são referências de tramitação. Em `_chave_data`, a data ilegível recebe `(9999, 99, 99)` e vai para o fim, para nunca virar a mais antiga por acidente, e a movimentação que cita o próprio número é ignorada antes de entrar na lista.
- **O padrão é ancorado no rótulo `processo principal`.** Despachos citam números em prosa corrida, e buscar qualquer CNJ nas movimentações transformaria toda menção de passagem em aresta de paternidade, o que é a diferença entre ler uma declaração e colher uma coincidência.
- **O DV do pai é validado antes de criar a aresta,** porque a aritmética sobre 20 dígitos custa menos que uma aresta falsa, que viraria órfão permanente e gastaria requisições da opção 3 para descobrir o que a conta já sabia.
- **A guarda de auto-referência compara o par, não só o número,** e fica no laço que percorre os candidatos, para cobrir todos os caminhos sem depender de lembrar. Comparar só o número mataria a aresta legítima `(N, 2) → (N, 1)`, que é a razão de a chave do banco ser composta.
- **`indefinido` é diferente de `sem_vinculo`.** `sem_vinculo` diz "olhei e não há sinal de pai", e `indefinido` diz "há sinal, mas não consegui transformá-lo em aresta". Juntar os dois esconderia os casos que merecem revisão, pelo mesmo raciocínio que separa `sem_dados` de `erro_transitorio` em [`status`](../status.md).
- **O tipo é decidido por um contador, não pelo texto das observações.** A condição era `any("ignorado" in o for o in obs)`, controle de fluxo passando por texto de log, e trocar `"Vínculo ignorado"` por `"Vínculo descartado"` faria todos esses registros migrarem de `indefinido` para `sem_vinculo` sem teste vermelho e sem nada de errado à vista. Hoje a variável `descartados` conta as arestas recusadas.
- **A capa de 2º grau sem número de 1ª instância deixa rastro,** porque é por esse caminho que uma quebra de seletor do `cposg` chegaria à base final, indistinguível de competência originária. O tipo continua `sem_vinculo`, já que não houve sinal, e a observação torna o caso contável sem afirmar o que não se viu.
- **Sem bruto, o padrão é `indefinido`, aplicado fora deste módulo.** `segredo_justica` e `sem_dados` chegam com `bruto=None` e nunca passam por aqui, e `sem_vinculo` afirmaria uma verificação que não aconteceu, de modo que uma consulta por processos sem pai incluiria os sigilosos como se tivessem sido conferidos. A regra vale nos dois caminhos que escrevem a coluna, `_vinculo_do_resultado` em `scripts/menu.py` na coleta e `reprojetar_vinculos` no reprocessamento.
- **O vínculo é reprojetável.** [`reprojetar_vinculos`](../store/sqlite_store.md) relê o bruto, chama esta função de novo e regrava as colunas. Antes disso, corrigir uma regra daqui valia só para o que fosse coletado dali em diante, e depois da mudança do padrão sem bruto os `segredo_justica` já gravados continuavam com `sem_vinculo`, enquanto recoletar um processo sigiloso gasta requisição sem trazer conteúdo. A reprojeção só roda quando `VERSAO_REGRA` (hoje `"1"`) difere da versão gravada no banco, e por isso toda mudança de regra precisa vir com uma versão nova.

## Alternativas Consideradas

| Alternativa | Motivo da rejeição |
|-------------|--------------------|
| Derivar o vínculo num passo posterior, sobre o banco | Foi o modelo anterior, com dois donos do campo `tipo`, em que o segundo desfazia o primeiro e o valor final dependia da ordem de execução. |
| Manter o rótulo `'Ação de Conhecimento (Pai)'` | Afirmava a classe, que já existe em campo próprio, e a paternidade, que só se sabe invertendo as arestas depois da coleta. |
| Vocabulário aberto, aceitando qualquer string descritiva | Impossibilita agregação, porque quatro valores fechados são consultáveis e texto livre não. |
| Deixar o recurso vencer o incidente | O incidente é o pai direto, já que o processo nasceu dele e só depois subiu de instância. |
| Descartar o vínculo perdedor | Perderia informação real sobre a topologia, que em `observacoes` continua recuperável. |
| Aceitar vários pais por processo | Complicaria o modelo, e o grafo deixaria de ser floresta, para representar um caso que a observação já cobre. |
| Buscar qualquer CNJ nas movimentações | Despachos citam números em prosa, e toda menção de passagem viraria aresta de paternidade. |
| Usar a movimentação mais recente | As citações posteriores são referências de tramitação, e a de origem é a primeira. |
| Ordenar datas sem tratar as ilegíveis | Uma data que não casa o padrão viraria a mais antiga e determinaria a origem do processo. |
| Não validar o DV do pai | Criaria aresta para número inexistente, que viraria órfão permanente e consumiria requisições da opção 3. |
| Guarda de auto-referência só comparando o número | Mataria a aresta legítima `(N, 2) → (N, 1)`, razão de a chave do banco ser `(processo, grau)`. |
| Um único valor para "sem pai" | Juntaria "não há sinal" e "há sinal que não resolvi", escondendo os casos que merecem revisão. |
| Decidir o tipo procurando `"ignorado"` nas observações | Seria controle de fluxo por texto de log, e reescrever a mensagem mudaria o tipo de todos esses registros em silêncio. |
| Deixar a capa de 2º grau sem 1ª instância passar sem observação | É por esse caminho que uma quebra de seletor do `cposg` chegaria à base final, indistinguível de competência originária. |
| Classificar essa capa como `indefinido` | Inventaria um indício que a página não trouxe, enquanto a observação registra o caso sem afirmar o que não se viu. |
| `sem_vinculo` como padrão para registro sem bruto | Afirmaria "olhei e não há sinal de pai" sobre uma capa que a coleta não chegou a ver. |
| Recoletar para aplicar uma regra de vínculo nova | Gastaria requisições para reprocessar dado que já está no banco, e o bruto guardado tem tudo de que esta função precisa. |
| Derivar o vínculo na projeção, abandonando as colunas | `orfaos()` e `vinculos()` deixariam de ser SQL, e a reprojeção mantém a coluna recalculando seu conteúdo. |

## Limitações Conhecidas

- **Um processo tem no máximo um pai.** O modelo é floresta, não grafo geral, e o segundo vínculo vira texto em `observacoes`, recuperável por leitura mas não por consulta.
- **O grau do pai é inferido, nunca observado,** e um incidente que tramite em instância diferente da do processo principal seria registrado com o grau errado.
- **O tipo não é validado depois daqui,** porque a [projeção](projecao.md) copia `reg.get("tipo_vinculo")` direto para o JSONL, sem conferir contra o vocabulário.
- **`_dv_ok` reimplementa o cálculo que `NumeroProcesso.dv_esperado` já faz.** Isso mantém o módulo puro ao custo de duas cópias da regra mais delicada do projeto, como registra o [backlog §1](../../backlog.md).
- **`_PADRAO_PAI_MOV` embute a máscara CNJ em vez de reaproveitá-la,** e é a cópia mais fácil de esquecer num ajuste, porque está escondida dentro de outro padrão.
- **O rótulo `'processo principal'` é uma lista de uma frase só.** Se o e-SAJ escrever "autos principais" ou "processo de origem", a movimentação deixa de ser reconhecida, sem erro e sem observação.
- **O ramo da capa de 2º grau sem 1ª instância tem um exemplo só.** Das três capas de 2º grau em `data/spike/`, só `30000018920228269013_g2.html`, do Colégio Recursal, chega ao `elif` e produz a observação, e nenhuma asserção confere isso.

## Exemplo de Uso

```python
from pathlib import Path
from src.scrapers.coletor import PARSER_POR_GRAU
from src.transformers.vinculo import derivar_vinculo

html = Path("data/spike/30000042520198260000_g2.html").read_text(encoding="utf-8")
bruto = PARSER_POR_GRAU[2](html).parse()
derivar_vinculo(bruto, 2, "30000042520198260000")
# {'tipo': 'recurso', 'processo_pai': '10110499020188260066',
#  'processo_pai_grau': 1, 'observacoes': []}
```

Na coleta, `_vinculo_do_resultado` em `scripts/menu.py` faz essa chamada só quando há bruto, usa `INDEFINIDO` quando não há e anexa `observacoes` ao bruto. As três primeiras chaves viram colunas em `registrar_resultado`, e `observacoes` chega à base final pela projeção.

## Testes e Validação

Não há suíte automatizada. O módulo é puro, recebe dict, int e str e devolve dict, sem precisar de HTML nem de rede. `scripts/checar_offline.py` imprime o vínculo derivado das capas de `data/spike/`, sem asserção, e é a única execução sobre dado real. Em 2026-11-30 ele devolve `incidente` para duas capas, `recurso` para uma e `sem_vinculo` para três, além de um `recurso` numa capa de identidade divergente, que a coleta real descartaria antes do parser. As 9 invariantes que valeria fixar estão no [backlog de testes](../../backlog_testes.md).

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-08-10 | @alexandrehiero | Criação e testes iniciais |
| 2026-08-11 | @alexandrehiero | Os três pontos em aberto viraram correção de código; registrados como decisões |
| 2026-08-11 | @alexandrehiero | `reprojetar_vinculos` no store: a limitação "corrigir vínculo exige recoleta" deixou de existir |
| 2026-09-04 | @alexandrehiero | Reescrita enxuta (≤150 linhas). Removida a limitação "a reprojeção não reescreve as observações", que o código já contradiz: `reprojetar_vinculos` reescreve `bruto["observacoes"]` |
| 2026-11-30 | @alexandrehiero | Texto revisado no padrão sem travessão, exemplo sobre uma capa real do spike, `VERSAO_REGRA` como condição da reprojeção e contagem do `checar_offline` atualizada, que agora passa pelo ramo de 2º grau sem 1ª instância |
