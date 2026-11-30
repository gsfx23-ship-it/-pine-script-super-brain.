# Engenharia de linguagem Pine Script

## Modelo mental
Pine é uma linguagem orientada a séries temporais, executada sequencialmente sobre barras e, em tempo real, potencialmente em múltiplos ticks. Não é correto tratar cada linha como execução única independente.

## Tipos e qualifiers
Qualifiers de valores: `const < input < simple < series`. Um valor mais forte não pode ser passado onde um qualifier mais fraco é exigido.
- const: conhecido em compilação.
- input: definido pelo usuário nas configurações.
- simple: disponível em runtime e constante ao longo das barras.
- series: pode variar por barra.

Revisar tipo e qualifier de cada expressão quando houver erro de compilação.

## Variáveis e persistência
- Declarações comuns são reavaliadas conforme o escopo executa.
- `var` inicializa uma vez e mantém estado entre barras.
- `varip` escapa ao rollback intrabar e exige cautela: comportamento tick-a-tick pode não ser reproduzível em histórico.
- Entender rollback/commit antes de acumular estado ou objetos em barra aberta.

## Escopos e funções
Funções, condicionais e loops criam escopos locais. A execução de um escopo local pode ocorrer zero, uma ou várias vezes por execução global. Não presumir que toda série local recebe avaliação uniforme em todas as barras.

## Coleções e objetos
Arrays, matrices, maps, UDTs e IDs de drawings são referências. Avaliar ciclo de vida, tamanho, índice válido, remoção e limites de recursos. Proteger acessos a coleções vazias e índices fora do intervalo.

## Arquitetura recomendada
1. Inputs e validação.
2. Dados/contextos.
3. Cálculos puros.
4. Estado e regras de sinal.
5. Saídas visuais.
6. Alertas.
7. Diagnóstico opcional.

Separar módulos quando isso facilitar auditoria, não por abstração excessiva.

## Fontes
- https://www.tradingview.com/pine-script-docs/language/
- https://www.tradingview.com/pine-script-docs/language/type-system/
- https://www.tradingview.com/pine-script-docs/language/variable-declarations/
- https://www.tradingview.com/pine-script-docs/language/arrays/
