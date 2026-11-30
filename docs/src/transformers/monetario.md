# Correção monetária – `src/transformers/monetario.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-10-23                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Dependências principais | `csv`, `decimal` e `dataclasses`, sem dependências externas |

## Contexto e Motivação

`processo.valorCorrigido` da base do GPDR leva o valor da ação ao Real e ao poder de compra de junho de 2026. Para que um valor corrigido signifique o mesmo nas duas bases, este módulo é uma **cópia deliberada** de `Codigos_dados_GPDR/src/monetary.py`, que gerou o campo na v2 daquela base, já que os dois projetos não compartilham pacote e os dois se chamam `src`.

São duas operações, e as duas são necessárias. A conversão de moeda muda a unidade de conta, porque Cr$ de 1981 e R$ de hoje são unidades diferentes, e a correção pelo IPCA repõe o poder de compra. Fazer só a primeira produz números absurdos, como Cr$ 620.000 que viram R$ 0,0000002, e fazer só a segunda mistura unidades.

## Decisões de Arquitetura

- **A referência é a mesma do GPDR, `COMPETENCIA_REFERENCIA = "2026-06"`,** porque mudá-la muda todos os valores e quebra a comparação entre as bases.
- **A moeda sai do símbolo e do ano do CNJ juntos.** `Cr$` existiu em três períodos e nos anos de troca convivem duas moedas, por isso `era_de` procura em `ERAS` a era daquele símbolo que contém o ano. `Cr$` e `CR$` são moedas diferentes, separadas por fator 1.000, e a comparação nunca normaliza a caixa.
- **A competência é o mês da distribuição quando ela cai no ano do CNJ, e senão o ano do CNJ com junho.** A distribuição de outro ano marca outro evento, tipicamente uma redistribuição, e `MES_PADRAO = "06"` fica no meio do ano para minimizar o erro médio. O vocabulário de `fonteCompetencia` é o do GPDR, `ultimaDistribuicao` e `ano_cnj`.
- **A competência conferida à mão não veio junto,** porque `competencias_conferidas.csv` é trabalho humano sobre processos do GPDR, e aqui só vale a regra automática.
- **O cálculo usa `Decimal` com 40 dígitos, num contexto local,** que é a precisão do GPDR, sem alterar o contexto global do processo, como o GPDR fazia com `getcontext().prec = 40` na importação.
- **`carregar_ipca` lê a tabela 1737 do SIDRA como ela vem,** transposta, com os meses em colunas e os valores na linha `Brasil`, em UTF-8 ou latin-1, e reconhece o mês pelas três primeiras letras, o que funciona com ou sem acento.
- **Os dois números-índice ficam no documento,** em `indiceOrigem` e `indiceReferencia`, para que a conta se refaça sem a tabela nem este código, multiplicando o nominal pela referência e dividindo pela origem.
- **O status diz por que uma etapa falhou.** Ele vale `convertido`, `fora_da_serie_ipca` (antes de dez/1979 ou competência não publicada) ou `moeda_nao_identificada` (símbolo e ano sem era, como o `$` isolado descrito nas limitações).

## Alternativas Consideradas

| Alternativa | Motivo da rejeição |
|-------------|--------------------|
| Importar o módulo do GPDR por caminho relativo | Os dois pacotes se chamam `src`, e o segundo sombrearia o primeiro. |
| Referência no mês mais recente do IPCA | Os valores deixariam de ser comparáveis com o GPDR, que fixou 2026-06. |
| `float` em vez de `Decimal` | O fator de 1981 até hoje passa de 10¹¹, e o arredondamento divergiria do GPDR. |

## Limitações Conhecidas

- **A cópia pode divergir do GPDR.** Se o GPDR mudar a regra, esta cópia não acompanha sozinha, e é a conferência descrita abaixo que denuncia a diferença.
- **Valor sem símbolo chega como `R$`** (ver [`estrutura_gpdr`](estrutura_gpdr.md)).
- **O `$` isolado vem do site, não de captura antiga.** Na Consulta de Requisitórios do DEPRE, alguns precatórios recentes trazem a moeda digitada como `Rs$` ou `Cr$`, que [`limpeza.moeda_do_valor`](limpeza.md) reduz a `$`, e o valor sai como `moeda_nao_identificada` (10 em 2021, 16 em 2022, 33 em 2023, 29 em 2024 e 10 em 2025). Recoletar não muda o resultado, e mesmo `Cr$` não teria era em 2022. Tratá-los como reais está no [backlog](../../backlog.md).

## Exemplo de Uso

Na base final, quem chama é [`estrutura_gpdr.projetar`](estrutura_gpdr.md), sempre que o documento tem `valor_acao`.

```python
from pathlib import Path
from src.transformers import monetario

ipca = monetario.carregar_ipca(Path("data/ipca_mensal.csv"))
bloco = monetario.valor_corrigido(22635.82, "R$", "00000073620258260383", "2025-01-08", ipca)
# {'moedaOriginal': 'R$', 'brlNominal': Decimal('22635.82'), 'brlAtualizado': Decimal('24356.17'),
#  'competencia': '2025-01', 'fonteCompetencia': 'ultimaDistribuicao', ...}
```

## Testes e Validação

O módulo foi conferido contra a v7 do GPDR em 3.003 documentos, inclusive em Cr$ e CR$, recalculados a partir do `valorAcao`, da moeda e da data de cada um, com **nenhuma diferença** em todas as chaves do bloco.

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-10-23 | @alexandrehiero | Criação, portado do GPDR |
| 2026-11-19 | @alexandrehiero | Origem do `$` isolado (Consulta de Requisitórios) e contagem por ano |
| 2026-11-30 | @alexandrehiero | Texto revisado no padrão sem travessão, com a leitura da tabela do SIDRA e o ano do CNJ como ano da era |
