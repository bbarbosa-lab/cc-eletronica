# Recusas

Tópico entra se destrava o semestre seguinte **ou** evita um modo de falha que o software sozinho não vê. O resto é moda.

## Recusado no eixo inteiro

| De fora | Motivo |
|---|---|
| Arduino como eixo | Esconde registrador, clock e linker |
| Segundo MCU no S0–S5 | Trocar de família é recomeçar o Reference Manual |
| Blink / foto de protoboard como portfólio | S0–S2 são caderno |
| MQTT no lugar de interlock | Camada errada da máquina |
| Watchdog chamado de “segurança” | Safety ≠ security |
| Kalman de biblioteca antes de \(G(s)\) | Filtro cosmética |
| SLAM / visão / LiDAR no núcleo | Exigem pose honesta |
| Três fieldbuses rasos | Um profundo ensina timeout |
| NR-12 como disciplina de assinatura | Consciência no S6; habilitação é outro diploma |
| IEC 62443 completa | Threat model de uma página até existir sistema no S8 |
| 127/220 V na mesa | Fora do teto; só tomada da fonte e do ferro |
| Kit combo / quatro cientistas / Tesla coil | Passivo duplicado, Arduino no eixo, zero STM32 |
| Fonte sem OCP | Curto vira fumaça |
| Scope sem banda no manual | Não mede o que S2 e S5 exigem |
| Impressora 3D / CNC como semestre | Meio, não disciplina |

## Recusado em Circuitos Elétricos (S0)

A disciplina universitária *Circuitos Elétricos II* frequentemente inclui itens que **este perfil não paga agora**. Ficam nomeados para ninguém achar que “faltou o capítulo”.

| De fora do S0 | Por quê | Quando (se um dia) |
|---|---|---|
| Circuitos trifásicos equilibrados / potência trifásica | Distribuição e máquinas; teto da mesa é 24 V didático | Fora. Não é pré-req de MCU |
| Fourier series / transform como curso | DSP e potência; S4 precisa de Laplace operacional, não de espectro completo | Depois de \(G(s)\) honesto, se o capstone pedir filtro |
| Two-port formal (z, y, h, ABCD) | Instrumentação e RF | Fora do núcleo |
| Máquinas elétricas de rede | Atribuição de EE; 127/220 V | Fora |
| Linhas de transmissão / modelo distribuído | O modelo deste curso é **concentrado** | Fora |
| Memristor / elementos de moda | Não destrava S1 | Fora |
| PSpice como substituto da mão | Simulação confirma; não substitui KCL no papel | Ferramenta auxiliar no S0-B |

Referência do recorte: ementa Unicamp EA513 e Nilsson/Riedel cobrem trifásico e Fourier; MIT 6.002 não faz da potência o eixo. Este currículo segue o segundo recorte com a profundidade de análise do primeiro **até segunda ordem e fasor operacional**.
