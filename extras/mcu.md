# Família de MCU

Uma: **STM32F4 ou STM32G4**, placa Nucleo.

## Por que esta e não outra

- Reference Manual público e denso — o texto-eixo do S2.
- Cortex-M com NVIC, DMA, timers de verdade.
- FreeRTOS com port oficial.
- Encapsulamento soldável em 2 L no S4 (LQFP), sem BGA.

## O que cada documento responde

| Documento | Responde |
|---|---|
| Datasheet do encapsulamento | Pino, tensão absoluta, corrente, envelope térmico |
| Reference Manual | Registrador, clock tree, periférico |
| Programming manual / ARM ARM | Instrução, fault, stacked frame |
| HAL / Cube | Andaime. Não é a disciplina |

Confundi-los gera PCB e firmware incompatíveis.

## Recusa

Arduino como eixo. ESP32 como *segundo* MCU no S1–S5. Trocar F4 por G4 no meio do S2 é recomeçar o RM — escolha uma e fique.
