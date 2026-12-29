# Pendências do módulo motor

| Campo | Valor |
|---|---|
| Documento | Pendências do módulo motor |
| Módulo | motor |
| Versão | 0.2.0 |
| Data | 29-12-2026 |

> O que está em aberto no módulo motor e, para o que se resolveu, um ponteiro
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

- **Tarefa 1: os dados do motor** (sessão 12)
  - Fazer: o bloco YAML, na seção [Dados](<concept.md#dados>) do `concept.md`,
    a partir do esquema da cena e das mensagens da interface do projeto
    detalhado.
  - Depende de: sessão 11.
  - Requisitos: todos os que guardam ajuste na cena.
  - Pronta quando: cada campo do esquema da cena e das mensagens de estado e de
    mudança está no bloco, com o mesmo nome, o mesmo tipo e os mesmos valores,
    e o bloco só tem dado.
- **Tarefa 2: a arquitetura e os esquemas** (sessão 13)
  - Fazer: o `architecture.md`, com as partes de dentro do motor e o caminho do
    som entre elas; depois, os `schemas/`, gerados do bloco YAML.
  - Depende de: tarefa 1.
  - Requisitos: R-70 e R-72, que mandam no desenho de dentro.
  - Pronta quando: cada requisito do motor que entra no MVP tem a parte que o
    cumpre; e os esquemas aceitam uma cena com só o que o MVP usa, com o resto
    vazio ou neutro, e recusam um campo que não existe.
- **Tarefa 3: os canais** (sessão 19)
  - Fazer: a entrada escolhida em cada canal, o ganho, a passagem pelos
    efeitos, o fader, o pan e o mudo.
  - Depende de: tarefa 2 e sessão 16.
  - Requisitos: R-04, R-16, R-37, R-70, R-72 e, do R-36, o fader, o pan e o
    mudo.
  - Pronta quando: subir ou descer o ganho em alguns decibéis muda o nível do
    canal na mesma quantidade; o pan leva o som de um lado ao outro; e o canal
    que sai do mudo volta ao nível de antes, com o fader onde estava.
- **Tarefa 4: as misturas e a saída final** (sessão 20)
  - Fazer: a mistura dos apps, a mistura do fone e o master, com o fader e o
    lugar dos efeitos dele.
  - Depende de: tarefa 3 e sessão 17.
  - Requisitos: R-55, R-70 e, do R-45 e do R-50, o que entra no MVP.
  - Pronta quando: mudar um nível numa mistura não muda a outra; o fone toca,
    quando se escolhe, exatamente o que vai para os apps; e, com todos os canais
    no máximo e somados, o som não satura dentro da mesa.
- **Tarefa 5: o envio ao reverb e os sons juntos no tempo** (sessão 28)
  - Fazer: um envio por canal para o barramento de efeitos e o alinhamento dos
    caminhos pelo atraso que cada efeito informa.
  - Depende de: tarefa 4 e sessões 22 e 27.
  - Requisitos: R-49 e, do R-43, um envio por canal.
  - Pronta quando: o nível do envio muda só o som que chega ao barramento; e o
    mesmo som em dois canais, um deles com um efeito que atrasa, toca ao mesmo
    tempo nos dois.
- **Tarefa 6: a voz da chamada só no fone** (sessão 33)
  - Fazer: o canal da voz que chega da chamada, que vai para a mistura do fone e
    nunca para a dos apps, e o da música, que vai para as duas.
  - Depende de: tarefa 4 e sessão 32.
  - Requisito: R-46.
  - Pronta quando: numa chamada, a voz do outro lado é ouvida no fone, e quem
    está do outro lado não ouve a própria voz de volta, mas ouve a música.
- **Depois do MVP:** o R-17, o R-38, o R-39, o R-40, o R-41, o R-42, o R-44, o
  R-47, o R-51, o R-57, o R-59, o R-62, o R-63, o R-64, o R-65, o R-66 e o
  R-67; do R-36, a largura e o solo; do R-43, os outros envios; do R-45, as
  outras misturas; e, do R-60, as páginas de canais montadas por quem opera,
  pela [ADR 0001](<../../../docs/decisions/0001-o-que-entra-no-mvp.md>).

## Resolvido

Nenhum item.

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 28-12-2026 | Criação inicial. | Começo do módulo motor |
| 0.2.0 | 29-12-2026 | Tarefas divididas por sessão, com o que entra no MVP e o que fica para depois. | Definição do MVP |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
