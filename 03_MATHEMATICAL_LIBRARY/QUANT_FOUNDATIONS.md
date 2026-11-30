# Fundamentos quantitativos e matemáticos

## Séries de preço
Distinguir preço, retorno simples e retorno logarítmico:
- retorno simples: (r_t=P_t/P_{t-1}-1)
- retorno log: (g_t=\ln(P_t/P_{t-1}))
A escolha depende da análise; não misturar unidades.

## Escala e normalização
- Pontos, ticks, pips, percentuais e unidades de preço não são intercambiáveis.
- Em futuros, converter distância em ticks usando tick size; valor monetário requer tick value/multiplicador do contrato.
- Em Forex, pip size depende do par e convenção de cotação; validar syminfo.mintick e especificação do provedor.
- Normalização por ATR pode tornar distâncias comparáveis, mas ATR não representa risco monetário por si só.

## Volatilidade
ATR mede amplitude média suavizada, não direção. Desvio padrão depende da janela e da série de retornos usada. Estimativas são sensíveis a regime, amostra e frequência.

## Estatística
Toda métrica deve informar:
- amostra e período;
- frequência de observação;
- tratamento de dados ausentes;
- estimador e parâmetros;
- intervalo de confiança/incerteza quando aplicável;
- comparação de benchmark.

## Risco de mineração
Testar muitas variantes e escolher a melhor aumenta falsos positivos. Separar treino/validação/teste, usar walk-forward quando adequado, corrigir data snooping e manter registro de todas as tentativas.

## Princípios
- Correlação não prova causalidade.
- Parâmetros ótimos históricos não são necessariamente estáveis.
- Resultados devem ser avaliados após custos e fora da amostra.
- Evitar precisão falsa em indicadores de baixa qualidade de dados.
