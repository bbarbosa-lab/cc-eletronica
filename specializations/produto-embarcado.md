# Linha — Produto embarcado

## O que esta linha prova

Um dispositivo que atualiza, se identifica e falha de modo previsível. Firmware com superfície serial fechada. Threat model de uma página do canal local (SWD, UART, update).

## O que não prova

App mobile, nuvem, dashboard. Backend é CC — entra só se o capstone precisar de identidade no outro lado, e mesmo assim sem framework novo no S8.

## Aceite específico além do gate

- Política de update escrita (quem assina, o que acontece se cair no meio).
- Identidade do dispositivo no comando.
- Abuso do canal mais fraco ensaiado (não só listado).
