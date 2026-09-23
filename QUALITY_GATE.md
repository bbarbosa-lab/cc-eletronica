# Quality gate

Todo artefato **público** passa neste checklist. S0–S2 não vão à vitrine.

## Campos obrigatórios

1. Problema em uma frase e restrições (tempo, hardware, segurança, custo).
2. Diagrama de blocos e, se houver modos, máquina de estados.
3. Decisões e trade-offs — ADR curto (MCU, \(T_s\), protocolo, bare-metal vs RTOS, MCU vs CLP).
4. Como reproduzir: hardware, toolchain, commit.
5. Medições do ativo: latência, \(T_s\), erro, stack, consumo, scan — o que o sistema promete. Eixo no gráfico.
6. Falha induzida: o que foi quebrado de propósito e o que o sistema fez.
7. Canal mais fraco + risco aceito por escrito.
8. Limites honestos.
9. Vídeo curto: nominal + falha.
10. No S8: um parágrafo em inglês.

## O que não passa

- README que só lista stack
- Captura sem unidade no eixo
- “Kalman” sem Q e R
- Dashboard sem identidade
- Firmware que só existe na IDE, sem `.map` nem instrução de probe

## Safety vs security no gate

| Dimensão | Pergunta | Evidência mínima |
|---|---|---|
| Safety | Como o laço falha sem destruir planta ou pessoa? | Vídeo de falha induzida + recuperação ou parada |
| Security | O que um agente no canal mais fraco consegue? | Threat model de uma página + ensaio do abuso |
