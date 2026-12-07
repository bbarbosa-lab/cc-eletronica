# Quality gate

Todo artefato **público** passa neste checklist. S0–S2 não vão à vitrine.

## Campos obrigatórios

1. Problema em uma frase e restrições (tempo, hardware, segurança, custo).
2. Diagrama de blocos e, se houver modos, máquina de estados.
3. Decisões e trade-offs — ADR curto (MCU, \(T_s\), protocolo, bare-metal vs RTOS, MCU vs CLP).
4. Como reproduzir: hardware, toolchain, commit, sistema operacional e passos de build/flash/debug.
   - MCU e revisão da placa identificados.
   - Versões de compilador, SDK/HAL, RTOS e dependências registradas.
   - Comandos de build e teste documentados.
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


## Reprodutibilidade técnica

Um terceiro deve conseguir reconstruir o ambiente e repetir o procedimento sem depender de instruções orais do autor.

Inclua, conforme aplicável:

- modelo e revisão do hardware;
- versão do KiCad e arquivos-fonte da placa;
- fabricante/revisão das bibliotecas ou footprints externos;
- toolchain, compilador, SDK/HAL e versão do RTOS;
- dependências e comandos exatos;
- procedimento de gravação, debug e recuperação;
- dados brutos ou logs usados nos gráficos;
- limitações conhecidas e itens ainda não verificados.

## Integridade das evidências

- Não apresentar simulação como medição física.
- Não apresentar captura ilustrativa como resultado do projeto.
- Identificar dados simulados, medidos e estimados.
- Não declarar certificação, conformidade EMC ou safety validado sem ensaios e escopo adequados.
- Preservar scripts e parâmetros que geraram gráficos e resultados.
