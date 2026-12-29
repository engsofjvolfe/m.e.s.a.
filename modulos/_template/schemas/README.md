# Esquemas do módulo <módulo>

| Campo | Valor |
|---|---|
| Documento | Esquemas do módulo <módulo> |
| Módulo | <módulo> |
| Versão | 0.1.0 |
| Data | 28-12-2026 |

> Modelo do índice dos esquemas de dados de um módulo, na pasta `schemas/`.
> Cada esquema nasce do bloco YAML do `concept.md`, nunca o contrário, e
> carrega só dado: sem campo de descrição (`description`), sem exemplo e sem
> explicação. O que cada campo é, por que existe e a que requisito atende fica
> no texto do `concept.md`, em volta do bloco. Num módulo, o que está entre `<`
> e `>` dá lugar ao que é dele.

## Índice

- [Esquemas](#esquemas)
- [Controle de versão](#controle-de-versão)

## Esquemas

| Arquivo | Dado | Origem |
|---|---|---|
| `<nome>.schema.json` | <o dado que o esquema descreve> | [Dados do concept.md](<../docs/concept.md#dados>) |

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 28-12-2026 | Criação inicial. | Criação do modelo dos módulos |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
