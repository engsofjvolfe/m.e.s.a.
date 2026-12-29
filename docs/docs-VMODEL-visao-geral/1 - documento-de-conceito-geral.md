# 1 - Documento de conceito geral

| Campo | Valor |
|---|---|
| Documento | Conceito geral |
| Versão | 0.1.0 |
| Data | 28-12-2026 |

> O que o sistema é, que problema resolve e dentro de que limites. É o
> primeiro documento da visão geral do sistema; os seguintes partem dele e
> nunca o contradizem.

## Índice

- [Resumo](#resumo)
- [O problema](#o-problema)
- [Objetivo](#objetivo)
- [Limites](#limites)
- [Como o sistema funciona](#como-o-sistema-funciona)
- [Fontes](#fontes)
- [Controle de versão](#controle-de-versão)

## Resumo

Um app livre para Android que faz o aparelho usar uma placa de áudio USB do
jeito que um computador usa. O som que entra na placa passa por uma mesa de
som completa, regulada no próprio aparelho, e chega a qualquer app como se
fosse o microfone do aparelho. Chamadas, transmissões ao vivo e gravações
recebem o som já tratado, venha ele de um microfone, de um instrumento ou de
qualquer outra fonte ligada à placa. Na mesma mesa entram também o som de
outros apps do aparelho e o de outros aparelhos da mesma rede.

## O problema

- O Android reconhece as placas de áudio USB padrão, as que funcionam sem
  instalar nada, e manda para elas, sozinho, a gravação e a reprodução dos
  apps, pelas regras de áudio do próprio sistema (AND-USB). Esse
  reconhecimento cobre só uma parte da primeira versão do padrão, com no
  máximo dois canais, isto é, dois sons separados, como o da esquerda e o da
  direita (AND-USB). Numa placa com mais entradas, nem todas ficam
  disponíveis por esse caminho.
- Quando mais de um app quer gravar ao mesmo tempo, o Android segue uma
  ordem de prioridade. Desde o Android 10, dois apps comuns nunca gravam
  juntos: o que perde continua rodando, mas recebe silêncio. Ganha, por
  exemplo, o app que está com a tela à frente ou o que grava no modo de
  chamada ou de câmera; durante uma chamada de voz, é sempre a chamada que
  recebe o som (AND-COMP).
- Por isso, um app comum que gravasse a placa por esse caminho, ao fundo,
  para tratar o som e repassá-lo aos outros apps, receberia silêncio sempre
  que o app da chamada ou da transmissão estivesse com a tela à frente ou
  gravasse no modo de chamada ou de câmera.
- Até 27-12-2026, nenhuma solução livre e robusta, sem root (sem desbloquear
  o sistema do aparelho), fazia as duas coisas: todos os apps receberem o som
  da placa e esse som ser regulado no aparelho antes de chegar a eles.
  Robusta quer dizer: relatos de pessoas diferentes em aparelhos diferentes,
  projeto mantido, licença livre de verdade e limitações documentadas.
- O mais perto disso era um microfone virtual livre (licença MIT), sem root,
  que põe um som no sistema como se fosse o microfone, para qualquer app. As
  fontes de som dele são arquivos e o som de outros apps; a lista de recursos
  dele não traz controle de nível nem de equalização (VIRTUMIC).

## Objetivo

Em três partes:

1. o aparelho usar a placa de áudio USB para entrada e saída de som;
2. todos os apps que gravam receberem o som da placa;
3. esse som ser regulado no aparelho, numa mesa de som completa, antes de
   chegar aos apps.

## Limites

Valem para as três partes do objetivo:

- **Sem root.**
- **Software livre**, sob a licença GPL-3.0 ou posterior.
- **Qualquer aparelho e qualquer placa padrão.** O sistema vale para
  aparelhos Android em geral e para qualquer placa de áudio USB padrão. As
  versões do Android e do padrão aceitas saem da especificação e dos testes.
- **Mesa completa**, o máximo possível, com as funções que as fontes sobre
  mesas de som e sobre transmissão descrevem, listadas no documento de
  requisitos.
- **Desempenho.** Nenhuma função sai por falta de desempenho do aparelho sem
  antes passar por toda a otimização possível.
- **Sem computador.** O app funciona sozinho no aparelho, sem nenhum
  computador ligado a ele.

## Como o sistema funciona

Visão de cima, parte por parte:

1. **Entrada (partes 1 e 2 do objetivo).** O app lê a placa direto pelo USB,
   sem pedir o som ao sistema de áudio do Android. Assim, a gravação da placa
   fica fora da ordem de prioridade que silencia apps, e todas as entradas da
   placa ficam disponíveis, não só duas. O app descobre na própria placa
   quantas entradas e saídas ela tem e em que qualidades de som (formatos e
   taxas) ela trabalha, pelas informações que toda placa USB dá sobre si
   mesma (AND-USB).
2. **A mesa (parte 3).** O som passa pela mesa: canais, efeitos, barramentos
   (somas de canais) e master (a saída final). Os efeitos vêm, sempre que
   existirem, de peças livres já prontas. Além do som da placa, entram na
   mesa o som de outros apps do aparelho, que a técnica do microfone virtual
   já capta (VIRTUMIC), e o som de outros aparelhos da mesma rede; a mesa
   também pode mandar som a outro aparelho pela rede.
3. **Entrega a todos os apps (parte 2).** O som tratado vai para um microfone
   virtual: o app põe esse som no sistema como se fosse o microfone, e
   qualquer app que grava o recebe (VIRTUMIC).
4. **Saída (parte 1).** A saída da placa toca a mistura de monitoração da
   mesa, para quem opera ouvir o que está saindo.
5. **Operação.** A mesa é operada no próprio aparelho ou por outro aparelho
   na mesma rede, como um celular ou o navegador de um computador, sem
   ocupar a tela do app da chamada ou da transmissão.
6. **Permissões especiais.** O microfone virtual depende de duas permissões
   especiais que, sem root, se obtêm pelo shell do Android, o acesso de
   depuração do sistema (VIRTUMIC). O app as obtém sozinho, sem computador.

## Fontes

| Sigla | Fonte |
|---|---|
| AND-USB | [Android: áudio digital USB](https://source.android.com/docs/core/audio/usb) |
| AND-COMP | [Android: compartilhar a entrada de áudio](https://developer.android.com/media/platform/sharing-audio-input) |
| VIRTUMIC | [VirtuMic, microfone virtual livre](https://gitlab.com/IndiDevs/VirtuMic) |

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 28-12-2026 | Criação inicial. | Criação da visão geral do sistema |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../LICENSE>).*
