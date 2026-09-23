# CC — Eletrônica

**Hardware Master.** Eletrônica para quem estuda Ciência da Computação.

Currículo **fechado**: oito semestres + uma fundação de circuitos elétricos. Não é awesome-list. Não equivale a diploma de Engenharia Elétrica, Eletrônica ou ECA. Não autoriza ART.

> Como uma pessoa de Ciência da Computação constrói sistemas que fecham malha com o mundo físico.

Regra de ouro: **explicar o modelo + implementar + medir + induzir falha + documentar a decisão.** LED aceso e tutorial reproduzido não fecham capítulo.

Repositório privado enquanto o contrato e o S1 estiverem em revisão.

---

## O que este currículo é

Formação **paralela** à graduação em CC. A CC permanece o núcleo (algoritmo, estrutura, SO, rede, correção). Este eixo ensina a representação que a CC não cobra com ferro na mesa: tensão, corrente, energia armazenada, transitório, registrador, deadline, planta, modo de máquina.

Público: estudante ou egresso de CC com disposição de bancada. Não assume diploma de engenharia.

## O que este currículo não é

- Bacharelado em Engenharia Elétrica / Eletrônica / ECA
- Curso de instalações 127/220 V, máquinas de rede ou NR-12 assinada
- Especialização “Embarcados” da UBL (lista de playlists sem aceite)
- Coleção de placas e de MCUs

Leia [LIMITES_LEGAIS.md](LIMITES_LEGAIS.md) antes de se apresentar no mercado.

---

## Ordem causal (não é preferência pedagógica)

```
Circuitos elétricos (fundação)
    → bancada + C no metal + analógica I
        → digital + instrumento + MCU
            → firmware / RTOS
                → PCB + modelo G(s)
                    → malha medida + canal
                        → automação  |  robótica   (uma linha no capstone)
                            → sistema + tese + falha + abuso
```

Eletrônica analógica e digital **presupõem** circuitos elétricos. Quem começa no transistor sem KCL, energia em C/L e primeira ordem está decorando esquema.

A fundação não é “eletrotécnica de potência”. É a disciplina de *análise de circuitos* que Unicamp (EA513), Nilsson/Riedel e MIT 6.002 tratam como primeiro curso: modelo concentrado, leis, métodos, transitório, fasor operacional. Trifásico de distribuição, Fourier completo e two-port formal ficam de fora — ver [RECUSAS.md](RECUSAS.md).

---

## Mapa

| Código | Centro | Artefato de aceite | Público? |
|---|---|---|---|
| **S0** | Circuitos elétricos | caderno de análise + RC/RL medido + Thévenin medido | não |
| **S1** | Bancada, C no metal, analógica I | previsto vs medido + `.map` + HardFault | não |
| **S2** | Digital, instrumento, MCU | captura + periférico pelo Reference Manual | não |
| **S3** | Firmware e RTOS | tasks + deadline + watchdog + superfície serial | lab |
| **S4** | PCB e Controle I | Gerber + \(G(s)\) escrito | se passar no gate |
| **S5** | Controle II e canal | degrau medido + falha de canal | sim, se gate |
| **S6** | Automação de máquina | modos + interlock ensaiado | sim |
| **S7** | Robótica de bancada | pose honesta + fail-safe | sim |
| **S8** | Capstone | um sistema + tese + falha + abuso + inglês | peça central |

Carga declarada: **~720 h** (S0 ~80 h + S1–S8 ~640 h), 8–12 h/semana, paralelo à CC.

- Fundação: [foundations/circuitos-eletricos/](foundations/circuitos-eletricos/README.md)
- Semestres: [curriculum/](curriculum/)
- Matemática que destrava S4: [math/antes-do-S4.md](math/antes-do-S4.md)
- Mesa: [extras/bancada.md](extras/bancada.md)
- Contrato: [PRINCIPIOS.md](PRINCIPIOS.md) · [RECUSAS.md](RECUSAS.md) · [QUALITY_GATE.md](QUALITY_GATE.md)

---

## Especializações (depois do S5, uma no S8)

1. Produto embarcado — integridade de firmware, update, identidade
2. Célula de automação — modos, IEC 61131, MCU vs CLP
3. Robô móvel — odometria, ROS 2 como barramento, fail-safe

Três pela metade falha o capstone.

---

## Família de MCU

Uma só até o primeiro HardFault e o primeiro periférico lido no Reference Manual: **STM32F4 ou G4** (Nucleo). Trocar de família no S1–S5 é recomeçar o RM.

---

## Como estudar

```
teoria → exercício à mão → implementar → medir → falhar de propósito → documentar
```

Cursos em vídeo são insumo. O semestre fecha no **aceite**, não na playlist.

Língua: português na mesa. Inglês no datasheet, no Reference Manual e num parágrafo de decisão de cada artefato público.

---

## Fontes da grade (não são o currículo)

A grade foi fechada a partir dos manuais Hardware Master (set/2026) e cruzada com ementas de análise de circuitos (Unicamp EA513, Nilsson & Riedel *Electric Circuits*, MIT 6.002). O repositório não reproduz livro-texto. Aponta o que estudar, por que existe neste perfil, e o que prova que fechou.
