# 01 — Modelo concentrado e grandezas

Antes de KCL existe uma decisão de modelo: o circuito cabe em elementos com tensão entre terminais e corrente nos fios, sem onda viajando no cobre. MIT 6.002 chama isso de lumped circuit abstraction (aula 1). EA513 começa por elementos e leis.

Vale quando o tamanho do circuito é muito menor que o comprimento de onda do sinal mais rápido. Em 1 MHz, lambda ~ 300 m; protoboard de 10 cm está folgada. Em 50 MHz, cabo de 30 cm já dói (ringing, SPI instável). Este currículo opera no primeiro regime e avisa quando sai dele.

Grandezas: q (C), i = dq/dt (A), v (V), p = v i (W). Energia w = integral de p dt. Tensão é diferença. GND é nó físico com caminho, não o zero do software.

Convenção receptora: corrente de referência entra no + da tensão. Número negativo não é erro — é álgebra. Fonte de tensão impõe v; fonte de corrente impõe i.

Prefixos de bancada: m, µ, n, p, k, M. Resistor 10 k 5% não é 10000,000 ohm.

DMM em tensão: paralelo. DMM em corrente: série. Fonte com OCP em 50 mA na primeira energia.

Exercícios E1–E5 no arquivo local completo (carga, potência do LED, por que o DMM se liga como se liga, quebra do modelo concentrado em 50 MHz, reescrever "o pino é 3,3 V").
