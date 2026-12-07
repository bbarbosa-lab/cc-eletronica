# S5 — Controle II e canal

**80 h.** Fonte: grade Hardware Master, bloco S5.

Assume \(G(s)\) escrito e timer do MCU no laço.

## Por que existe

S4 deu equação e cobre. S5 fecha a malha no motor real e admite que o mundo mente: sensor solto, fila cheia, barramento aberto. Sem este semestre automação e robótica são coreografia.

## Estudar (com causa)

| Tópico | Por que está na grade |
|---|---|
| PID: P, I, D, anti-windup, D filtrada, saturação | Ki até parar de oscilar é o anti-padrão |
| Discretização: Euler explícito/implícito e Tustin | O controlador digital precisa de uma lei discreta explícita |
| Transformada Z introdutória e polos discretos | Relaciona dinâmica discreta e estabilidade |
| Amostragem, aliasing e filtro anti-alias | A taxa de amostragem limita o que pode ser observado |
| Quantização de ADC/PWM e resolução efetiva | O controlador opera com valores finitos |
| Jitter, atraso computacional e período real do laço | O tempo de execução altera a malha implementada |
| Degrau simulado versus medido; mismatch | Escrever o quanto o modelo mente |
| Sensor lost e modo fault da malha | Integrar erro cego acelera o motor |
| Espaço de estados — ideia; Kalman só se o PID já for honesto | Evita filtro cosmética |
| Um barramento de campo: CAN **ou** Modbus — um | Máquina não fala USB |
| Falha de canal ensaiada | Puxar o cabo é o laboratório |
| Identidade mínima no update ou no tópico de comando | Quem fala com o setpoint |

## Prática obrigatória

PID no timer do MCU, encoder na realimentação, gráfico com eixos. Desconectar sensor. Derrubar o barramento. Comparar pelo menos uma discretização (Euler ou Tustin) e documentar o período de amostragem efetivamente observado.

PID no `loop()` com \(T_s\) variável (padrão Arduino / muitos tutoriais) **não fecha**. O período de amostragem é requisito.

## Aceite

\(T_s\) justificado; overshoot/settling anotados; vídeo ou figura da saturação; log da falha de canal.

## Texto-eixo

Ogata / Åström — PID e discretização. Datasheet do transceiver CAN ou do chip Modbus escolhido.


## Implementação digital e evidências

Na implementação do controlador, documente:

- método de discretização escolhido (Euler ou Tustin) e justificativa;
- equação discreta implementada, com unidades e convenção de sinais;
- período de amostragem configurado e período efetivamente medido;
- resolução do ADC e do PWM e efeito da quantização;
- atraso de cálculo e jitter observados;
- saturação do atuador e comportamento do anti-windup;
- diferença entre resposta simulada e resposta medida.

A transformada Z deve ser utilizada como ferramenta introdutória para interpretar polos e estabilidade em tempo discreto, sem sugerir que uma verificação isolada substitui a análise da malha completa.
