# S0 — Circuitos elétricos

Fundação. Sem isto, eletrônica analógica e digital são desenho.

Este não é curso de *eletrotécnica* (geração, distribuição, máquina). É o curso de **análise de circuitos** que a faculdade coloca no primeiro ano de EE/ECA/Mecatrônica e que o MIT 6.002 chama de *lumped circuit abstraction*: o mundo cabe em nós, ramos e elementos com relação $v$--$i$ local.

Carga: **80 h**. Fecha em paralelo ao início do S1 ou imediatamente antes. O S1 *usa* este capítulo no cobre e no C.

## Por que existe neste currículo

O pino do STM32 é um nó de um circuito. O ADC mede uma tensão daquele nó. O decoupling é um RC. O motor é L com resistência de enrolamento. O divisor do NTC é KVL. Quem não resolve isso no papel acusa o HAL quando o terra do motor sobe o GND do ADC.

Eletrônica adiciona elementos não-lineares e níveis lógicos sobre este modelo. Não o dispensa. Ementas de EA513 (Unicamp), LOM3262 (USP) e 6.002 (MIT) colocam este bloco *antes* de dispositivo.

## Recorte

Obrigatório: grandezas, KCL/KVL, Ohm, série/paralelo, divisor, Y-Δ, nodal/malha, superposição, Thévenin/Norton, C/L, 1ª e 2ª ordem, fasor operacional, Laplace/G(s).

Fora: trifásico, Fourier como disciplina, two-port, máquinas de rede, modelo distribuído. Ver RECUSAS.md.

## Arquivos

01 modelo e grandezas · 02 leis · 03 resistivo · 04 métodos · 05 teoremas · 06 energia C/L · 07 primeira ordem · 08 segunda ordem · 09 fasores · 10 Laplace/G(s) · ACEITE.md

Caps. 01–05 em paralelo com o início do S1. Cap. 07 antes do S2. Caps. 08–10 antes do S4.
