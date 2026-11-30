# Execução, estado e séries temporais

## Execução histórica e realtime
O runtime processa dados barra a barra. Em barras históricas, normalmente há uma execução por barra. Na barra realtime, indicadores executam a cada atualização do feed; estratégias têm comportamento padrão diferente e podem ser configuradas para recalcular em ticks.

## Rollback e commit
Durante atualizações intrabar, Pine pode reverter variáveis e drawings ao estado confirmado da barra anterior antes da próxima execução. No fechamento, o estado final é confirmado/commitado.
- Não assumir que uma atribuição intrabar persiste sem `varip`.
- Não usar `varip` sem justificar e documentar a diferença histórico/realtime.
- Estado de ordens e eventos de estratégia tem regras próprias.

## Séries e histórico
- `close[1]` significa valor anterior na série, não índice genérico de array.
- Operadores históricos dependem de dados disponíveis e histórico carregado.
- Verificar warm-up de indicadores, na inicial e tamanho de buffer.
- Evitar dependência de resultados que só se tornam conhecidos depois.

## Bar states
Usar barstate.* somente com entendimento do contexto de execução. Não presumir que uma condição de confirmação resolve qualquer repainting originado em dados solicitados de outro timeframe.

## Diagnóstico
Ao analisar bug temporal, montar linha do tempo:
1. quando o valor surge;
2. se é provisório ou confirmado;
3. quando o sinal é calculado;
4. quando o estado é persistido;
5. se reload mantém o mesmo resultado.

Referências:
- https://www.tradingview.com/pine-script-docs/language/execution-model/
- https://www.tradingview.com/pine-script-docs/concepts/bar-states/
