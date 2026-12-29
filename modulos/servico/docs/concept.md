# Conceito do módulo servico

| Campo | Valor |
|---|---|
| Documento | Conceito do módulo servico |
| Módulo | servico |
| Versão | 0.1.0 |
| Data | 29-12-2026 |

> O que o módulo servico tem de fazer: o papel dele, o que recebe e o que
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

O servico é a parte Serviço do app do
[projeto arquitetônico](<../../../docs/docs-VMODEL-visao-geral/4 - projeto-arquitetonico.md#serviço-do-app>).
Ele mantém o app rodando com outro app à frente e abre, na hora certa, a placa,
a captura e a entrega. Quando a placa desliga, ele segue rodando e a abre de
novo quando ela volta.

## Recebe e entrega

Como no [projeto detalhado](<../../../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md#módulos>):

| Recebe | Entrega |
|---|---|
| O pedido de ligar e de desligar a mesa | O app rodando com outro app à frente; a placa, a captura e a entrega abertas |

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
| R-03 | Mantém o app rodando quando outro app grava com a tela à frente, para o som da placa continuar chegando à mesa; a leitura da placa fica com o leitor. | Arquitetônico: serviço do app e leitor da placa |
| R-06 | Cada arquivo de código do módulo começa com o aviso de direitos autorais e com o aviso de licença da GPL-3.0 ou posterior. | Arquitetônico: todas as partes |
| R-12 | Mantém a mesa rodando sem a tela dela aberta, para o app da chamada ou da transmissão ficar à frente. | Arquitetônico: serviço do app e interface |
| R-71 | Uma função que sai por falta de desempenho tem uma decisão registrada, com as medições no aparelho e as otimizações tentadas antes. | Arquitetônico: todas as partes |
| ADR 0002 | Continua rodando sem a placa e a abre de novo, sozinho, quando ela volta. | [ADR 0002](<../../../docs/decisions/0002-a-placa-que-desliga-durante-o-uso.md>) |

## Condições do desenho

- É um serviço em primeiro plano, que segue rodando com outro app à frente
  (Arquitetônico: Serviço do app).
- Desde o Android 14, declara os tipos do que usa (Arquitetônico: Serviço do
  app):
  - o de aparelho ligado, para a placa USB;
  - o de projeção de mídia, para a cópia do som de outros apps, que pede a
    autorização de quem usa;
  - o de microfone, para gravar com outro app à frente.
- Abre a placa, a captura e a entrega só depois que as permissões estão prontas
  (Arquitetônico: Caminho do controle; Detalhado: Permissões).
- Roda no processo principal do app, o mesmo do motor e da entrega (Detalhado:
  Um processo só).
- Falar com o Android fica fora da linha do som (Detalhado: Linhas de
  execução).

## Dados

- O estado da mesa: ligada ou desligada, e o que está aberto: a placa, a
  captura e a entrega. Ele vai para a interface.
- O bloco YAML desses dados, de onde nascem os esquemas de `schemas/`, é parte
  da tarefa 1 do [tasks.md](<tasks.md#em-aberto>).

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 29-12-2026 | Criação inicial. | Começo do módulo servico |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
