# 2 - Requisitos do conceito geral

| Campo | Valor |
|---|---|
| Documento | Requisitos do conceito geral |
| Versão | 0.1.0 |
| Data | 28-12-2026 |

> O que o sistema tem de fazer, item por item. Cada requisito tem um código,
> uma frase simples e de onde veio. Parte do documento de conceito geral; o
> documento de especificação diz como cada item se confere.

## Índice

- [Como ler](#como-ler)
- [Palavras da mesa](#palavras-da-mesa)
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

- Cada requisito tem um código (`R-NN`), uma frase simples e a origem: uma
  parte do [documento de conceito geral](<1 - documento-de-conceito-geral.md>)
  ou as fontes, pelas siglas da seção [Fontes](#fontes).
- Na origem, "item" é um item da seção "Como o sistema funciona" do documento
  de conceito geral, e "objetivo" é uma das três partes da seção "Objetivo".
- A lista da mesa vem de documentação oficial: manuais de fabricantes de mesas
  de som e de microfones, guias oficiais de programas de áudio e de
  plataformas de transmissão, e a documentação do Android. Quanto mais siglas
  num item, mais fontes descrevem aquela função.
- O que é só da placa fica fora da lista. É o caso do phantom de 48 V, a
  alimentação do microfone condensador (ROL-X; YAMAHA-DM3), e da escolha entre
  entrada de microfone e de linha (YAMAHA-DM3; YAMAHA-EMX): quando a placa
  tem, eles ficam nela.

## Palavras da mesa

| Palavra | O que é | Fonte |
|---|---|---|
| Canal | O caminho de um som dentro da mesa. Cada fonte de som entra num canal. | ROL-X; RODE-PRO2 |
| Fader | O controle deslizante do volume de um canal. | ROL-X; RODE-PRO2; OBS-KB |
| Mistura | A soma de vários canais que vai para um lugar, como os apps ou um fone. | RODE-PRO2 |
| Barramento | Uma soma de vários canais num caminho só, como a de um grupo de canais ou a que alimenta um efeito. | ROL-X; YAMAHA-DM3 |
| Envio | O controle que manda uma parte do som de um canal para um barramento. | YAMAHA-DM3 |
| Master | A saída final da mesa, com o volume final. | APPLE-LOGIC; RODE-PRO2 |
| Monitoração | O som que vai para um fone ou uma caixa de som, para ouvir, sem mudar a saída principal. | YAMAHA-DM3 |
| Ganho | Quanto o som que entra é aumentado ou abaixado. | AND-TERM; YAMAHA-DM3 |
| Saturar | Passar do máximo, o que distorce o som. | APPLE-LOGIC; OBS-KB |
| Decibel (dB) | A medida usada nos controles e nos medidores de volume. | RODE-PRO2; OBS-KB; APPLE-LOGIC |
| Frequência | O que faz um som ser grave ou agudo. | ROL-LIMPEZA; YAMAHA-DM3 |
| Mono e estéreo | Um som só, ou dois sons separados, o da esquerda e o da direita. | AND-USB; AND-TERM |
| Tempo real | O som tratado na hora, enquanto acontece. | AND-TERM |

## Sistema

| Código | Requisito | Origem |
|---|---|---|
| R-01 | O app usa a placa de áudio USB para entrada e saída de som. | Conceito geral, objetivo 1 |
| R-02 | Todo app que grava recebe o som tratado como se fosse o microfone do aparelho, também nos modos de chamada e de câmera. | Conceito geral, objetivo 2, "O problema" e item 3 |
| R-03 | O som da placa chega à mesa mesmo quando outro app grava com a tela à frente ou no modo de chamada ou de câmera: a ordem de prioridade do Android não o silencia. | Conceito geral, "O problema" e item 1 |
| R-04 | O som é regulado no aparelho, numa mesa completa, antes de chegar aos apps. | Conceito geral, objetivo 3 |
| R-05 | Funciona sem root, isto é, sem desbloquear o sistema do aparelho. | Conceito geral, limites |
| R-06 | É software livre, sob a licença GPL-3.0 ou posterior. | Conceito geral, limites |
| R-07 | Funciona em aparelhos Android em geral e com qualquer placa de áudio USB padrão, das que funcionam sem instalar nada. | Conceito geral, limites e "O problema" |
| R-08 | O app descobre na própria placa quantas entradas e saídas ela tem e em que qualidades de som (formatos e taxas) ela trabalha. | Conceito geral, item 1 |
| R-09 | Usa todas as entradas da placa, não só duas. | Conceito geral, item 1; AND-USB |
| R-10 | Os efeitos da mesa vêm, sempre que existirem, de peças livres já prontas. | Conceito geral, item 2 |
| R-11 | Funciona sozinho no aparelho, sem computador, também para obter as permissões especiais de que o microfone virtual precisa. | Conceito geral, limites e item 6 |
| R-12 | A mesa é operada no próprio aparelho ou em outro aparelho da mesma rede, como um celular, um tablet ou o navegador de um computador, sem ocupar a tela do app da chamada ou da transmissão. | Conceito geral, item 5; YAMAHA-DM3 |
| R-13 | A saída da placa toca a mistura de monitoração, para quem opera ouvir o que está saindo. | Conceito geral, item 4 |

## Mesa: entrada de cada canal

| Código | Requisito | Origem |
|---|---|---|
| R-14 | Cada canal recebe a entrada da placa que for escolhida, ou um par de entradas, em estéreo; o que cada entrada leva é definido por quem opera. | AND-USB; RODE-PRO2; YAMAHA-DM3 |
| R-15 | O som de outros apps do aparelho, como um jogo, uma música ou uma chamada, entra na mesa como um canal próprio. | Conceito geral, item 2; ROL-X; RODE-PRO2; RODE-MIC; KICK; VIRTUMIC; AND-CAPT; AND-COMP |
| R-16 | Ganho de entrada em cada canal, que aumenta ou abaixa o som que chega, para ele ficar forte o bastante sem saturar. | ROL-X; YAMAHA-DM3; AND-TERM |
| R-17 | Inversão de polaridade, para dois microfones que captam a mesma fonte se somarem em vez de se cancelarem. | YAMAHA-DM3 |
| R-18 | Filtro de graves (passa-altas), que se liga e se desliga e corta tudo abaixo de um ponto ajustável: ronco, vibrações e o barulho de mexer no microfone. | ROL-LIMPEZA; ROL-ONE; YAMAHA-DM3; RODE-MIC; AUDACITY |

## Mesa: limpeza e dinâmica

| Código | Requisito | Origem |
|---|---|---|
| R-19 | Gate e expansor: o gate corta e o expansor abaixa o som que fica abaixo de um limite, como o ruído nos silêncios entre as falas ou o som de outro instrumento que vaza no microfone, com ataque e liberação, o tempo que levam para agir e para soltar. | ROL-LIMPEZA; ROL-ONE; YAMAHA-DM7; APPLE-LOGIC |
| R-20 | Supressão de ruído constante, como o de ventilador ou de ar-condicionado, com intensidade ajustável, porque ela também pode mudar o som da voz. | ROL-LIMPEZA; ROL-ONE; KICK; AND-NS; AUDACITY |
| R-21 | Compressor, que diminui a diferença entre os sons mais altos e os mais suaves, com os ajustes de um compressor de verdade: limite (o nível a partir do qual ele age), razão (quanto ele abaixa), ataque, liberação, ganho antes e ganho depois. Também num modo simples, de um botão só. | ROL-LIMPEZA; ROL-ONE; YAMAHA-DM3; YAMAHA-DM7 |
| R-22 | De-esser, que reduz o chiado do "s" e de sons parecidos, com intensidade ajustável. | ROL-LIMPEZA; ROL-ONE; YAMAHA-DM7 |
| R-23 | Limitador, um máximo fixo que o som não passa, para não saturar. | APPLE-LOGIC; YAMAHA-DM7 |
| R-24 | Supressão de microfonia, o som que nasce quando o microfone capta o que sai das caixas de som. | KICK; YAMAHA-EMX |
| R-25 | Sidechain: um efeito de um canal ou barramento comandado pelo som de outro, como o compressor que abaixa o baixo quando o bumbo toca, ou o equalizador dinâmico, que abaixa uma faixa de frequências conforme o som de outro canal. | APPLE-LOGIC; YAMAHA-DM3; YAMAHA-DM7; FABFILTER |

## Mesa: equalização

| Código | Requisito | Origem |
|---|---|---|
| R-26 | Equalizador em cada canal, que reforça ou corta faixas de frequência: várias bandas com frequência, ganho e largura (Q) ajustáveis, mais filtros para os graves e para os agudos. | ROL-LIMPEZA; ROL-ONE; YAMAHA-DM3 |
| R-27 | Bandas com nomes simples, pensados para a voz. | ROL-ONE |
| R-28 | Gráfico, em tempo real, das frequências do som que entra (analisador de espectro). | ROL-ONE; YAMAHA-DM3; APPLE-LOGIC |

## Mesa: efeitos

| Código | Requisito | Origem |
|---|---|---|
| R-29 | Cada efeito se liga e se desliga, para comparar o som com e sem ele. | ROL-LIMPEZA; ROL-ONE; ROL-EFEITOS; APPLE-LOGIC |
| R-30 | A ordem dos efeitos é escolhida, porque a posição de cada um muda o resultado: o gate, por exemplo, fica antes da equalização e do fader. | APPLE-LOGIC; REASON; ARDOUR; AUDACITY |
| R-31 | Efeitos encaixados no caminho do som (inserts), num canal, num barramento ou no master, antes ou depois da equalização, ou depois do fader. | YAMAHA-DM3; APPLE-LOGIC; ARDOUR |
| R-32 | Reverb, que dá a impressão de espaço, com o tamanho da sala ajustável, e eco, cada um num barramento de efeitos alimentado pelos envios de vários canais, com filtro para os graves e para os agudos no próprio efeito. | ROL-EFEITOS; RODE-PRO2; YAMAHA-DM3 |
| R-33 | Mudança de voz: a altura (o tom) e o caráter (o formante) da voz. | ROL-EFEITOS; RODE-PRO2 |
| R-34 | Correção de afinação da voz e dos instrumentos, para usar de leve. | APPLE-LOGIC |
| R-35 | Efeitos de terceiros, carregados como peças avulsas (plug-ins). | YAMAHA-DM3 |

## Mesa: mistura

| Código | Requisito | Origem |
|---|---|---|
| R-36 | Em cada canal: fader, pan (o equilíbrio entre esquerda e direita; nos canais em estéreo, também o quanto os dois lados se abrem), mudo e solo (que cala os outros canais, para ouvir só aquele). | ROL-X; RODE-PRO2; APPLE-LOGIC; AND-TERM; OBS-KB |
| R-37 | O mudo cala o canal na hora, sem mexer no fader, e o ajuste do fader fica guardado. | AND-TERM; RODE-PRO2; APPLE-LOGIC |
| R-38 | Como o solo cala os outros canais também no que vai para os apps, ligá-lo pede um gesto deliberado: ligado sem querer, cala todo o resto. | YAMAHA-DM7 |
| R-39 | Grupo de controle: um fader só controla o volume de vários canais, sem somar o som deles. | YAMAHA-DM7; APPLE-LOGIC |
| R-40 | Mistura automática de microfones, para a fala de várias pessoas ficar clara. | YAMAHA-DM3 |
| R-41 | Ducking: a mesa abaixa sozinha as outras fontes, como a música, quando a voz entra. | YAMAHA-DM7; APPLE-LOGIC; AND-TERM |
| R-42 | Passagem suave de uma fonte para outra, como a troca de músicas nas mesas de DJ (crossfader). | ROL-DJ |

## Mesa: envios, barramentos e ligações

| Código | Requisito | Origem |
|---|---|---|
| R-43 | Envios auxiliares em cada canal, tirados antes ou depois do fader e antes ou depois da equalização, também em estéreo, com nível e pan. | YAMAHA-DM3 |
| R-44 | Subgrupos: vários canais somados num barramento, com fader, equalização, compressão e efeitos próprios. | APPLE-LOGIC |
| R-45 | Misturas separadas, cada uma com os próprios volumes e efeitos: a que vai para os apps, a de cada fone ou caixa de retorno (a caixa virada para quem toca) e a da gravação. | ROL-X; RODE-PRO2; RODE-MIC; YAMAHA-DM3 |
| R-46 | Mix-minus nas chamadas com convidados, recurso que evita o eco. | RODE-PRO2 |
| R-47 | Ligação livre entre as entradas, os canais, as misturas e as saídas, da placa ou virtuais, sem dobrar nem faltar nenhuma fonte; cada canal também pode sair sozinho, direto para uma saída. | YAMAHA-DM3; RODE-PRO2 |
| R-48 | Som pela rede: um canal recebe o som de outro aparelho da mesma rede, e a mesa manda som a outro aparelho pela rede, por exemplo para gravar. | Conceito geral, item 2; YAMAHA-DM3 |
| R-49 | Correção de atraso: quando o som segue por caminhos com tratamentos que o atrasam de forma diferente, a mesa alinha os caminhos antes de juntá-los de novo. | APPLE-LOGIC |

## Mesa: master

| Código | Requisito | Origem |
|---|---|---|
| R-50 | Master com fader, equalização, compressor e limitador próprios: a saída final é controlada para nunca saturar, e os picos não distorcem. | APPLE-LOGIC; YAMAHA-DM3 |

## Mesa: monitoração e medição

| Código | Requisito | Origem |
|---|---|---|
| R-51 | Cue: ouvir um ou mais canais no fone sem mudar o que sai para os apps, antes ou depois do fader. | YAMAHA-DM3; RODE-PRO2 |
| R-52 | Medidores do nível em cada canal, em cada mistura e na saída, em decibéis, com cores que avisam quando o som chega perto de saturar e quando satura; o volume também pode aparecer em porcentagem. | RODE-PRO2; YAMAHA-DM3; APPLE-LOGIC; OBS-KB |
| R-53 | Medidor do volume que o ouvinte percebe (LUFS) na saída final, com um alvo ajustável, como os -14 LUFS que algumas plataformas usam para igualar o volume, e uma prévia de como o som fica depois desse ajuste. | APPLE-LOGIC; SPOTIFY |
| R-54 | Medidor de quanto o compressor está abaixando o som. | ROL-ONE; RODE-PRO2; YAMAHA-DM3 |
| R-55 | Ouvir e ver no medidor exatamente o que está sendo entregue aos apps. | YAMAHA-DM3; ROL-X |
| R-56 | Aviso, na hora, de microfone baixo demais, saturando ou mudo. | APPLE-LOGIC; ROL-X; YAMAHA-DM3 |
| R-57 | Ouvir o próprio som no fone sem o atraso posto para casar o som com o vídeo (R-62). | ROL-X |

## Mesa: operação

| Código | Requisito | Origem |
|---|---|---|
| R-58 | Cenas e predefinições: todos os ajustes guardados com um nome, chamados de volta num toque e ajustáveis depois sem mudar o que está guardado; também levados para outro aparelho, como arquivo. | YAMAHA-DM3; ROL-EFEITOS; ROL-X |
| R-59 | Automação: gravar e repetir os movimentos dos faders e dos botões. | APPLE-LOGIC |
| R-60 | Tela com jeito de mesa de verdade: canais lado a lado, um mesmo ajuste de todos os canais à vista de uma vez, barramentos à vista, páginas de canais quando não cabem todos e arrumação que se ajusta; as funções mais completas se mostram ou se escondem. | YAMAHA-DM3 |
| R-61 | Controle por MIDI, a ligação de comunicação dos programas de música, para quem prefere comandar a mesa com botões e faders físicos. | YAMAHA-DM3; ROL-X; RODE-PRO2 |
| R-62 | Atraso ajustável do som, em milésimos de segundo (ms), para casar com o vídeo; o acerto típico fica entre 100 e 400 ms. | KICK; ROL-X; YAMAHA-DM3 |
| R-63 | Talkback: um microfone que fala só no fone ou no retorno de quem toca, separado dos barramentos e sempre no mesmo lugar da tela. | YAMAHA-DM7 |
| R-64 | Botões que tocam na hora efeitos sonoros e músicas guardados no app. | ROL-X; RODE-PRO2 |
| R-65 | Assistente que acerta sozinho o ganho de entrada. | AND-AGC |
| R-66 | Gerador de tom de teste, para conferir se os canais funcionam. | YAMAHA-DM3; APPLE-LOGIC |
| R-67 | Gravação no próprio app, da mistura e de cada canal em separado, para guardar uma cópia e para ouvir depois como ficou. | RODE-PRO2; YAMAHA-DM3 |

## Som que chega da chamada

| Código | Requisito | Origem |
|---|---|---|
| R-68 | Compressor e de-esser na voz de quem está do outro lado da chamada, para igualar o volume e reduzir o chiado. | ROL-CHAT; AND-COMP |

## Entrega, desempenho e qualidade

| Código | Requisito | Origem |
|---|---|---|
| R-69 | A entrega aos apps é em estéreo, a 48 kHz (48 mil amostras de som por segundo), o máximo que uma das plataformas de transmissão aceita; o app que grava em mono recebe os dois lados juntos, pelo próprio Android. | KICK; VIRTUMIC; AND-TERM |
| R-70 | Dentro da mesa, o som não satura, por mais canais que se somem; só na entrega ele passa para o formato de som que o Android exige no microfone virtual, o PCM de 16 bits. | AND-FORM; AND-TERM; VIRTUMIC; ROL-X |
| R-71 | Nenhuma função sai por falta de desempenho do aparelho sem antes passar por toda a otimização possível. | Conceito geral, limites |
| R-72 | O tratamento acompanha o tempo real, com atraso pequeno o bastante para quem fala e se ouve no fone, também com muitos efeitos ligados: o atraso no fone vira eco para quem fala. | RODE-MIC; APPLE-LOGIC |
| R-73 | A placa e o aparelho podem ter relógios próprios: quando a placa dita o ritmo do som, o aparelho o acompanha, e um relógio pode se afastar do outro com o tempo. Mesmo assim, o som chega aos apps sem cortes e sem atraso que aumenta. | AND-USB; AND-TERM |

## Fontes

| Sigla | Fonte |
|---|---|
| ROL-LIMPEZA | [Roland Bridge Cast X: limpeza do microfone](https://static.roland.com/manuals/bridge_cast_x/ptb/146804457.html) |
| ROL-EFEITOS | [Roland Bridge Cast X: efeitos de microfone](https://static.roland.com/manuals/bridge_cast_x/ptb/146804470.html) |
| ROL-CHAT | [Roland Bridge Cast X: bate-papo por voz](https://static.roland.com/manuals/bridge_cast_x/ptb/146804346.html) |
| ROL-ONE | [Roland Bridge Cast ONE: limpeza do microfone](https://static.roland.com/manuals/bridge_cast_one_v200/pt-BR/105411851139167499.html) |
| ROL-X | Manual da Roland Bridge Cast X: [Seção INPUT](https://static.roland.com/manuals/bridge_cast_x/ptb/146803940.html); [Seção OUTPUT](https://static.roland.com/manuals/bridge_cast_x/ptb/146803998.html); [Editar as configurações de áudio de saída](https://static.roland.com/manuals/bridge_cast_x/ptb/146804001.html); [Preparar para usar um microfone](https://static.roland.com/manuals/bridge_cast_x/ptb/146804491.html); [Lista de comandos](https://static.roland.com/manuals/bridge_cast_x/ptb/146804151.html); [Registrar efeitos sonoros para os pads](https://static.roland.com/manuals/bridge_cast_x/ptb/146804127.html); [Especificações principais](https://static.roland.com/manuals/bridge_cast_x/ptb/146804006.html); [Outras configurações](https://static.roland.com/manuals/bridge_cast_x/ptb/146804033.html) |
| ROL-DJ | [Roland SP-404MK2: Mixing the Samples (DJ MODE)](https://static.roland.com/manuals/sp-404mk2_reference_v200/eng/31836304.html) |
| YAMAHA-DM3 | Manual de referência da Yamaha DM3: [Tela INPUT](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6346126475.html); [Tela EQ](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6346138123.html); [Ajuste do EQ no modo manual](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6210282891.html); [Configuração do HPF](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6210286731.html); [Tela GEQ](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6346207115.html); [Tela DYN1](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6346142603.html); [Tela DYN2](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6346147467.html); [Sobre o Automixer](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/11084242443.html); [Tela INSERT](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/10964538891.html); [Uso do INSERT](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/10964537227.html); [Tela DELAY](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6346225035.html); [Configuração dos efeitos](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6210292491.html); [Envio para MIX/MATRIX BUS](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6210294411.html); [Envio para FX BUS](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6210296331.html); [Tela BUS SETUP](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6296270603.html); [Configuração de patch de entrada/saída](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6210227211.html); [Dante](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6651641099.html); [Tela MONITOR (CUE/MONITOR)](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6296246283.html); [Tela MONITOR (OSCILLATOR)](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6296248715.html); [Tela METER](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6296228491.html); [Tela SCENE](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6296221195.html); [Armazenamento de uma cena](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6210182795.html); [Chamada de uma cena](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6210184715.html); [Seção FADER BANK](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6153554571.html); [Área SENDS ON FADER](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6345977099.html); [Tela CH VIEW](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6346173067.html); [ST L/R](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6346318731.html); [Funções das teclas USER DEFINED KEYS](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6651596939.html); [Tela MIDI (Control Change)](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6296285195.html); [DM3 Editor](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6210336395.html); [Tela NETWORK](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/6296308235.html); [Especificações gerais](https://manual.yamaha.com/pa/mixers/dm3/rm/pt-BR/7424474891.html) |
| YAMAHA-DM7 | Manual de referência da Yamaha DM7: [Uso da função Solo](https://manual.yamaha.com/pa/mixers/dm7/rm/pt-BR/12493710603.html); [Sobre o DCA](https://manual.yamaha.com/pa/mixers/dm7/rm/pt-BR/12491078667.html); [Uso de DCAs](https://manual.yamaha.com/pa/mixers/dm7/rm/pt-BR/12491165067.html); [Uso do Talkback](https://manual.yamaha.com/pa/mixers/dm7/rm/pt-BR/12493795083.html); [Tela TALKBACK](https://manual.yamaha.com/pa/mixers/dm7/rm/pt-BR/12482028171.html); [Tela DYNAMICS](https://manual.yamaha.com/pa/mixers/dm7/rm/pt-BR/12487197835.html) |
| YAMAHA-EMX | [Yamaha EMX7/EMX5: especificações](https://usa.yamaha.com/business/audio/products/mixers/emx7-emx5/specs.html) |
| RODE-PRO2 | Guia da RØDECaster Pro II: [Setting Up Channels and Outputs](https://rode.com/en/user-guides/rodecaster-pro-ii/setting-up-the-mixer-and-assigning-channels); [Using the SMART Pads](https://rode.com/en/user-guides/rodecaster-pro-ii/using-the-smart-pads); [Recording and Exporting Audio](https://rode.com/en/user-guides/rodecaster-pro-ii/recording-and-exporting-audio) |
| RODE-MIC | Guias de microfones da RØDE: [NT-USB Mini](https://rode.com/en/user-guides/nt-usb-mini); [XDM-100](https://rode.com/en/user-guides/xdm-100) |
| APPLE-LOGIC | Guia do Logic Pro, da Apple: [Automação](https://support.apple.com/guide/logicpro/automation-overview-lgcpb1a1ea03/13.0/mac/27); [Canais auxiliares](https://support.apple.com/guide/logicpro/aux-channel-strips-overview-lgcp8e7db552/13.0/mac/27); [Canais de saída](https://support.apple.com/guide/logicpro/use-output-channel-strips-lgcp8e86de98/13.0/mac/27); [Grupos de canais](https://support.apple.com/guide/logicpro/track-stacks-overview-lgcp9bc4b63d/13.0/mac/27); [Grupos VCA](https://support.apple.com/guide/logicpro/use-vca-groups-lgcp4d50f425/13.0/mac/27); [Latência dos plug-ins](https://support.apple.com/guide/logicpro/work-with-plug-in-latencies-lgcpe11997ba/13.0/mac/27); [Mover plug-ins](https://support.apple.com/guide/logicpro/add-remove-move-and-copy-plug-ins-lgcpbc218a22/13.0/mac/27); [Mudo e solo](https://support.apple.com/guide/logicpro/mute-and-solo-channel-strips-lgcpbc21a09d/13.0/mac/27); [Pico e saturação](https://support.apple.com/guide/logicpro/peak-level-display-and-signal-clipping-lgcp8ec1ad64/13.0/mac/27); [Medidor de nível](https://support.apple.com/guide/logicpro/level-meter-lgcef24f3e79/13.0/mac/27); [Medidor de volume percebido](https://support.apple.com/guide/logicpro/loudness-meter-lgce12d9d256/13.0/mac/27); [Assistente de masterização](https://support.apple.com/guide/logicpro/mastering-assistant-parameters-lgcpa4b810ba/13.0/mac/27); [Limitador](https://support.apple.com/guide/logicpro/limiter-controls-lgcef1becd08/13.0/mac/27); [Sidechain do compressor](https://support.apple.com/guide/logicpro/compressor-side-chain-parameters-lgce0b2501de/13.0/mac/27); [Noise Gate](https://support.apple.com/guide/logicpro/noise-gate-overview-lgcef1bececd/13.0/mac/27); [Direction Mixer](https://support.apple.com/guide/logicpro/direction-mixer-lgcef240d9d7/13.0/mac/27); [Correção de afinação](https://support.apple.com/guide/logicpro/pitch-correction-overview-lgcef2835dcc/13.0/mac/27); [Oscilador de teste](https://support.apple.com/guide/logicpro/test-oscillator-lgcef2d8c9eb/13.0/mac/27) |
| AUDACITY | Manual do Audacity: [Filtro passa-altas](https://www.audacityteam.org/manual/effects/eq-and-filters/high-pass-filter); [Redução de ruído](https://manual.audacityteam.org/man/noise_reduction.html) |
| ARDOUR | [Manual do Ardour: Processor Box](https://manual.ardour.org/working-with-plugins/processor-box/) |
| REASON | [Manual do Reason: The channel strip](https://docs.propellerheads.se/reason9/TTM%20Mixer.16.05.html) |
| FABFILTER | [Ajuda do FabFilter Pro-Q 4: Dynamic EQ](https://www.fabfilter.com/help/pro-q/using/dynamic-eq) |
| KICK | [Kick: Audio issues on your KICK stream](https://help.kick.com/en/articles/14994096-audio-issues-on-your-kick-stream) |
| SPOTIFY | [Spotify: Loudness normalization on Spotify](https://support.spotify.com/us/artists/article/loudness-normalization/) |
| OBS-KB | [OBS Studio: Audio Mixer Guide](https://obsproject.com/kb/audio-mixer-guide) |
| AND-USB | [Android: áudio digital USB](https://source.android.com/docs/core/audio/usb) |
| AND-TERM | [Android: terminologia de áudio](https://source.android.com/docs/core/audio/terminology) |
| AND-FORM | [Android: formatos de dados de áudio](https://source.android.com/docs/core/audio/data_formats) |
| AND-AGC | [Android: AutomaticGainControl](https://developer.android.com/reference/android/media/audiofx/AutomaticGainControl) |
| AND-NS | [Android: NoiseSuppressor](https://developer.android.com/reference/android/media/audiofx/NoiseSuppressor) |
| AND-CAPT | [Android: captar o som tocado por outros apps](https://developer.android.com/media/platform/av-capture) |
| AND-COMP | [Android: compartilhar a entrada de áudio](https://developer.android.com/media/platform/sharing-audio-input) |
| VIRTUMIC | [VirtuMic, microfone virtual livre](https://gitlab.com/IndiDevs/VirtuMic) |

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 28-12-2026 | Criação inicial. | Criação da visão geral do sistema |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../LICENSE>).*
