# Pendências do módulo permissoes

| Campo | Valor |
|---|---|
| Documento | Pendências do módulo permissoes |
| Módulo | permissoes |
| Versão | 0.1.0 |
| Data | 29-12-2026 |

> O que está em aberto no módulo permissoes e, para o que se resolveu, um
> ponteiro curto para onde a solução está. Uma pendência que envolveu escolha
> real entre alternativas só vira resolvida depois da decisão registrada (ADR)
> em `decisions/`, e o ponteiro leva a ela; sem escolha, o ponteiro leva ao
> documento onde a solução está.

## Índice

- [Em aberto](#em-aberto)
- [Resolvido](#resolvido)
- [Controle de versão](#controle-de-versão)

## Em aberto

Cada tarefa cabe numa sessão. O número da sessão é o da
[ordem das sessões do MVP](<../../../TASKS.md#ordem-das-sessões-do-mvp>), e os
requisitos são os do [concept.md](<concept.md#requisitos>).

- **Tarefa 1: as permissões só com o aparelho** (sessão 10)
  - Fazer: pôr no app mínimo de teste as peças do pareamento e da elevação e
    obter as duas permissões sem computador. Depois, repetir em cada situação:
    sem Wi-Fi, com o Wi-Fi caindo durante o uso, com a tela apagada e depois de
    reiniciar o aparelho.
  - Depende de: sessão 1, o app mínimo de teste.
  - Requisitos: R-05 e R-11.
  - Pronta quando: o [registro](<../../../docs/testes/README.md>) diz, para
    cada situação, se as permissões são obtidas, se continuam valendo e o que
    quem usa precisa fazer de novo. Se a depuração sem fio pedir uma rede Wi-Fi
    ligada, isso entra nas condições de uso por uma decisão registrada; a
    [página oficial do ADB](https://developer.android.com/tools/adb) diz que a
    depuração sem fio é autorizada para cada rede.
- **Tarefa 2: obter as permissões no próprio app** (sessão 14)
  - Fazer: o bloco YAML dos [dados](<concept.md#dados>), o `architecture.md` e
    os `schemas/`; depois, o pareamento, a sessão do shell e a elevação, com o
    estado para a interface e para o serviço.
  - Depende de: tarefa 1 e sessão 11.
  - Requisitos: R-05 e R-11.
  - Pronta quando: num aparelho sem root e sem computador ligado, o app faz o
    pareamento, abre a sessão do shell e obtém as duas permissões, sem pedir o
    acesso de superusuário; e o estado mostra cada passo e cada erro.

## Resolvido

Nenhum item.

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 29-12-2026 | Criação inicial. | Começo do módulo permissoes |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
