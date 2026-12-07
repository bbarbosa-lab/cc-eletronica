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
| Layout 2 L: retorno de corrente, plano de referência, desacoplamento, cristal e geometria | O caminho de retorno faz parte do circuito; regras de layout não são apenas estética |
| DRC da fábrica, Gerber, BOM com MPN, viewer | ZIP não aberto no viewer é pedido de sucata |
| Integridade de sinal em baixa velocidade: bordas, capacitância, ringing e retorno | A frequência de clock não descreve sozinha a velocidade das bordas |
| Ruído conduzido e acoplamento: separação de potência e sinal, desacoplamento | O layout pode acoplar perturbações à medição |
| Noções de EMI/EMC e limites de uma PCB didática | Uma placa funcional em bancada não está automaticamente conforme EMC |
| Bring-up: curto, trilho, corrente de vazio, SWD | Primeira energia é o experimento mais perigoso |
| EDO de 1ª e 2ª ordem, polo, constante de tempo | Linguagem do motor e do RC |
| Laplace operacional e \(G(s)\) de um motor DC grosseiro | Contrato do S5 |
| Amostragem \(T_s\) e atraso de cálculo | \(T_s\) copiado de tutorial oscila "sem motivo" |

## Prática obrigatória

Esquema + layout da placa de interface. Dez problemas de 1ª ordem à mão. \(G(s)\) do motor no papel e em Python.

## Aceite

ERC limpo e Gerber no viewer (o pedido pode cair no início de S5). \(G(s)\) escrito com hipótese explícita.

## Texto-eixo

Documentação KiCad. Regra publicada da fábrica. Ogata (caps. de 1ª/2ª ordem) ou Åström & Murray caps. 1–4.

PCB 4 L, BGA e RF estão em [RECUSAS.md](../RECUSAS.md).


## Checklist de revisão de layout

Antes de considerar o layout pronto para fabricação, documente:

- caminho de retorno das correntes de alimentação e dos sinais;
- posição e conexão dos capacitores de desacoplamento;
- separação física e roteamento de sinais sensíveis em relação a trilhas de potência;
- compatibilidade entre footprint, datasheet e componente selecionado;
- resultados de ERC e DRC e exceções justificadas;
- revisão dos arquivos Gerber no visualizador;
- limites do projeto: uma revisão de layout em bancada não equivale a ensaio de EMC.

O estudante deve explicar as escolhas feitas. Uma lista de regras copiada de um tutorial não é evidência suficiente.


Não declare conformidade EMC, imunidade ou emissão dentro de um projeto didático sem ensaios apropriados, método documentado e escopo de avaliação definido.
