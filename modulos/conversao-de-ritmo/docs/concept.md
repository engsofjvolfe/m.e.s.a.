# Conceito do módulo conversao-de-ritmo

| Campo | Valor |
|---|---|
| Documento | Conceito do módulo conversao-de-ritmo |
| Módulo | conversao-de-ritmo |
| Versão | 0.1.0 |
| Data | 29-12-2026 |

> O que o módulo conversao-de-ritmo tem de fazer: o papel dele, o que recebe e
> o que entrega, os requisitos que ele cumpre, as condições que o desenho do
> sistema lhe impõe e os dados dele. É o primeiro documento do módulo, e os
> outros partem dele.

## Índice

- [Papel](#papel)
- [Recebe e entrega](#recebe-e-entrega)
- [Requisitos](#requisitos)
- [Condições do desenho](#condições-do-desenho)
- [Dados](#dados)
- [Controle de versão](#controle-de-versão)

## Papel

A conversao-de-ritmo é a parte Conversão de ritmo do
[projeto arquitetônico](<../../../docs/docs-VMODEL-visao-geral/4 - projeto-arquitetonico.md#conversão-de-ritmo>).
A mesa segue o ritmo da placa, e a captura e a entrega seguem o do Android. Os
dois andam em ritmos um pouco diferentes, mesmo na mesma taxa, e este módulo
passa o som de um para o outro sem corte e sem atraso que aumenta.

## Recebe e entrega

Como no [projeto detalhado](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md#módulos>):

| Recebe | Entrega |
|---|---|
| Som num ritmo | O mesmo som no outro ritmo |

## Requisitos

- Os códigos `R-NN` são os do
  [documento de requisitos](<../../../docs/docs-VMODEL-visao-geral/2 - requisitos-conceito-geral.md>),
  onde está o texto completo de cada um; a conferência de cada um está na
  [especificação](<../../../docs/docs-VMODEL-visao-geral/3 - especificacao-conceito-geral.md>).
- Nas origens deste documento, "Arquitetônico" é o
  [projeto arquitetônico](<../../../docs/docs-VMODEL-visao-geral/4 - projeto-arquitetonico.md>)
  e "Detalhado" é o
  [projeto detalhado](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md>),
  cada um seguido da seção de onde vem o fato. Na origem de um requisito, o que
  vem depois de "Arquitetônico" são as partes que o cumprem, pela seção
  Requisitos por parte.

| Código | O que o módulo faz | Origem |
|---|---|---|
| R-06 | Cada arquivo de código do módulo começa com o aviso de direitos autorais e com o aviso de licença da GPL-3.0 ou posterior. | Arquitetônico: todas as partes |
| R-69 | Leva a mistura dos apps aos 48 kHz da entrega quando a placa trabalha em outra taxa. | Arquitetônico: conversão de ritmo e entrega ao microfone virtual |
| R-71 | Uma função que sai por falta de desempenho tem uma decisão registrada, com as medições no aparelho e as otimizações tentadas antes. | Arquitetônico: todas as partes |
| R-73 | Acerta a diferença entre o ritmo da placa e o do aparelho enquanto o som passa, sem corte e sem atraso que aumenta. | Arquitetônico: leitor da placa e conversão de ritmo; Detalhado: Conversão de ritmo |

## Condições do desenho

- Usa a libsamplerate, com uma razão de conversão que muda com o tempo
  (Detalhado: Conversão de ritmo).
- A cada bloco, corrige a razão pelo nível da fila entre os dois ritmos: com a
  fila enchendo, a razão desce um pouco; esvaziando, sobe (Detalhado: Conversão
  de ritmo).
- O conversor é o SRC_SINC_MEDIUM_QUALITY; o SRC_SINC_FASTEST entra só quando a
  medição no aparelho pedir, e os de ordem zero e linear ficam de fora
  (Detalhado: Conversão de ritmo).
- Cada conversor nasce quando o caminho dele abre, fora da linha do som, e
  recebe sempre um pouco mais de som do que o bloco que precisa entregar
  (Detalhado: Conversão de ritmo).
- Passam pela conversão (Detalhado: Conversão de ritmo):
  - o som da captura, a caminho do motor;
  - a mistura dos apps, a caminho da entrega;
  - o som que chega pela rede, a caminho do motor;
  - o som que sai pela rede, quando a placa não trabalha a 48 kHz;
  - os sons dos botões, ao carregar, quando o arquivo tem outra taxa.
- A conversão roda na linha de quem a usa, como a da entrega e a da captura, e
  nunca faz a linha do som esperar (Detalhado: Linhas de execução).

## Dados

- De cada caminho: a taxa de entrada, a taxa de saída, a razão e o nível da
  fila. Nenhum deles vai para a cena.
- O bloco YAML desses dados, de onde nascem os esquemas de `schemas/`, é parte
  da tarefa 2 do [tasks.md](<tasks.md#em-aberto>).

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 29-12-2026 | Criação inicial. | Começo do módulo conversao-de-ritmo |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
