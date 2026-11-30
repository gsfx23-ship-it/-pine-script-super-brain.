# Validação estatística e robustez

## Métricas possíveis
Selecionar conforme objetivo e frequência:
- retorno acumulado e anualizado;
- volatilidade;
- drawdown máximo e duração;
- Sharpe/Sortino (com ressalvas sobre frequência, distribuição e taxa livre de risco);
- profit factor, payoff, taxa de acerto;
- expectativa por trade;
- turnover e exposição;
- custos e sensibilidade a slippage.

Nenhuma métrica isolada comprova edge.

## Protocolo mínimo
1. Definir hipótese antes de olhar o resultado.
2. Fixar universo, timeframe e período.
3. Registrar parâmetros e todas as variantes testadas.
4. Separar amostra de desenvolvimento e fora da amostra.
5. Incluir custos realistas.
6. Fazer análise por subperíodo e instrumento.
7. Testar estabilidade de parâmetros e perturbações.
8. Avaliar benchmark e risco.
9. Registrar resultados negativos também.

## Overfitting
A busca pelo melhor resultado em milhares de combinações contamina a estimativa de performance. Usar controles de data snooping, validação fora da amostra, walk-forward e, quando a metodologia permitir, Probability of Backtest Overfitting/Deflated Sharpe Ratio. Não apresentar um único backtest otimizado como prova.

## Referências para estudo
- Bailey et al., “The Probability of Backtest Overfitting” (SSRN): https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2326253
- Hsu, Taylor & Wang (2016), “Technical trading: Is it still beating the foreign exchange market?”, Journal of International Economics, DOI: 10.1016/j.jinteco.2016.03.012.
- Kuang, Schröder & Wang (2014), “Illusory profitability of technical analysis in emerging foreign exchange markets”, International Journal of Forecasting, DOI: 10.1016/j.ijforecast.2013.07.015.
