# Pendências do módulo entrega

| Campo | Valor |
|---|---|
| Documento | Pendências do módulo entrega |
| Módulo | entrega |
| Versão | 0.1.0 |
| Data | 29-12-2026 |

> O que está em aberto no módulo entrega e, para o que se resolveu, um ponteiro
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

- **Tarefa 1: apps de verdade recebem o som** (sessão 2)
  - Fazer: em cada app de chamada e de transmissão da lista
    [Testado com](<../../../docs/testes/README.md#apps>), falar e tocar um
    instrumento pela placa, com o app mínimo de teste. Gravar o que saiu do app
    mínimo e o que chegou do outro lado.
  - Depende de: sessão 1, o app mínimo de teste.
  - Requisito: R-02.
  - Pronta quando: o [registro](<../../../docs/testes/README.md>) diz, para
    cada app, se o som da placa chegou ao outro lado e o que o app mudou na voz
    e no instrumento. Se nenhum app receber o som, o trabalho para, e o que
    entra no MVP é decidido de novo.
- **Tarefa 2: entregar a todos os apps** (sessão 21)
  - Fazer: o bloco YAML dos [dados](<concept.md#dados>), o `architecture.md` e
    os `schemas/`; depois, o microfone virtual, com a mistura dos apps que vem
    do motor.
  - Depende de: tarefa 1 e sessões 14, 15, 18 e 20.
  - Requisitos: R-02, R-69, R-70 e ADR 0002.
  - Pronta quando: três apps, um por fonte de gravação, gravam o som que sai da
    mesa, e não o do microfone do aparelho; um app que grava em estéreo recebe
    os dois lados separados; sem som do motor, a gravação segue em silêncio, sem
    parar; e, numa gravação de uma hora da mistura dos apps, o atraso do começo
    e o do fim são iguais e não há nenhum corte.

## Resolvido

Nenhum item.

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 29-12-2026 | Criação inicial. | Começo do módulo entrega |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
