# 09 — Fasores e impedância

## Por que existe

Quando a fonte é senoidal e o transitório já morreu, tudo gira na mesma \(\omega\). Derivada vira multiplicar por \(j\omega\). A EDO vira álgebra complexa. É o regime em que filtro anti-alias, decoupling em frequência e "o capacitor a 1 kHz não é o mesmo que em DC" fazem sentido.

EA513: circuitos monofásicos, valor eficaz, senóide. LOM3262: senoides, fasores, impedância, KCL/KVL no domínio da frequência, \(H(j\omega)\), ressonância, filtros. Este capítulo é **operacional**: um ramo, não trifásico.

## Senoide e valor eficaz

\[
v(t) = V_p \cos(\omega t + \phi) \qquad \omega = 2\pi f
\]

Valor eficaz (RMS) de senoide: \(V_{\mathrm{rms}} = V_p / \sqrt{2}\). Potência média num resistor: \(P = V_{\mathrm{rms}}^2 / R\).

DMM em escala AC RMS mente se a onda não for senoide. No S0 você não precisa de True RMS de laboratório; precisa saber o que o número significa.

## Fasor

Representação:

\[
v(t) = \mathrm{Re}\!\left\{\hat{V}\, e^{j\omega t}\right\} \qquad \hat{V} = V_p e^{j\phi}
\]

(Alguns textos usam RMS no fasor. Escolha uma convenção e não misture.)

## Impedância

\[
Z_R = R \qquad Z_L = j\omega L \qquad Z_C = \frac{1}{j\omega C} = -\frac{j}{\omega C}
\]

Lei de Ohm generalizada: \(\hat{V} = Z \hat{I}\). KCL e KVL valem para fasores. Nodal e Thévenin valem. \(Z\) depende de \(\omega\): o capacitor que é aberto em DC é quase curto em alta frequência — é por isso que o cerâmico de decoupling existe.

Admitância \(Y = 1/Z\).

## Função de rede e filtro passivo de 1ª ordem

\[
H(j\omega) = \frac{\hat{V}_{out}}{\hat{V}_{in}}
\]

RC série, saída no capacitor: passa-baixa, polo em \(1/RC\).

RC série, saída no resistor: passa-alta.

Isso é o anti-alias pobre do ADC e o AC-coupling do scope. Bode completo e filtros ativos ficam para depois de \(G(s)\) (cap. 10 e S4). Ressonância RLC: \(\omega_0\) do cap. 08, agora vista em regime senoidal.

## Potência num ramo (sem trifásico)

Instantânea \(p = v i\). Média no resistor é o que esquenta. Média no C e no L ideais é zero (energia vai e volta). Potência complexa \(S = \hat{V}\hat{I}^*/2\) (fasores de pico) — ideia. Fator de potência de instalação **não** é aceite deste perfil.

## Exercícios

E1. \(C = 100\,\mathrm{nF}\). \(|Z_C|\) em 50 Hz, 1 kHz e 1 MHz. Em qual desses o capacitor "parece fio"?

E2. RC passa-baixa, \(R = 1\,\mathrm{k}\Omega\), \(C = 100\,\mathrm{nF}\). Frequência de corte \(f_c = 1/(2\pi RC)\)? O que um sinal de 10 kHz sofre?

E3. Escreva \(H(j\omega)\) do passa-baixa do E2. Calcule \(|H|\) e fase em \(f_c\).

E4. Por que o scope em AC coupling esconde o offset do sensor que o ADC do S2 vai ler? Responda com \(Z_C(j\omega)\).

## Mini-aceite do capítulo

Calculou \(|Z_C|\) em três frequências. Escreveu \(H(j\omega)\) de um passa-baixa. Não precisa de gerador de funções se não houver — o papel fecha; o scope no S2 confirma.
