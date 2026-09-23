# S2 — Digital, instrumentação e microcontrolador

**80 h.** Fonte: Hardware_Master_Grade.pdf (19/09/2026), bloco S2.

Assume aceite S1 e tau no caderno (S0 cap. 07).

## Por que existe

Analógica diz o nível. Digital diz o instante. O MCU é o lugar onde a CC encontra o pino. Sem instrumento, SPI funcionou é folklore. Sem Reference Manual, CubeMX vira a disciplina.

Eletrônica digital neste perfil é a abstração de níveis (6.002 aula 4, sem VLSI): VIL, VIH, margem, open-drain, Schmitt. CMOS interno fica no RM.

## Estudar (com causa)

| Tópico | Por que está na grade |
|---|---|
| Níveis lógicos, margem, open-drain, Schmitt | 5 V em pino 3V3 é modo de falha clássico |
| PWM: frequência, duty, resolução do timer | Atuador contínuo do motor e do LED de potência |
| UART, SPI, I2C — fio, frame, clock, ACK | Protocolo não é biblioteca; é sequência no fio |
| Osciloscópio: ponta 10x, terra, trigger, coupling | Único testemunho do tempo |
| Analisador lógico e decodificação de barramento | Onde o frame SPI mente |
| Amostragem e alias | ADC e scope mentem quando Ts é preguiçoso |
| Clock tree, PLL, consumo vs frequência | Clock errado quebra baud e timer do PID |
| GPIO, EXTI, timer, ADC, DMA no RM | DMA impede o laço de virar bit-bang |
| NVIC, prioridade, ISR curta | Jitter da malha nasce aqui |
| Datasheet do encapsulamento vs RM | Um responde pino e tensão; o outro, registrador |

## Prática e aceite

PWM no scope com duty anotado. Um barramento capturado. ADC+DMA com unidade no eixo. ISR sem delay(). Relatório de duas páginas citando o RM; uma captura com eixo; corrente sleep vs run anotada.
