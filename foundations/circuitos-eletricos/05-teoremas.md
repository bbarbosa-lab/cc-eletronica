# 05 — Teoremas: superposição, Thévenin, Norton

## Por que existe

Thévenin é o teorema que o resto do currículo *usa sem pedir licença*. O pino do MCU é um \(V_{Th}\) com um \(R_{Th}\). O sensor é outro. O driver do motor é outro. Quem não mediu um Thévenin trata impedância de saída como palavra.

EA513 e LOM3262 colocam superposição + Thévenin/Norton + máxima transferência neste bloco. 6.002 dedica a aula 3.

## Linearidade e superposição

Em circuito linear (R, fontes independentes, fontes vinculadas lineares), a resposta é soma das respostas a cada fonte independente, uma de cada vez.

- Fonte de tensão desligada = curto.
- Fonte de corrente desligada = aberto.

Superposição **não** se aplica a potência (\(p \propto v^2\)). Quem soma watt está errado.

## Equivalente de Thévenin

Qualquer rede linear vista por dois terminais A–B vale o mesmo que uma fonte \(V_{Th}\) em série com \(R_{Th}\).

Como achar:

1. \(V_{Th} = v_{AB}\) em aberto (nada ligado em A–B).
2. \(R_{Th}\): desligue fontes independentes (tensão → curto, corrente → aberto) e calcule a resistência equivalente em A–B. *Ou* \(R_{Th} = V_{Th}/I_{N}\), onde \(I_N\) é a corrente de curto entre A e B.

Fontes vinculadas **permanecem**. Elas não são independentes.

## Equivalente de Norton

Fonte de corrente \(I_N\) em paralelo com \(R_{N} = R_{Th}\). Relação:

\[
I_N = \frac{V_{Th}}{R_{Th}}
\]

Transformação de fonte: \(V_{Th}\) série \(R\) \(\leftrightarrow\) \(I_N\) paralelo \(R\). Útil para preparar nodal ou malha.

## Máxima transferência de potência

A carga \(R_L\) recebe potência máxima quando \(R_L = R_{Th}\) (caso resistivo real). A potência então é

\[
P_{max} = \frac{V_{Th}^2}{4 R_{Th}}
\]

Metade da potência da fonte equivalente vira calor em \(R_{Th}\). Eficiência nesse ponto = 50 %. Em embarcado você **quase nunca** quer máxima transferência: quer tensão previsível e calor baixo. O teorema existe para você saber o teto, não para casar 8 Ω de alto-falante com o pino.

## Experimento de aceite (obrigatório)

Monte um divisor 10 k / 10 k em 5 V. Terminais A–B = nó do meio e GND.

1. Meça \(V_{Th}\) (aberto).
2. Meça corrente de curto *com OCP baixo* — ou calcule \(I_N\) e meça \(v\) com um \(R_L\) conhecido, depois extraia \(R_{Th}\).
3. Compare \(R_{Th}\) previsto (paralelo de 10 k e 10 k = 5 k) com o extraído.

Caderno: previsto vs medido. Foto sem número não conta.

## Onde o currículo usa isto

| Semestre | Uso |
|---|---|
| S1 | o que o LED "vê" da fonte; carga do divisor |
| S2 | impedância de saída do pino; \(R_{Th}\) do sensor × \(C_{ADC}\) |
| S4 | driver: a planta vê um Thévenin, não um GPIO |

## Exercícios

E1. Faça o experimento de aceite.

E2. Rede: 12 V em série com 1 kΩ, nó A, depois 3 kΩ para GND. Thévenin em A–GND? Qual \(v\) se ligar 3 kΩ de carga?

E3. Por que superposição não calcula potência diretamente? Contraexemplo numérico de duas fontes e um resistor.

E4. GPIO de STM32 não é Thévenin de 3,3 V com 0 Ω. O que o datasheet chama de \(V_{OH}\), \(V_{OL}\) e corrente de pino tem a ver com \(R_{Th}\) do pino. Responda em cinco linhas (antecipação do S2).

## Mini-aceite do capítulo

Thévenin medido vs previsto no caderno.
