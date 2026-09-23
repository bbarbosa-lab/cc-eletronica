# Princípios

Contrato. Se um capítulo contradiz isto, o capítulo está errado.

## 1. Complementar a CC, não competir com ela

Algoritmos, estruturas, SO, redes e arquitetura continuam o núcleo. Embarcado não é desculpa para enfraquecer o diploma. Se o tempo quebrar, corta largura deste eixo. Não corta qualidade do artefato do ano.

## 2. Ordem causal

Não há eletrônica séria sem circuitos elétricos. Não há ROS 2 sério sem C, MCU, timing e controle. Não há controle sério sem modelo. Não há IoT sério sem identidade do dispositivo.

A seta no README é física.

## 3. Evidência > afirmação

Domínio = explicar + implementar + medir + induzir falha + documentar. Reproduzir tutorial não conta.

## 4. Circuitos elétricos são fundação, não eletiva

Analógica e digital operam sobre o mesmo modelo concentrado: KCL, KVL, energia em C e L, constante de tempo, equivalente de Thévenin visto pelo pino. Sem isso o transistor é desenho e o ADC é número sem unidade.

## 5. Segurança e safety são restrição, não disciplina no fim

- **Safety:** o sistema falha de modo previsível (planta, pessoa, dado de controle).
- **Security:** um agente hostil altera canal, firmware, relógio ou backend.

Watchdog não é security. TLS não é E-stop. Os dois entram a partir do S3.

## 6. Matemática precede o atuador

PID sem planta é ajuste de ganho. Kalman sem modelo de ruído é filtro cosmética. S4 só abre com modelo de 1ª/2ª ordem e \(T_s\) justificado.

## 7. Profundidade > quantidade

Um sistema medido vale mais que dez demos. S0–S2 são laboratório. O mercado lê o que passar no quality gate a partir do S3/S4. S8 é a peça central.

## 8. Uma família de MCU

STM32F4 ou G4. HAL é andaime. O registrador é o chão.

## 9. IA depois da medição

Código gerado que você não justifica em timing, ABI, amostragem ou covariância é dívida.

## 10. Título legal não se improvisa

Este currículo forma competência técnica. Não forma engenheira. Ver [LIMITES_LEGAIS.md](LIMITES_LEGAIS.md).
