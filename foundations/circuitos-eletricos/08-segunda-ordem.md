# 08 — Segunda ordem (RLC)

## Por que existe

Dois elementos de energia independentes. A EDO é de segunda ordem. Motor DC com inércia, filtro RLC e o "ringing" no clock são esta forma. Sem \(\omega_0\) e \(\zeta\), S4 não tem vocabulário para polo e overshoot.

6.002: second-order systems. LOM3262: circuitos de segunda ordem. EA513: dinâmicos, inclusive estado.

## Forma canônica

\[
\frac{\mathrm{d}^2 x}{\mathrm{d}t^2} + 2\zeta\omega_0\,\frac{\mathrm{d}x}{\mathrm{d}t} + \omega_0^2 x = \omega_0^2 u
\]

- \(\omega_0\) — frequência natural não amortecida (rad/s).
- \(\zeta\) — fator de amortecimento (adimensional).

Raízes (polos):

\[
s = -\zeta\omega_0 \pm \omega_0\sqrt{\zeta^2-1}
\]

| \(\zeta\) | Nome | Comportamento |
|---|---|---|
| \(\zeta > 1\) | superamortecido | duas exponenciais reais, sem oscilar |
| \(\zeta = 1\) | criticamente amortecido | fronteira; volta rápido sem oscilar |
| \(0 \le \zeta < 1\) | subamortecido | oscila com envelope \(e^{-\zeta\omega_0 t}\) |
| \(\zeta = 0\) | não amortecido | seno puro — idealização |

Frequência amortecida: \(\omega_d = \omega_0\sqrt{1-\zeta^2}\) quando \(\zeta<1\).

## RLC série

\[
\omega_0 = \frac{1}{\sqrt{LC}} \qquad \zeta = \frac{R}{2}\sqrt{\frac{C}{L}}
\]

## RLC paralelo

\[
\omega_0 = \frac{1}{\sqrt{LC}} \qquad \zeta = \frac{1}{2R}\sqrt{\frac{L}{C}}
\]

Não misture as fórmulas. Derive uma vez cada a partir de KVL/KCL + constitutivas.

## Overshoot de degrau (subamortecido)

\[
M_p = e^{-\pi\zeta / \sqrt{1-\zeta^2}}
\]

É o número que o S5 vai medir no motor e comparar com o modelo. Se o modelo prevê 10 % e a mesa dá 40 %, o modelo mente — e você escreve o quanto.

## Variáveis de estado (ideia)

EA513 cita estado. Neste perfil: o estado de uma rede RLC é o conjunto \(\{v_C, i_L\}\) (um de cada elemento de energia independente). O resto se calcula a partir deles. S4/S5 podem voltar aqui se o PID pedir; Kalman *não* entra neste capítulo.

## Exercício numérico de aceite

\(L = 1\,\mathrm{mH}\), \(C = 1\,\mu\mathrm{F}\), \(R = 10\,\Omega\) em série.

\[
\omega_0 = \frac{1}{\sqrt{10^{-3}\cdot 10^{-6}}} = 10^{4.5}\approx 3{.}16\cdot 10^4\,\mathrm{rad/s}
\]

\[
\zeta = \frac{10}{2}\sqrt{\frac{10^{-6}}{10^{-3}}} = 5 \cdot \sqrt{10^{-3}} \approx 0{,}158
\]

Subamortecido. Caderno: \(\omega_0\), \(\zeta\), classificação. Não precisa montar o RLC neste semestre se não houver indutor de valor conhecido — o número no papel fecha o item, a intuição de ringing fecha no S2 com o scope no clock.

## Exercícios

E1. Calcule o exemplo acima. Qual \(\omega_d\)? Período aproximado da oscilação?

E2. O que acontece com \(\zeta\) se R sobe para 100 Ω? Classifique de novo.

E3. Derive \(\omega_0\) e \(\zeta\) do RLC série a partir de KVL. Uma página.

E4. Relacione overshoot com o que você vai ver no degrau do motor no S5. Cinco linhas.

## Mini-aceite do capítulo

\(\omega_0\) e \(\zeta\) de um RLC numérico no caderno. Classificação. Uma derivação.
