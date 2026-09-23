# Linha — Robô móvel

## O que esta linha prova

Pose honesta. Odometria calibrada (reta 2 m, giro 360°, erro anotado). Controle reusa a planta do S5. ROS 2 como barramento, não como malha. Fail-safe filmado (morte do nó de controle).

## O que não prova

SLAM, LiDAR, visão como núcleo. Braço de 6 eixos sem a malha do S5.

## Aceite específico além do gate

- Log de pose com unidade.
- Erro da reta e do giro.
- Vídeo da parada quando o nó morre.
