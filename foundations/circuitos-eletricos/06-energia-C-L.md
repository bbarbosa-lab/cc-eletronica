# 06 — Energia em C e L

## Por que existe

Resistor dissipa. Capacitor e indutor *guardam*. Sem a constitutiva, primeira ordem é exponencial decorada e decoupling é "capacitor perto do pino porque o tutorial mandou".

EA513: "equacionamento de circuitos dinâmicos". LOM3262: bloco próprio antes de 1ª ordem. 6.002: aula de capacitor / first-order systems.

## Capacitor

Constitutiva (linear, tempo-invariante):

\[
i_C = C\,\frac{\mathrm{d}v_C}{\mathrm{d}t} \qquad v_C(t) = v_C(t_0) + \frac{1}{C}\int_{t_0}^{t} i_C(\tau)\,\mathrm{d}\tau
\]

Consequências que você precisa saber de cor:

1. A tensão no capacitor **não salta** se a corrente for finita. \(v_C(0^+) = v_C(0^-)\).
2. Em permanente DC, \(\mathrm{d}v/\mathrm{d}t = 0 \Rightarrow i_C = 0\): o capacitor é um aberto.
3. Energia armazenada:

\[
w_C = \frac{1}{2} C v_C^2
\]

Associação: série como resistores em paralelo (mesma \(q\)); paralelo como resistores em série (mesma \(v\)).

\[
C_p = C_1+C_2 \qquad \frac{1}{C_s} = \frac{1}{C_1}+\frac{1}{C_2}
\]

## Indutor

\[
v_L = L\,\frac{\mathrm{d}i_L}{\mathrm{d}t} \qquad i_L(t) = i_L(t_0) + \frac{1}{L}\int_{t_0}^{t} v_L(\tau)\,\mathrm{d}\tau
\]

1. A corrente no indutor **não salta** se a tensão for finita. \(i_L(0^+) = i_L(0^-)\).
2. Em permanente DC, \(\mathrm{d}i/\mathrm{d}t = 0 \Rightarrow v_L = 0\): o indutor é um curto.
3. Energia:

\[
w_L = \frac{1}{2} L i_L^2
\]

Associação: série soma \(L\); paralelo como resistores em paralelo.

Motor DC é, em primeira aproximação, \(L\) de enrolamento + \(R\) + fem. No S0 o modelo é o elemento. No S4 a fem vira planta.

## Dualidade

O que o capacitor faz com \(v\) o indutor faz com \(i\). Por isso RC e RL têm a mesma forma de solução. Anote a dualidade uma vez — evita decorar duas disciplinas.

## Continuidade e a chave

Quando uma chave comuta, o circuito *muda*, mas \(v_C\) e \(i_L\) não saltam. O resto (corrente no capacitor, tensão no indutor) pode saltar. É a origem do spark no relé e da necessidade do diodo de roda livre: a energia \(\frac{1}{2}Li^2\) tem que ir a algum lugar. Sem caminho, \(v_L = L\mathrm{d}i/\mathrm{d}t\) explode. S1 mostra o diodo. Aqui você escreve por que ele existe.

## Decoupling — o capacitor que o S1 cobra

GPIO comuta → pico de corrente no VCC do MCU. Sem carga local, a indutância da trilha faz \(v\) no pino de alimentação cair e o chip reseta.

- Cerâmico 100 nF *perto* do pino: segura o instante (baixa ESL).
- Eletrolítico / tântalo 10–100 µF na entrada da placa: segura o fundo.

Os dois não se substituem. \(\tau\) da trilha + 100 nF é nanosssegundo — cap. 07.

## Indutância mútua (ideia, não disciplina)

Dois enrolamentos próximos: \(v_1 = L_1 \mathrm{d}i_1/\mathrm{d}t + M\mathrm{d}i_2/\mathrm{d}t\). Transformador ideal fica de fora (RECUSAS). Saber que \(M\) existe evita achar que "dois indutores no mesmo núcleo são dois elementos separados".

## Exercícios

E1. Capacitor 100 nF com 3,3 V. Energia armazenada? Se descarregar em 1 kΩ, a energia vira calor no resistor. Confira dimensionalmente.

E2. Corrente no indutor de 1 mH sobe de 0 a 100 mA em 10 µs. Qual \(|v_L|\) médio nesse intervalo?

E3. Em permanente DC, redesenhe um circuito com fonte, R, C e L substituindo C e L pelos equivalentes (aberto / curto). Ache as tensões.

E4. Derive \(w_C = \frac{1}{2}Cv^2\) a partir de \(p = v i\) e \(i = C\mathrm{d}v/\mathrm{d}t\). Não copie.

## Mini-aceite do capítulo

Derivou a energia. Redesenhou um circuito em DC permanente com C aberto e L em curto. Explicou o diodo de roda livre em quatro linhas.
