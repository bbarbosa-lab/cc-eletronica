# S0 — Circuitos elétricos

Fundação. Sem isto, eletrônica analógica e digital são desenho.

Este não é curso de *eletrotécnica* (geração, distribuição, máquina). É o curso de **análise de circuitos** que a faculdade coloca no primeiro ano de EE/ECA/Mecatrônica e que MIT 6.002 chama de *lumped circuit abstraction*: o mundo cabe em nós, ramos e elementos com relação \(v\)–\(i\) local.

Carga: **80 h** (teoria à mão + bancada de baixa tensão). Fecha em paralelo ao início do S1 ou imediatamente antes. O S1 não substitui este capítulo — o S1 *usa* este capítulo no cobre e no C.

## Por que existe neste currículo

O pino do STM32 é um nó de um circuito. O ADC mede uma tensão daquele nó. O decoupling é um RC. O motor é L com resistência de enrolamento. O divisor do NTC é KVL. Quem não resolve isso no papel acusa o HAL quando o terra do motor sobe o GND do ADC.

Eletrônica (diodo, transistor, porta CMOS) **adiciona** elementos não-lineares e níveis lógicos sobre este modelo. Não o dispensa.

## Recorte (o que a faculdade ensina vs o que este perfil paga)

Ementas cruzadas: Unicamp EA513 (Circuitos Elétricos I), Nilsson & Riedel *Electric Circuits*, UFU Circuitos Elétricos para Mecatrônica, MIT OCW 6.002.

| Bloco | Neste currículo | Fora (ver RECUSAS) |
|---|---|---|
| Grandezas, KCL/KVL, Ohm | obrigatório | — |
| Série/paralelo, divisor, Y-Δ | obrigatório | — |
| Nodal e malhas | obrigatório | — |
| Superposição, Thévenin, Norton | obrigatório | — |
| C, L, energia, 1ª ordem RC/RL | obrigatório | — |
| 2ª ordem RLC | obrigatório antes do S4 | — |
| Fasores, impedância, potência instantânea/média num ramo | operacional, sem trifásico | potência trifásica |
| Laplace / \(G(s)\) | operacional, ponte para controle | Fourier como disciplina |
| Amp-op como elemento de circuito | introdução (elemento ideal) | filtros ativos completos (S4+) |
| Fontes vinculadas | ideia (modelo de amp-op e transistor) | análise exaustiva de controladas |

## Dois regimes que você precisa nomear

- **Permanente (DC ou senoidal):** derivadas nulas, ou tudo gira na mesma \(\omega\) e vira álgebra de fasores.
- **Transitório:** a energia em C e L está mudando. É EDO. É o que o MCU vê quando o GPIO comuta e quando o motor parte.

Quase todo “bug misterioso” de embarcado é transitório ou terra — os dois são circuitos elétricos.

## Arquivos

| Arquivo | Fecha o quê |
|---|---|
| [01-modelo-e-grandezas.md](01-modelo-e-grandezas.md) | unidades, sinal, modelo concentrado |
| [02-leis.md](02-leis.md) | Ohm, KCL, KVL |
| [03-resistivo.md](03-resistivo.md) | série, paralelo, divisor, Y-Δ |
| [04-metodos.md](04-metodos.md) | nodal, malhas |
| [05-teoremas.md](05-teoremas.md) | superposição, Thévenin, Norton |
| [06-energia-C-L.md](06-energia-C-L.md) | constitutiva de C e L |
| [07-primeira-ordem.md](07-primeira-ordem.md) | RC, RL, \(\tau\) |
| [08-segunda-ordem.md](08-segunda-ordem.md) | RLC, amortecimento |
| [09-fasores.md](09-fasores.md) | \(j\omega\), impedância |
| [10-laplace-Gs.md](10-laplace-Gs.md) | ponte para o S4 |
| [ACEITE.md](ACEITE.md) | o semestre S0 fecha nisto |

## Texto-eixo

- Nilsson & Riedel, *Electric Circuits* — caps. de variáveis até 1ª/2ª ordem e senoidal. Não precisa do livro inteiro.
- Horowitz & Hill, *The Art of Electronics* — consulta de componente, não de método de rede.
- Reference Manual do STM32 — **não** é livro de circuitos. Entra no S1/S2.

Cursos em vídeo (Unicamp, IME, MIT 6.002) são insumo. O aceite é o caderno.

## Ligação com o resto

```
S0 permanente DC     → S1 divisor, LED, pull-up
S0 C e τ             → S1 decoupling, bounce; S2 amostragem
S0 Thévenin          → S2 o que o pino “vê”; S4 driver
S0 2ª ordem + G(s)   → S4 modelo do motor; math/antes-do-S4.md
S0 fasor             → filtro anti-alias, ideia de Z_C(jω)
```
