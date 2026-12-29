# Conceito do módulo motor

| Campo | Valor |
|---|---|
| Documento | Conceito do módulo motor |
| Módulo | motor |
| Versão | 0.1.0 |
| Data | 28-12-2026 |

> O que o módulo motor tem de fazer: o papel dele, o que recebe e o que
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

O motor é a parte Motor da mesa do
[projeto arquitetônico](<../../../docs/docs-VMODEL-visao-geral/4 - projeto-arquitetonico.md#motor-da-mesa>).
Ele faz os canais, os envios, os barramentos, os subgrupos, as misturas, o
master, o atraso para o vídeo, o cue, o talkback, os botões de som, o gerador
de tom, a mistura automática de microfones, o assistente de ganho e a
automação. Também corrige o atraso entre caminhos: cada efeito que atrasa o som
informa quanto, e o motor alinha os caminhos com esse valor.

## Recebe e entrega

Como no [projeto detalhado](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md#módulos>):

| Recebe | Entrega |
|---|---|
| O som das entradas, os comandos e as cenas | O som de cada saída e o de cada ponto de medida |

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
| R-04 | Regula, na mesa, o som de cada entrada antes de ele chegar às saídas; uma mudança num ajuste vale na hora. | Arquitetônico: motor da mesa |
| R-06 | Cada arquivo de código do módulo começa com o aviso de direitos autorais e com o aviso de licença da GPL-3.0 ou posterior. | Arquitetônico: todas as partes |
| R-16 | Aplica o ganho de entrada de cada canal. | Arquitetônico: motor da mesa; Detalhado: Canal |
| R-17 | Inverte a polaridade do canal em que ela está ligada. | Arquitetônico: motor da mesa; Detalhado: Canal |
| R-36 | Aplica o fader, o pan, a largura, o mudo e o solo de cada canal. | Arquitetônico: motor da mesa; Detalhado: Canal |
| R-37 | Cala o canal mudo na hora, sem mexer no valor do fader. | Arquitetônico: motor da mesa |
| R-38 | Não deixa o solo calar o canal marcado para ficar fora dele; o gesto deliberado para ligar o solo fica na interface. | Arquitetônico: interface e motor da mesa; Detalhado: Canal |
| R-39 | Muda, pelo fader de um grupo de controle, o nível de todos os canais dele na mesma quantidade, sem somar o som deles. | Arquitetônico: motor da mesa; Detalhado: Grupo |
| R-40 | Faz a mistura automática dos canais marcados para ela: o ganho de quem fala sobe e o dos outros desce, com o total constante. | Arquitetônico: motor da mesa; Detalhado: Canal |
| R-41 | Entrega ao efeito que abaixa as outras fontes o som do canal que o comanda; o efeito fica no anfitrião de efeitos. | Arquitetônico: anfitrião de efeitos e motor da mesa; Detalhado: Efeito |
| R-42 | Passa o som de um lado do crossfader para o outro conforme a posição dele. | Arquitetônico: motor da mesa; Detalhado: Crossfader |
| R-43 | Leva o som de cada envio ao barramento de destino, com o nível e o pan do envio, tirado do ponto escolhido: antes de um efeito da fila, como a equalização, antes do fader ou depois dele. | Arquitetônico: motor da mesa; Detalhado: Envio |
| R-44 | Soma os canais de um subgrupo num barramento, que passa pelo fader e pelos efeitos dele. | Arquitetônico: motor da mesa; Detalhado: Barramento |
| R-45 | Faz cada mistura com os próprios níveis e efeitos: a dos apps, a de cada fone ou retorno e a da gravação. | Arquitetônico: motor da mesa; Detalhado: Barramento |
| R-46 | Tira, da mistura que volta para a chamada, o som que chega da própria chamada. | Arquitetônico: motor da mesa |
| R-47 | Liga qualquer entrada a qualquer canal e qualquer mistura a qualquer saída, da placa ou virtual, com cada fonte uma vez em cada mistura e nenhuma faltando; cada canal também sai direto para uma saída. | Arquitetônico: motor da mesa; Detalhado: Canal e Saída |
| R-49 | Alinha os caminhos pelo atraso que cada efeito informa, antes de juntá-los. | Arquitetônico: motor da mesa |
| R-50 | Faz o master, o barramento da mistura dos apps, com o fader e a fila de efeitos dele, onde ficam a equalização, o compressor e o limitador do anfitrião de efeitos. | Arquitetônico: motor da mesa e anfitrião de efeitos; Detalhado: Barramento |
| R-51 | Manda ao fone, pelo cue, o som de antes ou de depois do fader dos canais escolhidos, sem mudar o que vai para os apps. | Arquitetônico: motor da mesa; Detalhado: Canal |
| R-55 | Leva ao fone e aos medidores, quando ela é a fonte do monitor, exatamente a mistura que vai para os apps. | Arquitetônico: motor da mesa; Detalhado: Saída |
| R-57 | Põe o atraso para o vídeo só na mistura dos apps, e nunca no fone. | Arquitetônico: motor da mesa; Detalhado: Entrega |
| R-59 | Grava e repete os movimentos dos faders e dos botões como pontos de automação; o arquivo da automação fica com o módulo de arquivos. | Arquitetônico: motor da mesa e arquivos; Detalhado: Automação |
| R-60 | Guarda na cena as páginas de canais montadas por quem opera; a tela fica na interface. | Arquitetônico: interface e motor da mesa; Detalhado: Cena |
| R-62 | Atrasa a mistura dos apps de 0 a 1000 ms, pelo valor da cena. | Arquitetônico: motor da mesa; Detalhado: Cena |
| R-63 | Manda o microfone do talkback só aos destinos escolhidos, e nunca ao microfone virtual; o botão fica na interface. | Arquitetônico: interface e motor da mesa; Detalhado: Talkback |
| R-64 | Toca na hora o som de um botão, lendo da memória o som que a linha dos arquivos já carregou. | Arquitetônico: motor da mesa e arquivos; Detalhado: Som de botão |
| R-65 | Leva sozinho o ganho de entrada até o nível escolhido, com a fala de quem vai usar o microfone. | Arquitetônico: motor da mesa |
| R-66 | Gera um tom senoidal, na frequência e no nível escolhidos, ou ruído, como a entrada de um canal, que também pode sair direto numa saída. | Arquitetônico: motor da mesa; Detalhado: Entrada |
| R-67 | Leva a mistura da gravação e os canais escolhidos às filas da gravação; os arquivos ficam com o módulo de arquivos. | Arquitetônico: motor da mesa e arquivos; Detalhado: Linhas de execução e Saída |
| R-70 | Faz as contas em ponto flutuante de 32 bits, que toleram passar do máximo no meio do caminho; a passagem para PCM de 16 bits fica com a entrega, depois do limitador do master. | Arquitetônico: motor da mesa e entrega; Detalhado: Som dentro do app |
| R-71 | Uma função que sai por falta de desempenho tem uma decisão registrada, com as medições no aparelho e as otimizações tentadas antes. | Arquitetônico: todas as partes |
| R-72 | Roda no ciclo do som sem nunca esperar por outra linha de execução, para o atraso ficar pequeno também com muitos efeitos ligados. | Arquitetônico: leitor da placa, motor da mesa e anfitrião de efeitos; Detalhado: Linhas de execução |

## Condições do desenho

- É código nativo (Arquitetônico: Motor da mesa).
- Roda no processo principal do app, junto com a entrega, e o som passa de um
  para o outro pela memória (Detalhado: Um processo só).
- Roda na linha do som, a de prioridade mais alta, que nunca espera por outra
  linha (Detalhado: Linhas de execução):
  - o som passa entre as linhas por filas sem bloqueio, com um só leitor e um
    só escritor;
  - os comandos que chegam ao motor e o estado que sai dele passam por cópia,
    e não por memória dividida com trava;
  - fica fora da linha do som tudo o que não é conta de som: pedir memória,
    abrir arquivo, usar a rede e falar com o Android.
- O ciclo do som é o da placa e tem tamanho fixo enquanto a placa está aberta:
  em cada volta, o motor recebe a entrada, roda a mesa e entrega a saída
  (Arquitetônico: Caminho do som; Detalhado: Linhas de execução).
- O controle por MIDI é lido no próprio ciclo do som, e os comandos dele chegam
  ao motor ali mesmo (Detalhado: Módulos e Linhas de execução).
- Uma peça de efeito nasce, e recebe o estado de uma cena, fora da linha do
  som, e entra no lugar da anterior por uma fila (Detalhado: Linhas de
  execução).
- Dentro do motor, o som é ponto flutuante de 32 bits, em que 1,0 é o máximo
  digital, 0 dBFS, e cada canal tem um buffer para cada lado do som
  (Detalhado: Som dentro do app).
- O motor entrega o som de cada ponto de medida: o pico de cada ponto se mede
  na própria linha do som, e o volume percebido e o gráfico de frequências se
  medem na linha dos medidores, a partir de cópias do som (Detalhado: Módulos e
  Linhas de execução).
- A mudança que chega, com o objeto da cena, o campo e o valor novo, o motor
  aplica e manda a todas as páginas ligadas (Detalhado: Ligação da
  interface).

## Dados

- O estado do motor é a cena, no
  [esquema da cena](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md#esquema-da-cena>)
  do projeto detalhado.
- Os comandos chegam nas
  [mensagens da interface](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md#mensagens-da-interface>),
  como a mudança: o objeto da cena, o campo e o valor novo.
- O bloco YAML desses dados, de onde nascem os esquemas de `schemas/`, é o
  primeiro item em aberto do [tasks.md](<tasks.md#em-aberto>).

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 28-12-2026 | Criação inicial. | Começo do módulo motor |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
