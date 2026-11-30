# Backlog técnico

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-08-10                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Cobertura atual     | todo o `src/` (20 módulos) e `scripts/`, incluindo o `preparar_base_final` |

Esta página reúne as dívidas estruturais, os riscos não confirmados e as verificações ausentes levantados pelos ADRs. Cada item nasce de uma página, que guarda o contexto completo, e aqui ficam o enunciado, a evidência no código e o efeito hoje.

**Nada nesta lista é bug conhecido.** Onde um item já produz comportamento errado, isso está dito.

As páginas irmãs são as [invariantes de teste](backlog_testes.md) e os [itens encerrados](backlog_encerrado.md).

## Como ler

- **Efeito hoje é o que já acontece,** não o que poderia acontecer.
- **Risco é o que muda se a premissa do item deixar de valer.**
- **Um item sai daqui quando o código muda,** a página de origem passa a registrar a decisão e a linha migra para os [itens encerrados](backlog_encerrado.md).

## 1. Duplicação de utilitários

Há cinco utilitários com mais de uma implementação. Nenhum diverge hoje, porque todas as cópias foram conferidas e são equivalentes, e é justamente por isso que uma divergência futura seria silenciosa.

| Item | Onde | Efeito hoje | Risco |
|---|---|---|---|
| `so_digitos` reimplementado | Canônico em `numero_processo.py:39`, reescrito como `_digitos` em `transformers/vinculo.py:37` e embutido como `re.sub(r"\D", "", ...)` em `page_state.py:41`, `parser_base.py:353`, `parser_segundo_grau.py:34` e `scripts/spike_seletores.py:146` | Nenhum, porque as seis formas são equivalentes | Uma mudança de regra precisa ser replicada em seis lugares, e o esquecimento não quebra nada visivelmente |
| Cálculo do DV do CNJ | `NumeroProcesso.dv_esperado` (`numero_processo.py:94`) e `_dv_ok` (`vinculo.py:41`) | Nenhum, porque é a mesma fórmula ISO 7064 MOD 97-10 escrita duas vezes | É a regra mais delicada do projeto, e um erro numa cópia só se manifesta em números que a outra aceitaria |
| Máscara de regex CNJ | `_MASCARA_CNJ` idêntico em `page_state.py:24` e `parser_segundo_grau.py:21`, e o mesmo padrão embutido em `_PADRAO_PAI_MOV` (`vinculo.py:31`) | Nenhum | Ajustar a máscara exige três edições, e a terceira está escondida dentro de outro padrão |
| Formatação da máscara CNJ | `NumeroProcesso.mascara` (`numero_processo.py:118`) e `projecao._mascara` (`projecao.py:30`) | Nenhum | A da projeção opera sobre string de 20 dígitos e não passa pelo value object, e nada detectaria uma divergência de formatação |
| `_norm` (minúsculas, sem acento, espaços colapsados) | Idêntico em `page_state.py:27` e `parser_base.py:28`, e `limpeza._chave_dedup` faz quase o mesmo com `casefold()` no lugar de `lower()` | Nenhum | As comparações precisam concordar entre módulos para casar, e a variante com `casefold()` já é uma terceira semântica |

Os itens desta seção vêm de [`page_state`](src/scrapers/page_state.md), [`parser_base`](src/scrapers/parser_base.md), [`parser_segundo_grau`](src/scrapers/parser_segundo_grau.md) e [`numero_processo`](src/scrapers/numero_processo.md).

## 2. Verificações ausentes ou incompletas

| Item | Onde | Efeito hoje | Risco |
|---|---|---|---|
| `_completude` recalcula `_extrair_classe()` | `parser_base.py:167` | Trabalho repetido, que pode incluir a varredura completa de `_rotulo_estrito` | Abre a possibilidade teórica de `completude["tem_classe"]` discordar do campo `classe` do mesmo dict |
| `_e_capa` aceita `#numeroProcesso` sozinho | `page_state.py:122` | Página com o número e nenhuma tabela é classificada como `DADOS_CAPA` e segue para o parser | A rede de segurança fica na etapa seguinte (`coletor._capa_suspeita`), não na classificação |
| `juiz` não entra em `completude` | `parser_base.py:162` | As três bandeiras são `tem_classe`, `tem_partes` e `tem_movimentacoes` | Se o seletor de juiz quebrar, **toda** a base fica com `juiz: null` sem que nada acuse, e `_capa_suspeita` continua aprovando |
| Nenhuma tupla com o vocabulário completo de status | `status.py` | `STATUS_TERMINAIS` cobre quatro dos cinco, e `ERRO_TRANSITORIO` fica fora | Uma validação abrangente precisa montar o conjunto no ponto de uso |
| Só os métodos de gravação validam o status | `SqliteStore.registrar_resultado` e `registrar_atualizacao` (`sqlite_store.py:202` e `:502`) | Fora deles, string arbitrária entra sem reclamação | A fonte única eliminou a divergência entre módulos, mas não introduziu checagem de tipo |
| `tipo_vinculo` não é validado contra o vocabulário | `projecao.projetar` copia `reg.get("tipo_vinculo")` (`projecao.py:134`) | Um valor fora dos quatro sairia na base final sem sinal | Diferente do `status`, que tem o ramo `else` para se denunciar, o vínculo passa calado |
| `_tem_dados_capa` ainda procura `#tabelaTodasMovimentacoes` | `page_state.py:108` | No layout novo do e-SAJ a tabela não existe na capa, e a classificação segue funcionando pela tabela de partes | Uma capa sem tabela de partes perde o segundo sinal de "há dados", e `_e_segredo` passa a depender só dele |
| Processo sem nenhuma movimentação não observado no layout novo | `coletor._exibir_movimentacoes` | Nenhum caso real conferido | Se a 1ª página vier sem tabela, o processo gasta as tentativas e vai para revisão manual como "resposta de movimentações não reconhecida" |

Os itens desta seção vêm de [`parser_base`](src/scrapers/parser_base.md), [`page_state`](src/scrapers/page_state.md), [`coletor`](src/scrapers/coletor.md), [`status`](src/status.md), [`sqlite_store`](src/store/sqlite_store.md), [`vinculo`](src/transformers/vinculo.md) e [`projecao`](src/transformers/projecao.md).

## 3. Seletores e premissas sobre o HTML do portal

| Item | Onde | Efeito hoje | Risco |
|---|---|---|---|
| Varredura `_PADRAO_SECAO_1A` é o único caminho até o número de 1ª instância | `parser_segundo_grau.py` | **Reescrito em 2026-10-26.** Nenhuma das 7 capas reais de 2º grau conferidas (2 do TJ, 5 do `cposgcr`) tem `#numeroProcessoPrimeiraInstancia`, e a varredura achou o número nas 6 que o têm | Se o título da seção mudar, não há segundo caminho, e como `completude` não cobre o campo, `processo_1a_instancia: null` sistemático não dispara nada |
| Só o primeiro número de 1ª instância é capturado | `_varrer_secao_1a_instancia` devolve na primeira célula com número, e `_cnj_de_texto` usa `search()` | Um recurso com mais de um processo de origem registra só um vínculo | A seção chama-se "Números", no plural, e os demais são perdidos sem observação |
| Texto original da célula descartado quando o CNJ é extraído | `parser_segundo_grau.py:46` | Foro, vara e juiz de origem, que estão nas colunas seguintes da mesma linha, ficam fora do dict | É uma assimetria frente à filosofia declarada em `parser_base`, de guardar o bruto e projetar depois |
| `_FRASES_NAO_ENCONTRADO` é lista fechada de três frases | `page_state.py:64` | Correto para as três redações conhecidas | Se o e-SAJ mudar o texto, todo processo inexistente vira `DESCONHECIDO`, depois `erro_transitorio` e por fim `erro_persistente`. A base não fica errada, mas a fila de falhas cresce sem explicação óbvia |
| `SELETORES_SITUACAO` e `ROTULOS_DISTRIBUICAO` são listas fechadas | `parser_base.py:78` e `:81` | Dois seletores de situação foram confirmados no spike, e `.unj-badge` e `.tag` nunca foram observados | Selo ou rótulo **novo** produz campo vazio, não erro, e campo vazio não dispara nenhuma bandeira de `completude` |

Os itens desta seção vêm de [`parser_segundo_grau`](src/scrapers/parser_segundo_grau.md), [`page_state`](src/scrapers/page_state.md) e [`parser_base`](src/scrapers/parser_base.md).

## 4. Pontos cegos operacionais

| Item | Onde | Efeito hoje | Risco |
|---|---|---|---|
| Captcha é ponto cego do circuit breaker | `esaj_client.py` | Não há tratamento, e as páginas de verificação caem em `DESCONHECIDO` e viram `erro_transitorio` | O breaker **não** dispara, porque do ponto de vista HTTP as requisições estão sendo bem-sucedidas, e a fila inteira consumiria tentativas até o teto sem sinal de que a causa é única |
| Bloqueio, captcha, manutenção e layout novo são indistinguíveis | `EstadoPagina.DESCONHECIDO` | Os quatro produzem o mesmo `erro_transitorio` com o motivo `"página não reconhecida"` | Diagnosticar exige olhar o HTML salvo por `scripts/spike_seletores.py` |
| Recusa de movimentações não abre o disjuntor | `parser_base.recusa_movimentacoes`, `coletor` | A recusa vem com HTTP 200, e cada processo recusado vira `erro_transitorio` | Uma recusa generalizada (limite de taxa) consumiria a fila até o teto de tentativas sem parar a execução, o mesmo ponto cego do captcha |
| Os "Mais" das movimentações ficam fora da cadência | `EsajClient.carregar_movimentacoes` (`cadenciar=not cursor`, `esaj_client.py:256`) | Com 3 workers paginando juntos, a taxa instantânea passa do teto do `Pacer`, e o teste de 2026-09-21 teve 0 recusas em 146 requisições | Se o e-SAJ passar a limitar rajadas, o sintoma é "e-SAJ recusou as movimentações" em série no console |
| `motivo` é string livre, sem código estruturado | `ResultadoColeta.motivo`, gravado em `ultimo_erro` e truncado em 500 caracteres | Agrupar falhas por causa exige *parsing* de string | Métricas de qualidade da coleta não são obteníveis em SQL |
| `Pacer` não é persistente | `esaj_client.py:66` | Reiniciar zera `_proximo`, e a primeira requisição sai imediatamente | Em retomadas frequentes, o intervalo entre a última requisição da execução anterior e a primeira da nova não é respeitado |
| `Session` mantém cookies e nunca é reciclada | `esaj_client.py:155` | É o que faz a navegação da seleção ao detalhe funcionar | Um cliente marcado pelo portal continua marcado até o fim da execução |
| Sem limite de tempo ou volume por execução | `EsajClient` | O circuito abre por falhas consecutivas, não por "requisições demais nesta sessão" | Nada limita o total de uma execução longa |
| A primeira reprojeção altera registros de erro já publicados | `reprojetar_vinculos` não filtra por status, e as linhas de erro têm `bruto` nulo | O `tipo_vinculo` desses registros passa de `NULL` a `indefinido`, e em `erro_persistente`, que é exportável, o `relacionamento.tipo` da base final deixa de ser `null` | É coerente com o critério, mas muda valor em base já entregue sem que nada no JSONL registre a mudança |

Os itens desta seção vêm de [`esaj_client`](src/scrapers/esaj_client.md), [`coletor`](src/scrapers/coletor.md), [`page_state`](src/scrapers/page_state.md), [`vinculo`](src/transformers/vinculo.md) e [`exportador`](src/aggregators/exportador.md).

## 5. Operação dos scripts

Nenhum destes itens impede a operação hoje, mas todos são armadilhas para quem for estender ou reutilizar os scripts.

| Item | Onde | Efeito hoje | Risco |
|---|---|---|---|
| Metade das funções depende de globais preenchidos por efeito colateral | `ENTRADA`, `SAIDA`, `JSONL`, `ORFAOS`, `FALHAS`, `REVISAO`, `INVALIDOS`, `BANCO` e `NAO_ATUALIZADOS` nascem `None` (`menu.py:66`) e são definidos por `configurar_projeto()` (`menu.py:70`) | Nenhum, porque `main()` sempre configura antes de qualquer opção | `atualizar_arquivos_de_falha` e `_mostrar` recebem `store` por parâmetro, mas leem caminhos de globais, assim como `escrever_relatorio`, e nenhuma delas é reutilizável fora do fluxo do menu. A falha seria um `TypeError` ou `AttributeError` sobre `None`, longe da causa |
| A opção 3 descarta os números inválidos sem registrar | `numeros, _ = ler_numeros(ORFAOS)` (`menu.py:345`) | A opção 1 grava os rejeitados em `numeros_invalidos.txt`, e aqui o segundo retorno é ignorado | Como `vinculo._dv_ok` já filtra o DV, o caso restante é um pai **fora do TJSP**, que sumiria da fila sem aparecer em lugar nenhum e voltaria a ser listado como órfão em toda opção 4 |
| O `Ctrl+C` descarta os resultados em voo | `executar_coleta` trata `KeyboardInterrupt` cancelando os futures pendentes no `finally` (`menu.py:237`), e o `with ThreadPoolExecutor` espera os que já rodavam sem gravá-los | Até `WORKERS * 2` requisições já pagas são perdidas e refeitas na execução seguinte, sem registro pela metade, porque cada processo é uma transação | O disjuntor drena o que está em voo e o `Ctrl+C` não, e a página do `menu` dizia antes que os dois preservavam o que foi pago |
| A docstring do `menu` descreve a opção 4 sem mencionar a reprojeção | O cabeçalho de `menu.py` diz só *"transforma os dados coletados na estrutura JSON final (local, sem rede)"* | A docstring de `opcao_4` já registra os três passos | Quem ler só o topo do arquivo não descobre que a opção 4 **escreve no banco** |
| Duas docstrings do `spike` descrevem invocações diferentes | O cabeçalho de `spike_seletores.py` documenta `# lê data/entrada/processos.txt`, e a de `main()` já descreve o nome de projeto | O padrão sem argumento é `processos`, que não existe no repositório (o projeto de exemplo é `teste1.txt`, fora do Git como toda a pasta `data/`) | Benigno, porque a mensagem de arquivo não encontrado orienta, mas o arquivo diz duas coisas sobre si mesmo |
| O spike não clica em "Exibir movimentações" | `spike_seletores._relatar_capa` chama só `parse()` sobre a capa | No layout novo, o relatório `[parse]` mostra 0 movimentações | Quem usar o spike para validar seletores antes de uma coleta concluiria que as movimentações quebraram |
| Nome de projeto com 20 dígitos vira número de processo | `numeros = [a for a in argumentos if len(re.sub(r"\D", "", a)) == 20]` (`spike_seletores.py:146`) | Nenhum com os nomes em uso | Um projeto como `coleta_20240101_20241231_0001` cairia na lista de números e seria consultado no e-SAJ |
| `preparar_base_final` depende dos globais e de uma função privada do `menu` | `menu.configurar_projeto` antes de `executar_coleta` e `atualizar_arquivos_de_falha`, `menu._escrever_atomico`, desde 2026-10-29 `menu.rota_nova` e `menu.reabrir_rotas_novas`, e as pastas de entrada e saída, todas derivadas de `menu.DIR_DADOS` e `menu.DIR_BANCOS` | Nenhum, porque o script sempre configura o projeto antes de coletar | Amplia o primeiro item desta seção, porque uma mudança de assinatura no `menu` quebra o script e nada aponta a dependência fora desta linha |

Os itens desta seção vêm de [`menu`](scripts/menu.md), [`spike_seletores`](scripts/spike_seletores.md) e [`preparar_base_final`](scripts/preparar_base_final.md).

### Base final na estrutura do GPDR

| Item | Onde | Efeito hoje | Risco |
|---|---|---|---|
| `tiposParte` sempre vazio | `projecao._grupo` deixa `tipo_parte` só no bruto, e `estrutura_gpdr` lê o JSONL | Nenhum documento da base final tem tipo de parte | Consultas do GPDR que filtram por `tiposParte` não acham nada nesta base |
| Tabela de foros de 2008 | `data/unidades_foro_tjsp.md` (Resolução TJSP nº 65/2008) | Códigos posteriores (Núcleos 4.0, `9061`) saem com `foro.descricao: null` e são listados no `.meta.json` | A tabela cresce a cada unidade nova, e a capa não serve de substituta |
| Regras copiadas do GPDR | `monetario`, `nomes` e o bloco de `atos_pge` | Nenhum, com zero diferenças contra a v7 em 2026-10-23 | Uma mudança de regra no GPDR não chega aqui, e só uma nova conferência a denuncia |
| Valor sem símbolo assumido em Real | `limpeza.moeda_do_valor` devolve `R$` por padrão | Em 2025, sem efeito | Um processo de 1994 sem símbolo seria tratado como Real, e o GPDR só assumia Real a partir de 1995 |
| `CR$` lido como `R$` | `_MOEDA` em `limpeza.py:25` tenta `R\$` antes de `\$`, e o `search` acha o `R$` dentro de `CR$` | Nenhum caso nos cerca de 34,6 mil brutos dos bancos `faltantes_<ano>` desta máquina, e as bases de 2021 a 2025 são de processos distribuídos depois do real | Um valor em cruzeiro real, das faixas antigas ou digitado assim num requisitório, seria corrigido como se fosse real, cerca de 2.750 vezes maior, sem nenhum aviso no `.meta.json` |
| Moeda `$` isolada nos requisitórios | A Consulta de Requisitórios mostra `Rs$` e `Cr$` digitados, e `_MOEDA` em `limpeza` fica com o `$` | Esses valores saem como `moeda_nao_identificada`, sem valor em reais (10 em 2021, 16 em 2022, 33 em 2023, 29 em 2024 e 10 em 2025) | Tratar como Real é decisão do projeto ainda não tomada, e recoletar não muda nada |
| Aresta entre graus diferentes | `consolidacao.mapa_filhos` chaveia por `(processo, grau)`, e o export procura o grau do registro do pai (`exportador_gpdr.py:88`) | Quando o filho declara o pai num grau e o pai está no outro, o pai não lista o filho (341 arestas em 2024) | O grafo fica assimétrico sem nenhum aviso no documento |
| Forma canônica do ente não reconhecida | `ENTES_POLO_PASSIVO` (`nomes.py:47`) não traz entre as variantes a própria forma canônica com a sigla, como "Fazenda Pública do Estado de São Paulo (FESP)" e "Caixa Beneficente da Polícia Militar (CBPM)" | O nome que já chega do e-SAJ nessa forma não é unificado e sai com a sigla em minúsculas, como "(fesp)", o que acontece uma vez nas partes da base de 2021 | Consultas pelo nome unificado do GPDR deixam de achar esses processos |
| `Invtante` fora do requisitório | O parser deixa a abreviação em `OUTRO`, e `projecao._polo` só a leva a `autores` em capa com `Ent. Devedora`, enquanto a palavra inteira `inventariante` está em `_ROTULOS_ATIVO` (`parser_base.py:45`) e é sempre polo ativo | Em inventários comuns, o inventariante abreviado não aparece em `partes`, e o escrito por extenso aparece como autor | É a mesma supressão das partes de polo neutro, mas sobre quem é parte ativa de fato, e a mesma pessoa sai em polos diferentes conforme a grafia do rótulo |

Os itens desta subseção vêm de [`estrutura_gpdr`](src/transformers/estrutura_gpdr.md), [`monetario`](src/transformers/monetario.md), [`nomes`](src/transformers/nomes.md), [`atos_pge`](src/aggregators/atos_pge.md), [`consolidacao`](src/aggregators/consolidacao.md) e [`projecao`](src/transformers/projecao.md).

## 6. Ausência de testes

Não há suíte automatizada no repositório, e o obstáculo não é técnico. `page_state` e `parser_base` são funções puras sobre string, `coletar_um` aceita um `client` dublê e `scripts/spike_seletores.py` **já produz os fixtures**, os arquivos `data/spike/<numero>_g<grau>.html`, que são HTML real.

O que existe é `scripts/checar_offline.py`, que reprocessa esses HTMLs sem nenhuma requisição e imprime o resultado para leitura humana. **Não é teste,** porque não tem asserção, runner nem veredito de passa ou falha.

As 106 invariantes que valeria fixar, com a ordem sugerida, estão no [backlog de testes](backlog_testes.md).

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-08-10 | @alexandrehiero | Criação: consolidação dos pontos em aberto de `src/status.py` e `src/scrapers/` |
| 2026-08-11 | @alexandrehiero | Cobertura estendida a `store`, `transformers` e `aggregators`; 13 itens encerrados |
| 2026-08-11 | @alexandrehiero | Mais 6 itens encerrados; 3 itens novos, todos consequências da reprojeção |
| 2026-08-11 | @alexandrehiero | Cobertura estendida a `scripts/`: nova §5 (6 itens); "Ausência de testes" passou a §6 |
| 2026-09-04 | @alexandrehiero | Divisão em três páginas: invariantes de teste e itens encerrados ganharam página própria; §6 virou ponteiro |
| 2026-09-21 | @alexandrehiero | Layout novo do e-SAJ: 2 itens em §2, 2 em §4 e 1 em §5; contagem de invariantes corrigida para 96 |
| 2026-10-09 | @alexandrehiero | Contagem de invariantes atualizada para 97 (Consulta de Requisitórios) |
| 2026-10-23 | @alexandrehiero | Base final na estrutura do GPDR: 1 item em §5 e a subseção "Base final na estrutura do GPDR" (4 itens) |
| 2026-10-26 | @alexandrehiero | Colégio Recursal (`cposgcr`): item da varredura de 1ª instância em §3 reescrito; contagem de invariantes atualizada para 98 |
| 2026-10-29 | @alexandrehiero | Opções 5 e 6 do menu: item da origem dos órfãos em §5 encerrado; contagem de invariantes atualizada para 104 |
| 2026-10-29 | @alexandrehiero | Rótulo `Sucessora` em §3 (precatórios sem autor); dependências novas do `preparar_base_final` em §5 |
| 2026-10-29 | @alexandrehiero | Item do rótulo `Sucessora` encerrado (regra de contexto na projeção); contagem de invariantes atualizada para 106 |
| 2026-11-19 | @alexandrehiero | Três itens na base final (moeda `$` dos requisitórios, aresta entre graus diferentes e `Invtante` fora do requisitório) |
| 2026-11-30 | @alexandrehiero | `preparar_base_final` em `scripts/`, cobertura corrigida para 20 módulos, referências de linha atualizadas, validação de status também em `registrar_atualizacao`, exemplo do spike com 20 dígitos de fato e texto revisado no padrão sem travessão, com o total de invariantes em 106, e dois itens já resolvidos no código (observações reescritas na reprojeção e varredura guardada por versão de regra) movidos para os encerrados, além do item do `Ctrl+C` em §5, do `CR$` lido como `R$` na base final, do ramo de 2º grau sem 1ª instância (já exercitado por uma capa do spike) movido para os encerrados, da linha de 1ª instância descrita como colunas, e não como célula, da forma canônica do ente não reconhecida e da grafia do inventariante |
