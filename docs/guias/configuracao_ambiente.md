# Configuração do Ambiente

Este guia mostra como preparar uma máquina para rodar o `orquestrador`, onde ficam os dados locais e como ajustar a coleta por variáveis de ambiente.

## Pré-requisitos

- **Python 3.11 ou mais novo,** a versão declarada em `requires-python` no `pyproject.toml`.
- **uv,** o gerenciador de pacotes e de ambientes virtuais usado pelo projeto.

### Instalando o uv

```bash
# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# macOS e Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Ou pelo pip
pip install uv
```

## Configuração inicial

```bash
git clone <url-do-repositorio>
cd orquestrador
uv sync
```

O `uv sync` cria o ambiente virtual em `.venv/` e instala as dependências declaradas no `pyproject.toml`, nas versões fixadas pelo `uv.lock`.

## Executando código

```bash
# Orquestrador de coleta, o ponto de entrada do projeto
uv run python scripts/menu.py <nome_do_projeto>

# Diagnóstico de seletores, antes de qualquer coleta em massa
uv run python scripts/spike_seletores.py <nome_do_projeto>
uv run python scripts/spike_seletores.py 0000001-58.2013.8.26.0477

# Base final de um ano, depois de terminada a coleta
uv run python scripts/preparar_base_final.py <ano>

# Python interativo e módulos
uv run python
uv run python -m src.scrapers.numero_processo
```

O `<nome_do_projeto>` determina **todos** os caminhos de entrada e saída, porque um projeto é uma lista, um banco e uma pasta de saída, e assim bases diferentes com processos em comum não interferem uma na outra. O [`menu`](../scripts/menu.md) detalha a operação, e a [sequência de comandos](atualizar_notebook.md) mostra como levar à versão nova do código um computador que já coleta.

## Dados locais

Nada em `data/` vai para o Git. A [página inicial](../index.md#pastas-fora-do-github) descreve cada pasta e de onde vem o seu conteúdo, e esta seção lista os arquivos que o código gera nelas.

| Arquivo em `data/saida/<projeto>/` | Conteúdo |
|---------|-----|
| `base_final.jsonl` | Base do projeto em JSONL, pronta para `mongoimport` |
| `orfaos.txt` | Pais citados que ainda não têm registro, usados como entrada da opção 3 |
| `orfaos_diagnostico.txt` | Os mesmos órfãos, com os graus em que foram citados |
| `falhas_pendentes.txt` | Fila da opção 2 |
| `revisao_manual.txt` | Processos que estouraram o teto de tentativas |
| `numeros_invalidos.txt` | Números rejeitados na leitura, com o motivo |
| `relatorio_recoleta_<data>.txt` | Desfecho de cada número recoletado pela opção 2 |
| `relatorio_rotas_novas_<data>.txt` | Desfecho de cada número recoletado pela opção 5 |
| `atualizacao_nao_atualizados.txt` | Registros que a opção 6 manteve ou desistiu de atualizar, com o motivo |

Esses arquivos são **visões regeneradas** a cada execução, porque o banco é a fonte da verdade, e apagar qualquer um deles não perde trabalho.

| Arquivo em `data/auditoria_final/<ano>/` | Conteúdo |
|---------|-----|
| `faltantes.txt` | Números da lista do ano ausentes do JSONL |
| `sem_desfecho.txt` | Registros em `erro_persistente`, que voltam para a coleta |
| `rotas_novas.txt` | Registros `sem_dados` do Colégio Recursal (`9xxx`) ou do DEPRE (`0500`), que voltam para a coleta pela rota nova |
| `fora_da_lista.txt` | Registros do JSONL que não estão na lista, como os órfãos da opção 3, e que são mantidos |
| `invalidos.txt` | Linhas da lista rejeitadas, com o motivo |
| `nao_coletados.txt` | Números da lista ainda sem registro depois da coleta |
| `orfaos.txt` | Pais citados que não estão nesta base, quase sempre por serem de outro ano |
| `duplicados.txt` | Cada número repetido, com a linha mantida e a descartada |
| `removidos_<carimbo>.jsonl` | Linhas tiradas do JSONL, byte a byte, para reconstituir a base anterior |
| `recoletar_*.txt` | Listas criadas à mão para o `--recoletar`, como a dos precatórios sem autor |

## Variáveis de ambiente

| Variável | Padrão | Para que serve |
|----------|--------|----------------|
| `ORQUESTRADOR_DB_DIR` | `data/bancos` | Diretório dos bancos SQLite |
| `ORQUESTRADOR_WORKERS` | `3` | Threads de coleta |

**O banco não pode ficar em pasta sincronizada.** Clientes como OneDrive, Google Drive e Dropbox copiam o `.db` e o `-wal` em momentos diferentes e produzem um banco incoerente **sem emitir erro**, o que perderia semanas de coleta em silêncio. Por isso o projeto detecta a pasta sincronizada e se recusa a abrir o banco, e a saída é apontar `ORQUESTRADOR_DB_DIR` para um disco local.

```bash
# PowerShell
$env:ORQUESTRADOR_DB_DIR = 'C:\dados_coleta'

# bash
export ORQUESTRADOR_DB_DIR=/home/voce/dados_coleta
```

Aumentar `ORQUESTRADOR_WORKERS` **não** acelera a coleta, porque a cadência é global, de uma requisição a cada 1,1 a 1,6 s com qualquer número de workers, e só os "Mais" das movimentações ficam fora dela. Os workers apenas evitam que um pico de latência numa página deixe a fila ociosa, como explica o [`esaj_client`](../src/scrapers/esaj_client.md).

## Adicionando dependências

```bash
uv add pandas                    # dependência de execução
uv add --dev pytest              # dependência de desenvolvimento
uv add "beautifulsoup4>=4.12"    # com versão mínima
```

Use sempre `uv add` em vez de `pip install`, porque só assim o `pyproject.toml` e o `uv.lock` continuam sincronizados. As dependências de execução são poucas, e cada uma tem um motivo registrado.

| Pacote | Onde é usado | Por quê |
|--------|--------------|---------|
| `curl_cffi` | [`esaj_client`](../src/scrapers/esaj_client.md) | Imita a impressão digital TLS de um navegador real, sem a qual o `requests` é bloqueado |
| `beautifulsoup4` | `page_state`, parsers e `spike_seletores` | Leitura do HTML das capas |
| `tqdm` | [`menu`](../scripts/menu.md) e [`preparar_base_final`](../scripts/preparar_base_final.md) | Barra de progresso em coletas longas |

## Documentação (MkDocs)

O MkDocs fica no grupo de dependências `docs`, que o `uv sync` não instala por padrão, e por isso os comandos levam `--group docs`.

```bash
# Servidor local com recarga automática
uv run --group docs mkdocs serve

# Conferência completa, que falha em qualquer link quebrado
uv run --group docs mkdocs build --strict
```

Rode sempre o `--strict` antes de abrir um PR, porque ele transforma link quebrado em erro em vez de aviso. A documentação fica em `docs/`, e a [página inicial](../index.md) traz a visão geral do projeto e o mapa dos módulos.

## Documentando seu trabalho

Copie o template ADR correspondente ao artefato, registre a página no `nav` do `mkdocs.yml` e abra o PR com código e documentação juntos. As regras de escrita, que mantêm cada página breve, estão em [como documentar](como_documentar.md).

## Referências

- [Documentação do uv](https://docs.astral.sh/uv/)
- [Página inicial da documentação](../index.md), com a visão geral e o mapa dos módulos
- [Padrão de logging](logging_padrao.md), com as convenções para scripts de pipeline
