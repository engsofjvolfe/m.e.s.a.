# Arquitetura do módulo <módulo>

| Campo | Valor |
|---|---|
| Documento | Arquitetura do módulo <módulo> |
| Módulo | <módulo> |
| Versão | 0.1.0 |
| Data | 28-12-2026 |

> Modelo do `architecture.md` de um módulo: como construir o que o
> `concept.md` pede, quando o requisito sozinho não basta para construir. Ele
> parte do `concept.md`, e a implementação parte dele e dos `schemas/`, nunca
> o contrário. Num módulo, o que está entre `<` e `>` dá lugar ao que é dele.

## Índice

- [Partes](#partes)
- [Como as partes se ligam](#como-as-partes-se-ligam)
- [Peças prontas](#peças-prontas)
- [Requisitos por parte](#requisitos-por-parte)
- [Fontes](#fontes)
- [Controle de versão](#controle-de-versão)

## Partes

| Parte | O que faz |
|---|---|
| <uma parte de dentro do módulo> | <o que ela faz> |

## Como as partes se ligam

<o caminho dos dados entre as partes e entre o módulo e os outros módulos>

## Peças prontas

<cada peça livre que o módulo usa; a escolha entre peças diferentes tem a decisão registrada em `decisions/`>

| Peça | Para quê | Licença | Fonte |
|---|---|---|---|
| <peça> | <o que ela faz no módulo> | <licença> | <SIGLA> |

## Requisitos por parte

| Requisitos | Parte |
|---|---|
| <R-NN> | <parte> |

## Fontes

| Sigla | Fonte |
|---|---|
| <SIGLA> | <o título e o endereço da fonte> |

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 28-12-2026 | Criação inicial. | Criação do modelo dos módulos |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
