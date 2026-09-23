# S7 — Robótica de bancada

**80 h.** Assume S5 fechado. Um mecanismo — diferencial recomendado.

Robô é planta + estimativa + controle + fail-safe. ROS 2 é barramento, não malha.

Cinemática só do mecanismo da mesa. Odometria calibrada (2 m em linha, 360). Incerteza e viés de IMU. Controle reusa a planta do S5. ROS 2: node, topic, TF, QoS, launch. Fail-safe: morte do nó, perda de pose, E-stop.

Aceite: log de pose; erro da reta/giro; fail-safe observado.

SLAM, LiDAR e visão no núcleo estão em RECUSAS.md.
