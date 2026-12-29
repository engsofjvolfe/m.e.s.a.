# 5 - Projeto detalhado

| Campo | Valor |
|---|---|
| Documento | Projeto detalhado |
| Versão | 0.1.0 |
| Data | 28-12-2026 |

> Como cada parte do projeto arquitetônico é feita por dentro: os módulos, o
> processo e as linhas de execução, o formato do som e dos arquivos, a ligação
> da interface, o som pela rede e o esquema da cena. Parte do projeto
> arquitetônico e fecha a visão geral do sistema.

## Índice

- [Como ler](#como-ler)
- [Módulos](#módulos)
- [Processo e linhas de execução](#processo-e-linhas-de-execução)
- [Permissões](#permissões)
- [Som dentro do app](#som-dentro-do-app)
- [Arquivos](#arquivos)
- [Ligação da interface](#ligação-da-interface)
- [Som pela rede](#som-pela-rede)
- [Esquema da cena](#esquema-da-cena)
- [Requisitos neste documento](#requisitos-neste-documento)
- [Fontes](#fontes)
- [Controle de versão](#controle-de-versão)

## Como ler

- Os códigos `R-NN` são os do
  [documento de requisitos](<2 - requisitos-conceito-geral.md>); o jeito de
  conferir cada um está na [especificação](<3 - especificacao-conceito-geral.md>);
  as partes são as do [projeto arquitetônico](<4 - projeto-arquitetonico.md>).
- Cada módulo é uma parte do projeto arquitetônico, com o mesmo papel e uma
  pasta própria no código.
- Este documento fixa um valor só quando o desenho precisa dele, como o
  formato do som, o tamanho dos pacotes da rede e os campos da cena.
- As siglas são as das seções Fontes dos documentos de requisitos, de
  especificação e do projeto arquitetônico. As que só este documento usa estão
  na seção [Fontes](#fontes) daqui.

## Módulos

| Módulo | Parte | Recebe | Entrega |
|---|---|---|---|
| `servico` | Serviço do app | O pedido de ligar e de desligar a mesa | O app rodando com outro app à frente; a placa, a captura e a entrega abertas |
| `permissoes` | Permissões | O código de pareamento da depuração sem fio | O processo do app com as permissões do shell |
| `leitor-da-placa` | Leitor da placa | O identificador da placa aberta, dado pelo Android | As descrições da placa, o som de cada entrada e a reprodução nas saídas |
| `captura` | Captura | O som de outros apps e o da chamada | Esse som no ritmo da placa |
| `conversao-de-ritmo` | Conversão de ritmo | Som num ritmo | O mesmo som no outro ritmo |
| `motor` | Motor da mesa | O som das entradas, os comandos e as cenas | O som de cada saída e o de cada ponto de medida |
| `efeitos` | Anfitrião de efeitos | As peças LV2 e LADSPA e o som de cada efeito | O som tratado, o atraso de cada peça e o estado dela |
| `medidores` | Medidores | O som de cada ponto de medida | Níveis, volume percebido, redução, frequências e avisos |
| `entrega` | Entrega ao microfone virtual | A mistura dos apps | O som no microfone virtual, em PCM de 16 bits |
| `interface` | Interface | Os comandos da tela, no aparelho ou no navegador | O estado da mesa e os medidores na tela |
| `rede` | Som pela rede | Os pacotes de som de outro aparelho e a mistura escolhida | O som que chega, para um canal, e os pacotes que saem |
| `midi` | Controle por MIDI | As mensagens dos controladores | Os comandos ao motor |
| `arquivos` | Arquivos | Cenas, automação, gravações e sons dos botões | Os mesmos, guardados e lidos |

## Processo e linhas de execução

### Um processo só

- O processo é o app enquanto ele roda, com a memória dele. O código do app
  roda num processo só, o principal.
- A elevação ao shell vale para o processo principal do app inteiro (SHELLOM),
  e o núcleo do VirtuMic precisa das permissões especiais (VIRTUMIC-CORE). Por
  isso a entrega fica no processo principal, e o motor fica junto com ela: o
  som passa de um para o outro pela memória, sem troca entre processos.
- Com isso, todas as partes do processo têm as permissões do shell, também o
  servidor da interface. Daí as proteções da
  [ligação da interface](#ligação-da-interface).
- No aparelho, a interface abre numa WebView, a peça do Android que mostra
  páginas da web dentro de um app; ela usa um motor do Chromium com processos
  próprios (AND-WEBVIEW).

### Linhas de execução

Uma linha de execução é uma tarefa que roda ao mesmo tempo que as outras,
dentro do mesmo processo.

| Linha | O que faz |
|---|---|
| Som | Recebe o som da placa a cada transferência, roda o motor e os efeitos, lê o controle por MIDI, mede o pico de cada ponto e entrega o som às filas das saídas e à placa |
| Entrega | Lê a mistura dos apps, converte o ritmo e escreve no microfone virtual |
| Captura | Lê o som de outros apps e o da chamada, converte o ritmo e escreve na fila do motor |
| Rede | Recebe e manda os pacotes de som |
| Medidores | Roda a medida do volume percebido e o gráfico de frequências, a partir de cópias do som |
| Arquivos | Grava as gravações a partir das filas e carrega as cenas e os sons dos botões |
| Interface | Serve a página, recebe os comandos e manda o estado e os medidores |
| Principal | A tela do app e a WebView, cujos métodos rodam nesta linha (AND-WEBVIEW) |

- A linha do som é a de prioridade mais alta. Uma trava deixa só uma tarefa
  por vez mexer num dado. Quando uma tarefa de prioridade alta espera a trava
  de outra de prioridade baixa, o som falha: estalo, corte, som repetido ou
  atraso; aumentar o buffer, a reserva de som que espera a vez de tocar, só
  esconde o problema (AND-PI). Por isso, a linha do som nunca espera por outra
  linha:
  - o som passa entre as linhas por filas, os caminhos em que cada bloco de
    som espera a vez de passar de uma linha para a outra; as filas são sem
    bloqueio, com um só leitor e um só escritor (AND-PI);
  - os comandos que chegam ao motor e o estado que sai dele passam por cópia,
    e não por memória dividida com trava (AND-PI);
  - fica fora da linha do som tudo o que não é conta de som: pedir memória,
    abrir arquivo, usar a rede e falar com o Android;
  - o controle por MIDI é lido no próprio ciclo do som, porque essa leitura não
    trava (AND-MIDI).
- Uma peça de efeito nasce, e recebe o estado de uma cena, fora da linha do
  som, porque restaurar o estado não pode acontecer ao mesmo tempo que a peça
  toca (LILV). A peça pronta entra no lugar da anterior por uma fila.
- O ciclo do som tem tamanho fixo enquanto a placa está aberta. A entrega
  escreve em blocos do tamanho que o Android informa, ou múltiplos dele, sem
  valor fixo no código (AND-LAT).

## Permissões

- O módulo de permissões usa as mesmas peças do VirtuMic (VIRTUMIC):
  - o ADBeesh faz o pareamento da depuração sem fio: um serviço em primeiro
    plano mantém o app vivo, e a pessoa abre a depuração sem fio e digita o
    código de 6 dígitos numa notificação; o pareamento fica guardado
    (ADBEESH);
  - o Kadb abre a sessão direto com o serviço de depuração (KADB), numa
    ligação local, dentro do próprio aparelho (ADBEESH);
  - o Shellom eleva o processo principal à identidade do shell pelo modo de
    testes de instrumentação do Android, declarado no manifesto, o arquivo que
    descreve o app para o Android, e devolve o acesso com as permissões
    pedidas (SHELLOM): MODIFY_AUDIO_ROUTING e CAPTURE_AUDIO_OUTPUT
    (VIRTUMIC-CORE).
- O ADBeesh pede ao Android as permissões de internet, de serviço em primeiro
  plano do tipo aparelho ligado, de notificação e de descoberta de aparelhos na
  rede local (ADBEESH).
- A elevação sem reiniciar o app pede o Android 12 ou mais novo (SHELLOM); as
  condições de uso pedem o 13.
- Só um app por vez pode ser elevado assim (SHELLOM; VIRTUMIC).
- A interface mostra o estado da elevação: parada, elevando, pronta ou com
  erro (SHELLOM). Pronta a elevação, o serviço do app abre a placa, a captura e
  a entrega.

## Som dentro do app

- Dentro do motor, o som é ponto flutuante de 32 bits, o formato das peças
  LADSPA (LADSPA), em que 1,0 é o máximo digital, 0 dBFS (AND-FORM; LADSPA). As
  contas toleram passar do máximo no meio do caminho, e só a saída para fora do
  app limita a faixa (AND-FORM).
- O leitor da placa passa o som para esse formato ao ler e volta ao formato da
  placa ao tocar, com o limite da faixa nessa volta (AND-FORM).
- Cada canal tem um buffer para cada lado do som. Nas trocas com a
  libsamplerate, os lados de cada instante vão juntos, intercalados
  (LIBSAMPLERATE).
- Fora da placa, tudo o que entra e sai do app em tempo real trabalha a 48 kHz,
  em estéreo: a entrega, a captura e o som pela rede. A placa trabalha na taxa
  dela, e a conversão de ritmo passa de uma para a outra.

### Conversão de ritmo

- Usa a libsamplerate, biblioteca livre, de licença BSD, que converte a taxa do
  som em fluxo contínuo, com uma razão de conversão que pode mudar com o tempo
  (LIBSAMPLERATE).
- A razão é a taxa de saída dividida pela de entrada (LIBSAMPLERATE). A cada
  bloco, ela é corrigida pelo nível da fila entre os dois ritmos: com a fila
  enchendo, a razão desce um pouco; esvaziando, sobe. A biblioteca muda a razão
  aos poucos entre um bloco e o seguinte, e a precisão da razão passa de longe
  a dos relógios (LIBSAMPLERATE).
- O conversor é o SRC_SINC_MEDIUM_QUALITY. Ele tem 97 dB de relação
  sinal-ruído, o quanto o som fica acima do ruído que a conversão acrescenta, e
  guarda 90% da faixa de frequências. O SRC_SINC_FASTEST, que guarda 80% da
  faixa, entra só quando a medição no aparelho pedir (R-71). Os conversores de
  ordem zero e linear ficam de fora, porque não limitam a faixa de frequências
  (LIBSAMPLERATE).
- Cada conversor nasce quando o caminho dele abre, fora da linha do som. Ele
  tem um atraso interno, e por isso recebe sempre um pouco mais de som do que o
  bloco que precisa entregar (LIBSAMPLERATE).
- Passam pela conversão:
  - o som da captura, a caminho do motor;
  - a mistura dos apps, a caminho da entrega;
  - o som que chega pela rede, a caminho do motor;
  - o som que sai pela rede, quando a placa não trabalha a 48 kHz;
  - os sons dos botões, ao carregar, quando o arquivo tem outra taxa.

### Entrega

- A linha da entrega passa a mistura dos apps para PCM de 16 bits, depois do
  limitador do master (R-70), e escreve na faixa que o núcleo do VirtuMic
  prepara para o microfone virtual (VIRTUMIC-CORE).
- O atraso para casar com o vídeo (R-62) fica na mistura dos apps, antes da
  entrega, e nunca no fone (R-57).

## Arquivos

| Arquivo | Formato | Fonte |
|---|---|---|
| Cena | JSON, em texto UTF-8 sem marca de início (BOM), extensão `.json` | RFC8259 |
| Automação | JSON, como a cena | RFC8259 |
| Gravação | BWF, o WAV com o bloco de extensão para radiodifusão (`bext`), em PCM de 24 bits | EBU-3285 |
| Som de botão | WAV em PCM de 16 ou 24 bits, com 1 ou 2 canais | EBU-3285 |

O JSON é um formato de texto para dados, independente de linguagem de
programação (RFC8259).

### Cena

- O JSON não tem infinito nem "não número" (RFC8259). O fader no ponto sem
  som, que em decibéis é menos infinito, vai como `null`.
- O estado de cada peça LV2 vai dentro da cena, no texto que a lilv gera, e
  volta pelo mesmo texto (LILV); a peça fica identificada pelo endereço único
  dela, a URI (LILV).
- Cada peça LADSPA fica identificada pelo identificador único dela (LADSPA), e
  a cena guarda o valor de cada ajuste da peça.
- A cena sai do app e entra nele como um arquivo `.json` (R-58).

### Automação

- Uma lista de pontos, cada um com o tempo em quadros desde o começo da
  gravação dos movimentos, o objeto da cena, o campo e o valor (R-59). Um
  quadro é o conjunto das amostras de um instante, uma de cada lado.

### Gravação

- Arquivo WAV, do tipo RIFF WAVE, com os blocos `bext`, `fmt` e `data`, e o
  `fmt` antes do `data` (EBU-3285).
- PCM inteiro de 24 bits, com o byte menos significativo primeiro
  (EBU-3285).
- A mistura grava em estéreo, com a esquerda e a direita de cada instante
  juntas; cada canal grava num arquivo mono (EBU-3285; R-67).
- Acima de 4 GB, o arquivo pede outra norma (EBU-3285); por isso, antes de
  chegar a 4 GB, a gravação segue num arquivo novo.
- O bloco `bext` tem campos para o volume percebido: o integrado, a faixa de
  volume, o maior pico real (true peak) e os maiores valores momentâneo e de
  curto prazo (EBU-3285). A gravação da mistura grava neles as medidas da
  libebur128, que mede o volume momentâneo, o de curto prazo, o integrado, a
  faixa de volume e o pico real (LIBEBUR128).

### Som de botão

- O som é carregado inteiro na memória antes de tocar, pela linha dos arquivos;
  na hora do toque, a linha do som só lê da memória (R-64).

## Ligação da interface

- A interface é uma página da web servida pelo próprio app. A página chega por
  HTTP, o protocolo das páginas da web, e o canal vivo entre ela e o motor é um
  WebSocket: uma ligação só, nos dois sentidos, aberta a partir do HTTP
  (RFC6455).
- As mensagens vão em texto UTF-8, com JSON (RFC6455; RFC8259), nos formatos
  das [mensagens da interface](#mensagens-da-interface).
- Há quatro tipos de mensagem:
  - estado: a cena inteira, quando a página se liga;
  - mudança: o objeto da cena, o campo e o valor novo, nos dois sentidos. O
    motor aplica a mudança e a manda a todas as páginas ligadas, e assim um
    ajuste feito num lado aparece no outro (R-12);
  - medidores: o nível de cada ponto de medida, a redução de cada compressor, o
    volume percebido e as frequências, numa cadência fixa;
  - aviso: microfone baixo demais, saturando ou mudo (R-56).
- O ping e o pong, mensagens de controle do próprio WebSocket, mantêm a
  ligação viva e conferem a outra ponta; se a ligação cai, a página tenta de
  novo, com espera aleatória e crescente (RFC6455).

### Proteções

- O processo tem as permissões do shell (SHELLOM), e o WebSocket não traz um
  jeito próprio de autenticar quem se liga (RFC6455). Por isso:
  - o servidor escuta só no endereço do próprio aparelho, até quem opera ligar
    a operação por outro aparelho;
  - na rede, a ligação usa TLS, a camada de criptografia de https e de wss, que
    a norma do WebSocket exige que se possa usar e recomenda usar (RFC6455). O
    certificado é criado pelo app no próprio aparelho, e o app mostra a
    impressão digital dele, um código curto que identifica o certificado, para
    quem liga o navegador conferir;
  - a primeira ligação de cada navegador pede um código que só aparece na tela
    do aparelho; depois, a sessão fica guardada num cookie, um dado que o
    navegador guarda e devolve ao servidor (RFC6455);
  - o servidor confere a origem, o endereço do site de onde a página veio, e
    recusa as outras, com a resposta 403 (RFC6455);
  - o cookie e o código valem também no endereço do próprio aparelho, porque um
    programa fora do navegador pode falsificar a origem (RFC6455);
  - quadros e mensagens do WebSocket têm tamanho máximo, e todo dado que chega
    é conferido (RFC6455). O que não serve fecha a ligação com o código da
    norma: 1009, grande demais; 1007, texto que não é UTF-8; 1008, mensagem
    fora das regras (RFC6455).
- No aparelho:
  - a WebView abre a página com o JavaScript ligado (AND-WEBVIEW), no
    endereço do próprio aparelho, 127.0.0.1 (AND-NSC);
  - a página não ganha ponte de JavaScript para o app: ela fala com o motor só
    pelo WebSocket, como no navegador (AND-WEBVIEW);
  - os links para fora da interface abrem no navegador do aparelho
    (AND-WEBVIEW);
  - para os apps feitos para o Android 9 ou mais novo, o tráfego sem
    criptografia vem desligado; o app o libera só para o endereço do próprio
    aparelho, na configuração de segurança de rede, o que o Android 17 já faz
    sozinho (AND-NSC).

## Som pela rede

- Protocolo: RTP sobre UDP, um dos jeitos básicos de mandar pacotes pela rede,
  no perfil de áudio e vídeo, RTP/AVP (RFC3550; RFC3551). O RTP leva som em
  tempo real em pacotes, com o tipo do som, um número de sequência e o tempo de
  cada pacote, para quem recebe remontar o ritmo e contar as perdas (RFC3550).
- Carga:
  - o som que sai vai em L24: amostras de 24 bits com sinal, a parte mais
    significativa primeiro (RFC3190);
  - o som que chega pode vir em L24 ou em L16, o de 16 bits (RFC3190;
    RFC3551);
  - a 48 kHz, em estéreo, com a esquerda e depois a direita de cada instante,
    e todo instante num pacote só (RFC3190; RFC3551).
- O tipo de carga é o número dinâmico 96, descrito na descrição da sessão
  (RFC3551; RFC8866).
- Cada pacote leva 5 ms de som, 240 quadros. O perfil usa 20 ms como padrão, e
  pacote menor quer dizer atraso menor (RFC3551); o tamanho vai na descrição
  da sessão, no atributo `ptime` (RFC8866).
- Cabeçalho: o número de sequência, o tempo e o identificador da fonte (SSRC)
  começam em valores sorteados, e o tempo sobe de um a cada instante de som
  (RFC3550). Duas fontes com o mesmo identificador são detectadas, e o conflito
  se resolve (RFC3550).
- Controle: o RTCP, o protocolo de controle do RTP, leva os relatórios de quem
  manda e de quem recebe, com o nome canônico da fonte (CNAME), em outra porta
  (RFC3550). Portas padrão: 5004 para o som e 5005 para o controle (RFC3551).

### Descrição da sessão

- Para cada fluxo que sai, o app serve, pelo mesmo HTTP da interface, a
  descrição da sessão num arquivo `.sdp`, do tipo `application/sdp`, no
  formato SDP, o padrão para descrever uma sessão de som a quem recebe
  (RFC8866):

```
v=0
o=- <número da sessão> <versão da descrição> IN IP4 <endereço do aparelho>
s=<nome do fluxo>
c=IN IP4 <endereço do destino>
t=0 0
m=audio 5004 RTP/AVP 96
a=rtpmap:96 L24/48000/2
a=ptime:5
a=sendonly
```

- Ao receber, o canal de rede usa a descrição SDP do outro aparelho, colada ou
  carregada pelo endereço dela, ou a porta e o formato escolhidos por quem
  opera. A descrição só vale depois de conferida, e o app nunca abre outro
  programa por causa dela (RFC8866).

### Som que chega

- O som que chega passa por um buffer de chegada, com o tamanho ajustado pela
  variação do tempo de chegada dos pacotes (RFC3550). Quem recebe precisa lidar
  com os pacotes que não chegam (RFC3551); aqui, o pacote perdido vira
  silêncio no lugar dele. Depois, a conversão de ritmo leva o som ao ritmo da
  placa.
- O canal aceita pacotes só do endereço escolhido e limita a quantidade de
  pacotes que recebe (RFC3551).

### Segurança

- O RTP não autentica quem manda, e qualquer um pode falsificar endereços e
  mudar os pacotes (RFC3550). O som pela rede vai sem criptografia e é só para
  a rede local; o app avisa que quem estiver na mesma rede pode ouvir.

## Esquema da cena

A cena é um objeto JSON. As tabelas abaixo são o esquema dela: em cada linha,
o nome do campo, o tipo do JSON (RFC8259), os valores aceitos e se o campo é
obrigatório. Os nomes dos tipos são os do JSON em português: objeto, lista,
texto, número, lógico (verdadeiro ou falso) e nulo.

- **Cena**: a raiz do arquivo. Guarda todos os ajustes da mesa (R-58), o
  atraso para o vídeo (R-62), as páginas de canais montadas por quem opera
  (R-60) e o crossfader (R-42).
- **Canal**: um caminho de som. `entrada` diz de onde vem o som; `efeitos` é a
  fila de efeitos, na ordem em que o som passa (R-29 a R-31); o fader, o pan, a
  largura, o mudo e o solo são os do R-36 a R-38; `fora_do_solo` marca o canal
  que o solo nunca cala (R-38); `mistura_automatica` põe o canal na mistura
  automática de microfones (R-40); `cue` manda o canal ao fone (R-51); a saída
  direta é a do R-47.
- **Entrada**: as entradas da placa (R-14), um app, pelo nome do pacote dele,
  o identificador do app no Android (R-15), um lado da chamada (R-15), um fluxo
  de rede (R-48), os botões de som (R-64) ou o gerador de tom (R-66).
- **Efeito**: uma peça LV2 ou LADSPA (R-10, R-35). `lado_do_fader` diz se ela
  fica antes ou depois do fader (R-31). `comando` é o canal ou barramento que
  comanda a peça, no sidechain (R-25, R-41).
- **Envio**: o envio de um canal para um barramento (R-43), tirado antes de um
  efeito da fila, antes do fader ou depois dele.
- **Barramento**: um subgrupo (R-44), um barramento de efeitos (R-32) ou uma
  mistura (R-45, R-46). O master é o barramento da mistura dos apps (R-50).
- **Grupo**: o grupo de controle, em que um fader comanda vários canais sem
  somar o som deles (R-39).
- **Saída**: uma saída da placa, o microfone virtual, a gravação ou um fluxo de
  rede (R-13, R-47, R-55, R-67). `recebe_cue` diz se a saída passa a tocar o
  cue quando ele é ligado.
- **Talkback**: o microfone que fala só nos fones e nos retornos (R-63).
- **Botão**, **medidores**, **mapeamento MIDI** e **fluxo de rede**: os do
  R-64, R-53, R-61 e R-48.
- O fader com `null` está no ponto sem som. O identificador de cada objeto é o
  que as mensagens da interface usam como alvo.

### Cena

| Campo | Tipo | Valores | Obrigatório |
|---|---|---|---|
| `formato` | texto | `mesa-cena` | sim |
| `versao` | número | `1` | sim |
| `nome` | texto | - | sim |
| `canais` | lista de canal | - | sim |
| `barramentos` | lista de barramento | - | sim |
| `master` | barramento | `tipo` igual a `master` | sim |
| `grupos` | lista de grupo | - | sim |
| `saidas` | lista de saída | - | sim |
| `atraso_video_ms` | número | 0 a 1000 | sim |
| `talkback` | talkback | - | sim |
| `crossfader` | crossfader ou nulo | - | sim |
| `botoes` | lista de botão | - | sim |
| `medidores` | medidores | - | sim |
| `midi` | lista de mapeamento MIDI | - | sim |
| `rede` | lista de fluxo de rede | - | sim |
| `paginas` | lista de página | - | sim |

### Canal

| Campo | Tipo | Valores | Obrigatório |
|---|---|---|---|
| `id` | texto | único na cena | sim |
| `nome` | texto | - | sim |
| `entrada` | entrada | - | sim |
| `ganho_db` | número | - | sim |
| `polaridade_invertida` | lógico | - | sim |
| `efeitos` | lista de efeito | - | sim |
| `fader_db` | número ou nulo | - | sim |
| `pan` | número | -1 a 1 | sim |
| `largura` | número | 0 a 1 | sim |
| `mudo` | lógico | - | sim |
| `solo` | lógico | - | sim |
| `fora_do_solo` | lógico | - | sim |
| `mistura_automatica` | lógico | - | sim |
| `cue` | texto | `desligado`, `antes-do-fader`, `depois-do-fader` | sim |
| `envios` | lista de envio | - | sim |
| `saida_direta` | texto ou nulo | `id` de uma saída | sim |

### Entrada

| Campo | Tipo | Valores | Obrigatório |
|---|---|---|---|
| `tipo` | texto | `placa`, `app`, `chamada-que-sai`, `chamada-que-chega`, `rede`, `botoes`, `gerador` | sim |
| `entradas_da_placa` | lista de número | 1 ou 2 números de entrada da placa | quando `tipo` é `placa` |
| `app` | texto | nome do pacote de um app | quando `tipo` é `app` |
| `fluxo` | texto | `id` de um fluxo de rede | quando `tipo` é `rede` |
| `forma` | texto | `seno`, `ruido` | quando `tipo` é `gerador` |
| `frequencia_hz` | número | maior que 0 | quando `forma` é `seno` |
| `nivel_db` | número | até 0 | quando `tipo` é `gerador` |

### Efeito

| Campo | Tipo | Valores | Obrigatório |
|---|---|---|---|
| `id` | texto | único na cena | sim |
| `padrao` | texto | `lv2`, `ladspa` | sim |
| `peca` | texto | URI da peça LV2 ou identificador único da peça LADSPA | sim |
| `ligado` | lógico | - | sim |
| `lado_do_fader` | texto | `antes-do-fader`, `depois-do-fader` | sim |
| `estado_lv2` | texto | texto do estado gerado pela lilv | quando `padrao` é `lv2` |
| `ajustes` | lista de ajuste | - | quando `padrao` é `ladspa` |
| `comando` | texto ou nulo | `id` de um canal ou barramento | sim |

### Ajuste

| Campo | Tipo | Valores | Obrigatório |
|---|---|---|---|
| `indice` | número | inteiro, a partir de 0 | sim |
| `valor` | número | - | sim |

### Envio

| Campo | Tipo | Valores | Obrigatório |
|---|---|---|---|
| `destino` | texto | `id` de um barramento | sim |
| `ligado` | lógico | - | sim |
| `nivel_db` | número ou nulo | - | sim |
| `pan` | número | -1 a 1 | sim |
| `ponto` | texto | `antes-do-efeito`, `antes-do-fader`, `depois-do-fader` | sim |
| `efeito` | texto | `id` de um efeito do canal | quando `ponto` é `antes-do-efeito` |

### Barramento

| Campo | Tipo | Valores | Obrigatório |
|---|---|---|---|
| `id` | texto | único na cena | sim |
| `nome` | texto | - | sim |
| `tipo` | texto | `subgrupo`, `efeitos`, `mistura`, `master` | sim |
| `efeitos` | lista de efeito | - | sim |
| `fader_db` | número ou nulo | - | sim |
| `mudo` | lógico | - | sim |
| `envios` | lista de envio | - | sim |
| `destino` | texto ou nulo | `id` de um barramento do tipo `mistura` ou `master` | sim |

### Grupo

| Campo | Tipo | Valores | Obrigatório |
|---|---|---|---|
| `id` | texto | único na cena | sim |
| `nome` | texto | - | sim |
| `fader_db` | número ou nulo | - | sim |
| `membros` | lista de texto | `id` de canais | sim |

### Saída

| Campo | Tipo | Valores | Obrigatório |
|---|---|---|---|
| `id` | texto | único na cena | sim |
| `tipo` | texto | `placa`, `microfone-virtual`, `gravacao`, `rede` | sim |
| `origem` | texto | `id` de um barramento ou de um canal | sim |
| `saidas_da_placa` | lista de número | 1 ou 2 números de saída da placa | quando `tipo` é `placa` |
| `recebe_cue` | lógico | - | quando `tipo` é `placa` |
| `canais_separados` | lista de texto | `id` de canais | quando `tipo` é `gravacao` |
| `fluxo` | texto | `id` de um fluxo de rede | quando `tipo` é `rede` |

### Talkback

| Campo | Tipo | Valores | Obrigatório |
|---|---|---|---|
| `entradas_da_placa` | lista de número | 1 ou 2 números de entrada da placa | sim |
| `nivel_db` | número ou nulo | - | sim |
| `destinos` | lista de texto | `id` de saídas que não são do tipo `microfone-virtual` | sim |

### Crossfader

| Campo | Tipo | Valores | Obrigatório |
|---|---|---|---|
| `lado_a` | texto | `id` de um canal | sim |
| `lado_b` | texto | `id` de um canal | sim |
| `posicao` | número | 0 a 1 | sim |

### Botão

| Campo | Tipo | Valores | Obrigatório |
|---|---|---|---|
| `id` | texto | único na cena | sim |
| `nome` | texto | - | sim |
| `arquivo` | texto | nome de um som de botão guardado no app | sim |
| `nivel_db` | número ou nulo | - | sim |

### Medidores

| Campo | Tipo | Valores | Obrigatório |
|---|---|---|---|
| `alvo_lufs` | número | -30 a 0 | sim |
| `previa` | lógico | - | sim |

### Mapeamento MIDI

| Campo | Tipo | Valores | Obrigatório |
|---|---|---|---|
| `canal_midi` | número | inteiro | sim |
| `controle` | número | inteiro | sim |
| `alvo` | texto | `id` de um objeto da cena | sim |
| `campo` | texto | nome de um campo do alvo | sim |

### Fluxo de rede

| Campo | Tipo | Valores | Obrigatório |
|---|---|---|---|
| `id` | texto | único na cena | sim |
| `sentido` | texto | `envia`, `recebe` | sim |
| `endereco` | texto | endereço IPv4 ou IPv6 | sim |
| `porta` | número | inteiro par | sim |
| `formato` | texto | `L24`, `L16` | sim |
| `canais` | número | 1 ou 2 | sim |

### Página

| Campo | Tipo | Valores | Obrigatório |
|---|---|---|---|
| `nome` | texto | - | sim |
| `canais` | lista de texto | `id` de canais | sim |

### Arquivo de automação

| Campo | Tipo | Valores | Obrigatório |
|---|---|---|---|
| `formato` | texto | `mesa-automacao` | sim |
| `versao` | número | `1` | sim |
| `pontos` | lista de ponto | - | sim |

### Ponto

| Campo | Tipo | Valores | Obrigatório |
|---|---|---|---|
| `quadro` | número | inteiro, a partir de 0 | sim |
| `alvo` | texto | `id` de um objeto da cena | sim |
| `campo` | texto | nome de um campo do alvo | sim |
| `valor` | número, lógico ou nulo | - | sim |

### Mensagens da interface

Cada mensagem é um objeto JSON. `mudanca` usa o identificador do objeto e o
nome do campo do esquema da cena. Nos medidores, `pico_db` traz um valor para
cada lado, `reducao_db` vale para os efeitos de compressão, `espectro` traz o
nível de cada faixa de frequência do canal escolhido na tela, e `null` quer
dizer sem som.

| Mensagem | Campo | Tipo | Valores | Obrigatório |
|---|---|---|---|---|
| estado | `tipo` | texto | `estado` | sim |
| estado | `cena` | cena | - | sim |
| mudança | `tipo` | texto | `mudanca` | sim |
| mudança | `alvo` | texto | `id` de um objeto da cena | sim |
| mudança | `campo` | texto | nome de um campo do alvo | sim |
| mudança | `valor` | o tipo do campo | - | sim |
| medidores | `tipo` | texto | `medidores` | sim |
| medidores | `pontos` | lista de ponto de medida | - | sim |
| medidores | `lufs` | volume percebido | - | sim |
| medidores | `espectro` | lista de número ou nulo | - | sim |
| aviso | `tipo` | texto | `aviso` | sim |
| aviso | `alvo` | texto | `id` de um canal | sim |
| aviso | `aviso` | texto | `baixo`, `saturando`, `mudo` | sim |

| Objeto | Campo | Tipo | Valores | Obrigatório |
|---|---|---|---|---|
| ponto de medida | `alvo` | texto | `id` de um canal, barramento, efeito ou saída | sim |
| ponto de medida | `pico_db` | lista de número ou nulo | 1 ou 2 valores | sim |
| ponto de medida | `reducao_db` | número ou nulo | - | sim |
| volume percebido | `momentaneo` | número ou nulo | - | sim |
| volume percebido | `curto_prazo` | número ou nulo | - | sim |
| volume percebido | `integrado` | número ou nulo | - | sim |

## Requisitos neste documento

Cada módulo cumpre os requisitos da parte de mesmo nome, como na seção
Requisitos por parte do projeto arquitetônico. Esta tabela mostra onde este
documento detalha cada um:

| Requisitos | Onde |
|---|---|
| R-02, R-05, R-11 | Processo e linhas de execução; Permissões |
| R-12 | Ligação da interface |
| R-14, R-15, R-48, R-64, R-66 | Esquema da cena: entrada |
| R-10, R-25, R-29, R-30, R-31, R-35, R-41 | Esquema da cena: efeito |
| R-36, R-37, R-38, R-40, R-47, R-51 | Esquema da cena: canal |
| R-32, R-43, R-44, R-45, R-46, R-50 | Esquema da cena: envio e barramento |
| R-39, R-42, R-60, R-63 | Esquema da cena: grupo, crossfader, página e talkback |
| R-13, R-55, R-67 | Esquema da cena: saída; Arquivos: gravação |
| R-48 | Som pela rede |
| R-52, R-53, R-54, R-56 | Ligação da interface: mensagens; Esquema da cena: medidores |
| R-57, R-62 | Som dentro do app: entrega; Esquema da cena |
| R-58, R-59 | Arquivos; Esquema da cena |
| R-61 | Linhas de execução; Esquema da cena: mapeamento MIDI |
| R-64 | Arquivos: som de botão; Esquema da cena: botão |
| R-69, R-70, R-71, R-73 | Som dentro do app |
| R-72 | Processo e linhas de execução |

## Fontes

As siglas são as das seções Fontes dos documentos de requisitos, de
especificação e do projeto arquitetônico, mais estas:

| Sigla | Fonte |
|---|---|
| SHELLOM | [Shellom: README](https://gitlab.com/IndiDevs/shellom/-/blob/main/README.md) |
| ADBEESH | [ADBeesh: README](https://gitlab.com/IndiDevs/adbeesh/-/blob/main/README.md) |
| KADB | [Kadb: README](https://github.com/flyfishxu/Kadb/blob/main/README.md) |
| AND-PI | [Android: evitar a inversão de prioridade](https://source.android.com/docs/core/audio/avoiding_pi) |
| AND-WEBVIEW | [Android: apps da web na WebView](https://developer.android.com/develop/ui/views/layout/webapps/webview) |
| AND-NSC | [Android: configuração de segurança de rede](https://developer.android.com/privacy-and-security/security-config) |
| LIBSAMPLERATE | Documentação da libsamplerate: [página inicial](https://libsndfile.github.io/libsamplerate/); [modos de uso](https://libsndfile.github.io/libsamplerate/api.html); [uso completo](https://libsndfile.github.io/libsamplerate/api_full.html); [outras funções](https://libsndfile.github.io/libsamplerate/api_misc.html); [perguntas frequentes](https://libsndfile.github.io/libsamplerate/faq.html); [licença](https://libsndfile.github.io/libsamplerate/license.html) |
| RFC8259 | [RFC 8259: o formato JSON](https://www.rfc-editor.org/rfc/rfc8259.txt) |
| EBU-3285 | [EBU Tech 3285: o formato BWF](https://tech.ebu.ch/docs/tech/tech3285.pdf) |
| RFC6455 | [RFC 6455: o protocolo WebSocket](https://www.rfc-editor.org/rfc/rfc6455.txt) |
| RFC3550 | [RFC 3550: RTP, transporte em tempo real](https://www.rfc-editor.org/rfc/rfc3550.txt) |
| RFC3551 | [RFC 3551: perfil do RTP para áudio e vídeo](https://www.rfc-editor.org/rfc/rfc3551.txt) |
| RFC3190 | [RFC 3190: som de 24 bits no RTP](https://www.rfc-editor.org/rfc/rfc3190.txt) |
| RFC8866 | [RFC 8866: SDP, descrição de sessão](https://www.rfc-editor.org/rfc/rfc8866.txt) |

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 28-12-2026 | Criação inicial. | Criação da visão geral do sistema |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../LICENSE>).*
