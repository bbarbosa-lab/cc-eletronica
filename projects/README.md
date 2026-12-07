# Projetos

Artefatos medidos. Não é pasta de blink.

## Regras

- S0–S2 vivem no **caderno**. Não vão para a vitrine.
- A partir do S3, cada artefato que for público passa no [QUALITY_GATE.md](../QUALITY_GATE.md).
- Um projeto = um problema + um recorte + uma falha induzida. Tutorial reproduzido não entra.

## Mapa previsto (não antecipar)

| Quando | Tipo | Evidência |
|---|---|---|
| S3 | firmware observável | tasks, deadline, overflow ensaiado |
| S4 | placa + modelo | Gerber + \(G(s)\) |
| S5 | malha | degrau + falha de canal |
| S6 ou S7 | célula *ou* robô | modos / pose |
| S8 | capstone | gate completo |

Enquanto o semestre correspondente não fechou, esta pasta permanece como contrato — não como acervo vazio disfarçado de portfólio.


## Estrutura recomendada de um projeto público

```text
projeto/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── decisions/
│   └── measurements/
├── hardware/
│   ├── schematic/
│   ├── pcb/
│   ├── gerber/
│   └── bom/
├── firmware/
├── tests/
├── scripts/
└── media/
```

Use apenas os diretórios pertinentes ao projeto. Não crie pastas vazias para aparentar completude.

## Modelo mínimo de documentação

1. Problema, objetivo e requisitos verificáveis.
2. Diagrama de arquitetura e interfaces.
3. Hardware e versões dos componentes.
4. Como compilar, gravar e executar.
5. Como reproduzir as medições.
6. Resultados separados por origem: simulado, medido ou estimado.
7. Falhas induzidas e resposta observada.
8. Limitações e riscos residuais.
9. Licenças e atribuições de imagens, bibliotecas e projetos derivados.

A estrutura é uma referência, não uma exigência de criar todos os diretórios em todos os projetos.
