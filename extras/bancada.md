# Bancada

Teto da mesa deste currículo. Detalhe operacional em `Bancada_Hardware_Master.pdf` (19/09/2026).

## O que entra

- Fonte com **OCP** visível. Primeira energia sempre em 50 mA.
- DMM com fusível inteiro. Manual da escala e do RMS.
- Protoboard + jumpers que você inspeciona (trilha partida é "Ohm falhou").
- Ferro com descanso, ponta limpa, solda de qualidade conhecida.
- Nucleo STM32F4 ou G4 + ST-Link (embutido no Nucleo).
- Osciloscópio com banda declarada no manual — obrigatório a partir do S2 se o aceite pedir captura analógica. Analisador lógico barato cobre o barramento.

## Tensão

USB, 5 V, 12 V, no máximo 24 V didático. 127/220 V só na tomada da fonte e do ferro. Motor de rede, quadro de comando e "caneta 500 V" ficam fora.

## O que não entra como compra do eixo

- Kit combo de quatro cientistas / Tesla coil / Arduino como eixo.
- Segunda família de MCU no S1–S5.
- Fonte sem OCP.
- Scope sem banda no manual.

## Hábito da primeira energia

1. OCP baixo.
2. Polaridade antes do clip.
3. GND comum consciente.
4. Caderno aberto antes do LED.
5. Sobe corrente só quando o trilho está certo e a corrente de vazio faz sentido (Nucleo: dezenas de mA, não 1 A).
