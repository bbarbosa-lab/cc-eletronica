# 10 — Laplace operacional e G(s)

## Por que existe

S4 exige uma planta escrita. A forma que o controle clássico usa é

\[
G(s) = \frac{Y(s)}{U(s)}
\]

Laplace é a ponte entre a EDO do S0 e o \(G(s)\) do S4. Não é curso de variável complexa. É operação.

Se a matemática da CC atrasar, este capítulo *espera* — e o PID também. Ver [math/antes-do-S4.md](../../math/antes-do-S4.md).

## O que você precisa operar

\[
\mathcal{L}\{f'(t)\} = s F(s) - f(0^-)
\]

\[
\mathcal{L}\{\int f\} = \frac{F(s)}{s} \qquad
\mathcal{L}\{e^{-at}\} = \frac{1}{s+a}
\]

Impedâncias generalizadas (condições iniciais nulas):

\[
Z_R = R \qquad Z_L = sL \qquad Z_C = \frac{1}{sC}
\]

É o cap. 09 com \(j\omega\) trocado por \(s\). Resposta senoidal permanente é \(s = j\omega\).

## Do RC ao G(s)

RC série, entrada de tensão, saída \(v_C\), i.c. nulas:

\[
G(s) = \frac{V_C(s)}{V_{in}(s)} = \frac{1/\tau}{s + 1/\tau} \qquad \tau = RC
\]

Um polo real. Degrau \(V_{in}(s) = A/s\) devolve a exponencial do cap. 07. Se isto não bater, a transformada está errada.

## Motor DC grosseiro (o G(s) que o S4 pede)

Hipótese mínima, elétrica dominante ou mecânica dominante — **escreva qual**.

Mecânica de 1ª ordem (indutância desprezada):

\[
G(s) = \frac{\Omega(s)}{V_a(s)} = \frac{K}{\tau s + 1}
\]

Duas hipóteses explícitas valem mais que um \(G(s)\) copiado de tutorial. O S5 vai medir o degrau e anotar o mismatch.

## O que este capítulo recusa

- Fourier como disciplina.
- Inversão por resíduos de função de 8 polos.
- MATLAB como substituto da mão. Python + SymPy/scipy.signal *depois* da mão, para o gráfico que o S4 compara com a mesa.

## Exercícios

E1. Derive \(G(s)\) do RC (saída no capacitor) a partir da EDO. Confira com o cap. 07.

E2. Qual \(G(s)\) se a saída for a tensão no resistor (passa-alta)?

E3. Escreva um \(G(s)\) de motor DC com duas hipóteses. Não invente números de tutorial sem unidade.

E4. Relacione polo real \(-1/\tau\) com o tempo de acomodação \(\approx 4\tau\). Cinco linhas rumo ao S5.

## Mini-aceite do capítulo

EDO de um RC derivada **e** \(G(s)\) correspondente no caderno. Um \(G(s)\) de planta com hipótese — mesmo que os números só fechem no S4.
