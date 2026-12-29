# 3 - Especificação do conceito geral

| Campo | Valor |
|---|---|
| Documento | Especificação do conceito geral |
| Versão | 0.1.0 |
| Data | 28-12-2026 |

> Como cada requisito se confere: o que se faz, o que tem de acontecer e,
> quando a conferência precisa de um valor, qual é ele. Parte do documento de
> requisitos; o projeto arquitetônico diz como o sistema se organiza para
> cumprir cada item.

## Índice

- [Como ler](#como-ler)
- [Palavras desta especificação](#palavras-desta-especificação)
- [Condições de uso](#condições-de-uso)
- [Sistema](#sistema)
- [Mesa: entrada de cada canal](#mesa-entrada-de-cada-canal)
- [Mesa: limpeza e dinâmica](#mesa-limpeza-e-dinâmica)
- [Mesa: equalização](#mesa-equalização)
- [Mesa: efeitos](#mesa-efeitos)
- [Mesa: mistura](#mesa-mistura)
- [Mesa: envios, barramentos e ligações](#mesa-envios-barramentos-e-ligações)
- [Mesa: master](#mesa-master)
- [Mesa: monitoração e medição](#mesa-monitoração-e-medição)
- [Mesa: operação](#mesa-operação)
- [Som que chega da chamada](#som-que-chega-da-chamada)
- [Entrega, desempenho e qualidade](#entrega-desempenho-e-qualidade)
- [Fontes](#fontes)
- [Controle de versão](#controle-de-versão)

## Como ler

- Cada linha confere o requisito de mesmo código (`R-NN`) do
  [documento de requisitos](<2 - requisitos-conceito-geral.md>): o que se faz
  e o que tem de acontecer para o requisito estar cumprido.
- Conferir é ver, medir ou testar no aparelho, com uma placa das condições de
  uso, ou olhar os arquivos do projeto, quando o requisito trata deles.
- Este documento fixa um valor só quando a conferência do requisito precisa
  dele, como o formato da entrega, o atraso para casar com o vídeo, o atraso
  no fone e o alvo de volume. Os demais ajustes de cada efeito são os da peça
  livre de onde ele vem (R-10).
- As siglas são as da seção
  [Fontes do documento de requisitos](<2 - requisitos-conceito-geral.md#fontes>).
  As que só este documento usa estão na seção [Fontes](#fontes) daqui.

## Palavras desta especificação

| Palavra | O que é | Fonte |
|---|---|---|
| dBFS | Decibéis contados a partir do máximo digital: 0 dBFS é o máximo antes de saturar, e os níveis abaixo dele são negativos. | RODE-PRO2; APPLE-LOGIC |
| LUFS | A medida do volume que o ouvinte percebe; 1 LU vale 1 dB. | APPLE-LOGIC; EBU-3341 |
| Tom de teste | Um som de uma frequência só, tocado pelo gerador de tom (R-66) para medir. | APPLE-LOGIC |
| Atraso de ida e volta | O tempo que um som leva para entrar, ser tratado e sair: o atraso da entrada, mais o do tratamento, mais o da saída. | AND-LAT |
| Corte | A falha que se ouve quando o som não chega a tempo de ser tocado. | AND-TERM |
| Descrições da placa | As informações que toda placa USB dá sobre si mesma, lidas quando ela é ligada. | AND-USB |
| Fonte de gravação | O tipo de gravação que um app pede ao Android, como a comum do microfone, a de chamada (VOICE_COMMUNICATION) e a de câmera (CAMCORDER). | AND-COMP |
| Depuração sem fio | O acesso de depuração do Android pela rede, sem cabo; é por ele que se abre o shell. | AND-USB; VIRTUMIC |

## Condições de uso

Os aparelhos e as placas aceitos, e o que o sistema precisa para funcionar.
As versões aceitas do Android e do padrão saem daqui, como diz o
[documento de conceito geral](<1 - documento-de-conceito-geral.md>).

| Item | O que vale | Fonte |
|---|---|---|
| Aparelho | Android 13 ou mais novo. | VIRTUMIC |
| Placa | Placa da classe de áudio USB, nas duas edições do padrão: a 1 (UAC1) e a 2 (UAC2). São as placas que funcionam sem instalar nada. | AND-USB |
| Ligação | O aparelho é o anfitrião (host) da ligação USB, quase sempre com um adaptador OTG. | AND-USB |
| Energia | Quando o aparelho não dá energia bastante para a placa, ou para poupar a bateria, um hub USB com fonte própria fica entre os dois. | AND-USB |
| Permissões | MODIFY_AUDIO_ROUTING e CAPTURE_AUDIO_OUTPUT, obtidas pelo shell, pela depuração sem fio, porque com a placa na porta USB a depuração pelo cabo não funciona. | VIRTUMIC; AND-USB |
| Envio automático do Android | O Android manda sozinho o som dos apps para a placa ligada. Quando isso atrapalha o app, que usa a placa direto, o envio se desliga na seção Mídia das opções do desenvolvedor. | AND-USB |
| Entrega aos apps | PCM de 16 bits, em estéreo, a 48 kHz. | VIRTUMIC; KICK |

## Sistema

| Código | Como se confere | Fonte |
|---|---|---|
| R-01 | Com uma placa ligada, um som na entrada dela aparece no medidor do canal daquela entrada, e um som da mesa sai na saída dela. | - |
| R-02 | Três apps que gravam, um pela fonte de gravação comum do microfone, um pela de chamada e um pela de câmera, gravam o som que sai da mesa, e não o do microfone do aparelho. | AND-COMP; VIRTUMIC |
| R-03 | Com outro app gravando com a tela à frente, ou pela fonte de gravação de chamada ou de câmera, o medidor da mesa continua mostrando o som da placa, e os apps continuam recebendo o som tratado. | AND-COMP |
| R-04 | Uma mudança num ajuste da mesa, como o fader do master, muda na hora o som que o app que grava recebe. | - |
| R-05 | O app funciona num aparelho sem root: em nenhum momento ele pede acesso de superusuário, e as permissões especiais vêm do shell (R-11). | VIRTUMIC |
| R-06 | O arquivo LICENSE é o texto oficial da GPL-3.0; cada arquivo de código começa com o aviso de direitos autorais e com o aviso de licença da "versão 3 ou, à sua escolha, qualquer versão posterior"; o app mostra um aviso curto da licença; cada peça de terceiros tem a licença registrada no projeto. | GNU-HOWTO |
| R-07 | O app cumpre os requisitos nas condições de uso, conferido em aparelhos de fabricantes diferentes e com placas das duas edições do padrão. | VIRTUMIC; AND-USB |
| R-08 | Com a placa ligada, o app mostra as entradas, as saídas, os formatos e as taxas que as descrições da placa trazem, e esses dados batem com os da placa. | AND-USB |
| R-09 | Com uma placa de mais de dois canais de entrada, todas as entradas chegam à mesa, cada uma num canal. | AND-USB |
| R-10 | Cada efeito da mesa tem registrada a peça livre de onde vem e a licença dela; um efeito feito no próprio projeto tem uma decisão registrada que mostra que não havia peça livre pronta. | - |
| R-11 | Com o aparelho sozinho, sem computador ligado, o app faz o pareamento (a ligação inicial) da depuração sem fio, abre a sessão do shell e obtém as duas permissões especiais. | VIRTUMIC |
| R-12 | A mesa é operada no próprio aparelho e também de outro aparelho da mesma rede, como um celular, um tablet ou o navegador de um computador; um ajuste feito de um lado aparece no outro. Operada de outro aparelho, a mesa não ocupa a tela, e o app da chamada ou da transmissão continua com a tela à frente. | YAMAHA-DM3 |
| R-13 | Um fone ligado na saída da placa toca a mistura de monitoração. | - |

## Mesa: entrada de cada canal

| Código | Como se confere | Fonte |
|---|---|---|
| R-14 | Cada canal tem a escolha da entrada da placa, ou de um par de entradas ligado em estéreo; o som dessa entrada aparece só naquele canal; a escolha é de quem opera. | AND-USB; RODE-PRO2; YAMAHA-DM3 |
| R-15 | O som de um jogo ou de uma música que outro app toca entra num canal próprio, quando o app que toca deixa copiar o som, o que é o padrão nos apps feitos para o Android 10 ou mais novo. A voz da chamada, a que sai e a que chega, entra em canais próprios, pelas fontes de gravação de cada lado da chamada (VOICE_UPLINK e VOICE_DOWNLINK) e pela permissão CAPTURE_AUDIO_OUTPUT. | AND-CAPT; AND-COMP; VIRTUMIC |
| R-16 | Com um tom de teste na entrada, aumentar ou abaixar o ganho em alguns decibéis aumenta ou abaixa o nível do canal no medidor na mesma quantidade. | AND-TERM |
| R-17 | Com o mesmo som em dois canais e a inversão ligada num deles, a soma dos dois se cancela. | YAMAHA-DM3; REASON |
| R-18 | O filtro liga e desliga, e o ponto de corte cobre de 60 a 100 Hz, a faixa indicada para a fala. Com o filtro ligado, um tom de teste abaixo do ponto cai no medidor, e um bem acima fica igual. | ROL-LIMPEZA; AUDACITY |

## Mesa: limpeza e dinâmica

| Código | Como se confere | Fonte |
|---|---|---|
| R-19 | Com o som abaixo do limite, o gate o abaixa pela quantidade escolhida, até cortá-lo, e o expansor o abaixa conforme a razão escolhida; acima do limite, o som passa igual. O ataque e a liberação mudam o tempo que eles levam para agir e para soltar. | YAMAHA-DM7; REASON; APPLE-LOGIC |
| R-20 | Com um ruído constante gravado junto com a fala, a supressão abaixa o ruído, na intensidade escolhida. | AUDACITY; ROL-LIMPEZA |
| R-21 | Com o som acima do limite, o compressor o abaixa na proporção da razão escolhida; abaixo do limite, o som passa igual. O ataque e a liberação mudam o tempo que ele leva para agir e para soltar; o ganho antes muda quanto do som passa do limite; o ganho depois muda o nível que sai. O modo simples tem um botão só, que comanda a compressão inteira. | ROL-LIMPEZA; REASON; YAMAHA-DM7; ROL-ONE |
| R-22 | Numa fala com muitos "s", o de-esser abaixa só a faixa aguda do chiado, na intensidade escolhida, e o resto da voz fica igual. | YAMAHA-DM7; ROL-LIMPEZA |
| R-23 | Com um som que passa do máximo escolhido, nenhum pico na saída do limitador passa desse máximo. | APPLE-LOGIC |
| R-24 | Com o microfone captando o som da caixa até nascer a microfonia, a supressão abaixa a microfonia. | KICK; YAMAHA-EMX |
| R-25 | Com o som de outro canal como comando, o compressor abaixa o canal enquanto o comando toca, como o baixo enquanto o bumbo toca, e o equalizador dinâmico abaixa a faixa escolhida conforme o nível do comando; sem som no comando, nada muda. | APPLE-LOGIC; FABFILTER; YAMAHA-DM3 |

## Mesa: equalização

| Código | Como se confere | Fonte |
|---|---|---|
| R-26 | Com um tom de teste, cada banda muda o nível só perto da frequência escolhida, na quantidade do ganho, numa faixa mais estreita ou mais larga conforme o Q; o filtro de graves corta abaixo do ponto escolhido, e o de agudos, acima. | ROL-LIMPEZA; YAMAHA-DM3; REASON |
| R-27 | Cada banda tem um nome ligado à voz e diz o que muda nela, como as bandas de peso, de clareza, de brilho e de ar. | ROL-ONE |
| R-28 | Com um tom de teste tocando, o gráfico mostra um pico na frequência dele e acompanha o som enquanto ele toca. | APPLE-LOGIC; REASON; YAMAHA-DM3 |

## Mesa: efeitos

| Código | Como se confere | Fonte |
|---|---|---|
| R-29 | Cada efeito tem liga e desliga; desligado, o som que sai dele é igual ao que entra. | ARDOUR; APPLE-LOGIC |
| R-30 | A ordem dos efeitos de um canal se muda arrastando; trocar dois efeitos de lugar, como o gate e a equalização, muda o som que sai. | APPLE-LOGIC; ARDOUR; REASON; AUDACITY |
| R-31 | Um efeito pode ser posto num canal, num barramento ou no master, antes ou depois da equalização e antes ou depois do fader; a fila de efeitos de cada canal mostra onde fica o fader. | YAMAHA-DM3; ARDOUR; APPLE-LOGIC |
| R-32 | O reverb tem o tamanho da sala ajustável, e o eco, o tempo; cada um fica num barramento de efeitos que recebe os envios dos canais e tem filtro de graves e de agudos no próprio efeito. | ROL-EFEITOS; RODE-PRO2; YAMAHA-DM3 |
| R-33 | A altura da voz e o formante têm ajustes separados, e cada um muda a voz. | ROL-EFEITOS; RODE-PRO2 |
| R-34 | Uma voz um pouco desafinada sai afinada com a correção, e uma correção de leve quase não muda o som da voz. | APPLE-LOGIC |
| R-35 | Um efeito de terceiros, no formato de peça avulsa que o app aceita, é carregado num canal e funciona como os outros efeitos. | YAMAHA-DM3 |

## Mesa: mistura

| Código | Como se confere | Fonte |
|---|---|---|
| R-36 | O fader muda o nível do canal; o pan leva o som de um lado ao outro; num canal estéreo, a largura vai do estéreo cheio ao mono; o mudo cala o canal; o solo cala os outros canais. | OBS-KB; AND-TERM; REASON; APPLE-LOGIC |
| R-37 | Com o canal mudo, o fader fica onde estava; ao sair do mudo, o canal volta ao nível de antes. | APPLE-LOGIC; RODE-PRO2 |
| R-38 | Ligar o solo pede uma confirmação, e um canal pode ser marcado para nunca ser calado pelo solo. | YAMAHA-DM7 |
| R-39 | Mexer no fader do grupo muda o nível de todos os canais dele na mesma quantidade, e as diferenças entre eles ficam; o som deles não passa a ser somado num barramento. | YAMAHA-DM7; APPLE-LOGIC |
| R-40 | Com uma pessoa falando, o ganho do microfone dela sobe e o dos outros desce; com duas falando, o ganho se divide entre as duas, e o total fica constante. | YAMAHA-DM3 |
| R-41 | Quando a voz entra, a música, ou outra fonte escolhida, abaixa pela quantidade escolhida; quando a voz para, ela volta. | YAMAHA-DM7; APPLE-LOGIC |
| R-42 | O crossfader faz uma fonte entrar aos poucos enquanto a outra sai. | ROL-DJ |

## Mesa: envios, barramentos e ligações

| Código | Como se confere | Fonte |
|---|---|---|
| R-43 | Cada envio tem nível e liga e desliga, e sai de um ponto escolhido: antes da equalização, antes do fader ou depois do fader; o envio para um barramento estéreo tem pan. | YAMAHA-DM3; REASON |
| R-44 | Um subgrupo recebe vários canais, e o som somado passa pelo fader, pela equalização, pela compressão e pelos efeitos do subgrupo. | APPLE-LOGIC |
| R-45 | Cada mistura, a dos apps, a de cada fone ou retorno e a da gravação, tem os próprios níveis e efeitos; mudar um nível numa mistura não muda as outras. | ROL-X; RODE-PRO2; YAMAHA-DM3 |
| R-46 | A mistura que volta para a chamada tem tudo, menos o som que chega da própria chamada: quem está do outro lado não ouve a própria voz de volta. | RODE-PRO2 |
| R-47 | A tela de ligações liga qualquer entrada a qualquer canal e qualquer mistura a qualquer saída, da placa ou virtual; cada fonte entra uma vez em cada mistura, e nenhuma falta; cada canal pode ir direto para uma saída própria. | YAMAHA-DM3; RODE-PRO2 |
| R-48 | Um canal recebe o som de outro aparelho da mesma rede, e a mesa manda uma mistura para outro aparelho da rede, que a grava. | YAMAHA-DM3 |
| R-49 | Com o mesmo som em dois caminhos, um deles com um efeito que atrasa, a mesa atrasa o outro na mesma medida, e os dois, juntos, tocam ao mesmo tempo. | APPLE-LOGIC |

## Mesa: master

| Código | Como se confere | Fonte |
|---|---|---|
| R-50 | O master tem fader, equalização, compressor e limitador; com todos os canais no máximo, a saída final não passa do máximo do limitador, e nenhum pico distorce. | APPLE-LOGIC; YAMAHA-DM3 |

## Mesa: monitoração e medição

| Código | Como se confere | Fonte |
|---|---|---|
| R-51 | O cue de um ou mais canais toca no fone, com o som de antes ou de depois do fader, e o que vai para os apps não muda. | YAMAHA-DM3; RODE-PRO2 |
| R-52 | Os medidores mostram o nível em dBFS em cada canal, em cada mistura e na saída; ficam amarelos acima de -3 dBFS e vermelhos acima de 0 dBFS; o volume também pode ser visto em porcentagem. | APPLE-LOGIC; RODE-PRO2; OBS-KB |
| R-53 | O medidor de volume percebido segue a norma ITU-R BS.1770 e mostra os três tempos: momentâneo, curto prazo e integrado. Com o sinal de teste 1 da EBU, um tom de 1 kHz em estéreo com pico de -23,0 dBFS em cada lado, os três marcam -23,0 LUFS, com no máximo 0,1 de diferença. O alvo vai de -30 a 0 LUFS e inclui os -14 LUFS; com a prévia ligada, o som toca com o ganho que o leva ao alvo, para comparar com o original no mesmo volume. | EBU-3341; SPOTIFY; APPLE-LOGIC |
| R-54 | Com o compressor agindo, o medidor de redução mostra quantos decibéis ele está abaixando o som. | ROL-ONE; REASON; RODE-PRO2 |
| R-55 | Com a saída que vai para os apps escolhida como fonte do monitor, o fone toca o mesmo som que os apps recebem, e o medidor mostra o nível dele. | YAMAHA-DM3 |
| R-56 | Saturando: o indicador de pico acende. Mudo: os indicadores do canal piscam. Baixo demais: o guia de ganho mostra o nível abaixo do centro da faixa indicada. | APPLE-LOGIC; ROL-X; YAMAHA-DM3 |
| R-57 | Com o atraso para o vídeo ligado, só o que vai para os apps sai atrasado; o fone toca o próprio som sem esse atraso. | ROL-X |

## Mesa: operação

| Código | Como se confere | Fonte |
|---|---|---|
| R-58 | Uma cena guarda todos os ajustes com um nome; chamá-la num toque devolve todos os ajustes; mudar um ajuste depois não muda a cena guardada; a cena vira um arquivo que outro aparelho abre. | YAMAHA-DM3; ROL-EFEITOS; ROL-X |
| R-59 | Os movimentos dos faders e dos botões gravados enquanto o som toca se repetem iguais quando o som toca de novo. | APPLE-LOGIC |
| R-60 | A tela mostra os canais lado a lado, cada um com fader e medidor; um modo põe nos faders um mesmo ajuste de todos os canais, como os envios para um barramento; os barramentos têm faders à vista; quando os canais não cabem, eles vão para páginas; quem opera monta uma página própria de canais; um modo mostra as funções completas de um canal, e outro, só as simples. | YAMAHA-DM3 |
| R-61 | Um controlador MIDI move os faders e liga e desliga funções da mesa, por mensagens de mudança de controle (CC). | YAMAHA-DM3; ROL-X |
| R-62 | O atraso vai de 0 a 1000 ms, o que cobre o acerto típico de 100 a 400 ms; um som curto sai atrasado pelo tempo escolhido. | ROL-X; KICK |
| R-63 | O botão de talkback fica sempre no mesmo lugar da tela e manda o microfone só aos destinos escolhidos, como fones e retornos, e nunca ao que vai para os apps. | YAMAHA-DM7 |
| R-64 | Um toque num botão toca na hora o som guardado nele; os sons são arquivos guardados no app. | ROL-X; RODE-PRO2 |
| R-65 | Com a fala de quem vai usar o microfone, o assistente leva sozinho o ganho até o nível escolhido. | AND-AGC |
| R-66 | O gerador toca um tom senoidal na frequência e no nível escolhidos, ou ruído, num canal ou numa saída escolhida. | APPLE-LOGIC; YAMAHA-DM3 |
| R-67 | A gravação grava a mistura e cada canal em arquivos separados, e o app toca as gravações. | RODE-PRO2; YAMAHA-DM3 |

## Som que chega da chamada

| Código | Como se confere | Fonte |
|---|---|---|
| R-68 | Na voz que chega pela chamada, o compressor deixa o volume mais igual e o de-esser abaixa o chiado, o que se ouve ligando e desligando cada um. | ROL-CHAT; AND-COMP |

## Entrega, desempenho e qualidade

| Código | Como se confere | Fonte |
|---|---|---|
| R-69 | Um app que grava em estéreo a 48 kHz recebe os dois lados separados; um app que grava em mono recebe os dois lados juntos. | KICK; VIRTUMIC |
| R-70 | Com todos os canais no máximo e somados, o som não satura dentro da mesa, porque as contas são feitas em ponto flutuante, um formato de número que tolera passar do máximo no meio das contas. O que sai para os apps é PCM de 16 bits, e o limitador do master (R-50) não o deixa passar do máximo. | AND-FORM; VIRTUMIC |
| R-71 | Cada função tirada por falta de desempenho tem uma decisão registrada, com as medições no aparelho e as otimizações tentadas antes. | - |
| R-72 | O atraso de ida e volta, da entrada da placa ao fone ligado nela, é de no máximo 20 ms, o limite que o Android exige do áudio profissional, também com muitos efeitos ligados. Ele se mede mandando um som e medindo o tempo até ele voltar. | AND-LAT |
| R-73 | Com uma placa que dita o ritmo do som (o modo assíncrono), a mesa segue o ritmo da placa, mesmo com o relógio do aparelho andando num ritmo um pouco diferente. Durante toda uma gravação, o atraso medido no começo e no fim é o mesmo, e não há nenhum corte. | AND-USB; AND-LAT; AND-TERM |

## Fontes

As siglas são as da seção Fontes do documento de requisitos, mais estas:

| Sigla | Fonte |
|---|---|
| AND-LAT | [Android: latência de áudio](https://developer.android.com/ndk/guides/audio/audio-latency) |
| EBU-3341 | [EBU Tech 3341: medição do volume percebido no modo EBU](https://tech.ebu.ch/docs/tech/tech3341.pdf) |
| GNU-HOWTO | [FSF: como usar as licenças GNU no próprio programa](https://www.gnu.org/licenses/gpl-howto.html) |

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 28-12-2026 | Criação inicial. | Criação da visão geral do sistema |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../LICENSE>).*
