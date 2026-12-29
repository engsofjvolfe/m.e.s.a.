# Conceito do módulo interface

| Campo | Valor |
|---|---|
| Documento | Conceito do módulo interface |
| Módulo | interface |
| Versão | 0.1.0 |
| Data | 29-12-2026 |

> O que o módulo interface tem de fazer: o papel dele, o que recebe e o que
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

A interface é a parte Interface do
[projeto arquitetônico](<../../../docs/docs-VMODEL-visao-geral/4 - projeto-arquitetonico.md#interface>).
Ela mostra a mesa e recebe os comandos. É uma página só, servida pelo próprio
app: no aparelho, abre dentro do app; em outro aparelho da mesma rede, no
navegador.

## Recebe e entrega

Como no [projeto detalhado](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md#módulos>):

| Recebe | Entrega |
|---|---|
| Os comandos da tela, no aparelho ou no navegador | O estado da mesa e os medidores na tela |

## Requisitos

- Os códigos `R-NN` são os do
  [documento de requisitos](<../../../docs/docs-VMODEL-visao-geral/2 - requisitos-conceito-geral.md>),
  onde está o texto completo de cada um; a conferência de cada um está na
  [especificação](<../../../docs/docs-VMODEL-visao-geral/3 - especificacao-conceito-geral.md>).
- Nas origens deste documento, "Arquitetônico" é o
  [projeto arquitetônico](<../../../docs/docs-VMODEL-visao-geral/4 - projeto-arquitetonico.md>),
  "Detalhado" é o
  [projeto detalhado](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md>)
  e "Especificação" é a especificação, cada um seguido da seção de onde vem o
  fato. Na origem de um requisito, o que vem depois de "Arquitetônico" são as
  partes que o cumprem, pela seção Requisitos por parte.

| Código | O que o módulo faz | Origem |
|---|---|---|
| R-06 | Cada arquivo de código do módulo começa com o aviso de direitos autorais e com o aviso de licença da GPL-3.0 ou posterior, e o app mostra um aviso curto da licença. | Arquitetônico: todas as partes; Especificação: R-06 |
| R-12 | Opera a mesa no próprio aparelho e em outro aparelho da mesma rede, com o ajuste feito num lado aparecendo no outro. | Arquitetônico: serviço do app e interface; Detalhado: Ligação da interface |
| R-38 | Pede uma confirmação para ligar o solo; o canal que ele nunca cala fica no motor. | Arquitetônico: interface e motor da mesa |
| R-56 | Mostra, na hora, o aviso de microfone baixo demais, saturando ou mudo. | Arquitetônico: medidores e interface; Detalhado: Mensagens da interface |
| R-60 | Mostra os canais lado a lado, com fader e medidor, os barramentos à vista e as páginas de canais, com um modo completo e um simples; um modo põe nos faders um mesmo ajuste de todos os canais. | Arquitetônico: interface e motor da mesa; Especificação: R-60 |
| R-63 | Mantém o botão de talkback sempre no mesmo lugar da tela. | Arquitetônico: interface e motor da mesa |
| R-71 | Uma função que sai por falta de desempenho tem uma decisão registrada, com as medições no aparelho e as otimizações tentadas antes. | Arquitetônico: todas as partes |
| ADR 0002 | Mostra o aviso de que a placa desligou até ela voltar. | [ADR 0002](<../../../docs/decisions/0002-a-placa-que-desliga-durante-o-uso.md>) |

## Condições do desenho

- A página chega por HTTP, e a ligação viva entre ela e o motor é um WebSocket,
  com mensagens em JSON (Detalhado: Ligação da interface).
- Há quatro tipos de mensagem: estado, mudança, medidores e aviso. A mudança
  que o motor aplica volta a todas as páginas ligadas (Detalhado: Ligação da
  interface).
- Se a ligação cai, a página tenta de novo, com espera aleatória e crescente
  (Detalhado: Ligação da interface).
- As proteções (Detalhado: Proteções):
  - o servidor escuta só no endereço do próprio aparelho, até quem opera ligar
    a operação por outro aparelho;
  - na rede, a ligação usa TLS, com um certificado criado no próprio aparelho e
    a impressão digital dele à vista;
  - a primeira ligação de cada navegador pede um código que só aparece na tela
    do aparelho, e a sessão fica num cookie; os dois valem também no endereço
    do próprio aparelho;
  - o servidor confere a origem da página, o tamanho das mensagens e todo dado
    que chega.
- No aparelho, a página abre numa WebView, sem ponte de JavaScript para o app,
  e os links para fora abrem no navegador (Detalhado: Proteções).
- As cores dos medidores: amarelo acima de -3 dBFS e vermelho acima de 0 dBFS
  (Especificação: R-52).
- Mostra o estado da elevação das permissões: parada, elevando, pronta ou com
  erro (Detalhado: Permissões).

## Dados

- As mensagens, nas
  [mensagens da interface](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md#mensagens-da-interface>)
  do projeto detalhado. O bloco YAML das que levam a cena e as mudanças fica no
  [concept.md do motor](<../../motor/docs/concept.md#dados>); o das medidas e
  dos avisos de nível, no
  [concept.md dos medidores](<../../medidores/docs/concept.md#dados>).
- O aviso de placa ausente (ADR 0002), o estado da elevação e o estado da mesa,
  que a página mostra e as mensagens do projeto detalhado não trazem.
- As sessões dos navegadores que já passaram pelo código.
- O bloco YAML desses dados, menos o das mensagens do motor e dos medidores, é
  parte da tarefa 1 do [tasks.md](<tasks.md#em-aberto>).

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 29-12-2026 | Criação inicial. | Começo do módulo interface |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
