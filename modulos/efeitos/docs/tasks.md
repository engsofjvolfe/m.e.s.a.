# Pendências do módulo efeitos

| Campo | Valor |
|---|---|
| Documento | Pendências do módulo efeitos |
| Módulo | efeitos |
| Versão | 0.1.0 |
| Data | 29-12-2026 |

> O que está em aberto no módulo efeitos e, para o que se resolveu, um ponteiro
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

- **Tarefa 1: escolher uma peça livre por efeito** (sessão 6)
  - Fazer: para o filtro de graves, o gate e o expansor, a supressão de ruído,
    o compressor, o limitador, o equalizador e o reverb, comparar as peças LV2
    e LADSPA que existem. De cada uma, ver a licença, se compila para o Android,
    se é própria para tempo real, quanto atrasa o som e se tem os ajustes que a
    especificação pede.
  - Depende de: nada; não precisa do aparelho.
  - Requisitos: R-06 e R-10.
  - Pronta quando: cada efeito tem uma peça escolhida, com a decisão registrada
    em `decisions/`; o efeito que não tiver peça pronta tem a decisão que
    mostra isso.
- **Tarefa 2: as peças rodando ao vivo** (sessão 7)
  - Fazer: pôr as peças escolhidas no app mínimo de teste, entre a entrada da
    placa e o fone, e ouvir cada uma com voz e com instrumento.
  - Depende de: tarefa 1 e sessões 1 e 3.
  - Requisito: R-72.
  - Pronta quando: o [registro](<../../../docs/testes/README.md>) traz o atraso
    de ida e volta com todas as peças ligadas, com o limite de 20 ms, e diz se
    houve corte em 10 minutos. Uma peça que passar do limite volta para a
    tarefa 1.
- **Tarefa 3: carregar, ligar e desligar efeitos** (sessão 22)
  - Fazer: o bloco YAML dos [dados](<concept.md#dados>), o `architecture.md` e
    os `schemas/`; depois, carregar uma peça LV2 e uma LADSPA, rodar cada uma
    no ciclo do som, ligar, desligar e informar o atraso ao motor.
  - Depende de: tarefas 1 e 2 e sessões 11 e 19.
  - Requisitos: R-06, R-10, R-29 e R-72.
  - Pronta quando: com o efeito desligado, o som que sai é igual ao que entra;
    trocar uma peça com o som tocando não causa corte; e cada peça tem a
    licença registrada.
- **Tarefa 4: os efeitos de cada canal** (sessão 23)
  - Fazer: o filtro de graves, o gate e o expansor, o compressor, o limitador e
    o equalizador, este com as bandas de nomes simples, numa ordem fixa.
  - Depende de: tarefa 3 e sessão 20.
  - Requisitos: R-18, R-19, R-21, R-23, R-26, R-27 e, do R-50, o limitador do
    master.
  - Pronta quando: cada efeito passa na conferência do código dele na
    [especificação](<../../../docs/docs-VMODEL-visao-geral/3 - especificacao-conceito-geral.md#mesa-limpeza-e-dinâmica>);
    e, com todos os canais no máximo, a saída final não passa do máximo do
    limitador.
- **Tarefa 5: tirar o barulho constante** (sessão 29)
  - Fazer: a supressão de ruído em cada canal, com intensidade ajustável.
  - Depende de: tarefa 3 e sessão 28.
  - Requisito: R-20.
  - Pronta quando: com um ruído constante junto da fala, a supressão abaixa o
    ruído na intensidade escolhida; e, ligada só na voz, a voz e o instrumento
    continuam juntos no tempo.
- **Tarefa 6: reverb** (sessão 30)
  - Fazer: o reverb num barramento de efeitos, com o tamanho da sala e os
    filtros de graves e de agudos.
  - Depende de: tarefa 3 e sessão 28.
  - Requisito: R-32.
  - Pronta quando: o reverb recebe o envio de mais de um canal, o tamanho da
    sala muda o som, e os dois filtros agem só no som do reverb.
- **Depois do MVP:** o R-22, o R-24, o R-25, o R-30, o R-31, o R-33, o R-34, o
  R-35, o R-41 e o R-68; do R-32, o eco; e, do R-50, a equalização e o
  compressor do master, pela
  [ADR 0001](<../../../docs/decisions/0001-o-que-entra-no-mvp.md>).

## Resolvido

Nenhum item.

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 29-12-2026 | Criação inicial. | Começo do módulo efeitos |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
