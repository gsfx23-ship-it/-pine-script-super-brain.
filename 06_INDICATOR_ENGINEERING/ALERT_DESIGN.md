# Engenharia de alertas

## Tipos
- `alertcondition()`: condições nomeadas disponíveis no menu de alertas para indicadores. Em strategy, chamadas não disponibilizam alertas selecionáveis por esse mecanismo.
- `alert()`: chamada programática que pode ser usada em indicadores e estratégias; frequência e conteúdo precisam ser definidos.
- Estratégias também podem expor eventos de preenchimento de ordens.

## Princípios
- Um alerta definido no código não cria automaticamente um alerta ativo na conta do usuário. O usuário configura o alerta na interface.
- Especificar se dispara intrabar ou no fechamento.
- Evitar duplicidade por tick, por barra ou por múltiplos caminhos de condição.
- Mensagens devem indicar símbolo, timeframe, lado, preço/nível e estado do sinal quando aplicável.
- Se usar placeholders, respeitar restrições de string constante e placeholders documentados.
- Testar alertas em contexto realtime e não assumir que histórico reproduz notificações.

Fonte oficial: https://www.tradingview.com/pine-script-docs/concepts/alerts/
