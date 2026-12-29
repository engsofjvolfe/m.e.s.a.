# Mesa de som para Android

[![Licença: GPL-3.0 ou posterior](https://img.shields.io/badge/licen%C3%A7a-GPL--3.0%20ou%20posterior-blue)](LICENSE)
![Plataforma: Android](https://img.shields.io/badge/plataforma-Android-3DDC84?logo=android&logoColor=white)
![Root: não precisa](https://img.shields.io/badge/root-n%C3%A3o%20precisa-brightgreen)

App livre que faz o Android usar uma placa de áudio USB do jeito que um
computador usa. O som de um microfone ou de um instrumento ligado à placa
passa por uma mesa de som no próprio aparelho e chega a qualquer app que
grava, como se fosse o microfone do aparelho: chamadas, transmissões ao vivo
e gravações.

## Como funciona

- O app recebe o som da placa de áudio ligada ao aparelho.
- Na mesma mesa entram também o som de outros apps do aparelho, como uma
  música ou uma chamada, e o de outros aparelhos da mesma rede.
- O som é regulado na mesa: volume, equalização, efeitos e outros ajustes.
- O som regulado chega a qualquer app que grava, como se fosse o microfone.
- O fone ligado na placa toca o que está saindo.
- A mesa é usada no próprio aparelho ou em outro aparelho da mesma rede, como
  um celular ou o navegador de um computador.

## O que é preciso

- Um aparelho com Android 13 ou mais novo, a versão mínima da técnica do
  microfone virtual ([VirtuMic](https://gitlab.com/IndiDevs/VirtuMic)). Não
  precisa de root, isto é, não precisa desbloquear o sistema do aparelho.
- Uma placa de áudio USB padrão, das que funcionam no computador sem instalar
  nada.
- Um cabo ou adaptador para ligar a placa no aparelho.
- A depuração sem fio do Android, o ADB
  ([página oficial](https://developer.android.com/tools/adb)). É por ela que o
  app recebe as permissões especiais de que precisa. Ela é sem fio porque,
  com a placa ligada, a porta USB do aparelho fica ocupada e a depuração pelo
  cabo deixa de funcionar
  ([página do Android sobre áudio USB](https://source.android.com/docs/core/audio/usb)).

O aparelho pode não ter energia bastante para uma placa que tira energia do
próprio USB, e mesmo quando tem, a bateria dura bem menos. Nesses casos, o
recomendado é um hub USB com fonte própria: um divisor de portas USB ligado
na tomada, entre o aparelho e a placa
([página do Android sobre áudio USB](https://source.android.com/docs/core/audio/usb)).

## Como instalar

As versões do app são publicadas na página de versões (Releases) deste
repositório.

## Para saber mais

Como o app funciona por dentro:
[documento de conceito geral](<docs/docs-VMODEL-visao-geral/1 - documento-de-conceito-geral.md>).

## Licença

GPL-3.0 ou posterior ([LICENSE](LICENSE)): o app pode ser usado, estudado,
mudado e compartilhado por qualquer pessoa; quem distribuir uma versão
modificada precisa manter o código aberto.

## Créditos

- [VirtuMic](https://gitlab.com/IndiDevs/VirtuMic) (licença MIT): a técnica do
  microfone virtual.
