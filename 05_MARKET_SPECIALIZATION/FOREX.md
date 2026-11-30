# Especialização — Forex

## Estrutura do mercado
Spot FX é OTC, com execução distribuída entre bancos, dealers, ECNs, brokers e outros participantes. Cotação e liquidez podem variar entre provedores. Futuros de moedas negociados em bolsa são instrumentos distintos e podem fornecer dados centralizados da bolsa para o contrato listado.

## Implicações para Pine
- Registrar ticker/feed (ex.: broker/venue) usado.
- Não chamar tick volume de volume global.
- Spreads podem variar por horário e provedor; OHLC geralmente não contém histórico completo de bid/ask.
- Resultados em candles médios/indicativos não equivalem a execução real.
- Pares têm pip conventions diferentes; validar tick size e cotação.
- Sessões Londres/NY/Ásia precisam de timezone explícito e atenção ao DST.
- Swap/financiamento, spread e comissões podem ser importantes em horizontes longos.

## Validação de sinais
Testar ao menos em feeds e períodos distintos quando a tese depende de comportamento geral. Registrar se o sinal depende de volatilidade, sessão ou proxy de volume.

## Evidência
O BIS publica pesquisas trienais sobre turnover de FX. A metodologia confirma o caráter amplo e internacional do mercado; não transforma um feed de varejo em fita consolidada.
Referência: https://www.bis.org/statistics/rpfx22.htm
