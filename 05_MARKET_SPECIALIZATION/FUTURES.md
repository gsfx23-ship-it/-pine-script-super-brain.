# Especialização — Futuros

## Identidade do contrato
Não assumir que um ticker contínuo representa um contrato negociável específico. Registrar símbolo, exchange, mês/ano, vencimento e regra de série contínua.

## Especificação econômica
Antes de converter sinais em risco:
- tick size;
- tick value;
- multiplicador;
- moeda de cotação/settlement;
- tamanho do contrato;
- sessões e pausas;
- limites de preço quando aplicável.

## Rollover e ajustes
Séries contínuas podem concatenar vencimentos e usar ajustes. Saltos/ajustes alteram níveis históricos, médias, ATR e indicadores de preço. Documentar o método de construção e não misturar preços ajustados com execução do contrato individual sem reconciliação.

## Volume e open interest
Volume é fluxo de contratos negociados no mercado/contrato conforme fonte. Open interest é estoque de contratos em aberto e pode ser atualizado com periodicidade diferente do preço. Verificar horário e fonte; não tratar ambos como sinônimos.

## Backtest
Modelar rollover, custos, slippage, liquidez por horário, tamanho mínimo e preenchimento. Não supor execução no preço de fechamento do candle apenas porque o sinal foi calculado nele.

## Fonte de referência
CME Group — Contract Specifications: https://www.cmegroup.com/markets.html (selecionar produto e abrir Contract Specs). Para outros futuros, usar especificação oficial da bolsa correspondente.
