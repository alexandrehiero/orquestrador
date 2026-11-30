# Nomes das partes – `src/transformers/nomes.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-10-23                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Dependências principais | `re` e `unicodedata`, sem dependências externas |

## Contexto e Motivação

Uma consulta por `Fazenda Pública do Estado de São Paulo (FESP)` precisa achar os processos das duas bases. O GPDR formatou os nomes na v1 e unificou grafias na v7, e este módulo aplica as mesmas regras, copiadas de `normalize.py` e `unificacao.py`. Não é detalhe, porque na lista de 2025 **276 mil nomes do polo passivo** caem numa das grafias que a v7 unificou, e só a Fazenda aparece em cinco formas, como `FAZENDA DO ESTADO DE SÃO PAULO`, `Estado de São Paulo` e `Fazenda Publica do Estado de Sao Paulo`.

## Decisões de Arquitetura

- **São duas etapas, na ordem do GPDR, primeiro a forma e depois a unificação.** A unificação compara contra nomes já formatados, e o alvo (`… (FESP)`) nunca passa pela formatação, que o deixaria `(fesp)`.
- **A forma capitaliza as palavras, põe as partículas em minúsculo e preserva as siglas,** como em `Maria da Silva` e `IAMSPE` (`PARTICULAS` e `SIGLAS`). A acentuação diferencia (`José` não é `Jose`), e `NÃO HÁ REGISTRO`, sentinela do e-SAJ em `SENTINELAS`, fica intacto para não virar a pessoa `Não Há Registro`.
- **Só entram as regras da v7 que são tabelas fechadas,** as 2 grafias de advogado conferidas na OAB (`GRAFIAS_UNIFICADAS`) e os 3 entes do polo passivo (`ENTES_POLO_PASSIVO`). A regra das sociedades individuais de advocacia fica de fora, porque troca o nome quando o titular sem sufixo existe **na própria base**, uma decisão medida e tomada para o GPDR.
- **Os entes só valem para pessoas do polo passivo,** porque `Estado de São Paulo` no polo ativo é outro papel processual. Ali `chave_comparacao` ignora acento, caixa e pontuação, exceção que vale só para essa lista fechada de instituições, e é assim que 9 grafias alcançam dezenas de variantes reais.
- **A desduplicação vem depois das trocas,** num `dict` que guarda a ordem de primeira aparição, para que duas grafias que viram a mesma pessoa deixem de contar duas vezes e a ordem se mantenha entre execuções. As trocas e os colapsos são contados em `nomes_unificados_grafia`, `nomes_unificados_ente` e `nomes_colapsados`, que chegam ao `.meta.json` da base final.

## Alternativas Consideradas

| Alternativa | Motivo da rejeição |
|-------------|--------------------|
| Manter os nomes como o e-SAJ entrega | A mesma instituição apareceria em cinco grafias, e consultas entre as bases não casariam. |
| Aplicar também a regra das sociedades | Depende do vocabulário da base inteira e foi decidida para o GPDR. |
| Unificar por semelhança de texto | Nenhuma regra do GPDR é inferida, e toda troca é decisão humana declarada. |

## Limitações Conhecidas

- **Variantes fora da lista ficam intactas,** como na v7. `CBPM - CAIXA BENEFICENTE DA POLÍCIA MILITAR` (832 em 2025) começa pela sigla e não casa nenhuma das 9 grafias, e `São Paulo Previdência` sem a sigla também não.
- **`capitalize()` achata nomes com apóstrofo,** e `D'Angelo` vira `D'angelo`, igual ao GPDR.

## Exemplo de Uso

Na base final, quem chama é [`estrutura_gpdr`](estrutura_gpdr.md), para as pessoas e os representantes de cada polo.

```python
from collections import Counter
from src.transformers import nomes

nomes.normalizar_nomes(["FAZENDA DO ESTADO DE SÃO PAULO", "Estado de São Paulo"], True, Counter())
# ['Fazenda Pública do Estado de São Paulo (FESP)']
```

## Testes e Validação

Os 5.003 nomes da v7 do GPDR reformatados por `formatar_nome` saíram **sem nenhuma mudança**, o que mostra que a formatação é idempotente sobre a saída do GPDR.

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-10-23 | @alexandrehiero | Criação, portado do GPDR |
| 2026-11-30 | @alexandrehiero | Texto revisado no padrão sem travessão, com as tabelas e os contadores pelo nome do código |
