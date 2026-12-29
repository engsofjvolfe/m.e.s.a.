# Conceito do módulo entrega

| Campo | Valor |
|---|---|
| Documento | Conceito do módulo entrega |
| Módulo | entrega |
| Versão | 0.1.0 |
| Data | 29-12-2026 |

> O que o módulo entrega tem de fazer: o papel dele, o que recebe e o que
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

A entrega é a parte Entrega ao microfone virtual do
[projeto arquitetônico](<../../../docs/docs-VMODEL-visao-geral/4 - projeto-arquitetonico.md#entrega-ao-microfone-virtual>).
Ela cria o microfone virtual e põe nele o som que saiu da mesa. Qualquer app
que grava recebe esse som como se fosse o microfone do aparelho.

## Recebe e entrega

Como no [projeto detalhado](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md#módulos>):

| Recebe | Entrega |
|---|---|
| A mistura dos apps | O som no microfone virtual, em PCM de 16 bits |

## Requisitos

- Os códigos `R-NN` são os do
  [documento de requisitos](<../../../docs/docs-VMODEL-visao-geral/2 - requisitos-conceito-geral.md>),
  onde está o texto completo de cada um; a conferência de cada um está na
  [especificação](<../../../docs/docs-VMODEL-visao-geral/3 - especificacao-conceito-geral.md>).
- Nas origens deste documento, "Arquitetônico" é o
  [projeto arquitetônico](<../../../docs/docs-VMODEL-visao-geral/4 - projeto-arquitetonico.md>)
  e "Detalhado" é o
  [projeto detalhado](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md>),
  cada um seguido da seção de onde vem o fato. Na origem de um requisito, o que
  vem depois de "Arquitetônico" são as partes que o cumprem, pela seção
  Requisitos por parte.

| Código | O que o módulo faz | Origem |
|---|---|---|
| R-02 | Põe o som tratado no lugar do microfone para todo app que grava, pela fonte de gravação comum, pela de chamada e pela de câmera. | Arquitetônico: entrega ao microfone virtual |
| R-06 | Cada arquivo de código do módulo começa com o aviso de direitos autorais e com o aviso de licença da GPL-3.0 ou posterior. | Arquitetônico: todas as partes |
| R-69 | Entrega em estéreo, a 48 kHz; o app que grava em mono recebe os dois lados juntos, pelo próprio Android. | Arquitetônico: conversão de ritmo e entrega ao microfone virtual |
| R-70 | Passa o som para PCM de 16 bits só na entrega, depois do limitador do master. | Arquitetônico: motor da mesa e entrega ao microfone virtual; Detalhado: Entrega |
| R-71 | Uma função que sai por falta de desempenho tem uma decisão registrada, com as medições no aparelho e as otimizações tentadas antes. | Arquitetônico: todas as partes |
| ADR 0002 | Mantém o microfone virtual criado e escreve silêncio quando não chega som do motor. | [ADR 0002](<../../../docs/decisions/0002-a-placa-que-desliga-durante-o-uso.md>) |

## Condições do desenho

- Usa a técnica do VirtuMic: o núcleo dele cria o microfone virtual e põe nele
  o som que o próprio app escreve (Arquitetônico: Entrega ao microfone
  virtual).
- O microfone é criado com o formato da entrega e com as fontes de gravação que
  ele substitui: a comum, a de chamada e a de câmera (Arquitetônico: Entrega ao
  microfone virtual).
- Precisa das permissões MODIFY_AUDIO_ROUTING e CAPTURE_AUDIO_OUTPUT
  (Arquitetônico: Entrega ao microfone virtual), que o módulo permissoes obtém.
- Roda no processo principal do app, junto com o motor, e o som passa de um
  para o outro pela memória (Detalhado: Um processo só).
- A linha da entrega lê a mistura dos apps, converte o ritmo e escreve no
  microfone virtual (Detalhado: Linhas de execução).
- Escreve em blocos do tamanho que o Android informa, ou múltiplos dele, sem
  valor fixo no código (Detalhado: Linhas de execução).

## Dados

- A saída do tipo `microfone-virtual`, na
  [saída da cena](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md#saída>).
- O estado do microfone virtual: criado ou não, e se chega som a ele.
- O bloco YAML desses dados, de onde nascem os esquemas de `schemas/`, é parte
  da tarefa 2 do [tasks.md](<tasks.md#em-aberto>).

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 29-12-2026 | Criação inicial. | Começo do módulo entrega |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
