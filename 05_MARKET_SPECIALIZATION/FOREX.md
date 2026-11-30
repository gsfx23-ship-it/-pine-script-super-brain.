# Especialização — Forex

## Estrutura do mercado
Forex spot é OTC, com execução distribuída entre bancos, dealers, ECNs, brokers e outros participantes. Cotação e liquidez podem variar entre provedores. Futuros de moedas negociados em bolsa são instrumentos distintos e podem fornecer dados de bolsa para o contrato listado.

## Referência institucional mais recente
A pesquisa trienal de 2025 do BIS, com atividade de abril de 2025, foi publicada com resultados finais em 2026. O BIS reportou turnover OTC FX médio de US$ 9,6 trilhões/dia em abril de 2025; spot representou 31% do total e FX swaps 42%. Esses números descrevem turnover agregado OTC global e **não** volume de um feed spot individual nem volume disponível em Pine. Consultar sempre os dados mais recentes:
- https://www.bis.org/publications/triennial-central-bank-survey-foreign-exchange-and-over-the-counter-otc-derivatives-markets-2025
- https://www.bis.org/publications/202509-commentary-otc-derivatives
- https://data.bis.org/

## Implicações para Pine
- Registrar ticker/feed (broker/venue) usado.
- Não chamar tick volume de volume global.
- Spreads variam por horário e provedor; OHLC não contém histórico completo de bid/ask por padrão.
- Resultados em candles indicativos não equivalem a execução real.
- Pares têm pip conventions diferentes; validar tick size, point value e convenção de cotação.
- Sessões Londres/NY/Ásia precisam de timezone explícito e atenção ao DST.
- Swap/financiamento, spread e comissões podem ser importantes em horizontes longos.
- Distinguir spot, forwards, FX swaps e futuros de moedas.

## Validação de sinais
Testar em feeds e períodos distintos quando a tese depende de comportamento geral. Registrar se o sinal depende de volatilidade, sessão ou proxy de volume. Em estratégias, modelar custos por lado e condições reais de execução.

## Nota metodológica
A BIS compila turnover por instituições reportantes e jurisdições; isso confirma a escala e natureza OTC do mercado, mas não cria uma fita consolidada de volume spot para cada broker ou plataforma.
