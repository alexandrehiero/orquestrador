# Backlog de testes

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-09-04                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Origem              | seção "Testes e Validação" de 15 ADRs de `src/` |

Esta é a lista única das invariantes que valeria fixar em teste. Cada uma nasceu de um ADR, ao documentar o módulo, e continua ligada a ele pela coluna **Módulo**.

**Nenhuma delas é bug conhecido.** São afirmações que o código faz hoje e que nada verifica.

## O que existe hoje

Não há suíte automatizada no repositório, mas existem três coisas próximas.

- **`scripts/checar_offline.py` reprocessa os HTMLs de `data/spike/` sem nenhuma requisição** e imprime estado, identidade, campos e vínculo de cada capa. Não há asserção nem veredito, porque a saída é lida por uma pessoa, e o script cobre `page_state`, `numero_processo`, os dois parsers e `vinculo`, mas **não** cobre `sqlite_store`, `exportador`, `projecao`, `limpeza`, `coletar_um` nem os módulos da base final.
- **A validação operacional do [`menu`](scripts/menu.md)** é a contagem por status impressa ao fim de cada execução, com `falhas_pendentes.txt` e `revisao_manual.txt` regenerados do banco.
- **O [`preparar_base_final`](scripts/preparar_base_final.md) confere a própria saída** e sai com código 1 se os documentos escritos não forem exatamente os processos distintos da base.

Os fixtures já existem, porque os 16 arquivos `data/spike/<numero>_g<grau>.html` são HTML real do e-SAJ, e a maior parte da camada de análise é composta de funções puras sobre string.

## Ordem sugerida

A ordem abaixo segue a relação entre risco e custo apontada pelas próprias páginas de origem.

1. `coletar_um` com um `client` dublê, porque a regra central é verificável pela **ausência** de uma chamada.
2. `page_state` sobre os fixtures do spike.
3. `parser_base`, com a classificação de polo, `_juiz_valido` e `completude`.
4. `exceptions`, que é uma linha, sem I/O nenhum.
5. `limpeza`, o mais barato, com funções puras e casos-limite já conferidos à mão.
6. `reprojetar_vinculos` contra `SqliteStore(":memory:")`, para idempotência e paginação.

## Invariantes

### scrapers

| Módulo | Invariante |
|---|---|
| `coletor` | `EsajRequisicaoError` no grau 1 devolve `erro_transitorio` e o dublê **não** recebe chamada do grau 2, que é a regra central |
| `coletor` | `NAO_ENCONTRADO` no grau 1 **faz** o dublê receber a chamada do grau 2 |
| `coletor` | `NAO_ENCONTRADO` após seleção resolvida devolve `erro_transitorio` **sem** chamar o grau 2 |
| `coletor` | Segunda `LISTA_SELECAO` após abrir o detalhe usa o motivo da seleção aninhada, não "página não reconhecida" |
| `coletor` | `NAO_ENCONTRADO` nos dois graus devolve `sem_dados` com `grau == GRAU_INDETERMINADO` |
| `coletor` | `SENHA_SEGREDO` no grau 2 devolve `segredo_justica` com `grau == 2`, não `0` |
| `coletor` | Capa com identidade divergente devolve `erro_transitorio`, e os CNJs achados aparecem no motivo |
| `coletor` | Capa com movimentações e sem partes devolve `erro_transitorio`, não `coletado` |
| `coletor` | `EsajIndisponivelError` do dublê **propaga** para fora, em vez de virar `erro_transitorio` |
| `coletor` | Recusa em qualquer página, 1ª página sem tabela ou cursor repetido devolvem `erro_transitorio`, **nunca** `coletado` com lista parcial |
| `coletor` | Três páginas do dublê produzem as movimentações na ordem das páginas, sem a linha oculta do cursor |
| `esaj_client` | `carregar_movimentacoes` com cursor (o "Mais") **não** chama `Pacer.aguardar`, e sem cursor (o "Exibir") chama |
| `esaj_client` | `Pacer.aguardar()` em sequência produz intervalos dentro de `[minimo, maximo]` |
| `esaj_client` | Após ociosidade longa, a chamada seguinte não dispara mais de um slot (`max(agora, _proximo)`) |
| `esaj_client` | `MonitorFalhas` abre no `limite`-ésimo `falha()` consecutivo, e um `sucesso()` intercalado zera |
| `esaj_client` | `Pacer` compartilhado por T threads mantém a mesma taxa agregada de uma thread só |
| `exceptions` | `issubclass(EsajIndisponivelError, EsajError)` é `False`, a invariante da qual tudo depende |
| `exceptions` | Com `limite` alto e uma falha, `_levantar_falha` levanta `EsajRequisicaoError`, não `EsajIndisponivelError` |
| `numero_processo` | Número com máscara, sem máscara e com ponto no lugar do hífen produzem o mesmo `digitos` |
| `numero_processo` | `dv_esperado` reproduz o DV de um número real conhecido |
| `numero_processo` | `origem == "0000"` ou iniciada por `"9"` ⇒ `graus_a_tentar == (2,)`, e caso contrário `(1, 2)` |
| `numero_processo` | `params_busca(1)` e `params_busca(2)` devolvem conjuntos de chaves diferentes |
| `numero_processo` | `origem == "0500"` ⇒ `params_busca(1)` leva `consultaDeRequisitorios=true`, e `params_busca(2)` e as demais origens não |
| `numero_processo` | Origem `9xxx` ⇒ `instancia(2) == "cposgcr"` e `instancia(1) == "cpopg"`, e as demais origens ⇒ `instancia(g) == instancia_do_grau(g)` |
| `page_state` | Capa com tabela de partes **não** é `LISTA_SELECAO` (guarda de `_e_selecao`) |
| `page_state` | Página com o formulário "Identificar-se" **não** é `SENHA_SEGREDO` |
| `page_state` | HTML vazio ou irreconhecível devolve `DESCONHECIDO`, nunca `DADOS_CAPA` nem `NAO_ENCONTRADO` |
| `page_state` | `escolher_na_selecao` devolve `verificada=True` com o número exato num rádio que **não** é o primeiro |
| `page_state` | `verificar_identidade` devolve `DIVERGE`, não `INDETERMINADO`, quando há CNJs e nenhum é o alvo |
| `parser_base` | `'Exeqte'` e `'Credor'` são `ATIVO`, `'Reqdo'`, `'Devedor'` e `'Ent. Devedora'` são `PASSIVO`, e `'Interessado'` é `OUTRO` |
| `parser_base` | `_rotulo_estrito("Juiz")` **não** casa com `'Juizado Especial Cível'` |
| `parser_base` | `_juiz_valido('Alvarado')` e `_juiz_valido('Areal')` são `True`, e `'1ª Vara da Fazenda Pública'` é `False` |
| `parser_base` | Capa com movimentações e sem partes produz `tem_partes: False` e `tem_movimentacoes: True` |
| `parser_base` | `_extrair_processo_principal` devolve `None` quando o número só aparece na aba Apensos |
| `parser_base` | Os campos saem **sem** normalização, com a classe mantendo os parênteses e `valor` continuando string |
| `parser_primeiro_grau` | Capa com `#juizProcesso` preenchido devolve exatamente esse valor |
| `parser_primeiro_grau` | Capa sem o id, com rótulo `Juiz` no layout `unj`, cai no passo 2 e devolve o nome |
| `parser_primeiro_grau` | Capa cujo texto próximo ao rótulo é nome de vara devolve `None`, que é o passo 3 |
| `parser_primeiro_grau` | `'Juizado Especial Cível'` na página não é confundido com o rótulo `'Juiz'` |
| `parser_segundo_grau` | Capa com seção "Números de 1ª Instância" devolve o CNJ em `processo_1a_instancia` |
| `parser_segundo_grau` | Número de origem citado numa movimentação **não** vira vínculo, graças à parada no próximo título |
| `parser_segundo_grau` | `foro` e `vara` não recebem as colunas homônimas da tabela de 1ª instância |
| `parser_segundo_grau` | Capa com `Processo principal` **e** número de 1ª instância preenche os dois campos |
| `parser_segundo_grau` | Formato antigo (`26747/2005`) dá `processo_1a_instancia: None` **e** `_bruto` preenchido nos dois caminhos, a tabela da seção e o `#numeroProcessoPrimeiraInstancia` sozinho |

### status, store, transformers e aggregators

| Módulo | Invariante |
|---|---|
| `status` | Todo status é aceito por `SqliteStore` no caminho apropriado, sem `ValueError` |
| `status` | Todo status ramificado pela `projecao` é um dos declarados no módulo |
| `status` | `registrar_erro` promove a `erro_persistente` exatamente na `TETO_TENTATIVAS_PADRAO`-ésima tentativa |
| `sqlite_store` | `(N, 0, erro_transitorio)` seguido de `(N, 1, coletado)` deixa **uma** linha para `N` |
| `sqlite_store` | `registrar_erro` no teto devolve `erro_persistente` só na última, e `erro_transitorio` antes |
| `sqlite_store` | `registrar_resultado` com `erro_transitorio` levanta `ValueError` |
| `sqlite_store` | `(N, 1)` e `(N, 2)` coexistem como registros distintos, que é a razão da chave composta |
| `sqlite_store` | `orfaos()` não devolve pai gravado como `sem_dados`, mas devolve pai nunca gravado |
| `sqlite_store` | `orfaos()` não devolve pai citado no grau 1 que existe no grau 2, e `graus_citados` traz o grau citado |
| `sqlite_store` | `iter_exportaveis()` traz `ultimo_erro` num `erro_persistente` e `None` num `coletado` que falhara |
| `sqlite_store` | `iter_exportaveis()` não devolve nenhum registro `erro_transitorio` |
| `sqlite_store` | Caminho com `OneDrive` levanta `PastaSincronizadaError`, e com o escape explícito abre |
| `sqlite_store` | `reprojetar_vinculos` é **idempotente**, e a segunda passada devolve `alterados = 0` |
| `sqlite_store` | Registro gravado com regra antiga sai com o valor novo após uma passada, **sem** requisição |
| `sqlite_store` | `vistos == total()`, sem nenhum registro escapando da paginação, inclusive o primeiro (cursor `("", -1)`) |
| `sqlite_store` | Com mais de 500 registros, `vistos == total()` e nenhuma linha é visitada duas vezes |
| `sqlite_store` | A reprojeção altera as três colunas de vínculo, `atualizado_em` e `bruto["observacoes"]`, e nada mais do `bruto` |
| `sqlite_store` | Com `versao_regra_vinculo` já gravado e `forcar=False`, a reprojeção devolve `{"pulado": True}` sem ler nenhuma linha |
| `sqlite_store` | Interromper a reprojeção e rodar de novo termina o serviço com o mesmo resultado |
| `sqlite_store` | Exceção dentro de `_transacao()` desfaz **todos** os comandos dela |
| `sqlite_store` | `(N, 0, erro, origem=orfao)` seguido de `registrar_resultado(N, 2, ..., origem=lista)` grava `origem = orfao` |
| `sqlite_store` | `reabrir` só altera linha de grau 0, e um número coletado continua coletado |
| `sqlite_store` | `registrar_atualizacao` de `(N, 1, coletado)` com resultado no grau 2 deixa **uma** linha para `N` |
| `sqlite_store` | `registrar_atualizacao` com resultado menos informativo devolve `mantido` e não altera `registro` |
| `sqlite_store` | `registrar_falha_atualizacao` não altera `registro` e devolve `desistido` só na tentativa do teto |
| `limpeza` | Toda função devolve `None`, nunca `''`, para entrada vazia ou não convertível |
| `limpeza` | `limpar_classe` resolve parênteses aninhados e múltiplos numa passada |
| `limpeza` | `dedup_nomes` preserva a grafia da **primeira** aparição e mantém a ordem |
| `limpeza` | `dedup_movimentacoes` preserva a ordem de entrada (a do e-SAJ) e só junta data, título e complemento idênticos |
| `limpeza` | `moeda_do_valor` leva `'R$ 4.832,96'` a `'R$'`, `'1.000,00'` a `'R$'` (padrão) e `None` a `None` |
| `limpeza` | `valor_para_float(3724.16)` devolve `3724.16`, idempotente sobre valor já convertido |
| `limpeza` | Um valor com centavos vence um ano que apareça **antes** dele, que é a razão dos dois passos |
| `vinculo` | Auto-referência no link do topo devolve `indefinido` com observação |
| `vinculo` | A aresta `(N, 2) → (N, 1)` é preservada e devolve `recurso` com `processo_pai_grau = 1` |
| `vinculo` | Link do topo e 1ª instância juntos devolvem `incidente`, com o recurso em `observacoes` |
| `vinculo` | Entre duas movimentações, vence a de data mais antiga, e data ilegível **não** vence |
| `vinculo` | CNJ sem a expressão "processo principal" antes **não** gera vínculo |
| `vinculo` | Pai com DV inválido devolve `indefinido` mesmo se a **mensagem** da observação for reescrita |
| `vinculo` | Grau 1 sem sinal devolve `sem_vinculo` com `observacoes` vazia |
| `vinculo` | Grau 2 sem 1ª instância devolve `sem_vinculo` com **uma** observação |
| `vinculo` | Após `reprojetar_vinculos`, `segredo_justica` com `sem_vinculo` vira `indefinido`, e a 2ª passada não altera |
| `projecao` | `segredo_justica` com filhos preserva `processos_filhos`, porque o sigilo não corta a topologia |
| `projecao` | Os quatro status produzem o **mesmo conjunto de chaves**, e status fora do vocabulário gera a observação própria |
| `projecao` | `erro_persistente` com `ultimo_erro` produz **duas** observações, a frase genérica e a causa |
| `projecao` | `chave(p,1) != chave(p,2)` e `chave(p,0) == chave(p,None)` |
| `projecao` | `grau = 0` no banco vira `grau: null` no documento |
| `projecao` | `inverter_filhos` de `(N,2) → (N,1)` mapeia `(N,1)` para `{(N,2)}` |
| `projecao` | Observações repetidas nas duas origens aparecem uma vez só, na ordem de primeira aparição |
| `projecao` | Partes todas em `OUTRO` produzem autores e réus vazios **com** a observação correspondente |
| `projecao` | `Sucessora`, `Favorecido`, `Cessionário` e `Invtante` com `Ent. Devedora` na capa saem em `autores`, e sem ela ficam fora dos dois polos |
| `exportador` | Linhas do arquivo == `resumo["total"]` == soma de `por_status` |
| `exportador` | **Nenhuma linha tem `status: "erro_transitorio"`**, que é a garantia de `STATUS_EXPORTAVEIS` |
| `exportador` | Cada linha é JSON válido isoladamente, e todas têm o mesmo conjunto de chaves |
| `exportador` | Os `_id` são únicos no arquivo, com a chave `(processo, grau)` respeitada de ponta a ponta |
| `exportador` | `com_filhos <= total` e `com_filhos + pares_pai_sem_documento == len(mapa_filhos)` |
| `exportador` | Exceção no laço deixa o arquivo anterior intacto e **não** deixa `.tmp`, tanto no JSONL quanto nos órfãos |
| `exportador` | `KeyboardInterrupt` produz o mesmo resultado, que é a razão de o `except` ser `BaseException` |
| `exportador` | Pai sem registro aparece em `orfaos.txt`, e gravado como `sem_dados` não aparece mais |
| `exportador` | **Toda linha de `orfaos.txt` sobrevive a `ler_numeros`**, porque nenhuma tem 21 dígitos |
| `exportador` | `orfaos_diagnostico.txt` tem uma linha de dados por linha de `orfaos.txt`, na mesma ordem |
| `exportador` | Pai citado no grau 1 que existe no grau 2 não entra em `orfaos.txt`, mas conta em `pares_pai_sem_documento` |
| `consolidacao` | Com `preferir_coleta`, `coletado` da coleta vence `coletado` da base, e `erro_persistente` da coleta continua perdendo |

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-09-04 | @alexandrehiero | Criação: consolidação das 89 invariantes antes dispersas na seção "Testes e Validação" dos 14 ADRs de `src/` |
| 2026-09-21 | @alexandrehiero | Layout novo do e-SAJ e moeda: 4 invariantes novas (`coletor` ×2, `esaj_client`, `limpeza`); a de `dedup_movimentacoes` reescrita — total 96 |
| 2026-10-09 | @alexandrehiero | Consulta de Requisitórios (origem `0500`): 1 invariante nova em `numero_processo`; a de polo ganhou `Ent. Devedora` — total 97 |
| 2026-10-26 | @alexandrehiero | Colégio Recursal (origem `9xxx`): 1 invariante nova em `numero_processo` (`instancia`); a de `graus_a_tentar` estendida — total 98 |
| 2026-10-29 | @alexandrehiero | Opções 5 e 6 do menu: 6 invariantes novas em `sqlite_store` (transação, origem, `reabrir`, atualização) — total 104 |
| 2026-10-29 | @alexandrehiero | Sucessora no requisitório e recoleta pedida: 1 invariante em `projecao` e 1 em `consolidacao` — total 106 |
| 2026-11-16 | @alexandrehiero | A invariante do credor no requisitório passa a cobrir `Favorecido`, `Cessionário` e `Invtante`, e o total segue em 106 |
| 2026-11-30 | @alexandrehiero | Células revisadas no padrão sem travessão, origem em 15 ADRs e a conferência do `preparar_base_final` entre o que existe hoje, com o total conferido em 106 |
