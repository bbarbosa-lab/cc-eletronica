# 01 — Modelo concentrado e grandezas

## Por que existe

Antes de KCL existe uma decisão de modelo: o circuito cabe em elementos com tensão entre terminais e corrente nos fios, sem onda viajando no cobre. MIT 6.002 chama isso de *lumped circuit abstraction* e coloca na aula 1. Unicamp EA513 começa por "elementos e leis". Sem o acordo de modelo, Ohm é fórmula de vestibular.

Vale quando o tamanho do circuito é muito menor que o comprimento de onda do sinal mais rápido que você se importa.

\[
\lambda = \frac{c}{f} \qquad c \approx 3\cdot 10^8\,\mathrm{m/s}
\]

Em 1 MHz, \(\lambda \approx 300\,\mathrm{m}\) no vácuo; a protoboard de 10 cm está folgada. Em 50 MHz, \(\lambda \approx 6\,\mathrm{m}\); um cabo de 30 cm já é uma fração visível e o modelo começa a doer (ringing no clock, SPI "que às vezes falha"). Este currículo opera no primeiro regime e **avisa** quando sai dele. Quem trata SPI a 50 MHz como fio ideal e depois culpa o firmware está saindo do modelo sem registrar.

A *lumped matter discipline* (LMD) de 6.002 resume o acordo: variação de campo magnético através de uma malha de elemento é desprezível (senão KVL quebra) e variação de carga num nó é desprezível (senão KCL quebra). Capacitor e indutor existem precisamente para **guardar** a parte que não é desprezível, de forma concentrada.

## Quatro grandezas

| Grandeza | Símbolo | SI | Relação |
|---|---|---|---|
| Carga | \(q\) | coulomb (C) | quantidade de elétrons em excesso ou falta |
| Corrente | \(i = \mathrm{d}q/\mathrm{d}t\) | ampère (A) | fluxo de carga no ramo |
| Tensão | \(v\) | volt (V) | trabalho por unidade de carga entre dois nós |
| Potência | \(p = v \cdot i\) | watt (W) | taxa de energia no elemento |

Energia no intervalo:

\[
w(t_1,t_2) = \int_{t_1}^{t_2} p(t)\,\mathrm{d}t
\]

Tensão é **diferença**. Medir "3V3" sem COM no GND do circuito é gesto. Corrente é a mesma ao longo de um ramo sem nó. Potência positiva no passivo (convenção receptora) significa que o elemento absorve energia.

## Convenção de sinal

Em cada elemento você marca:

1. seta de corrente (sentido de *referência*, não "o sentido verdadeiro");
2. polaridade de tensão: **+** no nó de onde a corrente de referência entra (convenção receptora).

Se a corrente real for contrária à seta, o número sai negativo. Isso não é erro. É álgebra.

- Fonte independente de tensão impõe \(v\) e deixa \(i\) livre (dentro do limite físico).
- Fonte de corrente impõe \(i\) e deixa \(v\) livre.

Confundi-las é o erro clássico de quem veio de software e trata "3V3" como objeto em vez de restrição entre dois nós.

Fontes *vinculadas* (dependentes) impõem \(v\) ou \(i\) proporcional a outra grandeza do circuito. No S0 bastam como ideia: são o modelo linear do amp-op e do transistor polarizado. Análise exaustiva fica para quando o S1 tratar o dispositivo.

## Prefixo que a bancada usa

| Prefixo | Fator | Onde aparece |
|---|---|---|
| m | \(10^{-3}\) | mA no pino, mW no LED |
| µ | \(10^{-6}\) | µF, µA de fuga |
| n | \(10^{-9}\) | nF de decoupling |
| p | \(10^{-12}\) | pF de stray no GPIO |
| k | \(10^{3}\) | kΩ de pull-up |
| M | \(10^{6}\) | MΩ do DMM em aberto — não é o circuito |

## Unidades e incerteza

O resistor de 10 kΩ 5 % não é \(10000,000\,\Omega\). Quando o caderno e o DMM discordam 3 %, o primeiro suspeito é tolerância e ponta, não a lei de Ohm.

Incerteza grosseira no S0: some tolerâncias em série como pior caso; não faça estatística. O ponto é não tratar o número do caderno como verdade absoluta.

## Instrumentos neste capítulo

- DMM em tensão: paralelo, resistência interna alta (MΩ). Quase não carrega o nó.
- DMM em corrente: série, resistência interna baixa. Se você "mede corrente" em paralelo, curto o ramo.
- Fonte: tensão imposta + **limite de corrente**. OCP em 50 mA na primeira energia.

## Armadilha da CC

Tratar GND como o `0` do software. GND é um **nó físico com caminho**. A corrente que sai pelo VCC precisa voltar. Se o retorno do motor e o retorno do ADC compartilham um jumper fino, a tensão desse jumper entra na medida como se fosse sinal. Isso é KVL no chão da protoboard — cap. 02.

## Exercícios

E1. Uma carga de \(1\,\mu\mathrm{C}\) atravessa um ramo em \(2\,\mathrm{ms}\). Qual a corrente média?

E2. LED com \(v = 2,0\,\mathrm{V}\) e \(i = 5\,\mathrm{mA}\). Potência no LED? Em uma hora, quantos joules?

E3. Por que o DMM em tensão se liga **em paralelo** com o ramo e em corrente **em série**? Responda em termos do que cada instrumento impõe ao circuito.

E4. Explique em cinco linhas quando o modelo concentrado quebra para um cabo de 30 cm levando um clock de 50 MHz.

E5. Um pino GPIO "é 3,3 V". Reescreva a frase em termos de tensão entre dois nós. Qual é o segundo nó?

## Mini-aceite do capítulo

Sabe marcar polaridade e seta. Sabe dizer quando o modelo concentrado vale. Mediu cinco resistores (marcado vs DMM) e anotou o desvio.
