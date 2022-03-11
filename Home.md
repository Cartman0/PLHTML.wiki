Welcome to the PLHTML wiki!

# Practical Logic HTML

## Introduction

This is a project thinking to deal HTML more logically with natural language(English, Japanese, emoji, Elvish, or etc.., may even be a mixture of them).

Any suggestions or comments are [welcome](https://github.com/Cartman0/PLHTML/discussions)!✍🙆

## Goals of this project

### small goal1: automatically drawing argument diagrams with "logic tag" like html

### small goal2: automatically drawing argument's skeleton diagrams

## Tools that may help visualize logics

- [PGF/TikZ](https://github.com/pgf-tikz/pgf): tex package. input:`.tex`
  - PGF is a TeX macro package for generating graphics. it can also draw Venn diagrams and Euler diagrams.
- [Graphviz](https://graphviz.org/)[[repo](https://gitlab.com/graphviz/graphviz)]: C. input:`.dot` output: [svg,etc](https://graphviz.org/docs/outputs/)
  - can select [layout styles](http://www.graphviz.org/docs/layouts/) 
    - [dot.c](https://gitlab.com/graphviz/graphviz/-/blob/main/cmd/dot/dot.c)
  - [hpcc-js-wasm/graphviz.wasm](https://github.com/hpcc-systems/hpcc-js-wasm/): wasm(js), [CDN](https://cdn.jsdelivr.net/npm/@hpcc-js/wasm/dist/index.min.js)
    - [example html code](https://github.com/hpcc-systems/hpcc-js-wasm/blob/trunk/helloworld.html)
    - [building env](https://github.com/hpcc-systems/hpcc-js-wasm/blob/trunk/docker/ubuntu-dev.dockerfile) 
    - [cmake for emscripten](https://github.com/hpcc-systems/hpcc-js-wasm/blob/trunk/cpp/graphviz/graphvizlib/CMakeLists.txt) -> `.js` -> tsc `.js` -> `.es6`
  - [Viz.js](https://github.com/mdaines/viz.js): js, end of update in 2018(v2.1.2)?
- [D3.js](https://d3js.org/)[[repo](https://github.com/d3/d3)]: [v7](https://github.com/d3/d3/releases/tag/v7.0.0) in 2021 June, [CDN](https://d3js.org/d3.v7.min.js), for interactive chart, input:`.js`, output: `.svg`
- [NetworkX](https://networkx.org/): Python package for network analysis, input: `.py`, output: `.dot` by `write_dot` func

## Basics of Practical logic

### Logical argument 論証

fig: https://github.com/Cartman0/PLHTML/blob/main/wiki/img/mermaid/fig_naive_argument.md

<details>
<summary>mermaid code:</summary>

```
graph TD;
    P["premise（前提・根拠）"]-- "derivation（導出）" -->C["conclusion（帰結・結論）"];
```
</details>

There are mainly 3 types in argument structures:

- (a) single argument （単純論証）
- (b) linked argument （結合論証）
- (c) convergent argument （合流論証）

<cite>[Iyad Rahwan, "Mass argumentation and the Semantic Web", 2008, Fig3.Common basic argument structures.](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3199381)</cite>

⚠️ There is also a "divergent argument", but it is omitted. Because we can think that there are multiple single argument. 

#### Single argument （単純論証）

example of sentences:

- *Because* A, B.
- B. *Because* A.
- A, *so* B.
- *If* A, *then* B.

#### Linked argument （結合論証）

#### Convergent argument （合流論証）


### Derivation 導出

There are mainly 2 types in derivation:

- presumption （推測）
- deduction （演繹）

### Indirect argument （間接論証）

- direct argument（直接論証）: arguments that premises derives **directly** a conclusion.
- indirect argument （間接論証）: arguments that making some assumption, thinking the conclusion derived from it, then concluding the acceptance or rejection of it.

#### Logical argument including assumption 仮定を含む論証

Logical arguments including assumption are very similar to proof by contradiction.
But we are not limited it to a mathematical proof by contradiction here.

##### Examples

###### Example1: G「No problem.」
 
> ![one scene of dragon ball z](https://github.com/Cartman0/PLHTML/blob/main/wiki/img/e.g.dragonball/dragonballz_vol24_ch279.PNG?raw=true)
>
> - B「Mom and dad will be killed!」
> - G「(No problem.) The Dragon Balls'll bring them back to life.」
>
> <cite>Akira Toriyama, "Dragon Ball Z, Vol. 24: Hercule to the Rescue (English Edition)", chapter279, VIZ Media: SHONEN JUMP, ASIN: ‎B00FDZETKO</cite>
>
> ⚠️ Goku's quote with round brackets has been omitted in English edition, perhaps due to character number per 1 frame. 

First, we number each sentence.

- (1)Mom and dad will be killed.
- (2)No problem.
- (3)The Dragon Balls'll bring them back to life.

(3) includs the meaning to 'we use the Dragon ball.'.
I.e. (if we use the Dragon ball), 'the Dragon Balls'll bring them back to life.'.
We also number this sentence.

- (3)-1: We use the Dragon ball.
- (3)-2: The Dragon Balls'll bring them back to life.

Next, try to draw a argument diagram for this argument.

fig: https://github.com/Cartman0/PLHTML/blob/main/wiki/img/e.g.dragonball/argument_diagram.md

<details>
<summary>mermaid code:</summary>

```
graph TD
  A[/"Assuming that (1)'Mom and dad will be killed.'"\];
  B["(1)"];
  A-->B;
  C["(3)-1: 'We use the Dragon ball.'"];
  D["(3)-2: 'The Dragon Balls'll bring them back to life.'"];
  B-->C-->D;
  E[\"End of assumption"/];
  D-->E;
  F["(2)'No problem.'"];
  E-->F;
```

</details>

Even though Goku assumes (1), he concludes (2) from premise (3)-2.

### Counterarguments (反論)

Counterarguments are 2 type.

- To criticism 批判する
- To disagree 異論を唱える

## Argument diagrams is Network Graph?

we can think argument diagram like Network graph ?
For example:

- if the premise(`A`) in linked arguments (`A->B->C`) is invalid, `B` and `C` are also invalid.    
Then, if we think it like network graph, node A has cut (or cut edge A-> B), indegree of `B` changes 1 to 0, can node `B`?

## Reference

- [Shigeki Noya, "新版 論理トレーニング", (哲学教科書シリーズ), ISBN-13:978-4782802113, 2006](https://amzn.to/35B1Oec)
