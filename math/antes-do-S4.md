# Matemática que destrava o S4

Se a grade da CC atrasar, este bloco de **~20 h** entra *antes* do PID. O atuador espera.

## Obrigatório

| Tópico | Para que |
|---|---|
| EDO linear de 1ª ordem | RC, RL, motor de 1ª ordem |
| EDO de 2ª ordem, \(\zeta\), \(\omega_0\) | overshoot, ringing |
| Laplace operacional (derivada, integral, polo real) | \(G(s)\) |
| Número complexo na forma polar | fasor do S0 cap. 09 |
| Discretização grosseira: \(s \approx (z-1)/T_s\) ou Tustin como *ideia* | PID no timer |

## Não é este bloco

- Variável complexa como disciplina.
- Fourier como curso.
- Espaço de estados formal (ideia no S0 cap. 08 e no S5, não prova aqui).
- Prova de existência e unicidade.

## Aceite deste bloco

Uma EDO de RC derivada. Um \(G(s)\) escrito. Um \(\zeta\) calculado. Sem isso o S4 abre só a frente de PCB — a frente de controle espera.
