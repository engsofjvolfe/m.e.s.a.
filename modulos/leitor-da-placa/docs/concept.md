# Conceito do módulo leitor-da-placa

| Campo | Valor |
|---|---|
| Documento | Conceito do módulo leitor-da-placa |
| Módulo | leitor-da-placa |
| Versão | 0.1.0 |
| Data | 29-12-2026 |

> O que o módulo leitor-da-placa tem de fazer: o papel dele, o que recebe e o
> que entrega, os requisitos que ele cumpre, as condições que o desenho do
> sistema lhe impõe e os dados dele. É o primeiro documento do módulo, e os
> outros partem dele.

## Índice

- [Papel](#papel)
- [Recebe e entrega](#recebe-e-entrega)
- [Requisitos](#requisitos)
- [Condições do desenho](#condições-do-desenho)
- [Dados](#dados)
- [Controle de versão](#controle-de-versão)

## Papel

O leitor-da-placa é a parte Leitor da placa do
[projeto arquitetônico](<../../../docs/docs-VMODEL-visao-geral/4 - projeto-arquitetonico.md#leitor-da-placa>).
Ele lê e toca a placa de áudio direto pelo USB, sem pedir o som ao sistema de
áudio do Android. Pelas descrições que a própria placa dá, ele sabe as
entradas, as saídas, os formatos e as taxas dela. Também percebe quando a placa
desliga e quando volta.

## Recebe e entrega

Como no [projeto detalhado](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md#módulos>):

| Recebe | Entrega |
|---|---|
| O identificador da placa aberta, dado pelo Android | As descrições da placa, o som de cada entrada e a reprodução nas saídas |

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
| R-01 | Lê o som das entradas da placa e toca som nas saídas dela. | Arquitetônico: leitor da placa; Detalhado: Módulos |
| R-03 | Lê a placa direto pelo USB, fora da ordem de prioridade do Android que silencia apps; manter o app rodando com outro à frente fica com o serviço. | Arquitetônico: serviço do app e leitor da placa |
| R-06 | Cada arquivo de código do módulo começa com o aviso de direitos autorais e com o aviso de licença da GPL-3.0 ou posterior. | Arquitetônico: todas as partes |
| R-07 | Lê e toca placas das duas edições do padrão de áudio USB. | Arquitetônico: leitor da placa; Especificação: Condições de uso |
| R-08 | Tira das descrições da placa as entradas, as saídas, os formatos e as taxas. | Arquitetônico: leitor da placa |
| R-09 | Entrega à mesa todas as entradas da placa, não só duas. | Arquitetônico: leitor da placa |
| R-13 | Toca na saída da placa a mistura de monitoração, que vem do motor. | Arquitetônico: leitor da placa; Detalhado: Saída |
| R-14 | Entrega o som de cada entrada em separado, para cada canal receber a entrada escolhida, ou um par delas. | Arquitetônico: leitor da placa; Detalhado: Entrada |
| R-71 | Uma função que sai por falta de desempenho tem uma decisão registrada, com as medições no aparelho e as otimizações tentadas antes. | Arquitetônico: todas as partes |
| R-72 | Lê e toca com atraso pequeno: a entrada e a saída da placa contam no limite de 20 ms de ida e volta. | Arquitetônico: leitor da placa, motor da mesa e anfitrião de efeitos; Especificação: R-72 |
| R-73 | Segue o ritmo da placa quando é ela que dita o ritmo do som. | Arquitetônico: leitor da placa e conversão de ritmo; Especificação: R-73 |
| ADR 0002 | Percebe na hora que a placa desligou e percebe quando ela volta. | [ADR 0002](<../../../docs/decisions/0002-a-placa-que-desliga-durante-o-uso.md>) |

## Condições do desenho

- Usa a libusb, a partir do identificador da placa que o Android já abriu, sem
  procurar aparelhos, o que funciona sem root (Arquitetônico: Leitor da placa).
- A transferência é a isócrona, em que um pacote com erro não é enviado de
  novo: um pacote perdido não volta, e o leitor segue sem parar (Arquitetônico:
  Leitor da placa).
- Ao ler, passa o som para ponto flutuante de 32 bits; ao tocar, volta ao
  formato da placa, com o limite da faixa nessa volta (Detalhado: Som dentro do
  app).
- A placa trabalha na taxa dela, e a passagem para outra taxa fica com a
  conversão de ritmo (Detalhado: Som dentro do app).
- A linha do som recebe o som da placa a cada transferência e devolve a ela o
  som das saídas, sem nunca esperar por outra linha (Detalhado: Linhas de
  execução).
- O ciclo do som é o da placa e tem tamanho fixo enquanto ela está aberta
  (Arquitetônico: Caminho do som; Detalhado: Linhas de execução).
- Enquanto o app usa a placa direto, os outros sons do aparelho podem deixar de
  sair por ela, e esse acesso pede cuidado com a segurança (Arquitetônico:
  Leitor da placa).
- O envio automático do som dos apps para a placa, feito pelo Android, pode
  atrapalhar o uso direto e se desliga nas opções do desenvolvedor
  (Especificação: Condições de uso).
- O aparelho pode não dar energia bastante para a placa; nesse caso, um hub USB
  com fonte própria fica entre os dois (Especificação: Condições de uso).

## Dados

- As descrições da placa: o nome, as entradas, as saídas, os formatos e as
  taxas (R-08). Os números das entradas e das saídas são os que a cena usa em
  `entradas_da_placa` e `saidas_da_placa`, no
  [esquema da cena](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md#esquema-da-cena>).
- O estado da ligação: placa presente ou ausente (ADR 0002).
- O bloco YAML desses dados, de onde nascem os esquemas de `schemas/`, é parte
  da tarefa 3 do [tasks.md](<tasks.md#em-aberto>).

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 29-12-2026 | Criação inicial. | Começo do módulo leitor-da-placa |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
