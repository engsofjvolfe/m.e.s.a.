# Pendências do módulo conversao-de-ritmo

| Campo | Valor |
|---|---|
| Documento | Pendências do módulo conversao-de-ritmo |
| Módulo | conversao-de-ritmo |
| Versão | 0.1.0 |
| Data | 29-12-2026 |

> O que está em aberto no módulo conversao-de-ritmo e, para o que se resolveu,
> um ponteiro curto para onde a solução está. Uma pendência que envolveu
> escolha real entre alternativas só vira resolvida depois da decisão
> registrada (ADR) em `decisions/`, e o ponteiro leva a ela; sem escolha, o
> ponteiro leva ao documento onde a solução está.

## Índice

- [Em aberto](#em-aberto)
- [Resolvido](#resolvido)
- [Controle de versão](#controle-de-versão)

## Em aberto

Cada tarefa cabe numa sessão. O número da sessão é o da
[ordem das sessões do MVP](<../../../TASKS.md#ordem-das-sessões-do-mvp>), e os
requisitos são os do [concept.md](<concept.md#requisitos>).

- **Tarefa 1: uma hora de gravação** (sessão 5)
  - Fazer: gravar por uma hora o som da placa pelo microfone virtual e comparar
    o que saiu do app mínimo de teste com o que foi gravado, primeiro sem a
    conversão e depois com ela.
  - Depende de: sessão 1.
  - Requisito: R-73.
  - Pronta quando: o [registro](<../../../docs/testes/README.md>) traz, sem e
    com a conversão, quantos trechos faltam, o atraso no começo e no fim e o
    quanto um ritmo se afasta do outro em uma hora.
- **Tarefa 2: acertar o ritmo entre a placa e o aparelho** (sessão 18)
  - Fazer: o bloco YAML dos [dados](<concept.md#dados>), o `architecture.md` e
    os `schemas/`; depois, a conversão da mistura dos apps, com a razão
    corrigida pelo nível da fila.
  - Depende de: tarefa 1 e sessões 11 e 16.
  - Requisitos: R-69 e R-73.
  - Pronta quando: com a conversão posta no app mínimo de teste e o som da placa
    no lugar da mistura dos apps, numa gravação de uma hora, o atraso do começo
    e o do fim são iguais e não há nenhum corte; e, com a placa em outra taxa, o
    som sai a 48 kHz. A mesma conferência, com a mistura dos apps, fica na
    [tarefa 2 do entrega](<../../entrega/docs/tasks.md#em-aberto>) (sessão 21).
- **Depois do MVP:** a conversão do som pela rede e a dos sons dos botões, que
  servem ao R-48 e ao R-64, pela
  [ADR 0001](<../../../docs/decisions/0001-o-que-entra-no-mvp.md>).

## Resolvido

Nenhum item.

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 29-12-2026 | Criação inicial. | Começo do módulo conversao-de-ritmo |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
