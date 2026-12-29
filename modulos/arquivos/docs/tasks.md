# Pendências do módulo arquivos

| Campo | Valor |
|---|---|
| Documento | Pendências do módulo arquivos |
| Módulo | arquivos |
| Versão | 0.1.0 |
| Data | 29-12-2026 |

> O que está em aberto no módulo arquivos e, para o que se resolveu, um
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

- **Tarefa 1: guardar e recuperar as regulagens** (sessão 26)
  - Fazer: o bloco YAML dos [dados](<concept.md#dados>), o `architecture.md` e
    os `schemas/`; depois, guardar a cena com um nome, chamá-la de volta, abrir
    a mesa com o último ajuste e trazer dois pontos de partida, um para voz e
    um para instrumento.
  - Depende de: sessões 11, 13, 19, 20, 22, 23 e 25.
  - Requisito: R-58.
  - Pronta quando: chamar uma cena num toque devolve todos os ajustes; mudar um
    ajuste depois não muda a cena guardada; e a mesa, fechada e aberta de novo,
    volta com o último ajuste.
- **Depois do MVP:** o R-59, o R-64, o R-67 e, do R-58, a cena levada como
  arquivo para outro aparelho, pela
  [ADR 0001](<../../../docs/decisions/0001-o-que-entra-no-mvp.md>).

## Resolvido

Nenhum item.

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 29-12-2026 | Criação inicial. | Começo do módulo arquivos |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
