# 4 - Projeto arquitetônico

| Campo | Valor |
|---|---|
| Documento | Projeto arquitetônico |
| Versão | 0.1.0 |
| Data | 28-12-2026 |

> Como o sistema se divide em partes para cumprir a especificação: o que cada
> parte faz, de que peças livres parte e como as partes se ligam. Parte da
> especificação; o projeto detalhado diz como cada parte é feita por dentro.

## Índice

- [Como ler](#como-ler)
- [Visão das partes](#visão-das-partes)
- [Caminho do som](#caminho-do-som)
- [Caminho do controle](#caminho-do-controle)
- [As partes, uma a uma](#as-partes-uma-a-uma)
- [Requisitos por parte](#requisitos-por-parte)
- [Fontes](#fontes)
- [Controle de versão](#controle-de-versão)

## Como ler

- Os códigos `R-NN` são os do
  [documento de requisitos](<2 - requisitos-conceito-geral.md>); o jeito de
  conferir cada um está na [especificação](<3 - especificacao-conceito-geral.md>).
- Cada parte diz o que faz e de que peças livres parte; a seção
  [Requisitos por parte](#requisitos-por-parte) liga cada requisito às partes
  que o cumprem.
- O que fica dentro de cada parte, como o formato dos arquivos, o protocolo do
  som pela rede e o processo do Android em que cada parte roda, é do projeto
  detalhado.
- As siglas são as das seções Fontes dos documentos de requisitos e de
  especificação. As que só este documento usa estão na seção
  [Fontes](#fontes) daqui.

## Visão das partes

```mermaid
flowchart LR
    placa["Placa de áudio USB"] <--> leitor["Leitor da placa"]
    leitor <--> motor["Motor da mesa"]
    outros["Outros apps e chamada"] --> captura["Captura"]
    captura --> ritmo["Conversão de ritmo"]
    ritmo <--> motor
    ritmo --> entrega["Entrega ao microfone virtual"]
    entrega --> gravam["Apps que gravam"]
    motor <--> efeitos["Anfitrião de efeitos"]
    motor --> medidores["Medidores"]
    rede["Outro aparelho da rede"] <--> somrede["Som pela rede"]
    somrede <--> motor
    motor <--> arquivos["Arquivos"]
    interface["Interface"] <--> motor
    midi["Controle por MIDI"] --> motor
    permissoes["Permissões"] --> entrega
    servico["Serviço do app"] --> motor
```

| Parte | O que faz |
|---|---|
| Serviço do app | Mantém o app rodando com outro app à frente. |
| Leitor da placa | Lê e toca a placa direto pelo USB. |
| Captura | Recebe o som de outros apps e o da chamada. |
| Conversão de ritmo | Passa o som entre o ritmo da placa e o do Android. |
| Motor da mesa | Faz a mesa: canais, envios, barramentos, misturas, master, atrasos e gerador de tom. |
| Anfitrião de efeitos | Carrega e roda os efeitos das peças livres. |
| Medidores | Mede o nível, o volume percebido e a redução do compressor, e avisa. |
| Entrega ao microfone virtual | Põe o som tratado no lugar do microfone, para todos os apps que gravam. |
| Permissões | Obtém as permissões especiais pelo shell, no próprio aparelho. |
| Interface | Mostra a mesa e recebe os comandos, no aparelho e em outro aparelho da rede. |
| Som pela rede | Recebe som de outro aparelho da mesma rede e manda som a ele. |
| Controle por MIDI | Recebe os comandos de controladores MIDI. |
| Arquivos | Guarda cenas, sons dos botões, automação e gravações. |

## Caminho do som

1. A placa dita o ritmo da mesa (AND-USB). O leitor da placa recebe o som
   dela, e o som passa para ponto flutuante, o formato das contas da mesa
   (AND-FORM).
2. O som de outros apps e o da chamada chegam pela captura, no ritmo do
   Android, e passam pela conversão de ritmo antes de entrar no motor: os
   relógios da placa e do aparelho andam em ritmos um pouco diferentes, e isso
   pede conversão de taxa contínua (AND-LAT).
3. No motor, cada canal passa pelo ganho, pela inversão de polaridade, pelos
   efeitos na ordem escolhida, pelo fader e pelo pan; os envios levam o som aos
   barramentos e às misturas; o master fecha a mistura que vai para os apps.
4. As saídas:
   - a mistura dos apps passa pela conversão de ritmo e chega à entrega ao
     microfone virtual, em PCM de 16 bits, estéreo, a 48 kHz (VIRTUMIC-CORE);
   - a mistura de monitoração e as outras saídas da placa voltam a ela pelo
     leitor;
   - a mistura da gravação e os canais gravados vão para os arquivos;
   - o som pela rede leva a mistura escolhida;
   - os medidores leem cada ponto do caminho.
5. O ciclo do som é o da placa: em cada volta, o motor recebe a entrada, roda
   a mesa e entrega a saída. Nada do caminho do controle faz esse ciclo
   esperar.

## Caminho do controle

1. A interface manda os comandos ao motor e recebe dele o estado da mesa e os
   medidores, no próprio aparelho e no navegador de outro aparelho.
2. O controle por MIDI lê os comandos no próprio ciclo do som, porque essa
   leitura não trava (AND-MIDI).
3. As cenas saem do motor e voltam a ele pelos arquivos, com o estado de cada
   efeito (LILV).
4. O serviço do app abre a placa, a captura e a entrega, depois que as
   permissões estão dadas.

## As partes, uma a uma

### Serviço do app

- O motor roda num serviço em primeiro plano, que segue rodando com outro app
  à frente.
- Desde o Android 14, cada serviço desse tipo declara o que usa (AND-FGS): o
  tipo de aparelho ligado, para a placa USB; o de projeção de mídia, para a
  cópia do som de outros apps, que pede a autorização de quem usa (AND-CAPT);
  e o de microfone, para gravar com outro app à frente.

### Leitor da placa

- A placa de áudio usa a transferência isócrona, feita para tempo real, em que
  um pacote com erro não é enviado de novo (AND-USB). A parte do Android que os
  apps usam para falar com aparelhos USB não aceita esse tipo de transferência
  (AND-USBK).
- Por isso, o leitor usa a libusb, uma biblioteca livre que dá acesso genérico
  a aparelhos USB, também no Android (LIBUSB). O Android dá ao app a permissão
  de USB e um identificador da placa aberta; a libusb parte desse
  identificador, sem procurar aparelhos, o que funciona sem root, e daí em
  diante todas as funções dela ficam disponíveis (LIBUSB-AND).
- O leitor lê as descrições da placa (AND-USB) e, por elas, as entradas, as
  saídas, os formatos e as taxas, nas duas edições do padrão.
- Um pacote perdido não volta, e o leitor segue sem parar.
- Enquanto o app usa a placa direto, os outros sons do aparelho, como os de
  outros apps, os alarmes, as notificações e os toques, podem deixar de sair
  por ela, e esse acesso pede cuidado com a segurança (AND-REPR).

### Captura

- O som de outros apps chega pela cópia do som que eles tocam, nos usos que o
  Android deixa copiar (AND-CAPT).
- A voz da chamada, a que sai e a que chega, chega pelas fontes de gravação de
  cada lado da chamada, com a permissão CAPTURE_AUDIO_OUTPUT (AND-COMP).

### Conversão de ritmo

- A captura e a entrega seguem o ritmo do Android, e a mesa segue o da placa.
  Os dois relógios andam em ritmos um pouco diferentes, também quando os dois
  lados trabalham a 48 kHz, e isso pede conversão de taxa contínua (AND-LAT).
- A mesma conversão leva o som aos 48 kHz da entrega quando a placa trabalha
  em outra taxa.

### Motor da mesa

- É código nativo, como a libusb (LIBUSB-AND), as peças de efeito, que são
  bibliotecas compiladas (LILV), e a API de MIDI do código nativo (AND-MIDI).
- Faz as contas em ponto flutuante, que tolera passar da faixa no meio do
  caminho e só limita no fim (AND-FORM).
- Faz os canais, os envios, os barramentos, os subgrupos, as misturas, o
  master, o atraso para o vídeo, o cue, o talkback, os botões de som, o gerador
  de tom, a mistura automática de microfones, o assistente de ganho e a
  automação.
- Corrige o atraso entre caminhos: cada efeito que atrasa o som informa
  quanto, e o motor alinha os caminhos com esse valor (LILV).

### Anfitrião de efeitos

- Carrega as peças livres nos dois formatos abertos que têm coleções prontas:
  - LV2, um padrão aberto de efeitos de áudio, de licença livre (LV2), com a
    lilv, a implementação padrão que descobre, carrega e roda as peças e guarda
    e devolve o estado delas (LILV);
  - LADSPA, um padrão de efeitos encaixáveis, com muitas coleções prontas e
    som sempre em ponto flutuante de 32 bits (LADSPA). É o formato que o Amp
    Rack, um app livre para Android, carrega, com mais de 200 peças, em
    qualquer ordem (AMPRACK).
- As peças vão dentro do app, e a lilv procura só nelas (LILV).
- As peças rodam no ciclo do som; uma peça LV2 marcada como própria para tempo
  real não trava ao rodar (LILV).
- O motor entrega a cada efeito de sidechain o som do canal que o comanda.

### Medidores

- Medem o nível em dBFS em cada ponto do caminho, a redução de cada
  compressor e as frequências do som que entra, e dão os avisos de nível.
- O volume percebido vem da libebur128, uma biblioteca livre, de licença MIT,
  que segue a norma EBU R 128 e mede em tempo real, nos três tempos:
  momentâneo, curto prazo e integrado (LIBEBUR128).

### Entrega ao microfone virtual

- Usa a técnica do VirtuMic: o núcleo dele cria o microfone virtual e põe nele
  o som que o próprio app escreve (VIRTUMIC-CORE).
- O microfone é criado com o formato da entrega, PCM de 16 bits a 48 kHz, e
  com as fontes de gravação que ele substitui (VIRTUMIC-CORE): a comum, a de
  chamada e a de câmera (AND-COMP).
- O som entra só em PCM de 16 bits, e a técnica precisa das permissões
  MODIFY_AUDIO_ROUTING e CAPTURE_AUDIO_OUTPUT (VIRTUMIC-CORE).

### Permissões

- O pareamento da depuração sem fio, a elevação ao shell e as sessões do shell
  usam as mesmas peças do VirtuMic, no modo dele que roda pelo modo de testes
  de instrumentação do Android, um app por vez (VIRTUMIC).

### Interface

- Uma interface só, servida pelo próprio app na rede local: no próprio
  aparelho, ela abre no app; em outro aparelho, no navegador. Assim, a mesma
  interface serve aos dois jeitos de operar, e a tela do app da chamada ou da
  transmissão fica livre.

### Som pela rede

- Um canal recebe o som de outro aparelho da mesma rede, e a mesa manda uma
  mistura a outro aparelho da rede.

### Controle por MIDI

- Os controladores se descobrem e se abrem pela API de MIDI do Android, e o
  código nativo lê as mensagens direto, no ciclo do som (AND-MIDI).

### Arquivos

- As cenas guardam todos os ajustes da mesa e o estado de cada efeito. O
  estado de uma peça LV2 se guarda no formato de predefinição do LV2, e cada
  peça fica identificada pelo endereço (URI) dela, e não pelo caminho do
  arquivo (LILV).
- Os arquivos guardam também os sons dos botões, a automação e as gravações:
  a mistura e cada canal em separado.

## Requisitos por parte

| Requisitos | Partes |
|---|---|
| R-01, R-07, R-08, R-09, R-13, R-14 | Leitor da placa |
| R-02 | Entrega ao microfone virtual |
| R-03 | Serviço do app; leitor da placa |
| R-04, R-16, R-17 | Motor da mesa |
| R-05, R-11 | Permissões |
| R-06, R-71 | Todas as partes |
| R-10, R-18 a R-27, R-29 a R-35 | Anfitrião de efeitos |
| R-12 | Serviço do app; interface |
| R-15 | Captura |
| R-28, R-52, R-53, R-54 | Medidores |
| R-36, R-37, R-39, R-40, R-42 a R-47, R-49, R-51, R-55, R-57, R-62, R-65, R-66 | Motor da mesa |
| R-38, R-60, R-63 | Interface; motor da mesa |
| R-41 | Anfitrião de efeitos; motor da mesa |
| R-48 | Som pela rede |
| R-50 | Motor da mesa; anfitrião de efeitos |
| R-56 | Medidores; interface |
| R-58 | Arquivos |
| R-59, R-64, R-67 | Motor da mesa; arquivos |
| R-61 | Controle por MIDI |
| R-68 | Captura; anfitrião de efeitos |
| R-69 | Conversão de ritmo; entrega ao microfone virtual |
| R-70 | Motor da mesa; entrega ao microfone virtual |
| R-72 | Leitor da placa; motor da mesa; anfitrião de efeitos |
| R-73 | Leitor da placa; conversão de ritmo |

## Fontes

As siglas são as das seções Fontes dos documentos de requisitos e de
especificação, mais estas:

| Sigla | Fonte |
|---|---|
| LIBUSB | [libusb](https://libusb.info/) |
| LIBUSB-AND | [libusb para Android](https://github.com/libusb/libusb/blob/v1.0.30/android/README) |
| AND-USBK | [Android: constantes de USB (UsbConstants)](https://developer.android.com/reference/android/hardware/usb/UsbConstants) |
| AND-REPR | [Android: melhorar a reprodução de áudio](https://developer.android.com/media/platform/improve-audio-playback) |
| AND-FGS | [Android: tipos de serviço em primeiro plano](https://developer.android.com/develop/background-work/services/fgs/service-types) |
| AND-MIDI | [Android: API nativa de MIDI](https://developer.android.com/ndk/guides/audio/midi) |
| LV2 | [LV2](https://lv2plug.in/) |
| LILV | [Lilv: documentação](https://drobilla.net/docs/lilv/) |
| LADSPA | [LADSPA](https://www.ladspa.org/) |
| AMPRACK | [Amp Rack](https://github.com/djshaji/amp-rack) |
| LIBEBUR128 | [libebur128](https://github.com/jiixyj/libebur128) |
| VIRTUMIC-CORE | [VirtuMic Core: README](https://gitlab.com/IndiDevs/VirtuMic/-/blob/main/virtumic-core/README.md) |

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 28-12-2026 | Criação inicial. | Criação da visão geral do sistema |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../LICENSE>).*
