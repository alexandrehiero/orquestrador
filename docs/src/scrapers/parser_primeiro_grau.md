# Parser de 1º grau – `src/scrapers/parser_primeiro_grau.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-08-10                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Dependências principais | herda de `src/scrapers/parser_base.py` |

## Contexto e Motivação

Com 19 linhas, este é o menor módulo do projeto, e o tamanho é a informação.

As capas de `cpopg` e `cposg` são parecidas o suficiente para compartilhar quase tudo, mas divergem num ponto que não tem como ser abstraído, porque **no 1º grau existe juiz e no 2º existe relator**. O [`ParserCapaBase`](parser_base.md) declara essa divergência como método abstrato e deixa cada subclasse resolvê-la, e esta classe é a implementação para o `cpopg`, com todo o resto herdado sem alteração.

A comparação entre as duas subclasses revela algo sobre a herança, já que o [`parser_segundo_grau`](parser_segundo_grau.md) sobrescreve quatro métodos e acrescenta três e este sobrescreve um. **O `ParserCapaBase` foi escrito contra o HTML de 1º grau,** e não é um denominador comum neutro entre as instâncias, mas o parser do `cpopg` com o juiz extraído para fora, o que quem for estender o projeto para outro tribunal precisa saber antes de supor que a base é genérica.

## Decisões de Arquitetura

- **`_extrair_juiz` é uma cascata de três passos que termina em desistência, não em chute.** O passo 1 é `#juizProcesso`, o identificador estável do layout tradicional, com resposta direta e sem ambiguidade. O passo 2 é `_rotulo_estrito("Juiz")`, para o layout `unj`, em que o campo pode não ter id, e a busca exige texto direto exatamente igual ao rótulo, o que impede `'Juizado Especial Cível'` de casar com `'Juiz'`. O passo 3 é `None`, sem palpite nenhum.
- **`_juiz_valido` é aplicado nos dois caminhos, inclusive no canônico.** O passo 1 não confia no id, porque um id estável poderia, em tese, trazer o texto errado, e a lista de bloqueio custa uma comparação de string. Validar os dois caminhos com o mesmo critério também garante uma única definição de "isto parece nome de juiz" no projeto, em vez de uma por caminho de extração.
- **O campo fica ausente em vez de errado.** Sem a lista de bloqueio, o passo 2 é capaz de devolver `"1ª Vara da Fazenda Pública"` como nome de juiz, por ser um texto que aparece perto do rótulo num layout em que a estrutura mudou, e uma vez no JSONL esse valor é indistinguível de um nome real, fazendo um agrupamento por juiz contar varas como pessoas. **A assimetria de custo decide,** porque um juiz que existe e não foi extraído produz um `null` a mais numa base que já tem muitos, e um juiz extraído errado contamina uma agregação inteira.
- **`GRAU = 1` deixou de ser decorativo.** O atributo sempre esteve aqui, mas ninguém o lia, e o pareamento entre grau e parser era feito por dicionários escritos à mão, um no coletor e outro no spike, repetindo o que estas classes já declaravam. Eram três afirmações sobre a mesma coisa, sem nada que as obrigasse a concordar, e `{1: ParserSegundoGrau}` seria aceito sem reclamação, rodando o parser de 2º grau sobre uma capa de 1º e devolvendo classe, partes e movimentações corretas (que vêm da base) com `juiz: None`. Derivado do atributo, em `PARSER_POR_GRAU`, **o erro deixa de ser expressável,** porque a chave é o `GRAU` da classe.
- **O roteamento tem uma fonte só,** já que o spike importa `PARSER_POR_GRAU` do coletor. Um spike que rodasse por um caminho diferente do da coleta poderia confirmar seletores que a coleta nunca usaria, o que é pior que não diagnosticar, porque produz confiança infundada.

## Alternativas Consideradas

| Alternativa | Motivo da rejeição |
|-------------|--------------------|
| Devolver a vara, o foro ou o órgão quando o juiz não for encontrado | Dado errado é pior que dado ausente, e uma agregação por juiz consumiria nomes de órgãos como se fossem pessoas, sem sinal nenhum. |
| Só o passo 1 (`#juizProcesso`) | Perderia todas as capas servidas no layout `unj`, em que o campo pode não ter id. |
| Só o passo 2 (busca por rótulo) | Descartaria o caminho mais confiável e barato em favor de uma varredura de todos os `span`, `td` e `div` da página. |
| Inverter a ordem, tentando o rótulo primeiro | Teria a mesma perda, porque a busca textual é mais cara e mais frágil que um id estável. |
| Confiar no id sem passar por `_juiz_valido` | Criaria dois critérios diferentes de "é nome de juiz" no mesmo método, e o caminho canônico ficaria sem rede de proteção. |
| Usar `if self.GRAU == 1` dentro do `ParserCapaBase`, sem subclasse | Espalharia condicionais de instância pela classe base, quando o ponto do Template Method é declarar a divergência num lugar só. |
| Tratar juiz e relator como campos separados no dict bruto | O projeto decidiu que o relator ocupa o campo `juiz` no 2º grau, e um campo só simplifica a projeção e a análise. |
| `PARSER_POR_GRAU` escrito à mão | Seriam três afirmações independentes sobre o mesmo fato, e `{1: ParserSegundoGrau}` rodaria o parser errado em silêncio. |

## Limitações Conhecidas

- **`juiz` não entra em `completude`,** cujas três bandeiras são `tem_classe`, `tem_partes` e `tem_movimentacoes`. Se `#juizProcesso` sumir do portal e o rótulo mudar de texto, toda a base passa a ter `juiz: null` sem que nada acuse, porque `_capa_suspeita` continua aprovando enquanto partes e movimentações chegam, e a detecção depende de alguém olhar a distribuição do campo depois da coleta. Ver [backlog §2](../../backlog.md).
- **Um juiz cujo sobrenome seja exatamente uma palavra da lista de bloqueio é descartado,** e `'Câmara'` é o caso nomeado no código. Nenhum critério de vocabulário resolve isso, mas o texto original preservado no bruto torna a correção futura uma reprojeção.
- **O módulo não tem lógica própria para testar isoladamente,** porque toda a mecânica (`_por_id`, `_rotulo_estrito`, `_juiz_valido`) vive na classe base e esta subclasse é a composição de três chamadas.

## Exemplo de Uso

O parser nunca é instanciado diretamente, porque quem escolhe a subclasse é o mapa derivado do atributo `GRAU`.

```python
from src.scrapers.coletor import PARSER_POR_GRAU

bruto = PARSER_POR_GRAU[1](html).parse()     # ParserPrimeiroGrau
bruto["juiz"]      # 'ALEXANDRE FRANCISCO SANTOS'   <- passo 1, via #juizProcesso
                   # None                            <- se o único candidato for uma vara
```

## Testes e Validação

Não há suíte automatizada. A validação em uso é o [`spike_seletores`](../../scripts/spike_seletores.md), que imprime o campo `juiz` junto aos demais para cada capa diagnosticada, para comparar com o que a página exibe no navegador. Sendo função pura sobre HTML, é testável com os fixtures de `data/spike/`, que o `scripts/checar_offline.py` já reprocessa sem rede. As 4 invariantes estão no [backlog de testes](../../backlog_testes.md).

No dado real, a execução do projeto `teste1` teve 2 dos 5 processos coletados com `juiz: null`, o que é coerente com a limitação de `completude` acima e é o tipo de distribuição que vale olhar depois de qualquer coleta.

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-08-10 | @alexandrehiero | Criação e testes iniciais |
| 2026-08-10 | @alexandrehiero | `GRAU` passa a alimentar o `PARSER_POR_GRAU` do coletor; o spike importa o mesmo mapa e o roteamento fica com uma fonte só |
| 2026-09-04 | @alexandrehiero | Reescrita enxuta (≤150 linhas): narrativa das 4 decisões virou lista de tópicos; código copiado removido; invariantes migradas para o backlog de testes |
| 2026-11-30 | @alexandrehiero | Texto revisado no padrão sem travessão, com a cascata do juiz descrita passo a passo e o `checar_offline` na validação |
