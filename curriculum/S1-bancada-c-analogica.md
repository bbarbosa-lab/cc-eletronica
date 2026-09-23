# S1 — Bancada, C no metal, eletrônica analógica I

**80 h.** Fonte: `Hardware_Master_S1.pdf` (19/09/2026).

Assume S0 caps. 01–05 em andamento. Não assume Laplace, RTOS, KiCad nem osciloscópio.

## Objetivos

- Prever divisor e potência de resistor antes de medir.
- Montar Ohm e RC com fonte limitada; previsto vs medido no caderno.
- Identificar bounce, pull-up e retorno de terra como causa física de “bug”.
- Usar transistor como chave; dizer por que o pino do MCU não dirige motor.
- Ler `.map`, apontar variável global, forçar HardFault e ler stacked frame.

## Por que existe

CC ensina a representar. Hardware começa quando a representação encontra restrição que não negocia: 3,3 V, 20 mA, 64 KiB de SRAM, contato que treme. Quem pula o S1 chega no STM32 tratando HAL como SO.

Duas plantas na mesa: o circuito (nós, ramos, retorno) e o programa (`.text`, `.data`, stack). Mentir numa delas aparece como “às vezes falha”.

## Estudar (com causa)

| Tópico | Por que está na grade |
|---|---|
| Segurança da bancada, OCP 50 mA, ESD, ferro | Erro aqui é placa morta ou queimadura |
| Unidades, tolerância | Sem unidade o gráfico do S4 é enfeite |
| Ohm, Kirchhoff, divisor, potência | Já no S0; aqui vira reflexo com ferro |
| RC, \(\tau\), decoupling 100 nF | MCU reseta sem cerâmico perto |
| Diodo, LED, transistor como chave | MCU não dirige carga indutiva |
| Pull-up, bounce, terra como retorno | ISR “maluca” é bounce ou loop de terra |
| C: ponteiro, volatile, UB, struct, alignment | Registrador é memória; UB no motor é torque |
| Compilação, linker, `.map` | Stack overflow do S3 só se diagnostica se o mapa já for legível |
| Git atômico e caderno | Sem os dois o semestre foi tarde de protoboard |

## Sequência de laboratório

Semanas 1–6: circuito (alinha com S0). Semanas 7–8: toolchain STM32, blink por timer ou registrador, `.map`, HardFault. Semanas 9–16: repetir o pior circuito até o desvio ser explicado.

## Aceite

| Obrigatório | Não conta |
|---|---|
| Cinco pares previsto/medido | Foto sem número |
| `.map` com três símbolos | “o projeto compila” |
| HardFault forçado + uma página | Reset sem debugger |
| LED via chave, MCU fora da carga | LED no pino “porque acendeu” |
| OCP usado na 1ª energia | Fonte no máximo |

## Texto-eixo

K&R. Art of Electronics (R, C, chave). RM do STM32: memória, GPIO, reset e clock — capítulos, não o PDF inteiro. Datasheet do encapsulamento (tensão absoluta, corrente de pino) **não** é o RM.

## O que o S2 assume

Bounce e terra resolvidos. ST-Link fala com o chip. Caderno existe.
