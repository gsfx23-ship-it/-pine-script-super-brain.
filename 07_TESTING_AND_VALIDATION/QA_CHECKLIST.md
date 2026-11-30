# Checklist de QA Pine Script

## Requisitos
- [ ] Objetivo e comportamento esperado documentados.
- [ ] Pine version e tipo de script definidos.
- [ ] Inputs, defaults e unidades conferidos.
- [ ] Símbolo/feed/timeframe/sessão definidos.

## Código
- [ ] Compilação no Pine Editor executada pelo usuário ou ambiente autorizado.
- [ ] Assinaturas conferidas no Reference Manual.
- [ ] Tipos/qualifiers revisados.
- [ ] na, warm-up e histórico insuficiente tratados.
- [ ] Arrays e objetos protegidos contra índices/IDs inválidos.
- [ ] Limites de plots, requests e desenhos verificados.

## Tempo e dados
- [ ] Histórico vs realtime analisado.
- [ ] Barra aberta vs confirmada definido.
- [ ] MTF, gaps e lookahead auditados.
- [ ] Intrabars tratados corretamente.
- [ ] Reload não altera sinais confirmados inesperadamente.
- [ ] Feed, sessão e timezone documentados.

## Estratégias
- [ ] Broker emulator e timing de ordens entendidos.
- [ ] Comissão, slippage e spread modelados.
- [ ] Pyramiding, sizing e margem definidos.
- [ ] Fill assumptions e Bar Magnifier avaliados.
- [ ] Out-of-sample e robustez realizados.
- [ ] Data snooping/overfitting considerados.

## Entrega
- [ ] Código completo se solicitado.
- [ ] Mudanças explicadas.
- [ ] Limitações e não testados declarados.
- [ ] Instruções para reproduzir.
- [ ] Changelog atualizado.
