# Conceito do módulo medidores

| Campo | Valor |
|---|---|
| Documento | Conceito do módulo medidores |
| Módulo | medidores |
| Versão | 0.1.0 |
| Data | 29-12-2026 |

> O que o módulo medidores tem de fazer: o papel dele, o que recebe e o que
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

Os medidores são a parte Medidores do
[projeto arquitetônico](<../../../docs/docs-VMODEL-visao-geral/4 - projeto-arquitetonico.md#medidores>).
Eles medem o som em cada ponto da mesa: o nível, o volume percebido, a redução
de cada compressor e as frequências do som que entra. Também dão os avisos de
nível.

## Recebe e entrega

Como no [projeto detalhado](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md#módulos>):

| Recebe | Entrega |
|---|---|
| O som de cada ponto de medida | Níveis, volume percebido, redução, frequências e avisos |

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
| R-28 | Mede as frequências do som que entra, em tempo real, para o gráfico. | Arquitetônico: medidores |
| R-52 | Mede o nível em cada canal, em cada mistura e na saída, em decibéis; as cores ficam na interface. | Arquitetônico: medidores; Detalhado: Mensagens da interface |
| R-53 | Mede o volume percebido da saída final nos três tempos, momentâneo, curto prazo e integrado, com o alvo e a prévia do ajuste. | Arquitetônico: medidores; Detalhado: Medidores |
| R-54 | Mede quantos decibéis cada compressor está abaixando. | Arquitetônico: medidores; Detalhado: Mensagens da interface |
| R-56 | Avisa, na hora, quando o microfone está baixo demais, saturando ou mudo; mostrar o aviso fica com a interface. | Arquitetônico: medidores e interface; Detalhado: Mensagens da interface |
| R-71 | Uma função que sai por falta de desempenho tem uma decisão registrada, com as medições no aparelho e as otimizações tentadas antes. | Arquitetônico: todas as partes |

## Condições do desenho

- O pico de cada ponto se mede na própria linha do som (Detalhado: Linhas de
  execução).
- O volume percebido e o gráfico de frequências se medem na linha dos
  medidores, a partir de cópias do som (Detalhado: Linhas de execução).
- O volume percebido vem da libebur128, que segue a norma EBU R 128
  (Arquitetônico: Medidores).
- As medidas vão para a interface numa cadência fixa (Detalhado: Ligação da
  interface).

## Dados

- As mensagens `medidores` e `aviso`, com os pontos de medida e o volume
  percebido, nas
  [mensagens da interface](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md#mensagens-da-interface>).
- O alvo do volume percebido e a prévia, nos
  [medidores da cena](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md#medidores>).
- O bloco YAML desses dados, de onde nascem os esquemas de `schemas/`, é parte
  da tarefa 1 do [tasks.md](<tasks.md#em-aberto>).

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 29-12-2026 | Criação inicial. | Começo do módulo medidores |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
