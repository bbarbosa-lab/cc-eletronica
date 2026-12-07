# S0 — Circuitos elétricos

**80 h.** Fundação. Capítulo completo em [foundations/circuitos-eletricos/](../foundations/circuitos-eletricos/README.md).

## Por que o semestre existe

Eletrônica analógica e digital assumem o modelo concentrado, KCL/KVL, energia em C/L e primeira ordem. Sem isso o S1 vira receita de LED. As ementas de Unicamp EA513, USP LOM3262 e MIT 6.002 colocam este bloco *antes* de dispositivo — o currículo fecha o mesmo recorte, sem trifásico e sem Fourier.

## O que destrava se pular

S1 ainda acende. S2 mente no ADC. S4 não tem G(s). S5 sintoniza Ki no feeling.

## Estudar

| Cap. | Núcleo | Fecha quando |
|---|---|---|
| 01 | modelo concentrado, grandezas, sinal | cinco resistores medidos |
| 02 | Ohm, KCL, KVL | LED+R previsto e medido |
| 03 | série, paralelo, divisor, Y-Δ | três divisores, um com carga |
| 04 | nodal e malha | três análises no papel |
| 05 | superposição, Thévenin, Norton | Thévenin medido |
| 06 | constitutiva C/L, energia | DC permanente redesenhado |
| 07 | RC/RL, tau | tau observado |
| 08 | RLC, omega_0, zeta | número no caderno |
| 09 | fasor, Z(jω), H(jω) | passa-baixa no papel |
| 10 | Laplace operacional, G(s) | EDO + G(s) do RC |

Caps. 01–05 em paralelo com as primeiras semanas de bancada do S1. Cap. 07 antes do S2. Caps. 08–10 antes do S4.

## Prática obrigatória

Lista do ACEITE.md. Fonte com OCP. DMM. Protoboard. DMM fecha o S0 resistivo e o RC lento (use C grande se não houver scope).

## Texto-eixo

Nilsson & Riedel (caps. até 1ª/2ª ordem + senoidal). Horowitz & Hill como consulta. Aulas EA513 / 6.002 como insumo. Não o Reference Manual — isso é S1/S2.


## Como estudar e registrar os resultados

Para cada exercício relevante, siga o mesmo ciclo:

1. Desenhe o circuito e identifique nós, ramos, referências e polaridades.
2. Declare as hipóteses do modelo (componentes ideais ou não, regime permanente ou transitório).
3. Resolva à mão antes de simular.
4. Registre valores nominais e tolerâncias.
5. Simule quando isso ajudar a verificar a previsão.
6. Monte em baixa tensão, com fonte limitada em corrente.
7. Meça e compare com a previsão.
8. Explique diferenças observadas sem atribuí-las automaticamente a erro do instrumento.

### Registro mínimo de cada experimento

- Esquema do circuito e valores dos componentes.
- Equações utilizadas e resultado previsto com unidades.
- Instrumento, faixa e resolução.
- Resultado medido.
- Diferença entre previsão e medição.
- Hipótese para explicar a diferença.

### Critério de interpretação

Uma diferença entre teoria e bancada não invalida automaticamente o modelo. Primeiro verifique tolerância, condições iniciais, resistência interna do instrumento, contatos, parasitas e limites do modelo adotado.
