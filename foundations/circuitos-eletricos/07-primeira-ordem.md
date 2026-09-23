# 07 — Primeira ordem (RC e RL)

## Por que existe

Um elemento de energia (C **ou** L) + resistências. A EDO é de primeira ordem. É o primeiro *tempo* que a CC encontra no cobre. Sem isto, decoupling, bounce, subida de I²C e amostragem do ADC são folklore.

6.002 gasta várias aulas aqui. EA513 resolve por EDO e menciona variáveis de estado. Este capítulo exige a derivação, não a exponencial decorada.

## RC série, resposta natural (fonte retirada)

Capacitor carregado, chave abre a fonte, descarga em R. KVL + constitutiva:

\[
RC\,\frac{\mathrm{d}v_C}{\mathrm{d}t} + v_C = 0 \qquad
v_C(t) = v_C(0)\, e^{-t/\tau} \qquad \tau = RC
\]

\(\tau\) tem unidade de segundo. Em \(1\tau\), a tensão cai a \(\approx 37\,\%\) (ou sobe a \(\approx 63\,\%\) na carga). Em \(5\tau\), para efeito de bancada, chegou.

## RC com fonte degrau

Solução geral de 1ª ordem (a que você deve escrever sem olhar):

\[
x(t) = x(\infty) + \bigl(x(0^{+}) - x(\infty)\bigr)\, e^{-t/\tau}
\]

Para \(v_C\): \(v(\infty)\) é o permanente DC (C aberto). \(v(0^{+}) = v(0^{-})\).

Degrau, impulso e rampa como entradas: EA513 lista constante, degrau e impulso. Neste perfil, degrau basta — é o que o GPIO é e o que o S5 vai aplicar na planta.

## RL

\[
\tau = \frac{L}{R} \qquad
i_L(t) = i(\infty) + \bigl(i(0^{+}) - i(\infty)\bigr)\, e^{-t/\tau}
\]

\(i(\infty)\) é o permanente DC (L curto). \(i(0^{+}) = i(0^{-})\).

## Como achar \(\tau\) em rede qualquer de 1ª ordem

Thévenin visto pelos terminais do C (ou do L), fontes independentes desligadas.

\[
\tau = R_{\mathrm{Th}} C \qquad \text{ou} \qquad \tau = \frac{L}{R_{\mathrm{Th}}}
\]

Por isso o [05](05-teoremas.md) vem antes. Se você não sabe achar \(R_{Th}\), não sabe a constante de tempo do debounce nem do ADC.

## Onde o S1 e o S2 usam isto

| Fenômeno | \(\tau\) |
|---|---|
| Decoupling 10 Ω de trilha + 100 nF | nanossigundos — o pico que o cerâmico segura |
| Debounce RC 10 kΩ × 100 nF | \(1\,\mathrm{ms}\) — filtra bounce de 5–20 ms e atrasa o flanco |
| Subida do I²C | \(R_{\mathrm{pull}} \cdot C_{\mathrm{bus}}\) |
| Amostragem do ADC | \(R_{\mathrm{Th,sensor}} \cdot C_{\mathrm{ADC}}\) |

Não existe filtro de bounce de graça. O RC que mata o treme também atrasa a ISR.

## Exercício de bancada (aceite)

\(R = 10\,\mathrm{k}\Omega\), \(C = 100\,\mathrm{nF}\). \(\tau = 1\,\mathrm{ms}\). Cargue e descarregue. Cronometre o "quase final" no DMM (lento) ou no scope (S2). Caderno: \(\tau\) calculado vs observado.

DMM é lento demais para 1 ms. Use R = 4,7 kΩ e C = 100 µF se só houver DMM: \(\tau \approx 0,47\,\mathrm{s}\), observável no relógio.

## Exercícios

E1. \(R = 4,7\,\mathrm{k}\Omega\), \(C = 1\,\mu\mathrm{F}\). \(\tau\)? Em quantos ms você espera \(5\tau\)?

E2. Divisor 10 k / 10 k em 3,3 V, C de 100 nF do nó do meio para GND. Qual \(\tau\) de carga? Qual \(v(\infty)\)? Qual \(R_{Th}\)?

E3. Escreva a EDO de \(v_C\) no RC série a partir de KVL + constitutiva do C. Não copie a exponencial — derive.

E4. GPIO comuta de 0 para 3,3 V através de 100 Ω de \(R_{Th}\) do pino, C = 50 pF de stray. \(\tau\)? Isso é "instantâneo" na escala do debounce de 20 ms? E na escala de SPI a 12 MHz?

## Mini-aceite do capítulo

EDO derivada. \(\tau\) no caderno (calculado e observado). E2 resolvido.
