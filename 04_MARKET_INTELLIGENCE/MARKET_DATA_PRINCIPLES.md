# Inteligência de mercado e qualidade de dados

## Antes de calcular
Identificar símbolo exato, provedor, tipo de instrumento, moeda, sessão, timezone, timeframe, ajustes e histórico disponível.

## Qualidade de dados
Avaliar:
- gaps, barras ausentes e horários sem negociação;
- outliers e spikes;
- diferenças entre feeds;
- mudanças de contrato e ajustes;
- atraso e revisão de dados;
- se volume é negociado, tick count ou proxy.

## Forex
Forex spot é mercado OTC, descentralizado e fragmentado. Não existe um único livro global de negócios/volume spot consolidado. O volume/tick volume no TradingView pode representar atividade do feed específico e não deve ser anunciado como volume global negociado.
Distinguir spot FX, forwards, swaps e futuros de moedas listados em bolsa.

## Futuros
Dados dependem do contrato e bolsa. Verificar:
- símbolo e mês de vencimento;
- contrato individual ou série contínua;
- regra de rollover e ajuste;
- tick size e tick value;
- multiplicador, moeda e unidade;
- sessões regulares/estendidas;
- volume e open interest conforme disponibilidade e definição da fonte.

## Eventos e sessões
Ajustar análises a horário da bolsa e timezone IANA quando possível. Horário local do gráfico pode diferir do timezone do exchange. Considerar feriados, horário de verão e sessão overnight.

## Regra
Nunca comparar volume, volatilidade ou performance de dois feeds sem verificar se as séries são comparáveis.
