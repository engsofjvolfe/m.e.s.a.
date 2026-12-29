# Conceito do módulo permissoes

| Campo | Valor |
|---|---|
| Documento | Conceito do módulo permissoes |
| Módulo | permissoes |
| Versão | 0.1.0 |
| Data | 29-12-2026 |

> O que o módulo permissoes tem de fazer: o papel dele, o que recebe e o que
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

O permissoes é a parte Permissões do
[projeto arquitetônico](<../../../docs/docs-VMODEL-visao-geral/4 - projeto-arquitetonico.md#permissões>).
Ele obtém, no próprio aparelho, sem root e sem computador, as permissões
especiais de que o microfone virtual e a captura precisam. Elas vêm do shell do
Android, pela depuração sem fio.

## Recebe e entrega

Como no [projeto detalhado](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md#módulos>):

| Recebe | Entrega |
|---|---|
| O código de pareamento da depuração sem fio | O processo do app com as permissões do shell |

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
| R-05 | Obtém as permissões especiais pelo shell, sem pedir em nenhum momento o acesso de superusuário. | Arquitetônico: permissões |
| R-06 | Cada arquivo de código do módulo começa com o aviso de direitos autorais e com o aviso de licença da GPL-3.0 ou posterior. | Arquitetônico: todas as partes |
| R-11 | Faz o pareamento da depuração sem fio, abre a sessão do shell e obtém as duas permissões especiais com o aparelho sozinho, sem computador. | Arquitetônico: permissões; Detalhado: Permissões |
| R-71 | Uma função que sai por falta de desempenho tem uma decisão registrada, com as medições no aparelho e as otimizações tentadas antes. | Arquitetônico: todas as partes |

## Condições do desenho

- As permissões são MODIFY_AUDIO_ROUTING e CAPTURE_AUDIO_OUTPUT (Especificação:
  Condições de uso; Detalhado: Permissões).
- Usa as mesmas peças do VirtuMic (Detalhado: Permissões):
  - o ADBeesh, para o pareamento: um serviço em primeiro plano mantém o app
    vivo, e quem usa abre a depuração sem fio e digita o código de 6 dígitos
    numa notificação; o pareamento fica guardado;
  - o Kadb, para abrir a sessão com o serviço de depuração, numa ligação dentro
    do próprio aparelho;
  - o Shellom, para elevar o processo principal à identidade do shell, pelo
    modo de testes de instrumentação do Android.
- A elevação vale para o processo principal do app inteiro (Detalhado: Um
  processo só).
- Só um app por vez pode ser elevado assim (Detalhado: Permissões).
- A depuração é a sem fio porque, com a placa na porta USB, a depuração pelo
  cabo não funciona (Especificação: Condições de uso).
- A interface mostra o estado da elevação, e o serviço abre a placa, a captura
  e a entrega só depois de ela ficar pronta (Detalhado: Permissões).

## Dados

- O estado da elevação: parada, elevando, pronta ou com erro (Detalhado:
  Permissões). Ele vai para a interface e para o serviço.
- O bloco YAML desse dado, de onde nascem os esquemas de `schemas/`, é parte da
  tarefa 2 do [tasks.md](<tasks.md#em-aberto>).

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 29-12-2026 | Criação inicial. | Começo do módulo permissoes |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
