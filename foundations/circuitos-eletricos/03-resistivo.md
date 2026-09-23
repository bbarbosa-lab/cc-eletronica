# 03 — Redes resistivas: série, paralelo, divisor, Y-Δ

## Por que existe

Antes do método sistemático você precisa reduzir. Série, paralelo e divisor são KCL/KVL aplicados a topologias que se repetem em todo sensor e em todo pull-up. Y-Δ aparece no ponte e em rede que o olho não reduz em dois passos.

## Série

Mesma corrente. Resistência equivalente:

\[
R_s = R_1 + R_2 + \cdots + R_n
\]

Tensões se repartem na proporção das resistências (divisor).

## Paralelo

Mesma tensão. Condutâncias se somam:

\[
\frac{1}{R_p} = \frac{1}{R_1} + \frac{1}{R_2} + \cdots \qquad
R_p = \frac{R_1 R_2}{R_1+R_2}\quad (n=2)
\]

Correntes se repartem na proporção das condutâncias (divisor de corrente).

## Divisor de tensão

Dois resistores em série entre \(V_{cc}\) e GND, saída no nó do meio:

\[
v_{out} = V_{cc}\,\frac{R_2}{R_1+R_2}
\]

\(R_2\) é o que está do lado do GND. Decorou o contrário = caderno errado o semestre inteiro.

**Carga.** A fórmula assume que nada mais suga corrente daquele nó. DMM (MΩ) quase não carrega um divisor de 10 kΩ. Um pino de MCU, um ADC, um segundo 1 kΩ em paralelo com \(R_2\) — mudam \(v_{out}\). Previsto sem a carga é previsto do circuito errado.

Todo sensor resistivo (NTC, LDR, potenciômetro) é este circuito. Todo pull-up com chave para GND é este circuito nos extremos.

## Divisor de corrente

Dois resistores em paralelo, corrente de fonte \(i_s\) entrando no par:

\[
i_1 = i_s\,\frac{R_2}{R_1+R_2}
\]

A maior corrente vai para a *menor* resistência.

## Y-Δ (estrela-triângulo)

Três resistores em triângulo \(\leftrightarrow\) três em estrela. Fórmulas (memorizar uma e derivar a outra no papel uma vez):

\[
R_a = \frac{R_{ab} R_{ac}}{R_{ab}+R_{bc}+R_{ac}}
\]

e o inverso

\[
R_{ab} = \frac{R_a R_b + R_b R_c + R_c R_a}{R_c}
\]

No S0 você usa isso para reduzir ponte de Wheatstone e rede que não é série-paralelo puro. Não é capítulo de máquina trifásica.

## Ponte de Wheatstone (ideia)

Quatro resistores, fonte numa diagonal, medição na outra. Equilíbrio quando \(R_1/R_2 = R_3/R_4\). Fora do equilíbrio, a tensão do meio é o sinal do strain gauge / NTC. S2 vai ler essa tensão com ADC. Aqui você só calcula o \(v\) do meio por malha ou por dois divisores.

## Exemplo que deve sair sem calculadora no primeiro passe

\(V_{cc} = 3,3\,\mathrm{V}\), \(R_1 = 10\,\mathrm{k}\Omega\), \(R_2 = 20\,\mathrm{k}\Omega\).

\[
v_{out} = 3,3 \cdot \frac{20}{30} = 2,2\,\mathrm{V},\qquad i = \frac{3,3}{30\,\mathrm{k}} = 110\,\mu\mathrm{A}
\]

Meça. 2,15 V é tolerância. 0 V é jumper.

Agora coloque 1 kΩ em paralelo com \(R_2\). Recalcule *antes* de ligar. \(R_2' \approx 0,95\,\mathrm{k}\Omega\), \(v_{out}\) cai para cerca de 0,28 V. A carga comeu o divisor. É o que o ADC faz se a impedância de saída do sensor for alta — S2.

## Exercícios

E1. Divisor 4,7 k / 4,7 k em 5,00 V. \(v_{out}\), \(i\). Meça. Explique o desvio.

E2. O mesmo com um terceiro 4,7 k em paralelo com o de baixo. Recalcule antes de ligar.

E3. Três resistores: 1 k em série com o paralelo de 2 k e 2 k, alimentados por 12 V. Corrente da fonte? Tensão no paralelo?

E4. Escreva em quatro linhas por que o pull-up de 10 kΩ com chave para GND é um divisor nos extremos, e o que muda se o cabo até a chave tiver 30 cm (antecipação do S1).

## Mini-aceite do capítulo

Três divisores no caderno, um deles com carga. Previsto vs medido.
