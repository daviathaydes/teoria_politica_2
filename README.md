# Teoria Política II — Fichamentos

Fichamentos das leituras da disciplina **Teoria Política 2** do Instituto de Estudos Sociais e Políticos (IESP-UERJ), 2º semestre de 2026, ministrada pelos professores Fabiano Santos e Ulysses Ferraz.

O material está organizado como um livro em [Quarto](https://quarto.org/): um fichamento por texto da bibliografia, seguido de uma **revisão geral** do curso e de um conjunto de **questões de revisão** com respostas.

> 📖 **Versão navegável:** https://daviathaydes.github.io/teoria_politica_2/ <!-- ative o GitHub Pages (branch main, pasta /docs) para este link funcionar -->

## Sobre a disciplina

Segundo a ementa, o curso mostra como o objeto da ciência política hoje canônica, institucionalista e empírica, foi se constituindo na interseção entre as revoluções da virada do século XVIII para o XIX e a filosofia política anterior, de Maquiavel e Hobbes em diante. A revolução industrial e a democracia representativa, vista como modelo de governo capaz de estabilizar a ordem, recebem atenção especial.

As cinco questões centrais do curso:

1. O mecanismo do voto, associado à regra da maioria, como origem e fonte de legitimidade do governo;
2. A relação entre o voto, a regra da maioria e a racionalidade humana;
3. A sociedade industrial, as classes operárias e a nova concepção do papel do governo;
4. A engenharia constitucional como solução para a estabilidade do governo e para a ação coletiva;
5. Os fundamentos ontológicos e epistemológicos da ciência política positiva e empírica.

## Conteúdo

A numeração das "aulas" no livro começa na primeira aula com leituras. Por isso, a **Aula 1 do livro corresponde à Aula 2 da ementa**, e assim por diante.

| Livro | Ementa | Tema | Textos fichados |
|---|---|---|---|
| Aula 1 | Aula 2 | O voto e o princípio da maioria (parte 1) | Condorcet; Grofman & Feld |
| Aula 2 | Aula 3 | O voto e o princípio da maioria (parte 2) | Black; Riker |
| Aula 3 | Aula 4 | Facções, tirania da maioria e delegação | *O Federalista* (n. 10, 51, 78); Lupia & McCubbins |
| Aula 4 | Aula 5 | Direitos humanos e a crítica conservadora | Paine, *Rights of Man*; Burke; Paine, *Agrarian Justice* |
| Aula 5 | Aula 6 | Sociedade industrial e bem-estar coletivo | Hardin; Hume; Pareto |
| Aula 6 | Aula 7.1 | Classes sociais (parte 1) | Marx, *18 Brumário*; Kautsky |
| Aula 7 | Aula 7.2 | Classes sociais (parte 2) | Bernstein; J. S. Mill, *Chapters on Socialism*; Przeworski |
| Aula 8 | Aula 8 | Engenharia constitucional (parte 1) | Bagehot; Cox |
| Aula 9 | Aula 9 | Engenharia constitucional (parte 2) | Landemore; J. S. Mill, *On Liberty* e *Considerations* |
| Aula 10 | Aula 10 | Decadência da democracia liberal e partidos | Michels; Mosca; Schumpeter |
| Aula 11 | Aula 11 | Racionalidade democrática e poliarquia | Downs; Dahl, *Preface*; Dahl, *Polyarchy* |
| Aula 12 | Aula 12 | Ação coletiva | Olson, *Logic of Collective Action*; Olson, *Rise and Decline of Nations* |

Ficaram sem fichamento próprio três leituras da ementa: Marx, "The Chartists" (Aula 7.1); James Mill, "Government" e "The Ballot" (Aula 8); e Buchanan & Tullock, *The Calculus of Consent* (Aula 12).

Além dos fichamentos:

- [`revisao.qmd`](revisao.qmd): revisão geral, organizada pelos blocos temáticos do curso e fechada com as cinco questões centrais;
- [`questoes.qmd`](questoes.qmd): dez questões de revisão com respostas (paradoxo do voto, eleitor mediano, segredo eficiente, lei de ferro das oligarquias, poliarquia, lógica da ação coletiva etc.).

## Estrutura do repositório

```
├── _quarto.yml        # configuração do livro (capítulos, tema, layout)
├── index.qmd          # prefácio
├── notes/             # fichamentos: NN_aulaX.qmd
├── revisao.qmd        # revisão geral
├── questoes.qmd       # questões de revisão
├── theme-dark.scss    # ajustes do tema escuro
└── docs/              # site renderizado (HTML), servido pelo GitHub Pages
```

## Como renderizar

É preciso ter o [Quarto](https://quarto.org/docs/get-started/) instalado. O RStudio já vem com uma cópia dele (no Linux, em `/usr/lib/rstudio/resources/app/bin/quarto/bin/quarto`), e o botão **Render** do RStudio usa essa cópia.

```bash
quarto render
```

O site é gerado em `docs/`. Para visualizar localmente com recarga automática:

```bash
quarto preview
```

## Aviso

Estes são fichamentos pessoais de estudo e não substituem a leitura dos textos originais. Os direitos das obras fichadas pertencem a seus autores e editoras. Correções e sugestões são bem-vindas via *issues*.
