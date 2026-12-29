# Pendências do módulo servico

| Campo | Valor |
|---|---|
| Documento | Pendências do módulo servico |
| Módulo | servico |
| Versão | 0.1.0 |
| Data | 29-12-2026 |

> O que está em aberto no módulo servico e, para o que se resolveu, um ponteiro
> curto para onde a solução está. Uma pendência que envolveu escolha real
> entre alternativas só vira resolvida depois da decisão registrada (ADR) em
> `decisions/`, e o ponteiro leva a ela; sem escolha, o ponteiro leva ao
> documento onde a solução está.

## Índice

- [Em aberto](#em-aberto)
- [Resolvido](#resolvido)
- [Controle de versão](#controle-de-versão)

## Em aberto

Cada tarefa cabe numa sessão. O número da sessão é o da
[ordem das sessões do MVP](<../../../TASKS.md#ordem-das-sessões-do-mvp>), e os
requisitos são os do [concept.md](<concept.md#requisitos>).

- **Tarefa 1: seguir rodando com outro app à frente** (sessão 15)
  - Fazer: o bloco YAML dos [dados](<concept.md#dados>), o `architecture.md` e
    os `schemas/`; depois, o serviço em primeiro plano, com os tipos
    declarados, o ligar e o desligar da mesa e o ponto em que cada parte é
    aberta. A placa, a entrega e a captura entram nesse ponto nas sessões 16,
    21 e 32.
  - Depende de: sessões 11 e 14.
  - Requisitos: R-03, R-12 e ADR 0002.
  - Pronta quando: a mesa só liga com as permissões prontas; ligada, o serviço
    segue por uma hora com outro app à frente e com a tela apagada; e desligar
    a mesa encerra o serviço.

## Resolvido

Nenhum item.

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 29-12-2026 | Criação inicial. | Começo do módulo servico |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
