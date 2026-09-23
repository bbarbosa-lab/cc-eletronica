# S3 — Firmware, drivers e RTOS

**80 h.** Assume aceite S2.

Até aqui o programa é um laço. Máquina e robô são vários prazos ao mesmo tempo. RTOS sem análise de prioridade é delay() com nome caro.

## Estudar (com causa)

| Tópico | Por que está na grade |
|---|---|
| Camadas registrador → driver → serviço → aplicação | Sem fronteira o S8 vira um .c de quatro mil linhas |
| Buffer circular, DMA vs CPU, back-pressure | Perda de amostra é falha de requisito |
| FreeRTOS: task, fila, mutex, inversão, idle | Concorrência com memória curta |
| Stack high-water, overflow ensaiado, heap evitado | Overflow não ensaiado aparece no campo |
| Watchdog, brown-out, reset reason | Modo para quando o software mente ou a tensão cai |
| Log com tempo; assert com política debug/release | Sem log o S8 não se investiga |
| Update e SWD de campo | Canal que o threat model do S5 aponta |
| Threat model mínimo do canal local | Recusa do dashboard aberto |

Prática: três tasks, fila, watchdog, overflow de stack induzido, driver de sensor em pasta própria.

Aceite: diagrama de tasks com deadline medido; parágrafo fila cheia; log da falha de stack.

Texto-eixo: Elecia White; docs FreeRTOS Cortex-M.
