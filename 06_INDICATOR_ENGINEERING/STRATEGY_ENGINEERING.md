# Engenharia de estratégias Pine

> Documento conceitual; não implementa estratégia.

## Indicador vs strategy
Uma estratégia Pine envia ordens ao broker emulator do TradingView. O simulador usa dados disponíveis no gráfico e premissas para inferir preenchimentos intrabar em histórico. Isso não equivale à execução de corretora.

## Timing padrão
Comportamento padrão: estratégia calcula no fechamento da barra; ordem criada então é normalmente elegível para preenchimento no próximo tick, frequentemente abertura da próxima barra histórica. Parâmetros como `process_orders_on_close`, `calc_on_every_tick`, `calc_on_order_fills` e `calc_on_every_history_tick` mudam o comportamento e podem ampliar diferenças histórico/realtime.

## Checklist de modelagem
- tipo de ordem: market, limit, stop, stop-limit;
- momento de criação e elegibilidade;
- slippage e comissão;
- spread e custos específicos do instrumento;
- tamanho, pyramiding, margem e alavancagem;
- stop/target e prioridade em gaps;
- sessão, liquidez e rollover;
- Bar Magnifier/dados intrabar quando disponíveis;
- regras de saída e reversão;
- comparação com execução real/forward.

## Risco de interpretação
Um fill no preço do candle, um sinal visual e um alerta não são o mesmo evento. Descrever claramente o momento de sinal, envio, preenchimento simulado e notificação.

Fonte oficial: https://www.tradingview.com/pine-script-docs/concepts/strategies/
