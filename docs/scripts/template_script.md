> **Modelo de ADR de script.** Copie este arquivo para `docs/scripts/<nome_do_script>.md`, preencha todas as seções e registre a página no `nav` do `mkdocs.yml`. As regras de escrita estão em [como documentar](../guias/como_documentar.md), e os textos em itálico abaixo são instruções que saem da página final.

# [Nome do Script] – `scripts/<nome_do_script>.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | AAAA-MM-DD                                 |
| Data de atualização | AAAA-MM-DD                                 |
| Responsável(is)     | @usuario_github                            |
| Dependências principais | Pacotes externos e módulos de `src/` que o script usa |

## Contexto e Motivação

*Que etapa do pipeline o script executa e por que ela precisa de um script próprio.*

Exemplo. A base de um projeto termina em JSONL, mas a entrega ao centro de pesquisa precisa de uma conferência contra a lista do ano e de outra estrutura, e o script faz as duas coisas num comando.

## Decisões de Pipeline

*Um tópico por decisão, no padrão `- **Afirmação.** Por quê e consequência.` Uma tabela de passos ou opções pode vir antes dos tópicos.*

- **O estado fica num banco SQLite, e os `.txt` são visões regeneradas,** para que apagar um arquivo de saída nunca perca trabalho.
- **A cadência é a do `Pacer` compartilhado,** porque o portal vê a taxa total de requisições, e não a de cada thread.

## Como Executar

```bash
uv run python scripts/<nome_do_script>.py <argumento>
```

## Principais Parâmetros (constantes no código)

| Constante | Valor | Descrição |
|-----------|-------|-------------|
| `ENTRADA` | `data/entrada/<projeto>.txt` | Lista de processos, um por linha |
| `SAIDA` | `data/saida/<projeto>/` | Pasta de saída do projeto |

## Logs e Monitoramento

*Como o script informa o progresso e onde o operador confere o resultado, seguindo o [padrão de logging](../guias/logging_padrao.md).*

## Falhas Conhecidas e Workarounds

*Um tópico por falha, no padrão `- **Sintoma.** O que fazer.`*

- **O e-SAJ cai no meio da execução.** Nada se perde, e rodar o mesmo comando retoma de onde parou.

## Decisões Futuras

- [ ] Item que ficou para depois, com o motivo.

## Relação com Outros Artefatos

| Artefato | Usado para |
|---|---|
| [`menu`](menu.md) | Funções reaproveitadas, com o nome de cada uma |

## Lições Aprendidas

- **O que a experiência ensinou,** com o porquê.

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| AAAA-MM-DD | @usuario_github | Criação |
