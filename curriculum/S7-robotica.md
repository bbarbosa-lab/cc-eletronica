# S7 — Robótica de bancada

**80 h.** Fonte: grade Hardware Master, bloco S7.

Assume S5 fechado. Um mecanismo — base diferencial recomendada, salvo ADR explícito por braço.

## Por que existe

Robô é planta + estimativa + controle + fail-safe. Visão e SLAM escondem odometria mentirosa. ROS 2 é barramento de software, não milagre de controle. Este semestre aplica S5 no mecanismo, não abre faculdade nova.

## Estudar (com causa)

| Tópico | Por que está na grade |
|---|---|
| Cinemática só do mecanismo da mesa | Equação que você pode calibrar |
| Odometria, calibração de raio e via | Teste: 2 m em linha e 360° |
| Incerteza e viés de IMU | IMU crua diverge; fusão sem ruído é cosmética |
| Controle de velocidade/posição sobre a planta do S5 | Reusa PID e \(T_s\) |
| ROS 2: node, topic, TF, QoS, launch | QoS importa quando o Wi-Fi mente |
| Fail-safe: morte do nó, perda de pose, E-stop | Robô que continua sem controle é o oposto do ofício |

## Prática obrigatória

Reta e giro medidos. Arquitetura de nós desenhada. Matar o nó de controle e filmar a parada.

## Aceite

Log de pose; erro da reta/giro; fail-safe observado.

## Texto-eixo

Lynch & Park — capítulos do mecanismo escolhido. Documentação ROS 2 da distribuição pinada no SBC.

SLAM, LiDAR e visão no núcleo estão em [RECUSAS.md](../RECUSAS.md).
