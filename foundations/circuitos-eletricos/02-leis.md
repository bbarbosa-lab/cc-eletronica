# 02 — Leis: Ohm, KCL, KVL

## Por que existe

Três sentenças carregam a análise resistiva inteira. Sem elas, divisor, nodal e Thévenin são receitas. Com elas, você deriva o resto.

EA513 chama este bloco de "elementos e leis". LOM3262 coloca Ohm e Kirchhoff antes de qualquer método.

## Lei de Ohm

No resistor linear (na região em que o modelo vale):

\[
v_R = R\, i_R
\]

\(R\) tem unidade ohm (\(\Omega = \mathrm{V/A}\)). Condutância \(G = 1/R\) (siemens).

Potência no resistor, sempre absorvida:

\[
p_R = v_R i_R = R i_R^2 = \frac{v_R^2}{R}
\]

É o número que decide se o 1/4 W sobrevive. 220 Ω em 5 V: \(p = 25/220 \approx 114\,\mathrm{mW}\) — cabe. O mesmo 220 Ω em 12 V: \(\approx 0,65\,\mathrm{W}\) — não cabe.

Resistor real tem tolerância, coeficiente de temperatura e potência máxima. No S0 o modelo é o linear. No S1 você mede o desvio.

## KCL — Kirchhoff das correntes

A soma algébrica das correntes em um nó é zero (conservação de carga no modelo concentrado):

\[
\sum_k i_k = 0
\]

Equivalente: o que entra é o que sai. Válido em todo instante se a LMD vale. Capacitor *parece* violar KCL se você esquecer que a corrente dele é \(\mathrm{d}q/\mathrm{d}t\) saindo do nó para o elemento — não é mágica, é o cap. 06.

## KVL — Kirchhoff das tensões

A soma algébrica das tensões ao longo de uma malha fechada é zero (conservação de energia no modelo concentrado):

\[
\sum_k v_k = 0
\]

Caminhe a malha. Se atravessa um elemento no sentido da seta de referência da tensão, some \(+v\); no sentido contrário, \(-v\). A convenção precisa ser a mesma do cap. 01, senão o sinal mente.

## As duas juntas

KCL + KVL + constitutiva de cada elemento = sistema que determina todas as tensões e correntes. Métodos (nodal, malha) são só jeitos organizados de escrever esse sistema. Teoremas (Thévenin) são consequências.

## Exemplo mínimo — duas malhas sem método formal

Fonte \(V_s = 5\,\mathrm{V}\) em série com \(R_1 = 1\,\mathrm{k}\Omega\) e \(R_2 = 1\,\mathrm{k}\Omega\).

KVL: \(V_s - R_1 i - R_2 i = 0 \Rightarrow i = 5/2000 = 2,5\,\mathrm{mA}\).

Tensão em \(R_2\): \(2,5\,\mathrm{V}\). Potência em cada resistor: \(6,25\,\mathrm{mW}\).

Meça. Se o DMM der 2,4 V, o desvio é tolerância. Se der 0 V, o circuito não é o que você desenhou.

## Onde o S1 usa isto no primeiro dia

- LED + resistor: KVL \(V_{cc} - v_F - R i = 0\).
- Pull-up + chave: dois extremos de KVL (aberto = \(V_{cc}\), fechado = 0, ignorando \(R_{ds,on}\)).
- Terra compartilhado: KVL na malha de retorno. A queda \(R_{fio} i_{motor}\) aparece como offset no ADC.

## Armadilha da CC

Tratar KCL/KVL como "regras de desenho" em vez de conservação. O firmware não revoga conservação. Quando o ADC "lê lixo" com o motor ligado, a primeira hipótese é KVL no GND, não HAL.

## Exercícios

E1. Fonte 3,3 V, resistor 330 Ω, LED com \(v_F = 2,0\,\mathrm{V}\) em série. Corrente? Potência no resistor? Potência no LED? O 330 Ω de 1/4 W aguenta?

E2. Três correntes entram num nó: \(2\,\mathrm{mA}\), \(-5\,\mathrm{mA}\) e \(i_x\). Quanto é \(i_x\)?

E3. Malha: fonte 12 V, depois 100 Ω, depois 220 Ω, de volta à fonte. Escreva KVL com sinais explícitos e ache as duas tensões.

E4. Por que "medir 3V3 no pino" sem definir o COM é uma frase incompleta em KVL?

## Mini-aceite do capítulo

Resolve E1 à mão e mede o circuito equivalente na protoboard. Desvio explicado em duas linhas.
