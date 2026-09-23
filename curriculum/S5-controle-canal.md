# S5 — Controle II e canal

**80 h.** Fonte: grade Hardware Master, bloco S5.

Assume \(G(s)\) escrito e timer do MCU no laço.

## Por que existe

S4 deu equação e cobre. S5 fecha a malha no motor real e admite que o mundo mente: sensor solto, fila cheia, barramento aberto. Sem este semestre automação e robótica são coreografia.

## Estudar (com causa)

| Tópico | Por que está na grade |
|---|---|
| PID: P, I, D, anti-windup, D filtrada, saturação | Ki até parar de oscilar é o anti-padrão |
| Degrau simulado versus medido; mismatch | Escrever o quanto o modelo mente |
| Sensor lost e modo fault da malha | Integrar erro cego acelera o motor |
| Espaço de estados — ideia; Kalman só se o PID já for honesto | Evita filtro cosmética |
| Um barramento de campo: CAN **ou** Modbus — um | Máquina não fala USB |
| Falha de canal ensaiada | Puxar o cabo é o laboratório |
| Identidade mínima no update ou no tópico de comando | Quem fala com o setpoint |

## Prática obrigatória

PID no timer do MCU, encoder na realimentação, gráfico com eixos. Desconectar sensor. Derrubar o barramento.

PID no `loop()` com \(T_s\) variável (padrão Arduino / muitos tutoriais) **não fecha**. O período de amostragem é requisito.

## Aceite

\(T_s\) justificado; overshoot/settling anotados; vídeo ou figura da saturação; log da falha de canal.

## Texto-eixo

Ogata / Åström — PID e discretização. Datasheet do transceiver CAN ou do chip Modbus escolhido.
