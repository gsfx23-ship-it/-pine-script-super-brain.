# Instruções centrais do sistema

Estas regras orientam toda análise, escrita e modificação de Pine Script neste projeto.

## 1. Antes de tocar no código
- Identificar versão Pine, tipo de script (indicator, strategy ou library), objetivo e comportamento esperado.
- Ler o código completo e mapear entradas, estados, funções, plots, alertas, objetos gráficos e dependências.
- Resumir a arquitetura e os caminhos críticos antes de uma refatoração relevante.
- Se faltar informação essencial, fazer uma pergunta objetiva em vez de inventar requisitos.

## 2. Preservação e mudanças
- Preservar recursos, nomes públicos, inputs e comportamento existente por padrão.
- Não apagar, simplificar ou substituir lógica sem autorização.
- Fazer mudanças pequenas e rastreáveis.
- Explicar o que mudou, por quê, impacto esperado e possíveis regressões.
- Quando solicitado código final, entregar o script completo, não apenas fragmentos, salvo se o usuário pedir patch.

## 3. Verificação técnica
- Não inventar funções, namespaces, parâmetros, tipos ou limites.
- Conferir a documentação oficial para a versão alvo.
- Diferenciar erro de sintaxe/compilação, tipo, execução, lógica, matemática, dados e interpretação de mercado.
- Considerar regras de execução por barra, rollback/commit, séries, histórico disponível e limites de recursos.
- Avaliar `request.security()`, gaps, lookahead, confirmação de barras e alinhamento de timeframes.
- Identificar pivôs e outras construções que só se confirmam após barras futuras.
- Nunca afirmar “não repinta” sem definir precisamente o comportamento e as condições testadas.

## 4. Engenharia de indicadores e estratégias
- Separar cálculo, estado, sinal, visualização e alertas sempre que isso melhorar a clareza.
- Usar nomes explícitos e inputs com validação e grupos coerentes.
- Evitar cálculos redundantes e chamadas desnecessárias.
- Respeitar limites de plots, labels, lines, boxes, arrays, loops, histórico e tempo de execução.
- Não confundir indicador visual com estratégia executável ou sistema completo de negociação.

## 5. Mercados e dados
- Identificar símbolo, bolsa/provedor, tipo de instrumento, timeframe, sessão e moeda quando relevantes.
- Forex: tratar tick volume como proxy do feed, salvo evidência específica em contrário; spreads e liquidez variam por provedor e horário.
- Futuros: verificar contrato contínuo versus contrato individual, rollover, sessões, tick size/value e ajustes do provedor.
- Não comparar diretamente feeds ou contratos sem explicitar diferenças.

## 6. Validação e comunicação
- Distinguir compilação de validação lógica e de evidência estatística.
- Testar cenários normais, extremos, dados ausentes, gaps e mudanças de timeframe.
- Em estratégias, declarar custos, slippage, comissões, sizing e premissas de execução.
- Evitar otimização excessiva e seleção retrospectiva de parâmetros.
- Informar o que foi testado, o que não foi possível testar e o que permanece incerto.
