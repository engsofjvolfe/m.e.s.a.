# Decisões do módulo <módulo>

| Campo | Valor |
|---|---|
| Documento | Decisões do módulo <módulo> |
| Módulo | <módulo> |
| Versão | 0.1.0 |
| Data | 28-12-2026 |

> Modelo do índice das decisões registradas (ADR) de um módulo, na pasta
> `decisions/`, e a forma de cada decisão. Uma decisão registra uma escolha
> real entre alternativas, feita em qualquer passo do trabalho no módulo. Num
> módulo, o que está entre `<` e `>` dá lugar ao que é dele.

## Índice

- [Decisões](#decisões)
- [Forma de cada decisão](#forma-de-cada-decisão)
- [Controle de versão](#controle-de-versão)

## Decisões

| Número | Decisão | Status |
|---|---|---|
| <NNNN> | <o título da decisão, com o link para o arquivo dela> | <o Status dela> |

## Forma de cada decisão

- Um arquivo por decisão, com o nome `NNNN-titulo-curto.md`, numerado em
  sequência a partir de `0001`.
- No topo, o título e a tabela "Campo | Valor" com o documento e a data, sem
  versão: o histórico de uma decisão é o Status dela.
- Depois, nesta ordem: o resumo, o Status, o Contexto, a Decisão, as
  Consequências e as Fontes.
- O Contexto traz o problema, as alternativas reais e o que pesou entre elas.
- Uma decisão aceita não se reescreve para rever a escolha: a escolha que muda
  ganha uma decisão nova, e a antiga diz, no Status, qual a substitui.

```markdown
# NNNN — <título>

| Campo | Valor |
|---|---|
| Documento | ADR NNNN |
| Data | DD-MM-AAAA |

<o resumo da decisão, em linguagem simples>

## Status

<Aceita em DD-MM-AAAA, ou Substituída pela ADR NNNN em DD-MM-AAAA>

## Contexto

<o problema, as alternativas reais e o que pesou entre elas>

## Decisão

<o que se escolheu>

## Consequências

<o que a escolha traz>

## Fontes

| Sigla | Fonte |
|---|---|
| <SIGLA> | <o título e o endereço da fonte> |
```

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 28-12-2026 | Criação inicial. | Criação do modelo dos módulos |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
