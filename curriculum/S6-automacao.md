# S6 — Automação de máquina

**80 h.** Fonte: grade Hardware Master, bloco S6.

Assume malha do S5.

## Por que existe

Controle move um eixo. Automação governa uma máquina: sequência, gente perto, alarme, manutenção. IEC 61131 é o idioma do chão de fábrica brasileiro. Ignorá-lo forma alguém que só fala Nucleo. Achar que ele substitui C forma alguém que só fala ladder copiado.

## Estudar (com causa)

| Tópico | Por que está na grade |
|---|---|
| Camadas: campo, painel, controle, supervisão, restrição | Impede MQTT no lugar do interlock |
| IEC 61131-3: LD no interlock, ST na conta, SFC nos modos | Linguagem certa para o trabalho certo |
| Scan, jitter, determinismo do ciclo | Sem medir scan, a célula é sketch com bornes |
| Modos: off, manual, auto, hold, fault, reset | Transições ilegais escritas |
| 24 V, PNP/NPN, encoder, inversor como caixa preta | O curso não projeta o drive; comanda e protege o eixo |
| HMI mínima: modo visível, alarme, comando com permissão | Supervisão sem identidade é dashboard aberto |
| MCU versus CLP — critério de fronteira | Produto de volume ≠ célula de fábrica |
| NR-12 como limite, não como habilitação | Saber o que você não assina |

## Prática obrigatória

Célula didática: dois atuadores, um permissivo, E-stop, HMI de três telas. CODESYS ou OpenPLC no PC.

## Aceite

Diagrama de modos; ensaio "tira o permissivo → saída cai"; scan anotado.

## Texto-eixo

IEC 61131-3 (leitura dirigida). Manuais CODESYS. Texto da NR-12 só os itens de comando e parada — consciência, não projeto assinado.

## Limite legal

Este semestre não autoriza ART nem responsabilidade de máquina de chão de fábrica. Ver [LIMITES_LEGAIS.md](../LIMITES_LEGAIS.md).
