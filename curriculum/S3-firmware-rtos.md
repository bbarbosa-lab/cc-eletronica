# S3 — Firmware, drivers e RTOS

**80 h.**

Camadas: registrador → driver → serviço → aplicação. FreeRTOS com prioridade, fila, inversão, watchdog. Heap evitado no laço. Threat model mínimo do canal local.

## Aceite

Diagrama de tasks com deadline medido; parágrafo “fila cheia”; log da falha de stack.
