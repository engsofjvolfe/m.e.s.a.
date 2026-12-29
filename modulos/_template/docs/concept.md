# Conceito do módulo <módulo>

| Campo | Valor |
|---|---|
| Documento | Conceito do módulo <módulo> |
| Módulo | <módulo> |
| Versão | 0.1.0 |
| Data | 28-12-2026 |

> Modelo do `concept.md` de um módulo: o que o módulo tem de fazer, os
> requisitos que ele cumpre e os dados dele. É o primeiro documento do módulo,
> os outros partem dele, e ele nunca se reescreve para bater com o código: a
> divergência vira pendência no `tasks.md`. Num módulo, o que está entre `<` e
> `>` dá lugar ao que é dele.

## Índice

- [Papel](#papel)
- [Recebe e entrega](#recebe-e-entrega)
- [Requisitos](#requisitos)
- [Condições do desenho](#condições-do-desenho)
- [Dados](#dados)
- [Fontes](#fontes)
- [Controle de versão](#controle-de-versão)

## Papel

<o que o módulo faz no sistema e de que parte do projeto arquitetônico ele é feito>

## Recebe e entrega

| Recebe | Entrega |
|---|---|
| <o que chega ao módulo> | <o que sai dele> |

## Requisitos

| Código | O que o módulo faz | Origem |
|---|---|---|
| <R-NN> | <a parte do requisito que cabe a este módulo> | <o documento e a seção de onde veio> |

## Condições do desenho

- <cada regra do projeto arquitetônico ou do projeto detalhado que vale para este módulo, com a seção de onde veio>

## Dados

<o que cada dado do módulo é, para que serve e a que requisito atende; o bloco abaixo carrega só o dado, e dele nascem os esquemas de `schemas/`>

```yaml
<objeto>:
  <campo>: <tipo>
```

## Fontes

<as fontes que o módulo cita além dos documentos da visão geral>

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
