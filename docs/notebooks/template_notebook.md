> **Modelo de ADR de notebook.** Copie este arquivo para `docs/notebooks/<nome_do_estudo>.md`, preencha todas as seções e registre a página no `nav` do `mkdocs.yml`. As regras de escrita estão em [como documentar](../guias/como_documentar.md), e os textos em itálico abaixo são instruções que saem da página final.

# [Título do Estudo]

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | AAAA-MM-DD                                 |
| Data de atualização | AAAA-MM-DD                                 |
| Autor(es)           | @usuario_github                            |
| Notebook original   | `notebooks/<nome_do_estudo>/<arquivo>.ipynb` |

## Contexto e Motivação

*Que problema prático motivou o estudo.*

Exemplo. A base da PGE tem mais de 200 variações para o mesmo assunto jurídico, o que inviabiliza análises agregadas.

## Decisões Técnicas

*Um tópico por decisão, no padrão `- **Afirmação.** Por quê e consequência.`*

- **A similaridade usa o `thefuzz`,** pela leveza e pelo bom custo-benefício.
- **O limiar é 95,** para agrupar só variações muito pequenas, como plural e hífen.
- **O texto é normalizado antes da comparação,** sem acentos, em minúsculas e sem pontuação, e os falsos positivos são corrigidos por um dicionário manual.

## Resultados Alcançados

*Os principais números e achados.*

- Os 1.247 assuntos únicos foram reduzidos a 312 grupos canônicos.

## Aprendizados e Lições

*O que deu certo e o que não deu.*

- **O limiar de 95 evitou agrupamentos incorretos,** mas deixou de fora variações legítimas com abreviação, como "proc. adm.".

## Decisões Pendentes ou Encaminhamentos

- [ ] Validar o dicionário final com a equipe de domínio.
- [ ] Automatizar o processo num script.

## Como reproduzir este estudo

```bash
uv add thefuzz unidecode pandas
jupyter notebook notebooks/<nome_do_estudo>/<arquivo>.ipynb
```

## Referências

- [Documentação do thefuzz](https://github.com/seatgeek/thefuzz)
