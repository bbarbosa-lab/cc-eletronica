# 04 — Métodos: nós e malhas

## Por que existe

Série-paralelo não cobre circuito com fonte no meio da rede. Nodal e malha são o jeito sistemático de escrever KCL e KVL. EA513 chama isto de "equacionamento por métodos algébricos e matriciais". LOM3262 dedica um bloco inteiro. 6.002 ensina nodal como método default.

Você precisa fazer à mão. Simulador confirma. Print do LTspice sem KCL escrito não fecha o capítulo.

## Método dos nós (tensões nodais)

1. Escolha um nó de referência (GND). As incógnitas são as tensões dos outros nós em relação a ele.
2. Em cada nó não-referência, escreva KCL. Expresse cada corrente como \((v_a - v_b)/R\) ou pela fonte de corrente.
3. Fonte de tensão entre um nó e GND: aquele nó *deixa de ser incógnita* (\(v = V_s\)).
4. Fonte de tensão entre dois nós não-referência: supernó (KCL no conjunto + KVL da fonte).

Sistema \(G\mathbf{v} = \mathbf{i}\). No S0, duas ou três incógnitas bastam. Matriz de incidência formal da EA513 não é exigência deste perfil.

**Nós modificado** (MNA) entra como ideia: quando há fonte de tensão, a corrente dela vira incógnita extra. É o que o SPICE faz. Você não precisa implementar SPICE.

## Método das malhas (correntes de malha)

1. Atribua uma corrente a cada malha independente.
2. Escreva KVL em cada malha. Queda em resistor compartilhado usa a *diferença* das correntes.
3. Fonte de corrente na malha: aquela corrente deixa de ser incógnita, ou use supermalha.

Conveniente quando o circuito é planar e você quer correntes. Nodal costuma ganhar em circuitos com muitos nós aterrados (o caso da protoboard com GND comum).

## Qual usar

| Situação | Preferência |
|---|---|
| Muitos elementos ligados ao GND | nodal |
| Fontes de corrente | nodal |
| Fontes de tensão em série, poucas malhas | malha |
| Dúvida | nodal — é o que 6.002 privilegia e o que o MCU "é" (nós de tensão) |

## Exemplo nodal

GND na base. Nó A ligado a 5 V via 1 kΩ, a GND via 2 kΩ, e ao nó B via 2 kΩ. Nó B ligado a GND via 2 kΩ.

KCL em A:

\[
\frac{v_A-5}{1\mathrm{k}} + \frac{v_A}{2\mathrm{k}} + \frac{v_A-v_B}{2\mathrm{k}} = 0
\]

KCL em B:

\[
\frac{v_B-v_A}{2\mathrm{k}} + \frac{v_B}{2\mathrm{k}} = 0
\]

Resolva. Confira no DMM. Anote.

## Armadilha da CC

Achar que "o simulador é o método". Simulador é oráculo. O capítulo fecha quando você escreve as equações, resolve, e o DMM não desmente além da tolerância.

## Exercícios

E1. Resolva o exemplo acima à mão. Meça na protoboard.

E2. Tome o mesmo circuito e escreva as malhas. Os números têm que bater.

E3. Adicione uma fonte de 3 V entre B e GND (substituindo o resistor de B). O que acontece com o número de incógnitas no nodal?

E4. Três análises no caderno (pelo menos uma nodal e uma de malha), números conferidos.

## Mini-aceite do capítulo

Item do [ACEITE.md](ACEITE.md): três análises no papel, conferidas.
