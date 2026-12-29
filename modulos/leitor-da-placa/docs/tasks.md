# Pendências do módulo leitor-da-placa

| Campo | Valor |
|---|---|
| Documento | Pendências do módulo leitor-da-placa |
| Módulo | leitor-da-placa |
| Versão | 0.1.0 |
| Data | 29-12-2026 |

> O que está em aberto no módulo leitor-da-placa e, para o que se resolveu, um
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

- **Tarefa 1: tocar som na saída da placa** (sessão 3)
  - Fazer: no app mínimo de teste, tocar um tom na saída da placa, direto pelo
    USB, enquanto a entrada continua sendo lida.
  - Depende de: sessão 1, o app mínimo de teste.
  - Requisitos: R-01 e R-13.
  - Pronta quando: o tom é ouvido no fone ligado na placa por 10 minutos, sem
    corte, com o som da entrada chegando ao mesmo tempo, e o teste tem
    [registro](<../../../docs/testes/README.md>).
- **Tarefa 2: a placa que desliga** (sessão 9)
  - Fazer: durante uma gravação, tirar e recolocar a placa, com e sem o
    aparelho carregando, e ver como a perda e a volta são percebidas.
  - Depende de: sessão 1.
  - Requisito: ADR 0002.
  - Pronta quando: o registro diz, para cada caso, em quanto tempo a perda e a
    volta são percebidas e se a placa abre de novo sem nenhum toque.
- **Tarefa 3: descobrir e ler a placa** (sessão 16)
  - Fazer: o bloco YAML dos [dados](<concept.md#dados>), o `architecture.md` e
    os `schemas/`; depois, a leitura das descrições e das entradas, nas duas
    edições do padrão de áudio USB.
  - Depende de: sessões 11, 14 e 15.
  - Requisitos: R-01, R-03, R-07, R-08, R-14, R-72 e R-73.
  - Pronta quando: o app mostra as entradas, as saídas, os formatos e as taxas
    da placa, iguais aos das descrições dela; o som de cada entrada chega
    separado; e a leitura continua com outro app gravando com a tela à frente.
    A edição que não tiver placa para o teste fica marcada como não testada.
- **Tarefa 4: tocar nas saídas e voltar depois de desligar** (sessão 17)
  - Fazer: a reprodução nas saídas da placa e o aviso de perda e de volta para
    o `servico`.
  - Depende de: tarefas 1, 2 e 3.
  - Requisitos: R-01, R-13, R-72 e ADR 0002.
  - Pronta quando: um som entregue ao leitor é ouvido no fone ligado na placa;
    e, com a placa tirada e recolocada, a leitura e a reprodução voltam sem
    nenhum toque.
- **Depois do MVP:** o R-09, conferido com uma placa de mais de dois canais de
  entrada, pela [ADR 0001](<../../../docs/decisions/0001-o-que-entra-no-mvp.md>).

## Resolvido

Nenhum item.

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 29-12-2026 | Criação inicial. | Começo do módulo leitor-da-placa |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
