# S1 — Bancada, C no metal, eletrônica analógica I

**80 h.** Fonte: `Hardware_Master_S1.pdf` (19/09/2026).

Assume S0 caps. 01–05 em andamento. Não assume Laplace, RTOS, KiCad nem osciloscópio.

## Objetivos

- Prever divisor e potência de resistor antes de medir.
- Montar Ohm e RC com fonte limitada; previsto vs medido no caderno.
- Identificar bounce, pull-up e retorno de terra como causa física de "bug".
- Usar transistor como chave; dizer por que o pino do MCU não dirige motor.
- Ler `.map`, apontar variável global, forçar HardFault e ler stacked frame.

## Por que existe

CC ensina a representar. Hardware começa quando a representação encontra restrição que não negocia: 3,3 V, 20 mA, 64 KiB de SRAM, contato que treme. Quem pula o S1 chega no STM32 tratando HAL como SO.

Duas plantas na mesa: o circuito (nós, ramos, retorno) e o programa (`.text`, `.data`, stack). Mentir numa delas aparece como "às vezes falha".

Eletrônica analógica I, neste perfil, **não** é polarização de amplificador discreto. É dispositivo como elemento sobre o modelo do S0: diodo, LED, BJT/MOSFET *como chave*. Small-signal e amp-op como bloco entram depois, quando o S0 cap. 05 (fonte vinculada) e o S4 pedirem.

## Estudar (com causa)

| Tópico | Por que está na grade |
|---|---|
| Segurança da bancada, OCP 50 mA, ESD, ferro | Erro aqui é placa morta ou queimadura |
| Unidades, tolerância | Sem unidade o gráfico do S4 é enfeite |
| Ohm, Kirchhoff, divisor, potência | Já no S0; aqui vira reflexo com ferro |
| RC, \(\tau\), decoupling 100 nF | MCU reseta sem cerâmico perto |
| Diodo, LED, transistor como chave | MCU não dirige carga indutiva |
| Pull-up, bounce, terra como retorno | ISR "maluca" é bounce ou loop de terra |
| C: ponteiro, volatile, UB, struct, alignment | Registrador é memória; UB no motor é torque |
| Compilação, linker, `.map` | Stack overflow do S3 só se diagnostica se o mapa já for legível |
| Git atômico e caderno | Sem os dois o semestre foi tarde de protoboard |

## Sequência de laboratório

| Sem. | Trabalho | Saída no caderno |
|---|---|---|
| 1 | Mesa, OCP 50 mA, DMM, cinco resistores | R marcado vs R medido |
| 2 | Três divisores; um com carga 1 kΩ | previsto com e sem carga |
| 3 | LED + resistor; Vf, I, P | resistor que caberia |
| 4 | RC (lento se só DMM) | \(\tau\) calculado vs observado |
| 5 | Botão + pull-up; bounce | decisão de debounce |
| 6 | Transistor chaveando LED; MCU fora da carga | corrente do pino vs da carga |
| 7 | Toolchain STM32; blink por timer ou registrador; `.map` | endereço de uma global e do Reset_Handler |
| 8 | HardFault proposital; stacked frame | uma página: o que o fault disse |
| 9–16 | Repetir o pior circuito até o desvio ser explicado | aceite do S1 |

Osciloscópio, se existir, entra na semana 6 como testemunha — não como desculpa para pular o DMM.

## Aceite

| Obrigatório | Não conta |
|---|---|
| Cinco pares previsto/medido | Foto sem número |
| `.map` com três símbolos | "o projeto compila" |
| HardFault forçado + uma página | Reset sem debugger |
| LED via chave, MCU fora da carga | LED no pino "porque acendeu" |
| OCP usado na 1ª energia | Fonte no máximo |

## Texto-eixo

K&R. Art of Electronics (R, C, chave). RM do STM32: memória, GPIO, reset e clock — capítulos, não o PDF inteiro. Datasheet do encapsulamento (tensão absoluta, corrente de pino) **não** é o RM.

## O que o S2 assume

Bounce e terra resolvidos. ST-Link fala com o chip. Caderno existe.
