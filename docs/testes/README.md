# Testes

> Com o que o sistema foi testado e o registro de cada teste. É o único lugar
> do projeto em que aparecem nomes de aparelhos, placas, fones, adaptadores e
> apps usados em teste. O sistema vale para qualquer aparelho Android e
> qualquer placa de áudio USB padrão, nas
> [condições de uso](<../docs-VMODEL-visao-geral/3 - especificacao-conceito-geral.md#condições-de-uso>):
> o que falta aqui não foi testado, e isso não quer dizer que não funciona.

## Índice

- [Testado com](#testado-com)
- [Registros](#registros)
- [Como se registra um teste](#como-se-registra-um-teste)

## Testado com

"A testar" é o que está à disposição e ainda não tem registro. O modelo exato e
a versão do Android entram na lista com o primeiro teste.

### Aparelhos

| Aparelho | Android | Situação |
|---|---|---|
| Samsung Galaxy Tab S9 Ultra (SM-X910) | 16, One UI 8.5 | [Caminho do som](<27-12-2026-caminho-do-som.md>) |
| Samsung Galaxy S21 FE | - | A testar |
| Samsung Galaxy A51 | - | A testar |

### Placas

| Placa | Edição do padrão de áudio USB | Entradas | Situação |
|---|---|---|---|
| M-Audio MobilePre | 1 | 2 | [Caminho do som](<27-12-2026-caminho-do-som.md>), só a entrada de som |

### Fones e adaptadores

| Item | Como se liga | Situação |
|---|---|---|
| Fone Soundcore Q30 | Com fio, na saída P10 da placa | A testar |
| Adaptador com USB-A, USB-C e HDMI | Entre o aparelho e a placa, carregando durante o uso | A testar |

### Apps

| App | Situação |
|---|---|
| Gravador e Câmera do aparelho | [Caminho do som](<27-12-2026-caminho-do-som.md>), sem microfone virtual |
| WhatsApp | A testar |
| Tandem | A testar |
| Telegram | A testar |
| YouTube | A testar |

## Registros

| Data | Registro | O que se testou |
|---|---|---|
| 27-12-2026 | [Caminho do som](<27-12-2026-caminho-do-som.md>) | Se o som da placa chega, sem root, a um programa que grava |

## Como se registra um teste

- Um arquivo por teste, com a data e o assunto no nome:
  `DD-MM-AAAA-assunto.md`.
- O registro diz com o que se testou, o que estava ligado, como se testou, o
  que foi conferido em arquivo ou medido, o que é só relato e o que o teste não
  mostra.
- O tom é impessoal: diz se o teste foi manual ou por programa, e não quem o
  fez.
- Um registro não muda depois de feito: um teste novo ganha um registro novo, e
  esta lista passa a apontar para ele.
- A escolha deste lugar está na
  [ADR 0003](<../decisions/0003-o-lugar-dos-registros-de-teste.md>).

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../LICENSE>).*
