# 0002 — A placa que desliga durante o uso

| Campo | Valor |
|---|---|
| Documento | ADR 0002 |
| Data | 29-12-2026 |

Quando a placa desliga no meio do uso, o microfone virtual continua de pé, em
silêncio, e o app avisa. Quando a placa volta, o som volta sozinho, com os
mesmos ajustes.

## Status

Aceita em 29-12-2026.

## Contexto

Uma placa pode desligar durante o uso: um cabo solto, um adaptador que falha ou
falta de energia, já que o aparelho pode não ter energia bastante para ela
(AND-USB). Há o
[relato de um teste](<../testes/27-12-2026-caminho-do-som.md#o-que-é-só-relato>)
em que ela desligou poucos segundos depois do começo, com o aparelho sem
carregar.

Nenhum dos 73 requisitos diz o que o sistema faz nessa hora, e os documentos da
visão geral não mudam depois de aprovados. O que falta neles nasce aqui.

As alternativas:

1. **Fechar tudo e recomeçar do zero.** É a mais simples, mas tira o microfone
   do app da chamada ou da transmissão no meio do uso e deixa para quem opera
   religar cada parte.
2. **Passar para o microfone do aparelho.** O som continua, mas muda sem aviso
   para outro microfone, que pode captar o que não se queria mostrar, e não
   passa pela regulagem feita para a placa.
3. **Manter o microfone virtual em silêncio, avisar e esperar a placa voltar.**
   A outra ponta deixa de ouvir por um tempo, mas nada precisa ser religado.

## Decisão

Vale a alternativa 3:

- a perda da placa é percebida na hora, e a interface mostra o aviso até ela
  voltar;
- o microfone virtual continua criado e entrega silêncio, para o app que grava
  não perder o microfone;
- os ajustes da mesa ficam como estavam;
- a placa que volta é aberta de novo sozinha, e o som recomeça com os mesmos
  ajustes; se volta outra placa, o app mostra as entradas dela e espera a
  escolha de quem opera.

Confere-se assim: com um app gravando, a placa é tirada e recolocada. O aviso
aparece; a gravação não para e tem silêncio no intervalo; com a placa de volta,
o som volta sem nenhum toque, com os mesmos ajustes, e o aviso some.

## Consequências

- O `leitor-da-placa` percebe a perda e a volta da placa.
- O `servico` continua rodando sem a placa e a abre de novo quando ela volta.
- A `entrega` escreve silêncio quando não chega som do motor.
- A `interface` mostra o aviso. O dado que leva o aviso nasce nos dados do
  `concept.md` dela, porque os avisos do projeto detalhado são os de nível de
  cada canal.
- Vale para o MVP, pela [ADR 0001](<0001-o-que-entra-no-mvp.md>): sem isso, uma
  falha de um instante acaba com a conversa.

## Fontes

| Sigla | Fonte |
|---|---|
| AND-USB | [Android: áudio digital USB](https://source.android.com/docs/core/audio/usb) |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../LICENSE>).*
