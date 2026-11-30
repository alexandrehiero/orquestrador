# Cliente HTTP do e-SAJ – `src/scrapers/esaj_client.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | 2026-08-10                                 |
| Data de atualização | 2026-11-30                                 |
| Responsável(is)     | @alexandrehiero                            |
| Dependências principais | `curl_cffi`, `threading`, `random`, `time` |

## Contexto e Motivação

Este é o **único** módulo do projeto que toca a rede, e essa exclusividade é o que torna suas garantias verificáveis, porque se nenhum outro arquivo importa `curl_cffi` nenhuma requisição escapa da cadência anti-ban.

O segundo fato que molda o módulo é uma peculiaridade do portal, que **responde HTTP 200 tanto para "não encontrado" quanto para "segredo de justiça"**, com a mensagem no corpo. O código de status não carrega informação de domínio, e um cliente que tratasse `200` como sucesso estaria certo tecnicamente e errado no que importa, então este módulo entrega texto e o [`page_state`](page_state.md) entrega significado.

O terceiro é uma coleta que dura semanas contra um portal que pode cair, entrar em manutenção ou bloquear o acesso, e **uma coleta longa sem detecção de indisponibilidade não falha, ela conclui com sucesso aparente**, marcando a fila inteira como erro.

## Decisões de Arquitetura

- **Todo GET passa por `_get`, e isso é o anti-ban por construção.** Não existe caminho alternativo, e cada tentativa dentro de `_get` chama `_dormir()` antes de sair. Deixar o `sleep` a cargo de quem chama dependeria de disciplina em cada ponto, e bastaria esquecer num caminho, justamente o menos exercitado, para perder a garantia. A única exceção à espera é explícita e tem um usuário só, `cadenciar=False` para os "Mais" das movimentações, e mesmo ali retentativa, backoff, contagem e disjuntor continuam valendo porque a requisição ainda passa por `_get`.
- **O `Pacer` mede o intervalo entre requisições, e não soma sono a cada uma.** No modelo aditivo, `sleep(2.1)` seguido de uma requisição de 1,4 s produz um ciclo de 3,5 s para um alvo de 2,1 s, e metade da espera não protege ninguém, só reduz a vazão em 60%. Aqui a pergunta é "quando é o próximo horário livre?", e a latência cabe dentro do intervalo.
- **`max(agora, self._proximo)` descarta o crédito da ociosidade,** porque sem ele uma pausa longa (almoço, notebook suspenso) deixaria `_proximo` no passado e a fila dispararia uma rajada ao retomar. É a linha que separa uma cadência de um limitador ingênuo.
- **O slot é reservado dentro do lock e o `sleep` acontece fora dele,** senão cada thread bloquearia as outras durante a espera e o pool viraria um laço sequencial.
- **O intervalo é sorteado, não fixo,** porque um intervalo constante produz o padrão de tráfego regular que a detecção de automação procura.
- **O `Pacer` é global, e os workers não aumentam a taxa vista pelo e-SAJ.** O teto continua sendo uma requisição a cada 1,1 a 1,6 s (padrão do `Pacer` e do `EsajClient` desde 2026-09-21, antes 1,7 a 2,5 s) com 1 ou 3 workers. O que eles resolvem é a ociosidade, já que, quando uma página demora 8 s, o modelo de thread única deixa os slots seguintes passarem em branco. **A taxa não sobe, e a ociosidade cai.**
- **O disjuntor é compartilhado pelo mesmo motivo.** Com contadores por cliente, 3 workers precisariam de 60 falhas consecutivas para abrir o que deveria abrir em 20, e sem disjuntor nenhum uma queda do portal faz a fila inteira consumir ~12 s por número (3 tentativas e o backoff) e marcar tudo como falha, "descoberto só horas depois".
- **O disjuntor conta falhas consecutivas, não acumuladas,** e `sucesso()` zera o contador. Uma base grande sempre produz timeouts esparsos, e o circuito só deve abrir quando o padrão indica que o problema é do portal, não do processo.
- **`falha()` devolve a decisão e o contador que a produziu.** Um booleano bastaria para decidir, mas a mensagem precisa citar o número e quem a monta está fora do lock, e reler o atributo abriria janela para outra thread já ter incrementado ou zerado, fazendo a exceção dizer "23 falhas seguidas" num circuito calibrado em 20. É correção de diagnóstico, não de comportamento.
- **`requisicoes` e `operacoes` contam coisas diferentes.** Um `_get` que retentou três vezes é uma página pedida e três requisições contra o portal, e com um contador só a métrica subnotificaria o tráfego real por um fator de até `max_tentativas`, justamente o tráfego que a cadência existe para limitar. `tentativa()` é chamado depois de `_dormir()` e antes do envio, e por isso conta requisições que saíram, não intenções.
- **`_levantar_falha` carrega o contrato no nome.** `_get` não tem `return` depois do laço, então sua correção depende de a última linha nunca retornar. O nome antigo (`_registrar_falha`) descrevia contabilidade, e um `return` acidental devolveria `None`, que chegaria ao parser como HTML vazio, viraria `DESCONHECIDO` e devolveria o processo à fila indefinidamente sem nada apontar para o cliente HTTP.
- **O `except` é restrito a erros de rede,** em `_ERROS_DE_REDE`. Um `except Exception` transformaria qualquer bug em falha de rede aparente, com três tentativas, `erro_transitorio` e volta à fila para sempre sem que ninguém visse o `TypeError`, enquanto restrito um erro de programação sobe na hora.
- **A `Session` é por cliente, e o `Pacer` e o monitor são compartilhados,** porque a `Session` do `curl_cffi` não é thread-safe. O padrão `x or Padrão()` mantém o módulo utilizável sozinho, como o spike o usa, sem abrir mão da injeção quando há concorrência.
- **O backoff é exponencial, com teto de 15 s e jitter.** O teto impede que um `max_tentativas` alto produza esperas absurdas, e o jitter evita que workers que falharam juntos retentem em uníssono.
- **`impersonate="chrome120"` vai sozinho, sem nenhum header manual.** A premissa de um UA manual é que `impersonate` atua só na camada TLS/HTTP2, e ela é falsa, porque o perfil inteiro do navegador vem junto. O que denuncia automação é a incoerência, não o valor, e um cliente que anunciasse no cabeçalho uma versão do Chrome diferente da que negocia no TLS não pareceria um Chrome antigo, pareceria o que é. Trocar `impersonate` troca o disfarce inteiro de uma vez.
- **`abrir_detalhe` aceita três formas de endereço e exige o número.** Recebe href absoluto, caminho relativo ou o código interno opaco do SAJ, para o coletor repassar direto o que a tela de seleção deu. O href já traz a instância e os parâmetros da via de consulta, e o código opaco não traz nada, então o cliente monta o endereço com `numero_processo.instancia(grau)` e acrescenta `numero_processo.params_via(grau)` (ver [`numero_processo`](numero_processo.md)). Sem isso, um processo do DEPRE aberto pelo código responde "Usuário sem acesso ao processo." e um do Colégio Recursal seria procurado no `cposg`, e como o parâmetro é obrigatório esquecê-lo vira `TypeError`, não uma página errada.
- **A instância vem do número, não só do grau.** `buscar`, `abrir_detalhe` e `carregar_movimentacoes` montam o endereço com `numero_processo.instancia(grau)`, que leva a origem `9xxx` no 2º grau ao `cposgcr` (Colégio Recursal) e o resto a `cpopg` ou `cposg`, e por isso `carregar_movimentacoes` também recebe o `NumeroProcesso`, como `abrir_detalhe` desde o DEPRE.
- **`carregar_movimentacoes` reproduz os cliques "Exibir movimentações" e "Mais".** Desde set/2026 o e-SAJ não põe as movimentações no HTML da capa, e o navegador as busca em `carregarMovimentacoesAjax.do`, 5 por vez, com cada "Mais" mandando o cursor da página anterior. O nome do parâmetro depende do grau (`processo.codigo` no grau 1, `cdProcesso` no grau 2, que vale para `cposg` e `cposgcr`), e o endpoint **só responde na sessão que abriu a capa**, devolvendo numa sessão nova a mensagem de erro com HTTP 200. Na Consulta de Requisitórios é igual, porque o endpoint não leva o parâmetro da via e quem libera é a capa aberta com ele. Quem pagina e decide é o [`coletor`](coletor.md).
- **Os "Mais" saem sem cadência, e o "Exibir" continua nela.** Medido em 2026-09-21, um processo de 54 movimentações fazia 12 requisições, com 13,5 s de espera para 1,2 s de rede, e sem a espera nos "Mais" o mesmo processo leva 1,9 s, enquanto o de 605 movimentações faz 123 requisições em 10 s sem nenhuma recusa. A cadência continua separando um processo do outro, e dentro dele os cliques seguem o ritmo da rede, como num navegador.

## Alternativas Consideradas

| Alternativa | Motivo da rejeição |
|-------------|--------------------|
| `requests` ou `httpx` | Não reproduzem a impressão digital TLS de um navegador, e o `curl_cffi` com `impersonate` é a razão de o cliente ser atendido. |
| Selenium ou Playwright | Peso e lentidão incompatíveis com centenas de milhares de processos, e a capa do e-SAJ é HTML servido pronto, sem exigir JavaScript. |
| `sleep` no script que chama, em vez de dentro do cliente | Depende de lembrar em cada ponto de chamada, e um caminho esquecido, justamente o menos exercitado, derruba a garantia inteira. |
| Sono fixo somado após cada requisição (modelo anterior) | Soma a latência ao sono, com 3,5 s de ciclo para um alvo de 2,1 s, e a espera extra não protege o servidor, só reduz a vazão. |
| Intervalo constante em vez de `random.uniform` | Produz o padrão de tráfego regular que a detecção de automação identifica. |
| Um `Pacer` por worker | Multiplicaria a taxa real pelo número de workers, que é o que a cadência global existe para impedir. |
| Um `MonitorFalhas` por worker | Com 3 workers, seriam necessárias 60 falhas consecutivas para abrir um circuito calibrado em 20. |
| `sleep` dentro do lock do `Pacer` | As threads serializariam no próprio lock, anulando o pool. |
| `except Exception` no laço de retentativa | Transforma bug do nosso código em falha de rede aparente, que volta para a fila indefinidamente. |
| Circuito por total de falhas em vez de consecutivas | Uma base grande acumula falhas esparsas legítimas, e o circuito abriria sem que o portal tivesse caído. |
| Sem circuit breaker, confiando na leitura dos logs | Uma queda do e-SAJ consome ~12 s por número e marca a fila inteira como falha, "descoberto só horas depois". |
| Definir `User-Agent` manualmente por cima do `impersonate` | O `impersonate` já entrega o conjunto completo de headers, e um valor nosso por cima só pode divergir do resto, que é o que denuncia automação. |
| `falha()` devolvendo só um booleano | A mensagem precisa citar o contador, o chamador está fora do lock e reler o atributo depois traria o valor de outra thread. |
| Um contador único de requisições | Um `_get` que retentou três vezes é uma operação e três requisições, e com um contador só a carga real seria subnotificada por até `max_tentativas`. |
| Manter o nome `_registrar_falha`, com o contrato num comentário | O nome descrevia contabilidade, não interrupção, e um `return` acidental devolveria `None` como se fosse HTML. |
| O cliente interpretar o HTML para decidir "não encontrado" | O e-SAJ devolve 200 em todos os casos, e misturar transporte e semântica impediria o `page_state` de ser testável sem rede. |
| Cadência também nos "Mais" das movimentações | Seriam ~15 s por processo de 54 movimentações e ~2,7 min para um de 605, com 90% do tempo esperando. |
| Espera curta e global (~0,2 s) entre os "Mais" | Mais branda com o servidor, mas soma ~2,5 s por processo e foi preterida pela meta de acréscimo de ~1 s por processo. |
| Selenium clicando no botão "Mais" | Cada clique dispara a mesma requisição que o cliente já faz, com o custo extra de renderizar a página. |

## Limitações Conhecidas

- **Não há tratamento de captcha.** As páginas cairiam em `DESCONHECIDO` e virariam `erro_transitorio`, e o disjuntor **não** dispararia, porque do ponto de vista HTTP as requisições estão sendo bem-sucedidas.
- **O backoff é somado à cadência do `Pacer`.** Uma requisição que falha três vezes consome três slots e duas esperas, na ordem de ~12 s por número que falha.
- **`falhas` conta operações, não requisições.** Dos quatro números de `estatisticas()`, só `requisicoes` mede tentativas HTTP reais, e a taxa de requisições que deram errado não se deriva dos contadores expostos.
- **O `Pacer` não é persistente.** Reiniciar zera `_proximo` e a primeira requisição sai na hora, então em retomadas frequentes o intervalo entre execuções não é respeitado.
- **Não há limite de tempo total nem de volume por execução,** porque o circuito abre por falhas consecutivas e não por "requisições demais nesta sessão".
- **A `Session` mantém cookies e nunca é reciclada.** É o que faz a navegação da seleção ao detalhe e às movimentações funcionar, mas um cliente marcado pelo portal continua marcado até o fim da execução.
- **Os "Mais" produzem picos acima da cadência.** Com 3 workers paginando ao mesmo tempo, a taxa instantânea passa do teto do `Pacer`, e se o e-SAJ recusar a recusa vem com HTTP 200 e não abre o disjuntor, cabendo ao [`coletor`](coletor.md) reconhecê-la e devolver o processo à fila como `erro_transitorio`.

## Exemplo de Uso

```python
from src.scrapers.esaj_client import EsajClient, MonitorFalhas, Pacer
from src.scrapers.numero_processo import NumeroProcesso

# Isolado, como scripts/spike_seletores.py o usa
html = EsajClient().buscar(NumeroProcesso("10008582420228260396"), grau=1)

# Concorrente, com cadência e circuito criados uma vez e injetados em todos os clientes
pacer, monitor = Pacer(), MonitorFalhas()
cliente = EsajClient(pacer=pacer, monitor=monitor)   # um por thread, só a Session é local
print(cliente.estatisticas())
# {'requisicoes': 18, 'operacoes': 14, 'falhas': 0, 'falhas_seguidas': 0}
```

No projeto, a forma concorrente é a `fabrica_cliente` do [`menu`](../../scripts/menu.md), que cria um cliente por thread. Se `buscar` levantar exceção, **não** tente o outro grau, porque erro de rede no 1º seguido de sucesso no 2º gravaria o processo com o grau errado (ver [`coletor`](coletor.md)).

## Testes e Validação

Não há suíte automatizada. A validação disponível é o [`spike_seletores`](../../scripts/spike_seletores.md), que exercita `buscar` nos dois graus, salva o HTML em `data/spike/` e imprime `estatisticas()` no fim. O disjuntor de ponta a ponta se observa desligando a rede durante a opção 1, e depois de 20 falhas consecutivas a execução precisa parar em vez de consumir a fila. As 5 invariantes testáveis sem rede estão no [backlog de testes](../../backlog_testes.md).

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-08-10 | @alexandrehiero | Criação e testes iniciais |
| 2026-08-10 | @alexandrehiero | Remoção do `User-Agent` manual; `MonitorFalhas` separa `requisicoes` de `operacoes` e ganha `tentativa()`; `falha()` devolve `(deve_abrir, falhas_seguidas)`; `_registrar_falha` renomeado para `_levantar_falha` |
| 2026-09-04 | @alexandrehiero | Reescrita enxuta (≤150 linhas): narrativa das 12 decisões virou lista de tópicos; código copiado removido; invariantes migradas para o backlog de testes |
| 2026-09-21 | @alexandrehiero | Cadência padrão 1,1–1,6 s também no `Pacer`; `carregar_movimentacoes` para o layout novo do e-SAJ; `_get(cadenciar=False)` só para os "Mais" |
| 2026-10-09 | @alexandrehiero | `abrir_detalhe` recebe o `NumeroProcesso` e acrescenta os parâmetros da via ao abrir pelo código (Consulta de Requisitórios, origem `0500`) |
| 2026-10-26 | @alexandrehiero | Instância pedida ao `NumeroProcesso` em `buscar`, `abrir_detalhe` e `carregar_movimentacoes`, que passa a recebê-lo (Colégio Recursal, origem `9xxx`, no `cposgcr`) |
| 2026-11-30 | @alexandrehiero | Texto revisado no padrão sem travessão, exemplo com o import do `NumeroProcesso` e espera do `Pacer` descrita em cada tentativa de `_get` |
