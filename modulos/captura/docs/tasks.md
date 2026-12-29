# Pendências do módulo captura

| Campo | Valor |
|---|---|
| Documento | Pendências do módulo captura |
| Módulo | captura |
| Versão | 0.1.0 |
| Data | 29-12-2026 |

> O que está em aberto no módulo captura e, para o que se resolveu, um ponteiro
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

- **Tarefa 1: a voz da chamada no fone da placa** (sessão 4)
  - Fazer: durante uma chamada em cada app de chamada da lista
    [Testado com](<../../../docs/testes/README.md#apps>), captar a voz de quem
    está do outro lado e tocá-la no fone ligado na placa. Dois caminhos se
    experimentam, nesta ordem:
    1. o da especificação, pela fonte VOICE_DOWNLINK. A
       [página do Android](https://developer.android.com/media/platform/sharing-audio-input)
       fala dela para a chamada de voz e cita o aparelho de telefonia, sem
       dizer se vale para as chamadas pela internet;
    2. a cópia da voz de chamadas com a permissão
       CAPTURE_VOICE_COMMUNICATION_OUTPUT, que o
       [shell do Android](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/packages/Shell/AndroidManifest.xml)
       pede nas versões 14, 15 e 16, e não na 13.
  - Depende de: sessões 1 e 3.
  - Requisito: R-15.
  - Pronta quando: o [registro](<../../../docs/testes/README.md>) diz, para
    cada app e versão do Android, por qual caminho a voz chegou ao fone, ou que
    não chegou. Um caminho diferente do da especificação só vale com uma decisão
    registrada. Se nenhum servir, a sessão 11 decide o que fica no MVP.
- **Tarefa 2: a música de outro app** (sessão 8)
  - Fazer: copiar o som de apps que tocam música e ver quais deixam. Ver também
    se dá para calar a caixa de som do aparelho sem calar a cópia, para a música
    não voltar pelo microfone.
  - Depende de: sessões 1 e 3.
  - Requisito: R-15.
  - Pronta quando: o registro diz quais apps deixam copiar e se a música toca
    só no fone da placa, sem sair pela caixa do aparelho.
- **Tarefa 3: a voz da chamada e a música na mesa** (sessão 32)
  - Fazer: o bloco YAML dos [dados](<concept.md#dados>), o `architecture.md` e
    os `schemas/`; depois, a captura da voz que chega e a da música, cada uma
    entregue ao motor num canal próprio.
  - Depende de: tarefas 1 e 2 e sessões 11, 18 e 27.
  - Requisito: R-15.
  - Pronta quando: numa chamada, a voz de quem está do outro lado aparece num
    canal só dela, e a música de outro app, em outro; e a cópia só começa
    depois da autorização de quem usa.
- **Depois do MVP:** o R-68 e, do R-15, o canal da voz que sai da chamada, pela
  [ADR 0001](<../../../docs/decisions/0001-o-que-entra-no-mvp.md>).

## Resolvido

Nenhum item.

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 29-12-2026 | Criação inicial. | Começo do módulo captura |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
