# Conceito do módulo captura

| Campo | Valor |
|---|---|
| Documento | Conceito do módulo captura |
| Módulo | captura |
| Versão | 0.1.0 |
| Data | 29-12-2026 |

> O que o módulo captura tem de fazer: o papel dele, o que recebe e o que
> entrega, os requisitos que ele cumpre, as condições que o desenho do sistema
> lhe impõe e os dados dele. É o primeiro documento do módulo, e os outros
> partem dele.

## Índice

- [Papel](#papel)
- [Recebe e entrega](#recebe-e-entrega)
- [Requisitos](#requisitos)
- [Condições do desenho](#condições-do-desenho)
- [Dados](#dados)
- [Controle de versão](#controle-de-versão)

## Papel

A captura é a parte Captura do
[projeto arquitetônico](<../../../docs/docs-VMODEL-visao-geral/4 - projeto-arquitetonico.md#captura>).
Ela traz para a mesa o som que não vem da placa: o de outros apps do aparelho,
como uma música ou um jogo, e a voz da chamada. Cada um desses sons entra num
canal próprio.

## Recebe e entrega

Como no [projeto detalhado](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md#módulos>):

| Recebe | Entrega |
|---|---|
| O som de outros apps e o da chamada | Esse som no ritmo da placa |

## Requisitos

- Os códigos `R-NN` são os do
  [documento de requisitos](<../../../docs/docs-VMODEL-visao-geral/2 - requisitos-conceito-geral.md>),
  onde está o texto completo de cada um; a conferência de cada um está na
  [especificação](<../../../docs/docs-VMODEL-visao-geral/3 - especificacao-conceito-geral.md>).
- Nas origens deste documento, "Arquitetônico" é o
  [projeto arquitetônico](<../../../docs/docs-VMODEL-visao-geral/4 - projeto-arquitetonico.md>),
  "Detalhado" é o
  [projeto detalhado](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md>)
  e "Especificação" é a especificação, cada um seguido da seção de onde vem o
  fato. Na origem de um requisito, o que vem depois de "Arquitetônico" são as
  partes que o cumprem, pela seção Requisitos por parte.

| Código | O que o módulo faz | Origem |
|---|---|---|
| R-06 | Cada arquivo de código do módulo começa com o aviso de direitos autorais e com o aviso de licença da GPL-3.0 ou posterior. | Arquitetônico: todas as partes |
| R-15 | Traz para canais próprios o som de outros apps e a voz da chamada, a que sai e a que chega. | Arquitetônico: captura; Detalhado: Entrada |
| R-68 | Entrega a voz que chega da chamada em separado, para ela ter compressor e de-esser; os efeitos ficam no anfitrião de efeitos. | Arquitetônico: captura e anfitrião de efeitos |
| R-71 | Uma função que sai por falta de desempenho tem uma decisão registrada, com as medições no aparelho e as otimizações tentadas antes. | Arquitetônico: todas as partes |

## Condições do desenho

- O som de outros apps chega pela cópia do que eles tocam, só nos usos que o
  Android deixa copiar e quando o app que toca permite (Arquitetônico: Captura;
  Especificação: R-15).
- Essa cópia pede a autorização de quem usa (Arquitetônico: Serviço do app).
- A voz da chamada chega pelas fontes de gravação de cada lado da chamada
  (VOICE_UPLINK e VOICE_DOWNLINK), com a permissão CAPTURE_AUDIO_OUTPUT
  (Arquitetônico: Captura; Especificação: R-15).
- A linha da captura lê o som, passa pela conversão de ritmo e escreve na fila
  do motor, sem a linha do som esperar por ela (Detalhado: Linhas de execução).
- A captura trabalha a 48 kHz, em estéreo (Detalhado: Som dentro do app).

## Dados

- A origem de cada som é a entrada de um canal na cena, no
  [esquema da cena](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md#entrada>):
  o tipo `app`, com o nome do pacote do app; o tipo `chamada-que-sai`; e o tipo
  `chamada-que-chega` (R-15).
- O bloco YAML desses dados, de onde nascem os esquemas de `schemas/`, é parte
  da tarefa 3 do [tasks.md](<tasks.md#em-aberto>).

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 29-12-2026 | Criação inicial. | Começo do módulo captura |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
