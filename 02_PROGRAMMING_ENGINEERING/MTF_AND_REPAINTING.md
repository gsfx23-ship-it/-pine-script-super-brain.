# MTF, request.* e repainting

## Classificar o repainting
Nem toda atualização intrabar é fraude ou bug. Distinguir:
- atualização natural de OHLCV da barra ainda aberta;
- sinal que desaparece após fechamento;
- valores de timeframe superior ainda em formação;
- diferenças entre feeds históricos e realtime;
- lookahead indevido em histórico;
- pivôs/fractais confirmados com atraso;
- dados externos retroativamente revisados.

## Higher timeframe
Um padrão documentado comum para obter valor HTF confirmado sem antecipar dados é solicitar expressão deslocada (ex.: `close[1]`) com `lookahead = barmerge.lookahead_on`. A expressão deslocada é essencial; lookahead_on isolado pode vazar futuro no histórico.
Validar o contexto, alinhamento e se o usuário aceita atraso de uma barra HTF.

## Lower timeframe
`request.security()` devolve apenas um intrabar por barra do gráfico; para processar todos os intrabars disponíveis, avaliar `request.security_lower_tf()`, que retorna arrays. Dados LTF também podem variar entre histórico/realtime e após reload.
Nunca declarar LTF “sem repaint” sem teste de fluxo intrabar e feed.

## gaps
- gaps_off pode preencher com último valor disponível (incluindo valores em desenvolvimento no realtime, conforme contexto).
- gaps_on pode produzir na quando não há novo valor confirmado.
A escolha muda semântica e deve ser explícita.

## Checklist MTF
- [ ] Validar timeframe solicitado vs timeframe do gráfico.
- [ ] Definir se dado HTF deve ser confirmado ou em formação.
- [ ] Definir gaps.
- [ ] Verificar lookahead e deslocamento histórico.
- [ ] Verificar limite de chamadas únicas.
- [ ] Testar em histórico, realtime e após reload.
- [ ] Documentar atraso do sinal e disponibilidade de intrabars.

Fontes:
- https://www.tradingview.com/pine-script-docs/concepts/other-timeframes-and-data/
- https://www.tradingview.com/pine-script-docs/concepts/repainting/
- https://www.tradingview.com/pine-script-docs/faq/other-data-and-timeframes/
