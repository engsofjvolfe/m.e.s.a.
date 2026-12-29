# Pendências do projeto

| Campo | Valor |
|---|---|
| Documento | Pendências do projeto |
| Versão | 0.2.0 |
| Data | 29-12-2026 |

> As pendências do sistema que não são de um módulo só, a ordem das sessões do
> MVP e a lista dos módulos com pendências em aberto, cada um com o ponteiro
> para o `tasks.md` dele.

## Índice

- [Ordem das sessões do MVP](#ordem-das-sessões-do-mvp)
- [Do sistema](#do-sistema)
- [Módulos com pendências em aberto](#módulos-com-pendências-em-aberto)
- [Controle de versão](#controle-de-versão)

## Ordem das sessões do MVP

O que entra no MVP e por quê está na
[ADR 0001](<docs/decisions/0001-o-que-entra-no-mvp.md>). Cada linha é o trabalho
de uma sessão. O detalhe está no `tasks.md` do módulo, na tarefa indicada, ou em
[Do sistema](#do-sistema). Toda sessão de construção faz antes o
`architecture.md` e os `schemas/` que faltarem ao módulo, e toda sessão com
teste em aparelho deixa um [registro](<docs/testes/README.md>). O
[mapa das sessões](<docs/mapa-das-sessoes.md>) mostra o fluxo por que toda
sessão passa, com os portões, e o que cada uma cumpre em cada passo dele.

### Provas, antes de construir

| Sessão | Onde está | O que se faz |
|---|---|---|
| 1 | [Do sistema](#do-sistema) | O app mínimo de teste |
| 2 | [entrega](<modulos/entrega/docs/tasks.md#em-aberto>), tarefa 1 | Apps de verdade recebem o som |
| 3 | [leitor-da-placa](<modulos/leitor-da-placa/docs/tasks.md#em-aberto>), tarefa 1 | Tocar som na saída da placa |
| 4 | [captura](<modulos/captura/docs/tasks.md#em-aberto>), tarefa 1 | A voz da chamada no fone da placa |
| 5 | [conversao-de-ritmo](<modulos/conversao-de-ritmo/docs/tasks.md#em-aberto>), tarefa 1 | Uma hora de gravação |
| 6 | [efeitos](<modulos/efeitos/docs/tasks.md#em-aberto>), tarefa 1 | Escolher uma peça livre por efeito |
| 7 | [efeitos](<modulos/efeitos/docs/tasks.md#em-aberto>), tarefa 2 | As peças rodando ao vivo, com o atraso no fone |
| 8 | [captura](<modulos/captura/docs/tasks.md#em-aberto>), tarefa 2 | A música de outro app |
| 9 | [leitor-da-placa](<modulos/leitor-da-placa/docs/tasks.md#em-aberto>), tarefa 2 | A placa que desliga |
| 10 | [permissoes](<modulos/permissoes/docs/tasks.md#em-aberto>), tarefa 1 | As permissões só com o aparelho |
| 11 | [Do sistema](#do-sistema) | Rever o que entra no MVP com os resultados |

### Parte 1: o som passa e se regula

| Sessão | Onde está | O que se faz |
|---|---|---|
| 12 | [motor](<modulos/motor/docs/tasks.md#em-aberto>), tarefa 1 | Os dados do motor |
| 13 | [motor](<modulos/motor/docs/tasks.md#em-aberto>), tarefa 2 | A arquitetura e os esquemas do motor |
| 14 | [permissoes](<modulos/permissoes/docs/tasks.md#em-aberto>), tarefa 2 | A estrutura do projeto do app e as permissões no próprio app |
| 15 | [servico](<modulos/servico/docs/tasks.md#em-aberto>), tarefa 1 | Seguir rodando com outro app à frente |
| 16 | [leitor-da-placa](<modulos/leitor-da-placa/docs/tasks.md#em-aberto>), tarefa 3 | Descobrir e ler a placa |
| 17 | [leitor-da-placa](<modulos/leitor-da-placa/docs/tasks.md#em-aberto>), tarefa 4 | Tocar nas saídas e voltar depois de desligar |
| 18 | [conversao-de-ritmo](<modulos/conversao-de-ritmo/docs/tasks.md#em-aberto>), tarefa 2 | Acertar o ritmo entre a placa e o aparelho |
| 19 | [motor](<modulos/motor/docs/tasks.md#em-aberto>), tarefa 3 | Os canais |
| 20 | [motor](<modulos/motor/docs/tasks.md#em-aberto>), tarefa 4 | As misturas e a saída final |
| 21 | [entrega](<modulos/entrega/docs/tasks.md#em-aberto>), tarefa 2 | Entregar a todos os apps |
| 22 | [efeitos](<modulos/efeitos/docs/tasks.md#em-aberto>), tarefa 3 | Carregar, ligar e desligar efeitos |
| 23 | [efeitos](<modulos/efeitos/docs/tasks.md#em-aberto>), tarefa 4 | Os efeitos de cada canal |
| 24 | [medidores](<modulos/medidores/docs/tasks.md#em-aberto>), tarefa 1 | Níveis e avisos |
| 25 | [interface](<modulos/interface/docs/tasks.md#em-aberto>), tarefa 1 | A mesa na tela do próprio aparelho |
| 26 | [arquivos](<modulos/arquivos/docs/tasks.md#em-aberto>), tarefa 1 | Guardar e recuperar as regulagens |
| 27 | [Do sistema](#do-sistema) | Conferir a parte 1 inteira |

### Parte 2: o ambiente

| Sessão | Onde está | O que se faz |
|---|---|---|
| 28 | [motor](<modulos/motor/docs/tasks.md#em-aberto>), tarefa 5 | O envio ao reverb e os sons juntos no tempo |
| 29 | [efeitos](<modulos/efeitos/docs/tasks.md#em-aberto>), tarefa 5 | Tirar o barulho constante |
| 30 | [efeitos](<modulos/efeitos/docs/tasks.md#em-aberto>), tarefa 6 | Reverb |
| 31 | [Do sistema](#do-sistema) | Conferir a parte 2 inteira |

### Parte 3: os outros sons

| Sessão | Onde está | O que se faz |
|---|---|---|
| 32 | [captura](<modulos/captura/docs/tasks.md#em-aberto>), tarefa 3 | A voz da chamada e a música na mesa |
| 33 | [motor](<modulos/motor/docs/tasks.md#em-aberto>), tarefa 6 | A voz da chamada só no fone |
| 34 | [Do sistema](#do-sistema) | Conferir a parte 3 inteira |

### Parte 4: o outro aparelho

| Sessão | Onde está | O que se faz |
|---|---|---|
| 35 | [interface](<modulos/interface/docs/tasks.md#em-aberto>), tarefa 2 | A mesa em outro aparelho |
| 36 | [Do sistema](#do-sistema) | A conferência final do MVP |

## Do sistema

- **O app mínimo de teste** (sessão 1)
  - Fazer: um app pequeno, fora do projeto, que lê a placa direto pelo USB e
    entrega o som num microfone virtual, a partir do programa já usado no
    [teste do caminho do som](<docs/testes/27-12-2026-caminho-do-som.md>). Ele
    serve às provas das sessões 2 a 10, e as permissões podem vir de um
    computador até a sessão 10.
  - Depende de: nada.
  - Pronta quando: instalado num aparelho sem root, ele leva o som das duas
    entradas da placa a um programa que grava.
- **Rever o que entra no MVP com os resultados** (sessão 11)
  - Fazer: ler os registros das sessões 2 a 10 e conferir a
    [ADR 0001](<docs/decisions/0001-o-que-entra-no-mvp.md>) e as tarefas contra
    eles.
  - Depende de: sessões 2 a 10.
  - Pronta quando: cada prova tem um resultado registrado; o que muda no MVP
    tem uma decisão nova, com as tarefas acertadas por ela; e a construção foi
    aprovada.
- **A estrutura do projeto do app** (no começo da sessão 14, a primeira com
  código)
  - Fazer: o projeto que compila o app, com uma pasta por módulo do MVP, o
    código nativo e o aviso de licença.
  - Depende de: sessões 11 e 13.
  - Pronta quando: o app, ainda vazio, compila e instala num aparelho.
- **Conferir a parte 1 inteira** (sessão 27)
  - Fazer: usar a mesa numa chamada, com voz e com instrumento, regulando o som
    no próprio aparelho.
  - Depende de: sessões 12 a 26.
  - Pronta quando: uma chamada de uma hora passa sem cortes; cada ajuste muda
    na hora o som que chega ao outro lado; o atraso no fone é de no máximo 20 ms
    (R-72); e a placa tirada e recolocada volta sozinha.
- **Conferir a parte 2 inteira** (sessão 31)
  - Fazer: repetir a conferência da parte 1 com a supressão de ruído e o reverb
    ligados.
  - Depende de: sessões 28 a 30.
  - Pronta quando: tudo o que passou na sessão 27 continua passando, também o
    atraso no fone.
- **Conferir a parte 3 inteira** (sessão 34)
  - Fazer: uma chamada com a voz do outro lado no fone e com música de fundo de
    outro app.
  - Depende de: sessões 32 e 33.
  - Pronta quando: os dois lados se ouvem por uma hora, sem cortes e sem eco, e
    a música chega aos dois.
- **A conferência final do MVP** (sessão 36)
  - Fazer: conferir cada requisito do MVP pela
    [especificação](<docs/docs-VMODEL-visao-geral/3 - especificacao-conceito-geral.md>),
    na forma da ADR 0001, e gravar do outro lado o mesmo trecho de voz com
    instrumento, com e sem a mesa.
  - Depende de: sessões 27, 31, 34 e 35.
  - Pronta quando: valem as duas condições do fim da ADR 0001, a chamada de uma
    hora sem cortes e o som claramente melhor com a mesa para quem ouve sem
    saber qual é qual.
- **Os módulos que ficam para depois do MVP:** `rede`, com o som pela rede
  (R-48), e `midi`, com o controle por botões e faders físicos (R-61). Cada um
  começa pelo `concept.md`, quando o trabalho nele começar.
- **As decisões da visão geral:** as decisões registradas (ADR) das escolhas
  feitas nos cinco documentos da
  [visão geral do sistema](<docs/docs-VMODEL-visao-geral/README.md>), na pasta
  de [decisões do sistema](<docs/decisions/README.md>).

## Módulos com pendências em aberto

| Módulo | Pendências |
|---|---|
| servico | [modulos/servico/docs/tasks.md](<modulos/servico/docs/tasks.md>) |
| permissoes | [modulos/permissoes/docs/tasks.md](<modulos/permissoes/docs/tasks.md>) |
| leitor-da-placa | [modulos/leitor-da-placa/docs/tasks.md](<modulos/leitor-da-placa/docs/tasks.md>) |
| captura | [modulos/captura/docs/tasks.md](<modulos/captura/docs/tasks.md>) |
| conversao-de-ritmo | [modulos/conversao-de-ritmo/docs/tasks.md](<modulos/conversao-de-ritmo/docs/tasks.md>) |
| motor | [modulos/motor/docs/tasks.md](<modulos/motor/docs/tasks.md>) |
| efeitos | [modulos/efeitos/docs/tasks.md](<modulos/efeitos/docs/tasks.md>) |
| medidores | [modulos/medidores/docs/tasks.md](<modulos/medidores/docs/tasks.md>) |
| entrega | [modulos/entrega/docs/tasks.md](<modulos/entrega/docs/tasks.md>) |
| interface | [modulos/interface/docs/tasks.md](<modulos/interface/docs/tasks.md>) |
| arquivos | [modulos/arquivos/docs/tasks.md](<modulos/arquivos/docs/tasks.md>) |

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 28-12-2026 | Criação inicial. | Criação da estrutura de documentação |
| 0.2.0 | 29-12-2026 | Ordem das sessões do MVP, com o link para o mapa delas, tarefas do sistema e módulos que começam com ele; a conferência do Wi-Fi na depuração sem fio fica no módulo permissoes. | Definição do MVP |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<LICENSE>).*
