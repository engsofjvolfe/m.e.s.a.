# Mapa das sessões do MVP

> O fluxo por que toda sessão do MVP passa, com os portões dele, e o que cada
> uma das 36 sessões tem de cumprir em cada passo desse fluxo, na ordem. O
> detalhe de cada sessão está no
> [TASKS.md](<../TASKS.md#ordem-das-sessões-do-mvp>) e no `tasks.md` de cada
> módulo.

## Índice

- [Como usar](#como-usar)
- [O fluxo de toda sessão](#o-fluxo-de-toda-sessão)
- [O que cada sessão cumpre no fluxo](#o-que-cada-sessão-cumpre-no-fluxo)
- [Provas: sessões 1 a 11](#provas-sessões-1-a-11)
- [Parte 1: sessões 12 a 27](#parte-1-sessões-12-a-27)
- [Partes 2, 3 e 4: sessões 28 a 36](#partes-2-3-e-4-sessões-28-a-36)
- [Onde o trabalho para](#onde-o-trabalho-para)
- [O que dá para adiantar](#o-que-dá-para-adiantar)

## Como usar

1. Achar a sessão da vez nos desenhos das partes. A ordem é a dos números, uma de
   cada vez.
2. Percorrer com ela o [fluxo de toda sessão](#o-fluxo-de-toda-sessão), do portão
   de entrada ao portão 8.
3. Em cada passo do fluxo, cumprir o que a caixa da sessão pede naquele passo.
4. Um portão só abre com a condição dele confirmada de verdade, nunca presumida.
   Se não abre, o trabalho volta para onde a seta manda, e nunca pula para a
   frente.
5. Fechado o portão 8, a sessão está feita, e a seguinte entra no mesmo fluxo.

Nas caixas vermelhas, nada segue sem a decisão de quem conduz o projeto. Se este
mapa diferir das regras de trabalho do projeto ou do que está escrito na tarefa,
valem elas. Seta pontilhada não avança: ou volta, ou para, ou só anota.

## O fluxo de toda sessão

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 560}}}%%
flowchart TD
  INI(["<b>A SESSÃO DA VEZ</b><br/>A seguinte pelo número ou, se ela travar,<br/>outra que já tenha a entrada cumprida"])
  GE[["<b>PORTÃO DE ENTRADA</b><br/>Todas as sessões de que ela depende estão feitas"]]
  P1["<b>PASSO 1 · PREPARAR</b><br/>Conferir que a pasta não está atrasada em relação a develop,<br/>criar a worktree da tarefa e fazer a leitura obrigatória"]
  G1[["<b>PORTÃO 1</b><br/>A worktree existe e é a pasta em uso,<br/>e a leitura foi feita por inteiro"]]

  subgraph PASSO2["PASSO 2 · FAZER, na ordem dos documentos"]
    RQ["<b>REQUISITO</b><br/>concept.md, que nunca se reescreve para bater com o código;<br/>nas sessões de sistema, o item no TASKS.md"]
    CF["<b>CONFERIR ANTES</b><br/>O código que já existe contra o requisito:<br/>analysis.md e findings.md"]
    CO["<b>CONSTRUIR</b><br/>architecture.md e, depois, schemas/"]
    FA["<b>FAZER</b><br/>O código, a prova ou a conferência"]
    PT["<b>CONFERIR OS TESTES</b><br/>Plantar um erro por rodada e desfazer logo depois;<br/>a lista sai das regras, nunca dos testes; o erro que não<br/>muda nada visível é anotado e não conta: analysis.md"]
    AC["<b>ACHADOS</b><br/>pitfalls.md e findings.md"]
    DE[/"<b>DECISÃO</b><br/>Uma ADR em decisions/ do módulo ou, quando vale<br/>para o sistema inteiro, em docs/decisions/"/]
    TK["<b>PENDÊNCIAS</b><br/>tasks.md do módulo ou, nas sessões de sistema,<br/>TASKS.md: o resolvido vira ponteiro"]
    HA["<b>PASSAGEM</b><br/>handoff.md, o último do módulo"]
    RA["<b>RAIZ</b><br/>modulos/README.md, com módulo novo; TASKS.md e HANDOFF.md,<br/>quando a lista de pendências ou o trabalho recente muda"]
    CH{"A checagem<br/>mecânica passa?"}
  end

  G2[["<b>PORTÃO 2</b><br/>Todo erro plantado que muda algo visível derrubou um teste<br/>e foi desfeito; todos os documentos foram percorridos até<br/>o fim, com os da raiz; e a checagem mecânica passa"]]
  P3["<b>PASSO 3 · TESTAR</b><br/>Fazer o teste da sessão de verdade e, nas que<br/>usam o aparelho, deixar o registro em docs/testes"]
  G3[["<b>PORTÃO 3</b><br/>A SAÍDA da sessão está cumprida e confirmada"]]
  PX{{"<b>PARADA</b><br/>Decidir se a função sai, com as medições<br/>e as otimizações tentadas (R-71)"}}
  P4["<b>PASSO 4 · COMMITAR</b><br/>Em português, título curto, corpo em tópicos,<br/>fatos e não narrativa"]
  G4[["<b>PORTÃO 4</b><br/>git status limpo, nenhum arquivo esquecido"]]
  P5{{"<b>PASSO 5 · PARADA</b><br/>Esperar a ordem de abrir o PR"}}
  PR["Push e PR da branch da tarefa para develop, nunca<br/>para main, com o que muda, por que e como testar"]
  G5[["<b>PORTÃO 5</b><br/>O PR está aberto, e o link existe"]]
  P6{{"<b>PASSO 6 · PARADA</b><br/>Esperar a revisão do PR"}}
  P7["<b>PASSO 7 · MERGEAR EM DEVELOP</b><br/>merge --no-ff e push; depois,<br/>git pull na pasta principal"]
  G7{"<b>PORTÃO 7</b><br/>Há decisão explícita de<br/>levar para a versão estável?"}
  MA["Merge de develop em main"]
  P8["<b>PASSO 8 · LIMPAR</b><br/>Parar os processos de fundo da worktree e removê-la"]
  G8[["<b>PORTÃO 8</b><br/>git worktree list sem sobra"]]
  FIM(["<b>Sessão feita</b><br/>Marcar no mapa e passar à seguinte"])

  INI --> GE
  GE --> P1
  P1 --> G1
  G1 --> RQ
  RQ -->|"construção, módulo sem código"| CO
  CO --> FA
  FA -->|"código do projeto"| PT
  PT --> AC
  AC --> TK
  PT -.->|"o erro passou sem teste falhar"| FA
  FA -->|"prova ou conferência"| AC
  RQ -->|"prova ou conferência"| FA
  RQ -->|"construção, módulo que já tem código"| CF --> CO
  CF -.->|"diferença achada"| TK
  RQ & CO & FA -.->|"escolha real"| DE
  DE -.->|"fonte da lista de erros"| PT
  DE -.-> TK
  TK --> HA
  HA --> RA
  RA --> CH
  CH -.->|"não"| TK
  CH -->|"sim"| G2
  G2 --> P3
  P3 --> G3
  G3 -->|"sim"| P4
  G3 -.->|"não"| FA
  G3 -.->|"uma função não coube no desempenho do aparelho"| PX
  PX -.->|"com a decisão tomada"| FA
  P4 --> G4
  G4 --> P5
  P5 --> PR
  PR --> G5
  G5 --> P6
  P6 -->|"aprovado, em texto"| P7
  P6 -.->|"falta algo"| FA
  P7 --> G7
  G7 -->|"não"| P8
  G7 -->|"sim"| MA
  MA --> P8
  P8 --> G8
  G8 --> FIM

  subgraph SEMPRE["VALE EM QUALQUER PASSO"]
    R1["<b>ANTES DE ESCREVER NUM ARQUIVO</b><br/>Estar na worktree da tarefa, nunca na pasta principal<br/>Ter lido o arquivo inteiro<br/>Documento já aprovado não muda: a mudança nasce como ADR<br/>Documento de trabalho fica fora do projeto e do git"]
    R2["<b>EM TODO DOCUMENTO</b><br/>Tom impessoal, menos no analysis.md; sem emojis<br/>Esquema de dado só com dado, sem narrativa<br/>Rodapé da licença gerado pela ferramenta, nunca à mão<br/>Versão nova só no que já tinha subido e mudou;<br/>o que nasce na tarefa fica na primeira versão"]
    R3["<b>ANTES DE REESCREVER O HISTÓRICO DO GIT</b><br/>Conferir log, reflog, branches e remoto<br/>develop e main nunca são reescritos, só recebem merge"]
    R1 ~~~ R2 ~~~ R3
  end

  classDef passo fill:#eceff1,stroke:#607d8b,color:#1c262b
  classDef portao fill:#ffffff,stroke:#222222,color:#111111,stroke-width:4px
  classDef parada fill:#c62828,stroke:#7f0000,color:#ffffff,stroke-width:4px
  classDef escolha fill:#ffe08a,stroke:#b07d00,color:#3a2900
  classDef sempre fill:#e6dcf5,stroke:#6a45a8,color:#24143f
  class P1,RQ,CF,CO,FA,PT,AC,TK,HA,RA,CH,P3,P4,PR,P7,MA,P8 passo
  class GE,G1,G2,G3,G4,G5,G7,G8 portao
  class P5,P6,PX parada
  class DE escolha
  class R1,R2,R3 sempre
```

## O que cada sessão cumpre no fluxo

Nos desenhos das partes, cada linha da caixa de uma sessão é um passo do fluxo:

| Linha da caixa | Onde se cumpre no fluxo | O que diz |
|---|---|---|
| Entrada | Portão de entrada | As sessões que precisam estar feitas |
| Requisito | Passo 2, requisito | O que a sessão atende e o que ela escreve no `concept.md` |
| Conferir antes | Passo 2, conferir antes | O código que o módulo já tem, das sessões anteriores |
| Construir | Passo 2, construir | O `architecture.md` e os `schemas/` que faltam |
| Fazer | Passo 2, fazer | O código, a prova ou a conferência |
| Decisão | Passo 2, decisão | A decisão que já se sabe que a sessão pede ou pode pedir |
| Testes | Passo 2, conferir os testes | A conferência dos testes com erros plantados, nas sessões que escrevem código do projeto |
| Registro | Passo 3 | O [registro de teste](<testes/README.md>), nas sessões que usam o aparelho |
| SAÍDA, na caixa de borda grossa | Portão 3 | O que tem de ser verdade para a sessão sair do teste |

- A linha que não aparece não se aplica àquela sessão.
- O resto do fluxo é igual para todas: a preparação, os achados, as pendências, a
  passagem, a raiz, a checagem, o commit, o PR, a aprovação, o merge e a limpeza.
- Uma escolha real que apareça no meio do trabalho também vira decisão, mesmo sem
  a linha na caixa.
- As sessões "sistema" não são de um módulo: seguem o
  [TASKS.md](<../TASKS.md#do-sistema>) da raiz e as
  [decisões do sistema](<decisions/README.md>).
- As cores: azul, prova; cinza, construção; roxo, conferência; vermelho, parada;
  verde, sessão feita. A feita se marca na última linha de cada desenho, a de
  `feita`.

## Provas: sessões 1 a 11

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 560}}}%%
flowchart TD
  S1["<b>1 · O app mínimo de teste</b><br/>sistema<br/><b>Entrada:</b> nada<br/><b>Requisito:</b> o item da sessão no TASKS.md<br/><b>Fazer:</b> um app pequeno, fora do projeto, que lê a placa<br/>pelo USB e entrega o som num microfone virtual<br/><b>Registro:</b> em docs/testes"]
  G1[["<b>SAÍDA DA 1</b><br/>Num aparelho sem root, o som das duas entradas<br/>da placa chega a um programa que grava"]]
  S2["<b>2 · Apps de verdade recebem o som</b><br/>entrega, tarefa 1<br/><b>Entrada:</b> 1<br/><b>Requisito:</b> R-02<br/><b>Fazer:</b> em cada app de chamada e de transmissão, falar<br/>e tocar um instrumento, gravando os dois lados<br/><b>Registro:</b> em docs/testes"]
  G2[["<b>SAÍDA DA 2</b><br/>O registro diz, para cada app, se o som chegou<br/>ao outro lado e o que mudou nele"]]
  P2{{"<b>PARADA</b><br/>O trabalho para, e o que entra<br/>no MVP é decidido de novo"}}
  S3["<b>3 · Tocar som na saída da placa</b><br/>leitor-da-placa, tarefa 1<br/><b>Entrada:</b> 1<br/><b>Requisito:</b> R-01, R-13<br/><b>Fazer:</b> tocar um tom na saída da placa<br/>enquanto a entrada continua sendo lida<br/><b>Registro:</b> em docs/testes"]
  G3[["<b>SAÍDA DA 3</b><br/>O tom toca no fone por 10 minutos, sem corte,<br/>com o som da entrada chegando ao mesmo tempo"]]
  S4["<b>4 · A voz da chamada no fone da placa</b><br/>captura, tarefa 1<br/><b>Entrada:</b> 1, 3<br/><b>Requisito:</b> R-15<br/><b>Fazer:</b> numa chamada, levar a voz do outro lado ao fone,<br/>pelos dois caminhos, na ordem da tarefa<br/><b>Decisão:</b> se valer um caminho diferente do da especificação<br/><b>Registro:</b> em docs/testes"]
  G4[["<b>SAÍDA DA 4</b><br/>O registro diz, para cada app e versão do Android,<br/>por qual caminho a voz chegou, ou que não chegou"]]
  S5["<b>5 · Uma hora de gravação</b><br/>conversao-de-ritmo, tarefa 1<br/><b>Entrada:</b> 1<br/><b>Requisito:</b> R-73<br/><b>Fazer:</b> gravar uma hora, sem e com a conversão,<br/>e comparar o que saiu com o que foi gravado<br/><b>Registro:</b> em docs/testes"]
  G5[["<b>SAÍDA DA 5</b><br/>O registro traz, sem e com a conversão, os trechos que<br/>faltam, o atraso no começo e no fim e o quanto um ritmo<br/>se afasta do outro"]]
  S6["<b>6 · Escolher uma peça livre por efeito</b><br/>efeitos, tarefa 1<br/><b>Entrada:</b> nada<br/><b>Requisito:</b> R-06, R-10<br/><b>Fazer:</b> comparar as peças de cada efeito: licença, Android,<br/>tempo real, atraso e ajustes<br/><b>Decisão:</b> sempre, a peça de cada efeito"]
  G6[["<b>SAÍDA DA 6</b><br/>Cada efeito tem uma peça com decisão registrada,<br/>ou a decisão que mostra que não há peça pronta"]]
  S7["<b>7 · As peças rodando ao vivo</b><br/>efeitos, tarefa 2<br/><b>Entrada:</b> 1, 3, 6<br/><b>Requisito:</b> R-72<br/><b>Fazer:</b> pôr as peças entre a entrada da placa e o fone<br/>e ouvir cada uma com voz e com instrumento<br/><b>Registro:</b> em docs/testes"]
  G7[["<b>SAÍDA DA 7</b><br/>Com todas as peças ligadas, o atraso no fone é de até<br/>20 ms, e o registro diz se houve corte em 10 minutos"]]
  S8["<b>8 · A música de outro app</b><br/>captura, tarefa 2<br/><b>Entrada:</b> 1, 3<br/><b>Requisito:</b> R-15<br/><b>Fazer:</b> copiar o som de apps de música e tentar calar<br/>a caixa do aparelho sem calar a cópia<br/><b>Registro:</b> em docs/testes"]
  G8[["<b>SAÍDA DA 8</b><br/>O registro diz quais apps deixam copiar<br/>e se a música toca só no fone da placa"]]
  S9["<b>9 · A placa que desliga</b><br/>leitor-da-placa, tarefa 2<br/><b>Entrada:</b> 1<br/><b>Requisito:</b> ADR 0002<br/><b>Fazer:</b> tirar e recolocar a placa durante uma gravação,<br/>com e sem o aparelho carregando<br/><b>Registro:</b> em docs/testes"]
  G9[["<b>SAÍDA DA 9</b><br/>O registro diz em quanto tempo a perda e a volta são<br/>percebidas e se a placa abre de novo sem nenhum toque"]]
  S10["<b>10 · As permissões só com o aparelho</b><br/>permissoes, tarefa 1<br/><b>Entrada:</b> 1<br/><b>Requisito:</b> R-05, R-11<br/><b>Fazer:</b> obter as permissões sem computador e repetir sem<br/>Wi-Fi, com ele caindo, com a tela apagada e após reiniciar<br/><b>Decisão:</b> se a depuração pedir uma rede Wi-Fi ligada<br/><b>Registro:</b> em docs/testes"]
  G10[["<b>SAÍDA DA 10</b><br/>O registro diz, para cada situação, se as permissões são<br/>obtidas, se continuam valendo e o que se faz de novo"]]
  S11["<b>11 · Rever o que entra no MVP</b><br/>sistema<br/><b>Entrada:</b> 2 a 10<br/><b>Requisito:</b> a ADR 0001 e as tarefas<br/><b>Fazer:</b> conferir as duas contra os registros das provas<br/><b>Decisão:</b> uma nova para o que mudar no MVP"]
  G11[["<b>SAÍDA DA 11</b><br/>Cada prova tem resultado registrado, e o que muda<br/>no MVP tem decisão nova e tarefas acertadas"]]
  P11{{"<b>PARADA PRINCIPAL</b><br/>Aprovar a construção"}}
  F1["Segue para a sessão 12"]

  S1 --> G1
  G1 -.->|"não"| S1
  G1 -->|"passou"| S2
  S2 --> G2
  G2 -.->|"não"| S2
  G2 -->|"nenhum app recebeu"| P2
  G2 -->|"passou"| S3
  S3 --> G3
  G3 -.->|"não"| S3
  G3 -->|"passou"| S4
  S4 --> G4
  G4 -.->|"não"| S4
  G4 -->|"passou"| S5
  S5 --> G5
  G5 -.->|"não"| S5
  G5 -->|"passou"| S6
  S6 --> G6
  G6 -.->|"não"| S6
  G6 -->|"passou"| S7
  S7 --> G7
  G7 -.->|"não"| S7
  G7 -.->|"passa de 20 ms: trocar a peça"| S6
  G7 -->|"passou"| S8
  S8 --> G8
  G8 -.->|"não"| S8
  G8 -->|"passou"| S9
  S9 --> G9
  G9 -.->|"não"| S9
  G9 -->|"passou"| S10
  S10 --> G10
  G10 -.->|"não"| S10
  G10 -->|"passou"| S11
  S11 --> G11
  G11 -.->|"não"| S11
  G11 -->|"passou"| P11
  P11 -.->|"falta acertar"| S11
  P11 -->|"aprovada"| F1

  classDef prova fill:#d6e8fa,stroke:#2f6fad,color:#10273d
  classDef portao fill:#ffffff,stroke:#222222,color:#111111,stroke-width:4px
  classDef parada fill:#c62828,stroke:#7f0000,color:#ffffff,stroke-width:4px
  classDef feita fill:#2e7d32,stroke:#1b5e20,color:#ffffff
  class S1,S2,S3,S4,S5,S6,S7,S8,S9,S10,S11 prova
  class G1,G2,G3,G4,G5,G6,G7,G8,G9,G10,G11 portao
  class P2,P11 parada

  %% Sessões feitas: tirar os dois sinais de % da linha de baixo e trocar os números
  %% class S1,S2 feita
```

## Parte 1: sessões 12 a 27

O som passa e se regula. Começa só com a construção aprovada, depois da 11.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 560}}}%%
flowchart TD
  S12["<b>12 · Os dados do motor</b><br/>motor, tarefa 1<br/><b>Entrada:</b> 11<br/><b>Requisito:</b> o bloco de dados no concept.md, a partir do<br/>esquema da cena e das mensagens da interface"]
  G12[["<b>SAÍDA DA 12</b><br/>Cada campo da cena e das mensagens está no bloco<br/>de dados, com o mesmo nome, tipo e valores"]]
  S13["<b>13 · A arquitetura e os esquemas</b><br/>motor, tarefa 2<br/><b>Entrada:</b> 12<br/><b>Requisito:</b> R-70, R-72, que mandam no desenho de dentro<br/><b>Construir:</b> architecture.md e schemas/"]
  G13[["<b>SAÍDA DA 13</b><br/>Cada requisito do motor no MVP tem a parte que o cumpre;<br/>os esquemas aceitam a cena do MVP e recusam campo a mais"]]
  S14["<b>14 · A estrutura do app e as permissões</b><br/>sistema e permissoes, tarefa 2<br/><b>Entrada:</b> 10, 11, 13<br/><b>Requisito:</b> R-05, R-11, e o bloco de dados no concept.md<br/><b>Construir:</b> architecture.md e schemas/<br/><b>Fazer:</b> o projeto que compila o app; depois, o pareamento,<br/>a sessão do shell e a elevação<br/><b>Testes:</b> conferidos com erros plantados<br/><b>Registro:</b> em docs/testes"]
  G14[["<b>SAÍDA DA 14</b><br/>O app compila, instala e obtém as duas permissões,<br/>sem root e sem computador, mostrando cada passo e erro"]]
  S15["<b>15 · Seguir rodando com outro app à frente</b><br/>servico, tarefa 1<br/><b>Entrada:</b> 11, 14<br/><b>Requisito:</b> R-03, R-12, ADR 0002, e o bloco de dados<br/>no concept.md<br/><b>Construir:</b> architecture.md e schemas/<br/><b>Fazer:</b> o serviço em primeiro plano, o ligar e o desligar<br/>da mesa e o ponto em que cada parte se abre<br/><b>Testes:</b> conferidos com erros plantados<br/><b>Registro:</b> em docs/testes"]
  G15[["<b>SAÍDA DA 15</b><br/>A mesa só liga com as permissões prontas, segue por uma<br/>hora com outro app à frente e com a tela apagada, e<br/>desligá-la encerra o serviço"]]
  S16["<b>16 · Descobrir e ler a placa</b><br/>leitor-da-placa, tarefa 3<br/><b>Entrada:</b> 11, 14, 15<br/><b>Requisito:</b> R-01, R-03, R-07, R-08, R-14, R-72, R-73,<br/>e o bloco de dados no concept.md<br/><b>Construir:</b> architecture.md e schemas/<br/><b>Fazer:</b> ler as descrições e as entradas da placa,<br/>nas duas edições do padrão<br/><b>Testes:</b> conferidos com erros plantados<br/><b>Registro:</b> em docs/testes"]
  G16[["<b>SAÍDA DA 16</b><br/>O app mostra os dados da placa como ela os descreve,<br/>e cada entrada chega separada, com outro app gravando"]]
  S17["<b>17 · Tocar nas saídas e voltar depois de desligar</b><br/>leitor-da-placa, tarefa 4<br/><b>Entrada:</b> 3, 9, 16<br/><b>Requisito:</b> R-01, R-13, R-72, ADR 0002<br/><b>Conferir antes:</b> o código da 16<br/><b>Fazer:</b> tocar nas saídas da placa e avisar o servico<br/>da perda e da volta dela<br/><b>Testes:</b> conferidos com erros plantados<br/><b>Registro:</b> em docs/testes"]
  G17[["<b>SAÍDA DA 17</b><br/>O som sai no fone e, com a placa tirada e recolocada,<br/>a leitura e a reprodução voltam sem nenhum toque"]]
  S18["<b>18 · Acertar o ritmo entre a placa e o aparelho</b><br/>conversao-de-ritmo, tarefa 2<br/><b>Entrada:</b> 5, 11, 16<br/><b>Requisito:</b> R-69, R-73, e o bloco de dados no concept.md<br/><b>Construir:</b> architecture.md e schemas/<br/><b>Fazer:</b> a conversão da mistura dos apps, com a razão<br/>corrigida pelo nível da fila<br/><b>Testes:</b> conferidos com erros plantados<br/><b>Registro:</b> em docs/testes"]
  G18[["<b>SAÍDA DA 18</b><br/>No app mínimo de teste, uma hora de gravação sem corte<br/>e com o mesmo atraso no começo e no fim, a 48 kHz"]]
  S19["<b>19 · Os canais</b><br/>motor, tarefa 3<br/><b>Entrada:</b> 13, 16<br/><b>Requisito:</b> R-04, R-16, R-37, R-70, R-72 e parte do R-36<br/><b>Fazer:</b> a entrada de cada canal, o ganho, a passagem<br/>pelos efeitos, o fader, o pan e o mudo<br/><b>Testes:</b> conferidos com erros plantados<br/><b>Registro:</b> em docs/testes"]
  G19[["<b>SAÍDA DA 19</b><br/>O ganho muda o nível na mesma quantidade, o pan leva o som<br/>de um lado ao outro, e o mudo devolve o nível de antes"]]
  S20["<b>20 · As misturas e a saída final</b><br/>motor, tarefa 4<br/><b>Entrada:</b> 17, 19<br/><b>Requisito:</b> R-55, R-70 e parte do R-45 e do R-50<br/><b>Conferir antes:</b> o código da 19<br/><b>Fazer:</b> a mistura dos apps, a do fone e o master<br/><b>Testes:</b> conferidos com erros plantados<br/><b>Registro:</b> em docs/testes"]
  G20[["<b>SAÍDA DA 20</b><br/>Uma mistura não muda a outra, o fone toca o que vai<br/>para os apps, e o som não satura dentro da mesa"]]
  S21["<b>21 · Entregar a todos os apps</b><br/>entrega, tarefa 2<br/><b>Entrada:</b> 2, 14, 15, 18, 20<br/><b>Requisito:</b> R-02, R-69, R-70, ADR 0002, e o bloco<br/>de dados no concept.md<br/><b>Construir:</b> architecture.md e schemas/<br/><b>Fazer:</b> o microfone virtual, com a mistura dos apps<br/><b>Testes:</b> conferidos com erros plantados<br/><b>Registro:</b> em docs/testes"]
  G21[["<b>SAÍDA DA 21</b><br/>Três apps gravam o som da mesa, com os dois lados separados;<br/>sem som, a gravação não para; e uma hora passa sem corte"]]
  S22["<b>22 · Carregar, ligar e desligar efeitos</b><br/>efeitos, tarefa 3<br/><b>Entrada:</b> 6, 7, 11, 19<br/><b>Requisito:</b> R-06, R-10, R-29, R-72, e o bloco de dados<br/>no concept.md<br/><b>Construir:</b> architecture.md e schemas/<br/><b>Fazer:</b> carregar uma peça de cada formato, rodar, ligar,<br/>desligar e informar o atraso ao motor<br/><b>Testes:</b> conferidos com erros plantados<br/><b>Registro:</b> em docs/testes"]
  G22[["<b>SAÍDA DA 22</b><br/>Desligado, o efeito não muda o som; trocar uma peça não<br/>causa corte; e cada peça tem a licença registrada"]]
  S23["<b>23 · Os efeitos de cada canal</b><br/>efeitos, tarefa 4<br/><b>Entrada:</b> 20, 22<br/><b>Requisito:</b> R-18, R-19, R-21, R-23, R-26, R-27<br/>e parte do R-50<br/><b>Conferir antes:</b> o código da 22<br/><b>Fazer:</b> o filtro de graves, o gate e o expansor,<br/>o compressor, o limitador e o equalizador<br/><b>Testes:</b> conferidos com erros plantados<br/><b>Registro:</b> em docs/testes"]
  G23[["<b>SAÍDA DA 23</b><br/>Cada efeito passa na conferência da especificação,<br/>e a saída final não passa do máximo do limitador"]]
  S24["<b>24 · Níveis e avisos</b><br/>medidores, tarefa 1<br/><b>Entrada:</b> 11, 19, 20<br/><b>Requisito:</b> R-52, R-56, e o bloco de dados no concept.md<br/><b>Construir:</b> architecture.md e schemas/<br/><b>Fazer:</b> o nível de cada canal, mistura e saída,<br/>e os três avisos do microfone<br/><b>Testes:</b> conferidos com erros plantados<br/><b>Registro:</b> em docs/testes"]
  G24[["<b>SAÍDA DA 24</b><br/>Um tom de nível conhecido é medido com o mesmo nível,<br/>e baixo demais, saturando e mudo geram o aviso na hora"]]
  S25["<b>25 · A mesa na tela do próprio aparelho</b><br/>interface, tarefa 1<br/><b>Entrada:</b> 11, 13, 14, 15, 17, 20, 21, 23, 24<br/><b>Requisito:</b> R-06, R-12, R-56, R-60, ADR 0002, e o bloco<br/>de dados no concept.md<br/><b>Construir:</b> architecture.md e schemas/<br/><b>Fazer:</b> a página da mesa, a ligação com o motor<br/>e as proteções que valem no próprio aparelho<br/><b>Testes:</b> conferidos com erros plantados<br/><b>Registro:</b> em docs/testes"]
  G25[["<b>SAÍDA DA 25</b><br/>Os canais e os avisos aparecem, cada ajuste muda na hora<br/>o som do app que grava, e a página não abre de fora"]]
  S26["<b>26 · Guardar e recuperar as regulagens</b><br/>arquivos, tarefa 1<br/><b>Entrada:</b> 11, 13, 19, 20, 22, 23, 25<br/><b>Requisito:</b> R-58, e o bloco de dados no concept.md<br/><b>Construir:</b> architecture.md e schemas/<br/><b>Fazer:</b> guardar e chamar a cena, abrir com o último ajuste<br/>e trazer um ponto de partida para voz e um para instrumento<br/><b>Testes:</b> conferidos com erros plantados<br/><b>Registro:</b> em docs/testes"]
  G26[["<b>SAÍDA DA 26</b><br/>Um toque devolve todos os ajustes, mudar um depois não<br/>muda a cena, e a mesa reabre com o último ajuste"]]
  S27["<b>27 · CONFERIR A PARTE 1 INTEIRA</b><br/>sistema<br/><b>Entrada:</b> 12 a 26<br/><b>Requisito:</b> o item da sessão no TASKS.md, com o R-72<br/><b>Fazer:</b> usar a mesa numa chamada, com voz e com<br/>instrumento, regulando o som no aparelho<br/><b>Registro:</b> em docs/testes"]
  G27[["<b>SAÍDA DA 27</b><br/>Uma chamada de uma hora sem cortes, ajustes na hora,<br/>atraso no fone de até 20 ms, e a placa volta sozinha"]]
  F2["Segue para a sessão 28"]

  S12 --> G12
  G12 -.->|"não"| S12
  G12 -->|"passou"| S13
  S13 --> G13
  G13 -.->|"não"| S13
  G13 -->|"passou"| S14
  S14 --> G14
  G14 -.->|"não"| S14
  G14 -->|"passou"| S15
  S15 --> G15
  G15 -.->|"não"| S15
  G15 -->|"passou"| S16
  S16 --> G16
  G16 -.->|"não"| S16
  G16 -->|"passou"| S17
  S17 --> G17
  G17 -.->|"não"| S17
  G17 -->|"passou"| S18
  S18 --> G18
  G18 -.->|"não"| S18
  G18 -->|"passou"| S19
  S19 --> G19
  G19 -.->|"não"| S19
  G19 -->|"passou"| S20
  S20 --> G20
  G20 -.->|"não"| S20
  G20 -->|"passou"| S21
  S21 --> G21
  G21 -.->|"não"| S21
  G21 -->|"passou"| S22
  S22 --> G22
  G22 -.->|"não"| S22
  G22 -->|"passou"| S23
  S23 --> G23
  G23 -.->|"não"| S23
  G23 -->|"passou"| S24
  S24 --> G24
  G24 -.->|"não"| S24
  G24 -->|"passou"| S25
  S25 --> G25
  G25 -.->|"não"| S25
  G25 -->|"passou"| S26
  S26 --> G26
  G26 -.->|"não"| S26
  G26 -->|"passou"| S27
  S27 --> G27
  G27 -.->|"não"| S27
  G27 -->|"passou"| F2

  classDef obra fill:#eceff1,stroke:#607d8b,color:#1c262b
  classDef confere fill:#e6dcf5,stroke:#6a45a8,color:#24143f,stroke-width:3px
  classDef portao fill:#ffffff,stroke:#222222,color:#111111,stroke-width:4px
  classDef feita fill:#2e7d32,stroke:#1b5e20,color:#ffffff
  class S12,S13,S14,S15,S16,S17,S18,S19,S20,S21,S22,S23,S24,S25,S26 obra
  class S27 confere
  class G12,G13,G14,G15,G16,G17,G18,G19,G20,G21,G22,G23,G24,G25,G26,G27 portao

  %% Sessões feitas: tirar os dois sinais de % da linha de baixo e trocar os números
  %% class S12,S13 feita
```

## Partes 2, 3 e 4: sessões 28 a 36

O ambiente, os outros sons e o outro aparelho. Começa só depois da saída da 27.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 560}}}%%
flowchart TD
  subgraph PARTE2["Parte 2: o ambiente"]
    S28["<b>28 · O envio ao reverb e os sons juntos no tempo</b><br/>motor, tarefa 5<br/><b>Entrada:</b> 20, 22, 27<br/><b>Requisito:</b> R-49 e parte do R-43<br/><b>Conferir antes:</b> o código da 19 e da 20<br/><b>Fazer:</b> um envio por canal e o alinhamento dos caminhos<br/>pelo atraso que cada efeito informa<br/><b>Testes:</b> conferidos com erros plantados<br/><b>Registro:</b> em docs/testes"]
    G28[["<b>SAÍDA DA 28</b><br/>O envio muda só o som que chega ao barramento, e o mesmo<br/>som em dois canais toca junto, mesmo com um efeito que atrasa"]]
    S29["<b>29 · Tirar o barulho constante</b><br/>efeitos, tarefa 5<br/><b>Entrada:</b> 22, 28<br/><b>Requisito:</b> R-20<br/><b>Conferir antes:</b> o código da 22 e da 23<br/><b>Fazer:</b> a supressão de ruído em cada canal,<br/>com intensidade ajustável<br/><b>Testes:</b> conferidos com erros plantados<br/><b>Registro:</b> em docs/testes"]
    G29[["<b>SAÍDA DA 29</b><br/>O ruído abaixa na intensidade escolhida, e a voz<br/>e o instrumento continuam juntos no tempo"]]
    S30["<b>30 · Reverb</b><br/>efeitos, tarefa 6<br/><b>Entrada:</b> 22, 28<br/><b>Requisito:</b> R-32<br/><b>Conferir antes:</b> o código da 22, da 23 e da 29<br/><b>Fazer:</b> o reverb num barramento de efeitos, com o tamanho<br/>da sala e os filtros de graves e de agudos<br/><b>Testes:</b> conferidos com erros plantados<br/><b>Registro:</b> em docs/testes"]
    G30[["<b>SAÍDA DA 30</b><br/>O reverb recebe mais de um canal, o tamanho da sala<br/>muda o som, e os filtros agem só no som do reverb"]]
    S31["<b>31 · CONFERIR A PARTE 2 INTEIRA</b><br/>sistema<br/><b>Entrada:</b> 28 a 30<br/><b>Requisito:</b> o item da sessão no TASKS.md<br/><b>Fazer:</b> repetir a conferência da 27 com a supressão<br/>de ruído e o reverb ligados<br/><b>Registro:</b> em docs/testes"]
    G31[["<b>SAÍDA DA 31</b><br/>Tudo o que passou na 27 continua passando,<br/>também o atraso no fone"]]
  end
  subgraph PARTE3["Parte 3: os outros sons"]
    S32["<b>32 · A voz da chamada e a música na mesa</b><br/>captura, tarefa 3<br/><b>Entrada:</b> 4, 8, 11, 18, 27<br/><b>Requisito:</b> R-15, e o bloco de dados no concept.md<br/><b>Construir:</b> architecture.md e schemas/<br/><b>Fazer:</b> a captura da voz que chega e a da música,<br/>cada uma entregue ao motor num canal próprio<br/><b>Testes:</b> conferidos com erros plantados<br/><b>Registro:</b> em docs/testes"]
    G32[["<b>SAÍDA DA 32</b><br/>A voz do outro lado e a música chegam em canais próprios,<br/>e a cópia só começa com a autorização de quem usa"]]
    S33["<b>33 · A voz da chamada só no fone</b><br/>motor, tarefa 6<br/><b>Entrada:</b> 20, 32<br/><b>Requisito:</b> R-46<br/><b>Conferir antes:</b> o código da 19, da 20 e da 28<br/><b>Fazer:</b> o canal da voz, que vai só para o fone, e o da<br/>música, que vai para o fone e para os apps<br/><b>Testes:</b> conferidos com erros plantados<br/><b>Registro:</b> em docs/testes"]
    G33[["<b>SAÍDA DA 33</b><br/>A voz do outro lado toca no fone e não volta<br/>para quem falou, que ouve a música"]]
    S34["<b>34 · CONFERIR A PARTE 3 INTEIRA</b><br/>sistema<br/><b>Entrada:</b> 32, 33<br/><b>Requisito:</b> o item da sessão no TASKS.md<br/><b>Fazer:</b> uma chamada com a voz do outro lado no fone<br/>e com música de fundo de outro app<br/><b>Registro:</b> em docs/testes"]
    G34[["<b>SAÍDA DA 34</b><br/>Os dois lados se ouvem por uma hora, sem cortes<br/>e sem eco, e a música chega aos dois"]]
  end
  subgraph PARTE4["Parte 4: o outro aparelho"]
    S35["<b>35 · A mesa em outro aparelho</b><br/>interface, tarefa 2<br/><b>Entrada:</b> 25, 27<br/><b>Requisito:</b> R-12<br/><b>Conferir antes:</b> o código da 25<br/><b>Fazer:</b> a operação pela rede local, com o TLS, o código<br/>da primeira ligação e a conferência da origem<br/><b>Testes:</b> conferidos com erros plantados<br/><b>Registro:</b> em docs/testes"]
    G35[["<b>SAÍDA DA 35</b><br/>Um ajuste feito num lado aparece no outro, e um navegador<br/>sem o código ou uma página de outra origem é recusado"]]
    S36["<b>36 · A CONFERÊNCIA FINAL DO MVP</b><br/>sistema<br/><b>Entrada:</b> 27, 31, 34, 35<br/><b>Requisito:</b> cada um dos que entram no MVP, pela ADR 0001<br/><b>Fazer:</b> conferir todos pela especificação e gravar do outro<br/>lado o mesmo trecho, com e sem a mesa<br/><b>Registro:</b> em docs/testes"]
    G36[["<b>SAÍDA DA 36</b><br/>Uma chamada de uma hora sem cortes, e o som claramente<br/>melhor com a mesa para quem ouve sem saber qual é qual"]]
  end
  P36{{"<b>PARADA FINAL</b><br/>Levar develop para main,<br/>como versão estável"}}

  S28 --> G28
  G28 -.->|"não"| S28
  G28 -->|"passou"| S29
  S29 --> G29
  G29 -.->|"não"| S29
  G29 -->|"passou"| S30
  S30 --> G30
  G30 -.->|"não"| S30
  G30 -->|"passou"| S31
  S31 --> G31
  G31 -.->|"não"| S31
  G31 -->|"passou"| S32
  S32 --> G32
  G32 -.->|"não"| S32
  G32 -->|"passou"| S33
  S33 --> G33
  G33 -.->|"não"| S33
  G33 -->|"passou"| S34
  S34 --> G34
  G34 -.->|"não"| S34
  G34 -->|"passou"| S35
  S35 --> G35
  G35 -.->|"não"| S35
  G35 -->|"passou"| S36
  S36 --> G36
  G36 -.->|"não"| S36
  G36 -->|"passou"| P36

  classDef obra fill:#eceff1,stroke:#607d8b,color:#1c262b
  classDef confere fill:#e6dcf5,stroke:#6a45a8,color:#24143f,stroke-width:3px
  classDef portao fill:#ffffff,stroke:#222222,color:#111111,stroke-width:4px
  classDef parada fill:#c62828,stroke:#7f0000,color:#ffffff,stroke-width:4px
  classDef feita fill:#2e7d32,stroke:#1b5e20,color:#ffffff
  class S28,S29,S30,S32,S33,S35 obra
  class S31,S34,S36 confere
  class G28,G29,G30,G31,G32,G33,G34,G35,G36 portao
  class P36 parada

  %% Sessões feitas: tirar os dois sinais de % da linha de baixo e trocar os números
  %% class S28,S29 feita
```

## Onde o trabalho para

| Onde | Quando | O que se decide | Origem |
|---|---|---|---|
| Nos passos 5 e 6 de cada sessão | Sempre | A abertura do PR e, depois, o merge em `develop` | Regras de trabalho do projeto |
| Depois da 2 | Se nenhum app receber o som | O que entra no MVP, de novo | [entrega](<../modulos/entrega/docs/tasks.md#em-aberto>), tarefa 1 |
| Na 4 | Se a voz chegar por um caminho diferente do da especificação | Se esse caminho vale | [captura](<../modulos/captura/docs/tasks.md#em-aberto>), tarefa 1 |
| Na 6 | Sempre | A peça de cada efeito | [efeitos](<../modulos/efeitos/docs/tasks.md#em-aberto>), tarefa 1 |
| Na 10 | Se as permissões pedirem uma rede Wi-Fi ligada | O Wi-Fi nas condições de uso | [permissoes](<../modulos/permissoes/docs/tasks.md#em-aberto>), tarefa 1 |
| Depois da 11 | Sempre | A aprovação da construção e, se a voz da chamada não chegou na 4, o que fica no MVP | [TASKS.md](<../TASKS.md#do-sistema>), sessão 11 |
| Depois da 36 | Sempre | Se o MVP vira a versão estável, na branch `main` | Regras de trabalho do projeto |
| Em qualquer sessão | Se uma função não couber no desempenho do aparelho | Se ela sai, com as medições e as otimizações tentadas | [R-71](<docs-VMODEL-visao-geral/2 - requisitos-conceito-geral.md#entrega-desempenho-e-qualidade>) |

## O que dá para adiantar

A ordem é a dos números. Quando uma sessão trava, estas podem passar à frente,
porque já têm feitas todas as sessões de que dependem:

| Momento | O que pode andar |
|---|---|
| No começo | A 1 e a 6, que não dependem de nada |
| Depois da 1 | A 2, a 3, a 5, a 9 e a 10, com a 2 primeiro, porque ela pode parar o trabalho |
| Depois da 3 | A 4 e a 8; e a 7, com a 6 feita |
| Da 11 à 16 | Uma de cada vez, em fila |
| Depois da 16 | A 17, a 18 e a 19 |
| Depois da 19 | A 22, mesmo sem a 20 |
| Depois da 20 | A 24; a 21, com a 18 feita; e a 23, com a 22 feita |
| Da 25 à 27 | Uma de cada vez, em fila |
| Depois da 27 | As partes 2, 3 e 4, que começam na 28, na 32 e na 35 |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../LICENSE>).*
