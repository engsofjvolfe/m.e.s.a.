# Pendências do módulo interface

| Campo | Valor |
|---|---|
| Documento | Pendências do módulo interface |
| Módulo | interface |
| Versão | 0.1.0 |
| Data | 29-12-2026 |

> O que está em aberto no módulo interface e, para o que se resolveu, um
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

- **Tarefa 1: a mesa na tela do próprio aparelho** (sessão 25)
  - Fazer: o bloco YAML dos [dados](<concept.md#dados>), o `architecture.md` e
    os `schemas/`; depois, a página da mesa, a ligação dela com o motor e as
    proteções que valem no próprio aparelho.
  - Depende de: sessões 11, 13, 14, 15, 17, 20, 21, 23 e 24.
  - Requisitos: R-06, R-12, R-56, R-60 e ADR 0002.
  - Pronta quando: os canais aparecem lado a lado, com fader, mudo e medidor
    com as cores; um modo mostra só o simples de um canal, e outro, tudo; uma
    mudança num ajuste muda na hora o som que o app que grava recebe; os avisos
    de nível e o de placa desligada aparecem; e a página não abre de outro
    aparelho.
- **Tarefa 2: a mesa em outro aparelho** (sessão 35)
  - Fazer: a operação pela rede local, que se liga e se desliga, com o TLS, o
    código da primeira ligação e a conferência da origem.
  - Depende de: tarefa 1 e sessão 27.
  - Requisito: R-12.
  - Pronta quando: num celular e no navegador de um computador da mesma rede, um
    ajuste feito num lado aparece no outro, com o app da chamada à frente no
    aparelho da placa; e um navegador sem o código, ou uma página de outra
    origem, é recusado.
- **Depois do MVP:** o R-38 e o R-63; e, do R-60, as páginas de canais montadas
  por quem opera e o modo que põe nos faders um mesmo ajuste de todos os
  canais, pela [ADR 0001](<../../../docs/decisions/0001-o-que-entra-no-mvp.md>).

## Resolvido

Nenhum item.

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 29-12-2026 | Criação inicial. | Começo do módulo interface |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
