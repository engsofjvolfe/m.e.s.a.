# 0003 — O lugar dos registros de teste

| Campo | Valor |
|---|---|
| Documento | ADR 0003 |
| Data | 29-12-2026 |

Os aparelhos, as placas, os fones, os adaptadores e os apps usados nos testes
aparecem num lugar só, a pasta `docs/testes/`. Todos os outros documentos valem
para qualquer aparelho e qualquer placa, e apontam para lá quando precisam de
uma prova.

## Status

Aceita em 29-12-2026.

## Contexto

O sistema vale para aparelhos Android em geral e para qualquer placa de áudio
USB padrão, como diz o
[documento de conceito geral](<../docs-VMODEL-visao-geral/1 - documento-de-conceito-geral.md#limites>).
Mas todo teste roda num aparelho e numa placa de verdade, e um resultado sem
dizer com o que foi obtido não serve de prova. Os dois fatos pedem um lugar
próprio para o que tem nome e modelo.

As alternativas:

1. **Cada módulo guarda os próprios testes.** Ficam perto do código, mas os
   nomes se espalham por muitos documentos, e um teste que passa por vários
   módulos não tem dono.
2. **Guardar fora do projeto.** Os documentos ficam limpos, mas quem usa o
   projeto não vê com o que ele foi testado.
3. **Uma pasta só, dentro do projeto.** Os nomes ficam num lugar conhecido, e
   qualquer documento aponta para lá.

## Decisão

Vale a alternativa 3, em `docs/testes/`:

- o [README.md](<../testes/README.md>) da pasta tem a lista "Testado com" e o
  índice dos registros;
- cada teste tem um registro, num arquivo com a data e o assunto no nome,
  `DD-MM-AAAA-assunto.md`;
- o registro diz com o que se testou, o que estava ligado, como se testou e o
  que se viu, em tom impessoal, e separa o que foi conferido em arquivo do que
  é só relato;
- um registro não muda depois de feito: um teste novo ganha um registro novo.

## Consequências

- Fora de `docs/testes/`, nenhum documento cita o nome de um aparelho, de uma
  placa, de um fone, de um adaptador ou de um app usado em teste: diz "uma
  placa", "um app de chamada", com o link para o registro quando a prova
  importa.
- O `analysis.md` e o `findings.md` de um módulo contam o que se conferiu e o
  que se achou, e apontam para o registro.
- Um equipamento que falta na lista não quer dizer que não funciona, e sim que
  não foi testado.
- As gravações e os programas usados nos testes ficam fora do projeto.

## Fontes

Nenhuma fonte de fora: a escolha vem dos limites do documento de conceito
geral.

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../LICENSE>).*
