# 0001 — O que entra no MVP

| Campo | Valor |
|---|---|
| Documento | ADR 0001 |
| Data | 29-12-2026 |

O MVP, a primeira versão que já serve a alguém, junta duas coisas: a conversa
funciona, com os dois lados se ouvindo, e o som sai bem regulado. Entram 41 dos
73 requisitos, 30 inteiros e 11 numa forma menor. Os outros 32 continuam no
projeto e ficam para depois.

## Status

Aceita em 29-12-2026.

## Contexto

O [documento de requisitos](<../docs-VMODEL-visao-geral/2 - requisitos-conceito-geral.md>)
tem 73 requisitos e não diz quais vêm primeiro. Construir todos antes da
primeira versão adia o momento em que o app serve a alguém, e escopo largo
demais é um erro já conhecido nas primeiras versões (MVP).

As alternativas:

1. **A mesa completa de uma vez.** Atende a tudo, mas só serve a alguém no fim.
2. **Só o caminho do som:** a placa chega aos apps, sem regulagem. É a menor,
   mas acrescenta pouco, porque o Android já manda sozinho a gravação e a
   reprodução dos apps para as placas que reconhece (AND-USB).
3. **O caminho do som com a regulagem:** menor que a primeira, e com o que a
   segunda não dá.

O que pesou, do que as pesquisas com pessoas mostram:

| Necessidade, por peso | Fontes |
|---|---|
| Ser ouvido e entendido | SKYPE; CHAMADAS |
| Perceber quem está do outro lado | MDX; AULAS-2; LONDRINA |
| Conseguir sem virar técnico nem gastar muito | MDX; LONDRINA; AULAS-2 |
| Que a ligação não caia nem trave | CHAMADAS; AULAS-2 |
| Soar bem, e não só ser entendido | VOZ; TESTEMUNHAS |
| Que o barulho do lugar não atrapalhe | MDX; LONDRINA; SKYPE |
| Saber e controlar como está soando | MDX-N; VOZ |

A regra da escolha vem dos estudos sobre primeiras versões: cada item mostra a
que necessidade serve (ESCOLHA; VERSOES); entra junto aquilo de que ele depende
(VERSOES; ESCOLHA); se faltar algo sem o qual a pessoa não consegue o que
queria, ainda não é um MVP; o incerto se prova primeiro; na dúvida, fica para
depois (MVP).

## Decisão

Vale a alternativa 3. O MVP faz as duas coisas, e uma não anula a outra:

1. **A conversa funciona:** quem usa é bem ouvido e ouve o outro lado, em
   chamadas e transmissões.
2. **O som fica bem regulado:** boa equalização e bom equilíbrio entre voz,
   instrumento e ambiente, com pequenos efeitos quando preciso.

São indispensáveis nele a música de fundo de outro app, a operação por outro
aparelho, o reverb e a supressão de ruído constante.

| Grupo | Requisitos |
|---|---|
| Entram inteiros (30) | R-01, R-02, R-03, R-05, R-06, R-08, R-10, R-11, R-12, R-13, R-14, R-16, R-18, R-19, R-20, R-21, R-23, R-26, R-27, R-29, R-37, R-46, R-49, R-55, R-56, R-69, R-70, R-71, R-72, R-73 |
| Entram numa forma menor (11) | R-04, R-07, R-15, R-32, R-36, R-43, R-45, R-50, R-52, R-58, R-60 |
| Ficam para depois e servem a uma necessidade (9) | R-22, R-28, R-38, R-51, R-53, R-54, R-65, R-67, R-68 |
| Ficam para depois, sem necessidade nas pesquisas (23) | R-09, R-17, R-24, R-25, R-30, R-31, R-33, R-34, R-35, R-39, R-40, R-41, R-42, R-44, R-47, R-48, R-57, R-59, R-61, R-62, R-63, R-64, R-66 |

A forma menor de cada um:

| Requisito | No MVP |
|---|---|
| R-04 | As funções desta decisão |
| R-07 | Feito para as duas edições do padrão de áudio USB e conferido com as placas e os aparelhos dos registros de teste |
| R-15 | A música de outro app e a voz que chega da chamada |
| R-32 | O reverb, sem o eco |
| R-36 | O fader, o pan e o mudo |
| R-43 | Um envio por canal, para o reverb |
| R-45 | Duas misturas: a dos apps e a do fone |
| R-50 | O fader e o limitador do master |
| R-52 | Os medidores de canais, misturas e saída, em decibéis e com as cores de aviso |
| R-58 | Guardar com nome, voltar ao último ajuste e ter pontos de partida para voz e para instrumento |
| R-60 | Os canais lado a lado, com um modo simples e um completo |

## Consequências

- Onze dos treze módulos entram; `rede` e `midi` ficam para depois.
- O R-43 e o R-49 não servem sozinhos a uma necessidade: entram porque o
  reverb depende do primeiro, e porque a supressão de ruído pode atrasar a voz
  em relação ao instrumento, o que o segundo acerta.
- Antes da construção vêm as provas do que é incerto, na ordem do
  [TASKS.md](<../../TASKS.md>). Um resultado que mude o que entra vira uma
  decisão nova.
- Perceber o público numa transmissão, a segunda necessidade em peso, é
  atendida só em parte, pela voz da chamada no fone. Nenhum requisito trata do
  resto, que fica para depois do MVP.
- A cena guarda todas as partes da mesa desde o começo, com as que ficam para
  depois vazias ou neutras.
- O MVP está pronto quando uma chamada de uma hora passa sem cortes, com os
  dois lados se ouvindo, e quando o mesmo trecho de voz com instrumento,
  gravado do outro lado com e sem a mesa, soa claramente melhor com ela para
  quem ouve sem saber qual é qual.

## Fontes

| Sigla | Fonte |
|---|---|
| AND-USB | [Android: áudio digital USB](https://source.android.com/docs/core/audio/usb) |
| SKYPE | [Gupchup e outros, 2017: problemas em mais de 700 mil chamadas](https://arxiv.org/abs/1805.00373) |
| CHAMADAS | [Vučić e outras, 2022: qualidade em chamadas pelo celular](https://doi.org/10.1007/s11042-022-14173-4) |
| MDX | [Haferkorn, Kavanagh e Leak, 2021: transmissões de música ao vivo](https://repository.mdx.ac.uk/item/89783) |
| MDX-N | [A mesma pesquisa, análise dos números](https://repository.mdx.ac.uk/item/895w6) |
| AULAS-2 | [Váradi e outros, 2024: aulas de música a distância](https://doi.org/10.1016/j.heliyon.2024.e35357) |
| LONDRINA | [Leme e outros, 2022: professores de música a distância](https://doi.org/10.14393/OUV-v18n2a2022-66191) |
| VOZ | [Walter-Terrill, Ongchoco e Scholl, 2025: o som do microfone e o julgamento de quem fala](https://doi.org/10.1073/pnas.2415254122) |
| TESTEMUNHAS | [Bild e outros, 2021: a qualidade do som e o peso do que se ouve](https://doi.org/10.1037/lhb0000466) |
| MVP | [Alonso e outros, 2023: como se define um MVP](https://doi.org/10.1016/j.infsof.2022.107144) |
| VERSOES | [Svahnberg e outros, 2010: a escolha do que entra em cada versão](https://www.cse.chalmers.se/~feldt/publications/svahnberg_2010_sysrev_relplanningmodels.html) |
| ESCOLHA | [Schoenmakers, Kusters e Trienekens, 2018: a escolha do que entra numa versão](https://doi.org/10.5220/0006836702130220) |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../../LICENSE>).*
