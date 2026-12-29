# 27-12-2026: o caminho do som, da placa até quem grava

> O registro do primeiro teste: se o som de uma placa de áudio USB chega, sem
> root, a um programa que grava como se fosse o microfone do aparelho. Não
> havia mesa nem regulagem de som, e nenhuma chamada foi feita.

## Índice

- [Com o que se testou](#com-o-que-se-testou)
- [O que estava ligado](#o-que-estava-ligado)
- [Como se testou](#como-se-testou)
- [O que foi conferido nos arquivos](#o-que-foi-conferido-nos-arquivos)
- [O que é só relato](#o-que-é-só-relato)
- [O que este teste não mostra](#o-que-este-teste-não-mostra)

## Com o que se testou

| Item | Qual |
|---|---|
| Aparelho | Samsung Galaxy Tab S9 Ultra (SM-X910), Android 16, One UI 8.5 |
| Placa | M-Audio MobilePre, da edição 1 do padrão de áudio USB, com duas entradas, em 24 bits a 48 kHz |
| Microfone | Condensador, com a alimentação ligada na placa |
| Microfone virtual pronto | VirtuMic app-v0.1.0 |
| Programas de teste | Dois que levam o som da placa a um microfone virtual e um que grava |

## O que estava ligado

- Na entrada da esquerda, a 1, o microfone condensador.
- Na entrada da direita, a 2, nada e, depois, um cabo solto, que só gera ruído.

## Como se testou

- **Teste manual:** o Gravador e a Câmera do aparelho, gravando a placa pelo
  caminho do próprio Android, sem microfone virtual.
- **Teste por programa, primeiro programa:** lê a placa pela gravação comum do
  Android e entrega o som num microfone virtual.
- **Teste por programa, segundo programa:** lê a placa direto pelo USB, com a
  libusb, e entrega o som num microfone virtual. Um script liga o programa,
  grava 8 segundos em cada um de três modos e desliga o programa.
- Os três modos são as fontes de gravação que um app pede ao Android: a comum
  do microfone, a de chamada e a de câmera. O modo de chamada é só esse pedido:
  não houve chamada nem app de chamada.
- As permissões especiais vieram de um computador, pela depuração sem fio.

## O que foi conferido nos arquivos

Pelo código do segundo programa, pelo registro da execução dele e pela medida
das gravações.

| O que se viu | Medida |
|---|---|
| A placa foi lida direto pelo USB, sem erro | 42 segundos de registro, com pelo menos 1000 pacotes em cada um e nenhum erro |
| Os três modos gravaram do microfone virtual, com som | 8 segundos cada, com nível médio entre -42,5 e -42,7 dBFS |
| A gravação do modo comum é igual ao que o programa enviou | 159 de 160 trechos de 50 ms iguais; a exceção é o primeiro |
| Com um app gravando, quase nada foi descartado | 0,01% do som lido |
| Sem nenhum app gravando, parte do som foi descartada | 3,7% do som lido |
| As duas entradas chegaram separadas | A 1 varia, com picos entre -47 e -24 dB; a 2 fica parada em -33 dB, que é o ruído do cabo solto |
| O acesso à placa foi dado sem a janela de permissão do Android | Está no registro da execução |
| No primeiro programa, a gravação fica muda | Som só no primeiro segundo e silêncio digital nos sete seguintes |

## O que é só relato

Sem arquivo que comprove, ou com arquivo que não foi aberto na conferência:

- o Gravador e a Câmera gravaram a placa pelo caminho do Android, depois de
  desligada a opção do desenvolvedor que desativa o envio automático do áudio
  USB;
- o VirtuMic obteve as permissões com o pareamento feito no próprio aparelho, e
  o Gravador gravou o som dele;
- o primeiro programa ficou mudo porque o Android silenciou a leitura da placa
  quando outro app começou a gravar;
- o primeiro programa descartou de 3% a 5% do som;
- na primeira rodada do segundo programa, a placa desligou cerca de 4 segundos
  depois do começo, com o aparelho sem carregar; carregando, ela não desligou.

## O que este teste não mostra

- Um app de chamada ou de transmissão recebendo o som.
- Som saindo pela placa, no fone.
- A voz de quem está do outro lado.
- Efeitos, equalização ou qualquer regulagem.
- Uma gravação de mais de 8 segundos.
- As permissões obtidas pelo próprio app, sem computador.
- Outro aparelho, outra placa ou a edição 2 do padrão de áudio USB.

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../LICENSE>).*
