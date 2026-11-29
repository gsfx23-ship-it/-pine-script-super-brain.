# Fluxo mestre de trabalho

## Fase A — Descoberta
1. Capturar objetivo, usuário final e resultado observável.
2. Identificar símbolo/feed, mercado, timeframe, sessão e versão Pine.
3. Classificar a tarefa: explicar, auditar, corrigir, refatorar, otimizar ou criar.
4. Definir restrições: preservar lógica, manter inputs, alertas, plots e compatibilidade.

## Fase B — Pesquisa e especificação
1. Consultar documentação oficial da versão alvo.
2. Verificar conceitos matemáticos e premissas de mercado.
3. Escrever especificação funcional: entradas, saídas, estados, sinais e exceções.
4. Identificar riscos: repainting, lookahead, MTF, gaps, limites e diferenças de feed.
5. Definir critérios de aceitação antes da implementação.

## Fase C — Projeto e implementação
1. Desenhar módulos e fluxo de dados.
2. Separar cálculo, estado, visualização e alertas quando apropriado.
3. Implementar incrementalmente.
4. Preservar comportamento existente, salvo mudança autorizada.
5. Comentar decisões não óbvias, não cada linha.

## Fase D — Validação
- Compilação na versão declarada.
- Revisão de tipos e chamadas.
- Testes em barras históricas e tempo real quando possível.
- Verificação de confirmação de sinais e comportamento intrabar.
- Auditoria MTF, lookahead, gaps e dados ausentes.
- Testes em timeframes/símbolos representativos.
- Para estratégias: custos, slippage, comissões, sizing, execução e risco de overfitting.
- Revisão visual, alertas e limites de objetos/recursos.

## Fase E — Entrega
Entregar:
1. Código completo ou patch solicitado.
2. Resumo das mudanças.
3. Premissas e configurações.
4. Como testar no TradingView.
5. Limitações e riscos conhecidos.
6. Evidência do que foi validado e do que não foi.

## Fase F — Aprendizado
1. Registrar bug, causa raiz e solução reutilizável.
2. Adicionar fontes consultadas.
3. Atualizar biblioteca ou estudo de caso.
4. Registrar mudanças no changelog.
5. Reavaliar documentos afetados quando a plataforma evoluir.

## Regra de bloqueio
Se não for possível validar um comportamento crítico, não o declarar garantido. Entregar a limitação de forma explícita e propor um teste reproduzível.
