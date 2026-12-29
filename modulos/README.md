# Módulos

| Campo | Valor |
|---|---|
| Documento | Módulos |
| Versão | 0.2.0 |
| Data | 29-12-2026 |

> A lista dos módulos do sistema, com a parte do projeto arquitetônico de que
> cada um é feito, e o jeito de navegar pelos documentos de um módulo: o que
> cada um guarda, a ordem em que eles se escrevem e o porquê de cada passo.

## Índice

- [Os módulos](#os-módulos)
- [Como navegar](#como-navegar)
- [Módulo novo](#módulo-novo)
- [Controle de versão](#controle-de-versão)

## Os módulos

Os módulos são os do
[projeto detalhado](<../docs/docs-VMODEL-visao-geral/5 - projeto-detalhado.md#módulos>),
cada um com o mesmo nome e o mesmo papel. Um módulo entra nesta tabela quando o
trabalho nele começa.

| Módulo | Parte do projeto arquitetônico | O que faz |
|---|---|---|
| [servico](<servico/docs/concept.md>) | Serviço do app | Mantém o app rodando com outro app à frente |
| [permissoes](<permissoes/docs/concept.md>) | Permissões | Obtém as permissões especiais pelo shell, no próprio aparelho |
| [leitor-da-placa](<leitor-da-placa/docs/concept.md>) | Leitor da placa | Lê e toca a placa direto pelo USB |
| [captura](<captura/docs/concept.md>) | Captura | Recebe o som de outros apps e o da chamada |
| [conversao-de-ritmo](<conversao-de-ritmo/docs/concept.md>) | Conversão de ritmo | Passa o som entre o ritmo da placa e o do Android |
| [motor](<motor/docs/concept.md>) | Motor da mesa | Faz a mesa: canais, envios, barramentos, misturas, master, atrasos e gerador de tom |
| [efeitos](<efeitos/docs/concept.md>) | Anfitrião de efeitos | Carrega e roda os efeitos das peças livres |
| [medidores](<medidores/docs/concept.md>) | Medidores | Mede o nível, o volume percebido e a redução do compressor, e avisa |
| [entrega](<entrega/docs/concept.md>) | Entrega ao microfone virtual | Põe o som tratado no lugar do microfone, para todos os apps que gravam |
| [interface](<interface/docs/concept.md>) | Interface | Mostra a mesa e recebe os comandos, no aparelho e em outro aparelho da rede |
| [arquivos](<arquivos/docs/concept.md>) | Arquivos | Guarda cenas, sons dos botões, automação e gravações |

## Como navegar

Cada módulo tem a pasta `modulos/<módulo>/`, na forma do modelo,
[_template/](<_template/>):

| Lugar | O que guarda |
|---|---|
| `docs/concept.md` | O requisito do módulo: o papel, o que recebe e entrega, os requisitos que cumpre e os dados, num bloco YAML |
| `docs/architecture.md` | Como construir o módulo, quando o requisito sozinho não basta |
| `schemas/` | Os esquemas de dados, gerados do bloco YAML do `concept.md` |
| `docs/analysis.md` | Como se conferiu se o código cumpre o requisito e se os testes percebem os erros plantados |
| `docs/findings.md` | As divergências achadas na análise e os achados da implementação |
| `docs/pitfalls.md` | As armadilhas encontradas na implementação |
| `decisions/` | As decisões registradas (ADR), uma por escolha real entre alternativas |
| `docs/tasks.md` | As pendências do módulo |
| `docs/handoff.md` | Onde o trabalho no módulo parou e por onde continua |

A ordem, com o porquê de cada passo:

1. **`concept.md`, sempre o primeiro.** Tudo se confere contra o requisito, por
   isso ele vem antes e nunca se reescreve para bater com um código que já
   existe: a divergência vira pendência no `tasks.md`, e quem muda é o código.
2. **`architecture.md`, quando preciso.** Separa o que fazer, que é o
   requisito, de como fazer, para o jeito de construir poder mudar sem mexer no
   requisito.
3. **`schemas/`.** Os esquemas nascem do bloco YAML do `concept.md`, e nunca o
   contrário, para o mesmo dado não ficar escrito de dois jeitos. Cada esquema
   carrega só dado.
4. **Implementação.** Parte do `architecture.md` e dos `schemas/`, nunca o
   contrário, para o código poder ser conferido contra eles.
5. **Testes conferidos com erros plantados.** Um teste que nunca falha não prova
   nada. Antes de um teste valer, os erros mais prováveis de cada regra, tirados
   das regras escritas e nunca dos testes, são plantados no código, um por
   rodada, e desfeitos logo depois. Todo erro que muda algo visível tem de
   derrubar pelo menos um teste; se não derruba, o teste melhora, e a rodada se
   repete. O que se plantou e o que falhou fica no `analysis.md`, também o erro
   que não muda nada visível, que não conta.
6. **Módulo que já tem código.** O `analysis.md` registra como se conferiu se o
   código cumpre o requisito, e o `findings.md`, as divergências achadas.
7. **Durante a implementação.** A armadilha vai para o `pitfalls.md`, e o achado
   novo, para o `findings.md`, para ninguém cair de novo na mesma armadilha nem
   perder o que se aprendeu.
8. **Decisões, em qualquer passo.** Cada escolha real entre alternativas ganha
   uma decisão em `decisions/`. Uma pendência que envolveu essa escolha só vira
   resolvida depois da decisão registrada, para a escolha não se perder dentro
   de um item riscado.
9. **`tasks.md`.** Guarda o que está em aberto no módulo; o resolvido vira um
   ponteiro curto para a decisão ou para o documento onde ele se resolveu.
10. **`handoff.md`, sempre o último dentro do módulo,** para dizer o estado
    depois de todo o resto.
11. **Documentos gerais da raiz, depois do `handoff.md` do módulo:**
    - esta tabela, quando o módulo é novo;
    - o [TASKS.md](<../TASKS.md>) da raiz, quando a seção "Em aberto" de um
      `tasks.md` passa de vazia para não vazia, ou o contrário;
    - o [HANDOFF.md](<../HANDOFF.md>) da raiz, quando o trabalho do dia precisa
      ser conhecido, por cima, por quem abre uma sessão nova.

## Módulo novo

- A pasta `modulos/<módulo>/` nasce na forma de [_template/](<_template/>), e
  cada documento entra na ordem de [Como navegar](#como-navegar), quando o passo
  dele chega.
- Num documento que nasce do modelo, o que está entre `<` e `>` dá lugar ao que
  é do módulo, a descrição do topo passa a falar do módulo, e o documento
  começa na versão 0.1.0, com a data do dia.
- O módulo ganha uma linha na tabela de [Os módulos](#os-módulos).

## Controle de versão

| Versão | Data | Alteração | Origem da alteração |
|---|---|---|---|
| 0.1.0 | 28-12-2026 | Criação inicial. | Criação da estrutura de documentação |
| 0.2.0 | 29-12-2026 | Linhas dos dez módulos que começam com o MVP e o passo dos testes conferidos com erros plantados. | Definição do MVP |

<!-- rodape -->
---

*Este documento está sob a licença GPL-3.0 ou posterior: ver [LICENSE](<../LICENSE>).*
