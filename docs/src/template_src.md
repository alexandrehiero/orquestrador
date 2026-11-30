> **Modelo de ADR de módulo.** Copie este arquivo para `docs/src/<camada>/<modulo>.md`, preencha todas as seções e registre a página no `nav` do `mkdocs.yml`. As regras de escrita estão em [como documentar](../guias/como_documentar.md), e os textos em itálico abaixo são instruções que saem da página final.

# [Nome do Módulo] – `src/<camada>/<modulo>.py`

| Metadado            | Valor                                      |
|---------------------|--------------------------------------------|
| Data de criação     | AAAA-MM-DD                                 |
| Data de atualização | AAAA-MM-DD                                 |
| Responsável(is)     | @usuario_github                            |
| Dependências principais | Pacotes externos e módulos de `src/` que o módulo importa |

## Contexto e Motivação

*Por que o módulo existe e que problema ele resolve, em um ou dois parágrafos.*

Exemplo. O e-SAJ bloqueia clientes HTTP comuns, e a coleta precisa de um único ponto de rede que imite um navegador real e controle a cadência das requisições.

## Decisões de Arquitetura

*Um tópico por decisão, no padrão `- **Afirmação.** Por quê e consequência.`*

- **Toda requisição passa por este módulo,** para que a cadência e o disjuntor valham para o projeto inteiro.
- **A falha de rede levanta exceção em vez de devolver `None`.** Um `None` seria lido adiante como "o processo não existe", e a fila de falhas perderia o processo.

## Alternativas Consideradas

*A forma densa do porquê, que torna a decisão defensável.*

| Alternativa | Motivo da rejeição |
|-------------|--------------------|
| `requests` com `fake_useragent` | O portal bloqueia a impressão digital TLS do `requests`, e o `curl_cffi` imita a de um navegador |
| Selenium | Pesado e lento demais para centenas de milhares de processos |

## Limitações Conhecidas

*O que o módulo não cobre hoje e com que efeito. Defeitos e ambiguidades vão para o [backlog](../backlog.md).*

- **Captcha não é tratado,** e uma página de verificação é classificada como página não reconhecida.

## Exemplo de Uso

*O único bloco de código da página, mostrando o caminho de entrada real.*

```python
from src.camada.modulo import Classe

objeto = Classe()
resultado = objeto.metodo(entrada)
```

## Testes e Validação

*Como o comportamento foi conferido e quais invariantes valem um teste, com link para o [backlog de testes](../backlog_testes.md).*

- Conferido contra as capas reais salvas em `data/spike/`, sem divergência.

## Histórico de Modificações

| Data | Usuário | Alteração |
|------|---------|------------|
| AAAA-MM-DD | @usuario_github | Criação |
