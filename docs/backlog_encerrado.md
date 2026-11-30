# Backlog — itens encerrados

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-09-04                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Origem              | seção "Itens encerrados" de [backlog.md](backlog.md) |

Esta página registra o que já foi resolvido, para que não volte como "descoberta nova". O contexto completo, com a alternativa descartada, está na página de origem de cada item.

Um item chega aqui quando o código muda e a página de origem passa a registrar a decisão.

| Item | Página | Como foi resolvido |
|---|---|---|
| `_registrar_falha` lia `falhas_seguidas` fora do lock | `esaj_client` | `falha()` devolve `(abrir, falhas_seguidas)` |
| Contrato "sempre levanta" só num comentário | `esaj_client` | Renomeado para `_levantar_falha` |
| `_USER_AGENT` podia divergir do `impersonate` | `esaj_client` | UA manual removido |
| `estatisticas()` subnotificava requisições | `esaj_client` | `requisicoes` (HTTP real) separado de `operacoes` |
| Detector e resolvedor de seleção com listas diferentes | `page_state` | Seletores compartilhados em constantes |
| Vocabulário de status em três declarações | `coletor` | Extraído para `src/status.py` |
| Segunda tela de seleção caía no motivo errado | `coletor` | Motivo próprio |
| `NAO_ENCONTRADO` após seleção resolvida avançava de grau | `coletor` | Vira `erro_transitorio` |
| Grau do erro descartado na gravação | `coletor` | Decisão documentada, porque tentativa não é observação |
| `_juiz_valido` comparava por subcadeia | `parser_base` | Comparação por palavra inteira |
| `SELETORES_SITUACAO` nunca confirmado | `parser_base` | Confirmado no spike de 2026-08-10 |
| `GRAU` declarado e nunca lido | `parser_primeiro_grau` | Alimenta `PARSER_POR_GRAU` |
| `processo_1a_instancia_bruto` inalcançável | `parser_segundo_grau` | O filtro CNJ saiu da varredura |
| Docstring de `_varrer_secao_1a_instancia` contradizia o corpo | `parser_segundo_grau` | Docstring alinhada |
| Atalho por `id` mantinha filtro de CNJ | `parser_segundo_grau` | Mesmo critério `\d{4,}` |
| `TODOS` definido e nunca importado | `status` | Constante removida |
| `menu.py` com duas procedências do vocabulário | `status`, `coletor` | `ERRO_TRANSITORIO` vem de `src.status` |
| `exceptions.md` documentava `falha()` como booleano | `exceptions` | Bloco substituído pelo código real |
| `iter_exportaveis` não selecionava `ultimo_erro` | `sqlite_store` | Coluna no `SELECT`, e `erro_persistente` deixou de sair no JSONL sem a causa |
| Ciclo 4 → 3 → 4 podia não convergir | `sqlite_store` | `orfaos()` casa pelo NÚMERO, e as três granularidades concordam |
| `import os` sem uso | `sqlite_store` | Import removido |
| `PRAGMA foreign_keys = ON` sem efeito | `sqlite_store` | Pragma removido, e a ausência de FK virou decisão explicada no código |
| `contagem_por_grau` não fecha com `total()` sem aviso | `sqlite_store` | A docstring declara que só conta status com grau observado |
| `data_para_iso` aceitava datas inexistentes | `limpeza` | `datetime.date` dentro de `try`, iterando todas as ocorrências |
| `valor_para_float` era ganancioso sobre a string | `limpeza` | Passou a casar um padrão monetário e ignorar o resto (refinado no item da alternação única, mais abaixo) |
| Tipo do vínculo decidido pelo texto de log | `vinculo` | Contador `descartados` |
| Registro sem `bruto` recebia `sem_vinculo` | `vinculo`, `coletor` | `INDEFINIDO` em `scripts/menu.py` |
| Capa de 2º grau sem 1ª instância não gerava observação | `vinculo` | O `elif` registra o caso, exercitado pela capa `30000018920228269013_g2.html` de `data/spike/`, que sai como `sem_vinculo` com a observação |
| Partes todas em polo `OUTRO` saíam sem sinal | `projecao` | Observação explícita no JSONL |
| `.tmp` sobrava quando o export falhava | `exportador` | `try/except BaseException` remove e re-levanta |
| `pais_com_filhos` não era comparável com nada | `exportador` | `com_filhos` (documentos exportados) e um contador de pares |
| Corrigir uma regra de vínculo exigia RECOLETA | `sqlite_store`, `vinculo`, `projecao` | `reprojetar_vinculos`, com que a opção 4 recalcula as colunas a partir do bruto antes do export |
| Alternação única resolvia pelo padrão mais à esquerda | `limpeza` | Busca em dois passos, com o valor com centavos procurado em toda a string antes de aceitar inteiro solto |
| `pais_citados_sem_registro` era lido como tamanho de `orfaos.txt` | `exportador` | Renomeado para `pares_pai_sem_documento`, nome que diz a unidade |
| `graus_citados` não chegava a lugar nenhum | `exportador`, `sqlite_store` | Gravado em `orfaos_diagnostico.txt`, separado porque `orfaos.txt` é lido de volta pela opção 3 |
| `.tmp` sem proteção em `escrever_lista_orfaos` | `exportador` | Mesmo `try/except BaseException` das demais escritas |
| Docstring do script de conferência offline com o nome errado do arquivo | `backlog` §5 | Corrigida para `python scripts/checar_offline.py` |
| Movimentações vazias no layout novo do e-SAJ (set/2026), gravadas como `coletado` sem alarme | `coletor`, `parser_base`, `esaj_client` | Clique em "Exibir" e nos "Mais" até não haver cursor, e recusa ou resposta estranha vira `erro_transitorio` |
| Valor da ação sem o símbolo da moeda | `limpeza`, `projecao` | Campo `valor_acao_moeda`, com `R$` como padrão, e `valor_acao` segue número |
| Movimentações do JSON em duas direções (dias crescentes, mesmo dia decrescente) | `limpeza` | `dedup_movimentacoes` deixou de ordenar, e a lista sai na ordem do e-SAJ |
| Cadência alterada no `EsajClient` não chegava ao menu, que cria o `Pacer` à parte | `esaj_client`, `menu` | Padrão de 1,1 a 1,6 s também no `Pacer`, e o cabeçalho do menu lê o valor dele |
| A opção 2 reclassificava a origem dos órfãos como `lista` | `menu`, `sqlite_store` | `registrar_resultado` reaproveita a origem de uma linha anterior do número |
| `with self.con:` não abria transação, porque com `isolation_level=None` cada comando era gravado sozinho | `sqlite_store` | `_transacao()` com `BEGIN IMMEDIATE`, `COMMIT` e `ROLLBACK` |
| Precatório sem autor quando o credor vinha como `Sucessora` (polo `OUTRO`) | `parser_base`, `projecao` | `projecao._polo` leva sucessor(a) para `autores` em capa com `Ent. Devedora`, e a base de 2025 foi recoletada com `--recoletar` |
| Precatório sem autor quando o credor vinha como `Favorecido(a)`, `Cessionário` ou `Invtante` | `projecao` | O mesmo `_polo` estendido a esses rótulos, e as bases são refeitas com `--recoletar` |
| A reprojeção de vínculo não reescrevia `bruto["observacoes"]` | `sqlite_store`, `vinculo` | `reprojetar_vinculos` compara também as observações e regrava o bruto junto com as colunas (`sqlite_store.py:378`), então o tipo novo não convive mais com a observação da regra antiga |
| A reprojeção varria a base inteira a cada opção 4 | `sqlite_store`, `menu` | A guarda por `versao_regra_vinculo` em `meta` (`sqlite_store.py:343`) pula a varredura quando a regra não mudou, e o custo só volta com `VERSAO_REGRA` nova ou `forcar=True` |

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-09-04 | @alexandrehiero | Criação: os 37 itens encerrados saíram de `backlog.md` para esta página; o nome do script de conferência offline foi acertado para `checar_offline.py`, que é o arquivo existente |
| 2026-09-21 | @alexandrehiero | 4 itens do layout novo do e-SAJ: movimentações, moeda do valor, ordem das movimentações e cadência do menu |
| 2026-10-29 | @alexandrehiero | 2 itens do `sqlite_store`: origem dos órfãos na recoleta e transações que não existiam |
| 2026-10-29 | @alexandrehiero | Sucessora do credor no precatório |
| 2026-11-16 | @alexandrehiero | Favorecido, cessionário e inventariante no precatório |
| 2026-11-30 | @alexandrehiero | Células revisadas no padrão sem travessão, com a referência ao item da alternação única acertada, e dois itens do `sqlite_store` vindos do backlog, já resolvidos no código (observações na reprojeção e varredura guardada por versão de regra), e a cobertura do ramo de 2º grau sem 1ª instância |
