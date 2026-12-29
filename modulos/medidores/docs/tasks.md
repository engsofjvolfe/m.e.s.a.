# Pendências do módulo medidores

| Campo | Valor |
|---|---|
| Documento | Pendências do módulo medidores |
| Módulo | medidores |
| Versão | 0.1.0 |
| Data | 29-12-2026 |

> O que está em aberto no módulo medidores e, para o que se resolveu, um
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

- **Tarefa 1: níveis e avisos** (sessão 24)
  - Fazer: o bloco YAML dos [dados](<concept.md#dados>), o `architecture.md` e
    os `schemas/`; depois, o nível de cada canal, de cada mistura e da saída, e
    os três avisos do microfone.
  - Depende de: sessões 11, 19 e 20.
  - Requisitos: R-52 e R-56.
  - Pronta quando: um tom de nível conhecido, posto na entrada de um canal, é
    medido com o mesmo nível em decibéis; e cada situação, baixo demais,
    saturando e mudo, gera o aviso dela na hora.
- **Depois do MVP:** o R-28, o R-53, o R-54 e, do R-52, o volume em
  porcentagem, pela
  [ADR 0001](<../../../docs/decisions/0001-o-que-entra-no-mvp.md>).

## Resolvido

Nenhum item.

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 29-12-2026 | Criação inicial. | Começo do módulo medidores |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
