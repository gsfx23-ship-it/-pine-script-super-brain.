# Matriz de testes recomendada

| Dimensão | Casos |
|---|---|
| Mercado | Forex majors/minors; futuros líquidos e contrato menos líquido |
| Feed | provedor principal e feed alternativo, quando possível |
| Timeframe | timeframe alvo, um abaixo e um acima |
| Sessão | regular, estendida, overnight, abertura/fechamento |
| Dados | gaps, na, histórico curto, spikes, mudança de sessão |
| Estado | primeira barra, barra normal, barra aberta, barra confirmada |
| MTF | HTF em formação/confirmado; LTF com intrabars |
| Reload | antes e depois de fechar a barra |
| Estratégia | market/limit/stop, gaps, comissão, slippage |
| Robustez | subperíodos, walk-forward, perturbação de parâmetros |

## Resultado por teste
Registrar: ambiente, versão, dados, resultado esperado, resultado observado, status (PASS/FAIL/BLOCKED), evidência e limitações.

## Limite
Sem acesso ao Pine Editor/TradingView, uma revisão estática não é teste de compilação. Marcar como BLOCKED até que alguém execute o teste na plataforma.
