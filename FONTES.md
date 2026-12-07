# Fontes do recorte

Este arquivo documenta **o que foi consultado para fechar o recorte**, não o que o estudante precisa ler inteiro. Playlist e livro-texto continuam insumo. Aceite continua sendo caderno e medição.

## Manuais do programa (18–19/09/2026)

| Arquivo | Papel |
|---|---|
| Hardware_Master.pdf | Manifesto e recorte do eixo paralelo à CC |
| Hardware_Master_Grade.pdf | S1–S8: o que estudar, por quê, o que prova que fechou (~640 h) |
| Hardware_Master_S1.pdf | Capítulo completo do S1 (bancada, C no metal, analógica I) |
| Bancada_Hardware_Master.pdf | Teto da mesa, OCP, instrumentos |

A grade original **não tinha S0**. Circuitos elétricos entrou como fundação porque eletrônica analógica e digital operam sobre o modelo concentrado — sem ele o S1 vira receita.

## Ementas universitárias de Circuitos Elétricos (S0)

Cruzadas em setembro/2026. O S0 **não copia** nenhuma delas por inteiro.

| Fonte | O que entrou | O que ficou de fora |
|---|---|---|
| Unicamp EA513 (catálogo 2025) — Elementos e leis; métodos algébricos e matriciais; circuitos dinâmicos; circuitos monofásicos | Quase todo o núcleo até senoidal monofásica | Matriz de incidência formal, Tellegen como eixo, trifásico (aparece em outras disciplinas da FEEC, não no recorte deste perfil) |
| USP LOM3262 — elementos, Ohm, KCL/KVL, Y-Δ, nodal/malha, teoremas, C/L, 1ª/2ª ordem, SPICE, fasores, H(jω), ressonância, filtros, potência CA, transformador | Até filtros passivos de 1ª ordem e potência num ramo | Transformador como disciplina, laboratório de osciloscópio (vai para o S2) |
| Univesp EEC001 — grandezas, geradores, KCL/KVL, nodal/malha, 1ª ordem, Laplace, função de rede | Laplace operacional e G(s) como ponte para S4 | Quadripolo formal |
| UFSJ Circuitos I (2025.2) — segurança, resistivo, teoremas, C/L, 1ª ordem, fasores, potência média | Segurança de bancada de baixa tensão | Correção de fator de potência de instalação |
| MIT 6.002 (OCW, Agarwal) — lumped abstraction, nodal, Thévenin, 1ª/2ª ordem, senoidal, impedância, filtros, amp-op | O acordo de modelo e a ordem pedagógica | Abstração digital MOSFET e small-signal (S1/S2, não S0) |
| Nilsson & Riedel, *Electric Circuits* | Texto-eixo de análise | Capítulos de trifásico, Fourier completo, two-port |

## Eletrônica, MCU, controle (S1–S8)

Não são ementas copiadas. São o que a grade Hardware Master já fechou, conferido contra prática de curso:

- Eletrônica analógica I = dispositivo como *elemento* sobre o modelo do S0 (diodo, LED, BJT/MOSFET como chave). Não é curso de polarização de amplificador discreto.
- Eletrônica digital = abstração de níveis + margem + open-drain + Schmitt. CMOS interno fica no RM, não num segundo livro de VLSI.
- MCU = uma família, Reference Manual como texto, HAL como andaime.
- Firmware / RTOS = FreeRTOS no Cortex-M com deadline medido, não API decorada.
- Controle = G(s) escrito + PID no timer do MCU + degrau medido. Ogata ou Åström, não biblioteca "PID_v1" no loop.
- Automação = IEC 61131 como idioma de máquina, NR-12 como *limite*.
- Robótica = mecanismo da mesa + odometria honesta + ROS 2 como barramento.

## O que este arquivo recusa ser

Bibliografia inflada. Cada texto-eixo vive em [extras/bibliografia.md](extras/bibliografia.md) e na ficha do semestre. Se um livro não destrava aceite, não entra.


## Recurso visual do README

A captura do KiCad usada no cabeçalho é uma imagem real do editor PCB mostrando o projeto open-source Glasgow.

- Arquivo: [KiCad V6 PCB Full View](https://commons.wikimedia.org/wiki/File:KiCad_V6_PCB_Full_View.png)
- Autor: Jon Neal.
- Origem: Wikimedia Commons.
- Licença: [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/).
- Uso: imagem incorporada sem alteração; atribuição e link para a licença são mantidos no README.

Imagens ilustrativas do repositório devem seguir a mesma regra editorial: origem identificável, autoria/licença registradas e nenhuma fotografia sintética apresentada como registro de engenharia real.
