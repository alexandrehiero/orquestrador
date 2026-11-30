# Atualizando um notebook que já coleta

Esta é a sequência para levar à versão nova do código cada computador que tem uma coleta do [`menu`](../scripts/menu.md) em andamento ou terminada. A versão de 2026-10-29 trouxe duas correções de rota e duas opções novas, e as de novembro ampliaram quem recebe no precatório.

- **Processos do Colégio Recursal (origem `9xxx`) eram gravados como `sem_dados`,** um resultado final que nunca mais era tentado, e na base de 2025 eram 7.498, nenhum com dado.
- **Processos do DEPRE (origem `0500`) estouravam o teto de tentativas** e paravam em `revisao_manual.txt`.
- **A opção 5 reabre e recoleta esses dois grupos,** e a opção 6 recoleta a base inteira sem nunca piorar um registro.
- **No precatório, quem recebe passa a sair em `autores`,** isto é, a sucessora do credor e, desde a versão de 2026-11-16, também o favorecido, o cessionário e o inventariante (`Invtante`). Nada disso pede recoleta, porque a opção 4 corrige o que já está no banco.

Interromper o menu é seguro em qualquer ponto, porque cada processo é uma transação e rodar a mesma opção de novo continua de onde parou.

## Comandos

Os comandos são para o PowerShell, na pasta do projeto.

```powershell
# 1. Feche o menu (opção 0 ou Ctrl+C) e atualize o código e as dependências
git pull
uv sync

# 2. Só se o banco NÃO estiver em data/bancos, aponte a pasta na mesma janela
$env:ORQUESTRADOR_DB_DIR = 'C:\dados_coleta'

# 3. Abra o menu do MESMO projeto de antes, porque o nome define banco e saída
uv run python scripts/menu.py <nome_do_projeto>
```

Sem Git, copie a pasta do projeto **sem** `data/` e `.venv/`, para que os bancos e as listas do notebook fiquem onde estão, e depois rode o `uv sync`.

## No menu, nesta ordem

| Passo | Opção | Quando | O que conferir |
|---|---|---|---|
| 1 | **5** | Sempre, uma vez | O cabeçalho lista quantos `9xxx` e `0500` foram reabertos, e o resumo quantos viraram `coletado` |
| 2 | **5** de novo | Se a 5 foi interrompida | "Nenhum processo do Colégio Recursal ou do DEPRE pendente" encerra |
| 3 | **2** | Se o resumo mostrar falhas pendentes | `falhas_pendentes.txt` esvazia |
| 4 | **1** | Se a lista ainda não terminou | Continua de onde parou, já pelas rotas novas |
| 5 | **4** | No fim | `base_final.jsonl` regenerado, já com quem recebe como autor nos precatórios |
| 6 | **3** e **4** | Se a 4 apontar órfãos | "Nenhum órfão" encerra o ciclo |

A reabertura da opção 5 acontece **uma vez por banco**, porque depois dela um `sem_dados` dessas origens já veio da rota certa e é resultado legítimo. Rodar a 5 de novo só recoleta o que ficou pendente.

Enquanto um processo reaberto não é recoletado, ele fica fora do `base_final.jsonl`, porque `erro_transitorio` é fila e não resultado. Por isso a opção 4 vem depois da 5, e não antes.

## Renovar a base inteira com a opção 6

A opção 6 é opcional e recoleta todos os números do banco para trazer movimentações e dados novos. Ela leva tanto quanto a coleta original e pode ser interrompida e retomada pela própria opção 6.

| Passo | Opção | O que acontece |
|---|---|---|
| 1 | **6** | Pede confirmação, oferece backup do banco (`<projeto>_antes_atualizacao_<data>.db`) e começa a rodada |
| 2 | **6** de novo | Até aparecer "Rodada concluída", e cada execução tenta de novo as falhas |
| 3 | **4**, depois **3** e **4** | Leva os dados novos à base final |

Uma falha nunca toca o registro anterior, e uma resposta menos informativa, como um `coletado` que volta como `sem_dados`, não o substitui. Os dois casos saem com o motivo em `data/saida/<projeto>/atualizacao_nao_atualizados.txt`.

## Base final de um ano

Com a coleta terminada, copie `data/saida/<projeto>/base_final.jsonl` para `data/estrutura_jsonl_final/base_final_<ano>.jsonl` e rode o script do ano.

```powershell
uv run python scripts/preparar_base_final.py <ano>
```

O [`preparar_base_final`](../scripts/preparar_base_final.md) já manda para a coleta os `sem_dados` de `9xxx` e `0500`, listados em `data/auditoria_final/<ano>/rotas_novas.txt`, e por isso também conserta uma base montada antes das rotas novas sem passar pela opção 5.

Já a regra de quem recebe no precatório não chega sozinha a uma base que está em `data/estrutura_jsonl_final/`, porque o JSONL não guarda o bruto. Nesse caso, liste os precatórios sem autor em `data/auditoria_final/<ano>/recoletar_requisitorios.txt` e rode o script com `--recoletar` apontando para esse arquivo. Enquanto uma execução estiver aberta em outro terminal, não rode `uv sync`, porque ele reescreve o `.venv` que ela está usando.

## Problemas comuns

| Mensagem | O que fazer |
|---|---|
| "parece ser uma pasta sincronizada" | O banco está no OneDrive ou no Drive, e `ORQUESTRADOR_DB_DIR` (passo 2) deve apontar para uma pasta em disco local |
| "EXECUÇÃO INTERROMPIDA" | O e-SAJ caiu ou bloqueou, nada foi perdido, e basta esperar e rodar a mesma opção |
| A opção 5 não reabre nada | O banco já foi reaberto antes ou não tem `9xxx` e `0500` sem dado, o que o "por status" do resumo confirma |
| Projeto "vazio" depois de atualizar | O nome passado ao `menu.py` difere do de antes, e é o nome que define o banco |

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-10-29 | @alexandrehiero | Criação: sequência para as opções 5 e 6 e para o `preparar_base_final` com rotas novas |
| 2026-10-29 | @alexandrehiero | Sucessora no precatório corrigida pela opção 4 |
| 2026-11-19 | @alexandrehiero | Favorecido, cessionário e inventariante no precatório, e `--recoletar` para as bases já em `data_final/` |
| 2026-11-30 | @alexandrehiero | Caminhos de `data_final/` e `scripts_final/` trocados pelos novos em `data/` e `scripts/`, e texto revisado no padrão sem travessão |
