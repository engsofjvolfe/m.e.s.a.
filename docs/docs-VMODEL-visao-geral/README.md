# Visão geral do sistema

| Campo | Valor |
|---|---|
| Documento | Visão geral do sistema |
| Versão | 0.1.0 |
| Data | 28-12-2026 |

> O índice dos cinco documentos da visão geral do sistema e a regra que os
> protege: o que cada um responde, como eles se ligam e como nasce uma mudança
> depois que eles são aprovados.

## Índice

- [Os documentos](#os-documentos)
- [Como se ligam](#como-se-ligam)
- [Regra de imutabilidade](#regra-de-imutabilidade)
- [Controle de versão](#controle-de-versão)

## Os documentos

| Ordem | Documento | O que responde |
|---|---|---|
| 1 | [Conceito geral](<1 - documento-de-conceito-geral.md>) | O que o sistema é, que problema resolve e dentro de que limites |
| 2 | [Requisitos](<2 - requisitos-conceito-geral.md>) | O que o sistema tem de fazer, item por item, e de onde veio cada item |
| 3 | [Especificação](<3 - especificacao-conceito-geral.md>) | Como cada requisito se confere: o que se faz e o que tem de acontecer |
| 4 | [Projeto arquitetônico](<4 - projeto-arquitetonico.md>) | Em que partes o sistema se divide, de que peças livres cada uma parte e como elas se ligam |
| 5 | [Projeto detalhado](<5 - projeto-detalhado.md>) | Como cada parte é feita por dentro: os módulos, o processo, os formatos, a ligação da interface, o som pela rede e o esquema da cena |

## Como se ligam

- Cada documento parte do anterior e nunca o contradiz nem vai além dele.
- Os documentos de cada módulo, em [modulos/](<../../modulos/README.md>),
  partem destes cinco.

## Regra de imutabilidade

- Um documento desta visão geral, depois de aprovado, não muda.
- O que precisar mudar depois nasce como uma decisão registrada (ADR), que diz
  o que muda, por quê e o que fica valendo. A decisão que vale para o sistema
  inteiro fica na pasta de decisões do sistema, `docs/decisions/`; a que vale
  só para um módulo fica na pasta `decisions/` do módulo.
- Os documentos dos módulos seguem a decisão; estes cinco ficam como foram
  aprovados.

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 28-12-2026 | Criação inicial. | Criação da visão geral do sistema |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../LICENSE>).*
