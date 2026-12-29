# Conceito do módulo efeitos

| Campo | Valor |
|---|---|
| Documento | Conceito do módulo efeitos |
| Módulo | efeitos |
| Versão | 0.1.0 |
| Data | 29-12-2026 |

> O que o módulo efeitos tem de fazer: o papel dele, o que recebe e o que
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

O efeitos é a parte Anfitrião de efeitos do
[projeto arquitetônico](<../../../docs/docs-VMODEL-visao-geral/4 - projeto-arquitetonico.md#anfitrião-de-efeitos>).
Ele carrega e roda as peças livres que tratam o som: a limpeza, a dinâmica, a
equalização e os efeitos de cada canal, de cada barramento e do master. Também
diz ao motor quanto cada peça atrasa o som.

## Recebe e entrega

Como no [projeto detalhado](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md#módulos>):

| Recebe | Entrega |
|---|---|
| As peças LV2 e LADSPA e o som de cada efeito | O som tratado, o atraso de cada peça e o estado dela |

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
| R-06 | Cada arquivo de código do módulo começa com o aviso de direitos autorais e com o aviso de licença da GPL-3.0 ou posterior; cada peça de terceiros tem a licença registrada. | Arquitetônico: todas as partes |
| R-10 | Faz cada efeito com uma peça livre pronta, sempre que ela existe, com a peça e a licença registradas; um efeito feito no projeto tem uma decisão que mostra que não havia peça. | Arquitetônico: anfitrião de efeitos; Detalhado: Efeito |
| R-18 | Corta tudo abaixo de um ponto ajustável, com o filtro de graves, que se liga e se desliga. | Arquitetônico: anfitrião de efeitos |
| R-19 | Corta, com o gate, ou abaixa, com o expansor, o som que fica abaixo de um limite, com ataque e liberação. | Arquitetônico: anfitrião de efeitos |
| R-20 | Abaixa o ruído constante, com intensidade ajustável. | Arquitetônico: anfitrião de efeitos |
| R-21 | Diminui a diferença entre os sons altos e os suaves, com o compressor, com todos os ajustes ou num modo de um botão só. | Arquitetônico: anfitrião de efeitos |
| R-22 | Reduz o chiado do "s", com intensidade ajustável. | Arquitetônico: anfitrião de efeitos |
| R-23 | Não deixa o som passar de um máximo fixo, com o limitador. | Arquitetônico: anfitrião de efeitos |
| R-24 | Abaixa a microfonia. | Arquitetônico: anfitrião de efeitos |
| R-25 | Roda o efeito comandado pelo som de outro canal ou barramento, que o motor entrega. | Arquitetônico: anfitrião de efeitos; Detalhado: Efeito |
| R-26 | Reforça ou corta faixas de frequência em cada canal, com várias bandas de frequência, ganho e largura ajustáveis e filtros para os graves e para os agudos. | Arquitetônico: anfitrião de efeitos |
| R-27 | Dá às bandas do equalizador nomes simples, ligados à voz. | Arquitetônico: anfitrião de efeitos |
| R-29 | Liga e desliga cada efeito; desligado, o som que sai é igual ao que entra. | Arquitetônico: anfitrião de efeitos; Detalhado: Efeito |
| R-30 | Roda os efeitos na ordem escolhida. | Arquitetônico: anfitrião de efeitos; Detalhado: Efeito |
| R-31 | Roda o efeito onde ele foi posto: num canal, num barramento ou no master, antes ou depois da equalização, ou depois do fader. | Arquitetônico: anfitrião de efeitos; Detalhado: Efeito |
| R-32 | Faz o reverb, com o tamanho da sala ajustável, e o eco, cada um com filtro para os graves e para os agudos; os envios e o barramento ficam no motor. | Arquitetônico: anfitrião de efeitos; Detalhado: Barramento |
| R-33 | Muda a altura e o caráter da voz, com ajustes separados. | Arquitetônico: anfitrião de efeitos |
| R-34 | Corrige a afinação da voz e dos instrumentos. | Arquitetônico: anfitrião de efeitos |
| R-35 | Carrega efeitos de terceiros, nos formatos que o app aceita. | Arquitetônico: anfitrião de efeitos; Detalhado: Efeito |
| R-41 | Abaixa as outras fontes quando a voz entra, com o som da voz, que o motor entrega, como comando. | Arquitetônico: anfitrião de efeitos e motor da mesa; Detalhado: Efeito |
| R-50 | Dá ao master a equalização, o compressor e o limitador; o fader fica no motor. | Arquitetônico: motor da mesa e anfitrião de efeitos |
| R-68 | Roda o compressor e o de-esser na voz que chega da chamada, que a captura entrega. | Arquitetônico: captura e anfitrião de efeitos |
| R-71 | Uma função que sai por falta de desempenho tem uma decisão registrada, com as medições no aparelho e as otimizações tentadas antes. | Arquitetônico: todas as partes |
| R-72 | Roda dentro do ciclo do som, para o atraso ficar pequeno também com muitos efeitos ligados. | Arquitetônico: leitor da placa, motor da mesa e anfitrião de efeitos |

## Condições do desenho

- As peças vêm em dois formatos (Arquitetônico: Anfitrião de efeitos):
  - LV2, carregado com a lilv, que também guarda e devolve o estado das peças;
  - LADSPA, com o som sempre em ponto flutuante de 32 bits.
- As peças vão dentro do app, e a lilv procura só nelas (Arquitetônico:
  Anfitrião de efeitos).
- As peças rodam no ciclo do som; uma peça LV2 marcada como própria para tempo
  real não trava ao rodar (Arquitetônico: Anfitrião de efeitos).
- Uma peça nasce, e recebe o estado de uma cena, fora da linha do som, e entra
  no lugar da anterior por uma fila (Detalhado: Linhas de execução).
- Cada efeito que atrasa o som informa quanto, e o motor alinha os caminhos com
  esse valor (Arquitetônico: Motor da mesa).
- O motor entrega a cada efeito de sidechain o som do canal que o comanda
  (Arquitetônico: Anfitrião de efeitos).
- Os ajustes de cada efeito são os da peça livre de onde ele vem, menos os que
  a [especificação](<../../../docs/docs-VMODEL-visao-geral/3 - especificacao-conceito-geral.md#como-ler>)
  fixa.

## Dados

- O efeito e o ajuste, no
  [esquema da cena](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md#efeito>).
  A peça LV2 fica identificada pela URI dela, com o estado no texto que a lilv
  gera; a peça LADSPA, pelo identificador único dela, com o valor de cada
  ajuste.
- A lista das peças que vão dentro do app: o efeito que cada uma faz, o
  formato, o identificador, a licença e o atraso (R-06 e R-10).
- O bloco YAML dessa lista, de onde nascem os esquemas de `schemas/`, é parte
  da tarefa 3 do [tasks.md](<tasks.md#em-aberto>).

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 29-12-2026 | Criação inicial. | Começo do módulo efeitos |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
