# C-Eletrônica

<div align="center">

# HARDWARE · FIRMWARE · SISTEMAS FÍSICOS

**Uma trilha independente de formação complementar para estudantes de Ciência da Computação que desejam compreender, projetar e desenvolver sistemas eletrônicos e embarcados.**

![Captura real do KiCad PCB Editor mostrando o projeto open-source Glasgow](https://upload.wikimedia.org/wikipedia/commons/5/50/KiCad_V6_PCB_Full_View.png)

<sub>Captura real do KiCad V6 — projeto Glasgow. Autor: Jon Neal. Licença <a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a>. <a href="https://commons.wikimedia.org/wiki/File:KiCad_V6_PCB_Full_View.png">Fonte e atribuição</a>.</sub>

[Currículo](#currículo) · [Matriz de competências](MATRIZ_COMPETENCIAS.md) · [Projetos](projects/README.md) · [Fontes](FONTES.md)

</div>

---

**Hardware Master.** Eletrônica para quem estuda Ciência da Computação.

Currículo **fechado**: uma fundação de circuitos elétricos + oito semestres. Não é awesome-list. Não equivale a diploma de Engenharia Elétrica, Eletrônica ou de Controle e Automação. Não autoriza ART.

> Como uma pessoa de Ciência da Computação constrói sistemas que fecham malha com o mundo físico.

Regra de ouro: **explicar o modelo → implementar → medir → induzir falha → documentar a decisão.** LED aceso e tutorial reproduzido não fecham capítulo.

Repositório público e independente. O conteúdo é um currículo de estudos, não uma certificação acadêmica ou habilitação profissional.

---

## Visão geral

| Indicador | Escopo |
|---|---|
| Estrutura | Fundação S0 + oito etapas S1–S8 |
| Carga declarada | ~720 h |
| Ritmo previsto | 8–12 h/semana |
| Plataforma de referência | STM32F4 ou STM32G4 |
| Áreas | Circuitos, eletrônica, firmware, PCB, controle, automação e robótica |
| Público | Estudantes e egressos de Ciência da Computação |

## O que este currículo é

Formação **paralela** à graduação em CC. A CC permanece o núcleo (algoritmo, estrutura, SO, rede, correção). Este eixo ensina a representação que a CC não cobra com ferro na mesa: tensão, corrente, energia armazenada, transitório, registrador, deadline, planta, modo de máquina.

Público: estudante ou egresso de CC com disposição de bancada. Não assume diploma de engenharia.

Carga declarada: **~720 h** (S0 ~80 h + S1–S8 ~640 h), 8–12 h/semana, paralelo à CC.

## O que este currículo não é

- Bacharelado em Engenharia Elétrica / Eletrônica / ECA
- Curso de instalações 127/220 V, máquinas de rede ou NR-12 assinada
- Especialização "Embarcados" estilo playlist sem aceite
- Coleção de placas e de MCUs

Leia [LIMITES_LEGAIS.md](LIMITES_LEGAIS.md) antes de se apresentar no mercado.

---

## Arquitetura curricular

A sequência abaixo representa dependências técnicas. Não é uma lista de assuntos intercambiáveis.

```mermaid
flowchart TD
    S0["S0 · Circuitos elétricos"] --> S1["S1 · Bancada e analógica"]
    S1 --> S2["S2 · Digital, instrumentos e MCU"]
    S2 --> S3["S3 · Firmware e RTOS"]
    S3 --> S4["S4 · PCB e modelo de controle"]
    S4 --> S5["S5 · Controle e canal"]
    S5 --> S6["S6 · Automação"]
    S5 --> S7["S7 · Robótica"]
    S6 --> S8["S8 · Capstone"]
    S7 --> S8
```

### Método de aprendizagem

```mermaid
flowchart LR
    A["Explicar o modelo"] --> B["Implementar"]
    B --> C["Medir"]
    C --> D["Induzir uma falha"]
    D --> E["Documentar a decisão"]
    E --> A
```

## Ordem causal (não é preferência pedagógica)

```
Circuitos elétricos (S0 — fundação)
    → bancada + C no metal + analógica I
        → digital + instrumento + MCU
            → firmware / RTOS
                → PCB + modelo G(s)
                    → malha medida + canal
                        → automação  |  robótica   (uma linha no capstone)
                            → sistema + tese + falha + abuso
```

Eletrônica analógica e digital **pressupõem** circuitos elétricos. Quem começa no transistor sem KCL, energia em C/L e primeira ordem está decorando esquema.

A fundação não é eletrotécnica de potência. É a disciplina de *análise de circuitos* que Unicamp (EA513), USP (LOM3262), Nilsson/Riedel e MIT 6.002 tratam como primeiro curso: modelo concentrado, leis, métodos, transitório, fasor operacional. Trifásico de distribuição, Fourier completo e two-port formal ficam de fora — ver [RECUSAS.md](RECUSAS.md).

---

## Como ler a grade

Cada linha tem causa: ou destrava o semestre seguinte, ou evita um modo de falha que o software sozinho não vê.

Formato das tabelas (espelho estrutural do OSSU-BR, conteúdo fechado e com aceite):

| Campo | Significado |
|---|---|
| Etapa | Código do semestre |
| Núcleo | O que se estuda |
| Pré-requisitos | O que precisa existir *como evidência*, não como playlist assistida |
| Texto-eixo | Livro / manual que carrega o semestre |
| Aceite | O artefato que fecha. Sem ele o semestre não aconteceu |

---

## Mapa

| Código | Centro | Artefato de aceite | Público? |
|---|---|---|---|
| **S0** | Circuitos elétricos | caderno de análise + RC/RL medido + Thévenin medido | não |
| **S1** | Bancada, C no metal, analógica I | previsto vs medido + `.map` + HardFault | não |
| **S2** | Digital, instrumento, MCU | captura + periférico pelo Reference Manual | não |
| **S3** | Firmware e RTOS | tasks + deadline + watchdog + superfície serial | lab |
| **S4** | PCB e Controle I | Gerber + G(s) escrito | se passar no gate |
| **S5** | Controle II e canal | degrau medido + falha de canal | sim, se gate |
| **S6** | Automação de máquina | modos + interlock ensaiado | sim |
| **S7** | Robótica de bancada | pose honesta + fail-safe | sim |
| **S8** | Capstone | um sistema + tese + falha + abuso + inglês | peça central |

```
S0 permanente DC     → S1 divisor, LED, pull-up
S0 C e τ             → S1 decoupling, bounce; S2 amostragem
S0 Thévenin          → S2 o que o pino “vê”; S4 driver
S0 2ª ordem + G(s)   → S4 modelo do motor
S0 fasor             → filtro anti-alias, ideia de Z_C(jω)
```

---

## Currículo

### Fundação — S0 Circuitos elétricos

| Etapa | Núcleo | Pré-requisitos | Texto-eixo | Aceite |
|---|---|---|---|---|
| S0 | Modelo concentrado, KCL/KVL, nodal/malha, Thévenin/Norton, C/L, 1ª e 2ª ordem, fasor operacional, Laplace/G(s) | Aritmética. EDO antes dos caps. 07–10 (pode vir da CC) | Nilsson & Riedel (recortado). MIT 6.002 como insumo. Ementa cruzada com Unicamp EA513 e USP LOM3262 | [ACEITE.md](foundations/circuitos-eletricos/ACEITE.md) |

Capítulos: [foundations/circuitos-eletricos/](foundations/circuitos-eletricos/README.md).

Ficha: [curriculum/S0-circuitos-eletricos.md](curriculum/S0-circuitos-eletricos.md).

### 1ª etapa — Bancada e silício

| Etapa | Núcleo | Pré-requisitos | Texto-eixo | Aceite |
|---|---|---|---|---|
| S1 | Bancada 5/12/24 V, Ohm no ferro, RC, chave, C no metal, `.map`, HardFault | S0 caps. 01–05 em andamento | K&R. Art of Electronics (consulta). RM: memória e GPIO | caderno + `.map` + HardFault |
| S2 | Níveis lógicos, PWM, UART/SPI/I²C no fio, scope, clock tree, ADC+DMA, NVIC | Aceite S1. τ no caderno | RM do *seu* STM32 + datasheet + manual do scope | captura com eixo + página que cita o RM |

- [curriculum/S1-bancada-c-analogica.md](curriculum/S1-bancada-c-analogica.md)
- [curriculum/S2-digital-mcu.md](curriculum/S2-digital-mcu.md)

### 2ª etapa — Tempo e modelo

| Etapa | Núcleo | Pré-requisitos | Texto-eixo | Aceite |
|---|---|---|---|---|
| S3 | Camadas firmware, fila, FreeRTOS, stack, watchdog, threat model mínimo | Aceite S2. ISR curta já existe | Elecia White. Docs FreeRTOS Cortex-M | tasks + deadline medido + overflow ensaiado |
| S4 | PCB 2 L fabricável + EDO + Laplace operacional + G(s) de motor DC | S0 caps. 07–10. [math/antes-do-S4.md](math/antes-do-S4.md) | KiCad + regra da fábrica. Ogata ou Åström caps. 1–4 | ERC limpo + Gerber no viewer + G(s) com hipótese |

- [curriculum/S3-firmware-rtos.md](curriculum/S3-firmware-rtos.md)
- [curriculum/S4-pcb-controle-I.md](curriculum/S4-pcb-controle-I.md)

### 3ª etapa — Malha e máquina

| Etapa | Núcleo | Pré-requisitos | Texto-eixo | Aceite |
|---|---|---|---|---|
| S5 | PID honesto, degrau simulado vs medido, sensor lost, um fieldbus, falha de canal | G(s) escrito. Timer do MCU no laço | Ogata / Åström — PID e discretização | Ts justificado + overshoot anotado + log da falha |
| S6 | Camadas de máquina, IEC 61131, modos, interlock, MCU vs CLP, NR-12 como limite | Malha do S5 existe | IEC 61131-3 (leitura dirigida) + CODESYS | modos + "tira o permissivo → saída cai" |

- [curriculum/S5-controle-canal.md](curriculum/S5-controle-canal.md)
- [curriculum/S6-automacao.md](curriculum/S6-automacao.md)

### 4ª etapa — Mecanismo e ofício

| Etapa | Núcleo | Pré-requisitos | Texto-eixo | Aceite |
|---|---|---|---|---|
| S7 | Cinemática do mecanismo da mesa, odometria, ROS 2 como barramento, fail-safe | S5 fechado. Um mecanismo | Lynch & Park (só o mecanismo). ROS 2 da distro pinada | log de pose + erro da reta/giro + parada filmada |
| S8 | Um sistema, uma tese, uma falha, um abuso, um parágrafo em inglês | Uma especialização escolhida. Sem framework novo | Os textos-eixo da linha | [QUALITY_GATE.md](QUALITY_GATE.md) completo |

- [curriculum/S7-robotica.md](curriculum/S7-robotica.md)
- [curriculum/S8-capstone.md](curriculum/S8-capstone.md)

S6 e S7 podem densificar em paralelo **depois** da malha. Não antes.

---

## Competências por etapa

A matriz de competências explicita o que é introduzido, aplicado e aprofundado em cada etapa. Ela complementa as fichas sem substituir os critérios de aceite.

Consulte [MATRIZ_COMPETENCIAS.md](MATRIZ_COMPETENCIAS.md).

---

## Especializações (depois do S5, uma no S8)

| Linha | O que prova | Arquivo |
|---|---|---|
| Produto embarcado | integridade de firmware, update, identidade | [specializations/produto-embarcado.md](specializations/produto-embarcado.md) |
| Célula de automação | modos, IEC 61131, MCU vs CLP | [specializations/celula.md](specializations/celula.md) |
| Robô móvel | odometria, ROS 2 como barramento, fail-safe | [specializations/robo-movel.md](specializations/robo-movel.md) |

Três pela metade falha o capstone.

---

## Família de MCU

Uma só até o primeiro HardFault e o primeiro periférico lido no Reference Manual: **STM32F4 ou G4** (Nucleo). Trocar de família no S1–S5 é recomeçar o RM. Detalhe em [extras/mcu.md](extras/mcu.md).

---

## Como estudar

```
teoria → exercício à mão → implementar → medir → falhar de propósito → documentar
```

Cursos em vídeo são insumo. O semestre fecha no **aceite**, não na playlist.

Língua: português na mesa. Inglês no datasheet, no Reference Manual e num parágrafo de decisão de cada artefato público.

S0–S2 não vão à vitrine. O mercado lê o que passar no [QUALITY_GATE.md](QUALITY_GATE.md) a partir do S3/S4.

---

## Contrato

- [PRINCIPIOS.md](PRINCIPIOS.md) — dez regras não negociáveis
- [RECUSAS.md](RECUSAS.md) — o que fica de fora, e por quê
- [QUALITY_GATE.md](QUALITY_GATE.md) — checklist do artefato público
- [LIMITES_LEGAIS.md](LIMITES_LEGAIS.md) — Crea/ART, NR-10, NR-12
- [FONTES.md](FONTES.md) — ementas e manuais que fecharam o recorte
- [MATRIZ_COMPETENCIAS.md](MATRIZ_COMPETENCIAS.md) — competências por etapa
- [ASSETS.md](ASSETS.md) — origem, autoria e licenças dos recursos visuais

Mesa: [extras/bancada.md](extras/bancada.md).
Bibliografia: [extras/bibliografia.md](extras/bibliografia.md).
Matemática que destrava S4: [math/antes-do-S4.md](math/antes-do-S4.md).
Projetos: [projects/README.md](projects/README.md).

---

## Fontes da grade (não são o currículo)

A grade S1–S8 foi fechada a partir dos manuais Hardware Master (18–19/09/2026). O S0 foi desenhado em seguida — a grade original começava na bancada — porque eletrônica analógica e digital **não dispensam** análise de circuitos.

O recorte do S0 cruza Unicamp EA513, USP LOM3262, Nilsson & Riedel e MIT 6.002. O repositório não reproduz livro-texto. Aponta o que estudar, por que existe neste perfil, e o que prova que fechou.
