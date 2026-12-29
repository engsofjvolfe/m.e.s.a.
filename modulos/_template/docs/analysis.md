# Análise do módulo <módulo>

| Campo | Valor |
|---|---|
| Documento | Análise do módulo <módulo> |
| Módulo | <módulo> |
| Versão | 0.2.0 |
| Data | 29-12-2026 |

> Modelo do `analysis.md` de um módulo: como se conferiu se o código do módulo
> cumpre o `concept.md`, com o que se leu, o que se conferiu e o raciocínio, e
> se os testes dele percebem os erros plantados de propósito. Existe só quando o
> módulo já tem código, e é o único documento em que narrar o processo da
> investigação é o próprio propósito. Cada divergência achada vai para o
> `findings.md`. Num módulo, o que está entre `<` e `>` dá lugar ao que é dele.

## Índice

- [Conferências](#conferências)
- [Erros plantados](#erros-plantados)
- [Controle de versão](#controle-de-versão)

## Conferências

### <DD-MM-AAAA>: <o que se conferiu>

- **Lido:** <os arquivos de código e os documentos lidos, inteiros>
- **Como se conferiu:** <a leitura, o teste ou a medida, e o raciocínio>
- **Resultado:** <o que cumpre o requisito e o que não cumpre, com o ponteiro para cada divergência no `findings.md`>

## Erros plantados

<a lista dos erros mais prováveis de cada regra, tirada das regras escritas e nunca dos testes; cada erro é plantado sozinho, numa rodada, e desfeito logo depois; um erro que muda algo visível e não derruba nenhum teste pede um teste melhor, e a rodada se repete>

| Regra | Erro plantado | O que muda de visível | Teste que falhou |
|---|---|---|---|
| <a regra, com o documento de onde veio> | <o que se mudou no código> | <o que passa a dar errado, ou "nada"> | <o teste que falhou, ou "não conta", quando nada visível muda> |

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 28-12-2026 | Criação inicial. | Criação do modelo dos módulos |
| 0.2.0 | 29-12-2026 | Seção dos erros plantados, que confere os testes. | Regra dos testes conferidos com erros plantados |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../../LICENSE>).*
