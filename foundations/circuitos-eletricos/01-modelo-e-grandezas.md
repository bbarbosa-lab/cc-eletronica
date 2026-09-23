# 01 — Modelo concentrado e grandezas

Antes de KCL existe uma decisão de modelo: o circuito cabe em elementos com tensão entre terminais e corrente nos fios. *Lumped circuit abstraction* (MIT 6.002, aula 1).

Vale quando o tamanho do circuito é muito menor que o comprimento de onda do sinal mais rápido. Em 1 MHz, \(\lambda \approx 300\,\mathrm{m}\). Em 300 MHz a protoboard de 10 cm já não está folgada.

## Quatro grandezas

| Grandeza | Símbolo | SI |
|---|---|---|
| Carga | \(q\) | C |
| Corrente | \(i = \mathrm{d}q/\mathrm{d}t\) | A |
| Tensão | \(v\) | V |
| Potência | \(p = v \cdot i\) | W |

Tensão é **diferença**. GND é nó físico com caminho, não o `0` do software.

## Exercícios

E1. \(1\,\mu\mathrm{C}\) em \(2\,\mathrm{ms}\): corrente média?
E2. LED \(2,0\,\mathrm{V}\), \(5\,\mathrm{mA}\): potência e energia em 1 h.
E3. Por que DMM em V é paralelo e em A é série?
E4. Quando o modelo concentrado quebra num cabo de 30 cm a 50 MHz?
