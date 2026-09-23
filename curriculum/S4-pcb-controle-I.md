# S4 — PCB e Controle I (modelo)

**80 h.** Fonte: grade Hardware Master, bloco S4.

Assume S0 caps. 07–10 e [math/antes-do-S4.md](../math/antes-do-S4.md).

## Por que existe

Protoboard não é produto. PID sem modelo não é controle. Este semestre abre as duas frentes que o mercado reconhece: placa fabricável e planta com equação. Elas ainda não se fecham — isso é S5.

## Estudar (com causa)

| Tópico | Por que está na grade |
|---|---|
| Requisito elétrico da placa: tensão, corrente, conector, envelope | Layout sem corrente do motor é arte |
| Esquema, net, power flag, ERC | Pino no ar nasce no esquema |
| Footprint contra datasheet, courtyard | Peça "parecida" não solda |
| Layout 2 L: terra no bottom, cristal curto, decoupling, 45° | Sem plano de terra o ADC mente |
| DRC da fábrica, Gerber, BOM com MPN, viewer | ZIP não aberto no viewer é pedido de sucata |
| Bring-up: curto, trilho, corrente de vazio, SWD | Primeira energia é o experimento mais perigoso |
| EDO de 1ª e 2ª ordem, polo, constante de tempo | Linguagem do motor e do RC |
| Laplace operacional e \(G(s)\) de um motor DC grosseiro | Contrato do S5 |
| Amostragem \(T_s\) e atraso de cálculo | \(T_s\) copiado de tutorial oscila "sem motivo" |

## Prática obrigatória

Esquema+layout da placa de interface. Dez problemas de 1ª ordem à mão. \(G(s)\) do motor no papel e em Python.

## Aceite

ERC limpo e Gerber no viewer (o pedido pode cair no início de S5). \(G(s)\) escrito com hipótese explícita.

## Texto-eixo

Documentação KiCad. Regra publicada da fábrica. Ogata (caps. de 1ª/2ª ordem) ou Åström & Murray caps. 1–4.

PCB 4 L, BGA e RF estão em [RECUSAS.md](../RECUSAS.md).
