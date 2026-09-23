# S3 — Firmware, drivers e RTOS

**80 h.** Fonte: grade Hardware Master, bloco S3.

Assume aceite S2.

## Por que existe

Até aqui o programa é um laço. Máquina e robô são vários prazos ao mesmo tempo: amostrar, comunicar, vigiar, registrar. RTOS sem análise de prioridade é `delay()` com nome caro.

## Estudar (com causa)

| Tópico | Por que está na grade |
|---|---|
| Camadas: registrador → driver → serviço → aplicação | Sem fronteira o S8 vira um `.c` de quatro mil linhas |
| Buffer circular, DMA vs CPU, back-pressure | Perda de amostra é falha de requisito, não azar |
| FreeRTOS: task, fila, mutex, inversão, idle | Concorrência com memória curta |
| Stack high-water, overflow ensaiado, heap evitado | Overflow não ensaiado aparece no campo |
| Watchdog, brown-out, reset reason | Modo para quando o software mente ou a tensão cai |
| Log com tempo e nível; assert com política debug/release | Sem log o S8 não se investiga |
| Update e SWD de campo | SWD aberto é o canal que o threat model do S5 aponta |
| Threat model mínimo do canal local | Recusa do dashboard aberto |

## Prática obrigatória

Três tasks, fila, watchdog. Overflow de stack induzido. Driver de sensor em pasta própria.

## Aceite

Diagrama de tasks com deadline medido; parágrafo "fila cheia"; log da falha de stack.

## Texto-eixo

Elecia White — *Making Embedded Systems*. Documentação FreeRTOS do port Cortex-M. Valvano como consulta de timer/ISR.

## O que o S4 assume

Tempo é requisito escrito. Driver testável existe. Watchdog não foi chamado de "segurança".
