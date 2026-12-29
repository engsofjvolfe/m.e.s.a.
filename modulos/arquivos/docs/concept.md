# Conceito do módulo arquivos

| Campo | Valor |
|---|---|
| Documento | Conceito do módulo arquivos |
| Módulo | arquivos |
| Versão | 0.1.0 |
| Data | 29-12-2026 |

> O que o módulo arquivos tem de fazer: o papel dele, o que recebe e o que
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

O arquivos é a parte Arquivos do
[projeto arquitetônico](<../../../docs/docs-VMODEL-visao-geral/4 - projeto-arquitetonico.md#arquivos>).
Ele guarda e lê o que a mesa precisa lembrar: as cenas, que são todos os
ajustes da mesa com um nome, a automação, as gravações e os sons dos botões.

## Recebe e entrega

Como no [projeto detalhado](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md#módulos>):

| Recebe | Entrega |
|---|---|
| Cenas, automação, gravações e sons dos botões | Os mesmos, guardados e lidos |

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
| R-58 | Guarda todos os ajustes da mesa com um nome e os devolve; a cena sai do app e entra nele como um arquivo. | Arquitetônico: arquivos; Detalhado: Arquivos |
| R-59 | Guarda e lê a automação, os movimentos dos faders e dos botões gravados pelo motor. | Arquitetônico: motor da mesa e arquivos; Detalhado: Automação |
| R-64 | Guarda os sons dos botões e os carrega na memória antes do toque. | Arquitetônico: motor da mesa e arquivos; Detalhado: Som de botão |
| R-67 | Grava em arquivos a mistura da gravação e cada canal em separado, a partir das filas do motor, e lê as gravações para o app tocar. | Arquitetônico: motor da mesa e arquivos; Detalhado: Gravação |
| R-71 | Uma função que sai por falta de desempenho tem uma decisão registrada, com as medições no aparelho e as otimizações tentadas antes. | Arquitetônico: todas as partes |

## Condições do desenho

- Abrir, ler e gravar arquivo fica fora da linha do som, na linha dos arquivos
  (Detalhado: Linhas de execução).
- A cena e a automação são JSON, em texto UTF-8 sem marca de início (Detalhado:
  Arquivos).
- O fader no ponto sem som vai na cena como `null` (Detalhado: Cena).
- O estado de cada peça LV2 vai dentro da cena, no texto que a lilv gera, e a
  peça fica identificada pela URI dela; a peça LADSPA, pelo identificador único
  dela, com o valor de cada ajuste (Detalhado: Cena).
- A gravação é BWF, em PCM de 24 bits: a mistura em estéreo e cada canal num
  arquivo mono; antes de chegar a 4 GB, ela segue num arquivo novo (Detalhado:
  Gravação).
- O som de botão é WAV em PCM de 16 ou 24 bits, com 1 ou 2 canais, carregado
  inteiro na memória (Detalhado: Arquivos e Som de botão).

## Dados

- A cena, no
  [esquema da cena](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md#esquema-da-cena>).
  O bloco YAML dela fica no [concept.md do motor](<../../motor/docs/concept.md#dados>),
  porque a cena é o estado do motor.
- O arquivo de automação, no
  [esquema da automação](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md#arquivo-de-automação>).
- A lista das cenas guardadas e qual é a última usada, para a mesa abrir com
  ela.
- O bloco YAML desses dados, menos o da cena, é parte da tarefa 1 do
  [tasks.md](<tasks.md#em-aberto>).

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 29-12-2026 | Criação inicial. | Começo do módulo arquivos |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
