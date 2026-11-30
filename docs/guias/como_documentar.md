# Como documentar

Esta página reúne as regras de escrita da documentação, que antes ficavam na [página inicial](../index.md). Cada página deve ser breve, simples e direta, cabendo em até 150 linhas (a página inicial passa disso por carregar o dicionário da base final), e escrita em frases completas e ligadas entre si, sem frases muito curtas e sem dois-pontos ou travessão no meio da frase.

## Regras

- **Não copie código para a página.** Referencie o arquivo e o símbolo, porque o código está no repositório e uma segunda cópia diverge em silêncio, que é a mesma falha que [`status`](../src/status.md) existe para impedir.
- **Decisões de Arquitetura é uma lista de tópicos,** um por decisão, no padrão `- **Afirmação.** Por quê e consequência.`
- **A tabela Alternativas Consideradas é a forma densa do porquê** e deve ser preservada, porque é ali que a decisão fica defensável.
- **Há um único bloco de código,** em Exemplo de Uso, mostrando o caminho de entrada real.
- **O que parecer ambíguo ou defeito vai para o [backlog](../backlog.md),** com a evidência, em vez de adivinhar a intenção, e as invariantes que valeria testar vão para o [backlog de testes](../backlog_testes.md). As páginas não têm seção de pontos em aberto, para que a dívida tenha um lugar só.
- **Os títulos de seção dos templates não mudam,** porque outras páginas linkam as âncoras, e quem renomear um título precisa procurar os links para ele em `docs/`.
- **Os caminhos citados são os do repositório,** com os dados sempre em `data/` e os scripts sempre em `scripts/`, e a página muda junto com o código quando um arquivo troca de lugar.

## Páginas novas

Ao criar um artefato novo, copie o template correspondente e preencha **todas** as seções.

| Tipo | Template | Destino |
|------|----------|---------|
| Módulo `src/` | [template_src.md](../src/template_src.md) | `docs/src/<caminho>/<nome>.md` |
| Script | [template_script.md](../scripts/template_script.md) | `docs/scripts/<nome>.md` |
| Notebook | [template_notebook.md](../notebooks/template_notebook.md) | `docs/notebooks/<nome>.md` |

A estrutura de `docs/src/` e `docs/scripts/` espelha a de `src/` e `scripts/`, e os `__init__.py` vazios não são documentados. Registre a página nova no `nav` do `mkdocs.yml`, confira os links com `uv run --group docs mkdocs build --strict` e abra o PR com código e documentação juntos.

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| 2026-11-19 | @alexandrehiero | Criação, com as regras que estavam na página inicial e o padrão de escrita sem dois-pontos ou travessão no meio da frase |
| 2026-11-30 | @alexandrehiero | Regras sobre os títulos de seção e sobre os caminhos citados, depois da união de `data_final/` com `data/` e de `scripts_final/` com `scripts/` |
