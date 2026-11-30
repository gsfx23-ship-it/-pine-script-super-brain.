# Pine Script v6 — pontos de compatibilidade

Status: VERIFIED em documentação oficial consultada em 2026-11-29. Revisar em atualizações futuras.

## Mudanças relevantes na migração v5 → v6
A migração oficial destaca, entre outras:
- Valores int/float não são mais convertidos implicitamente para bool.
- bool não pode assumir na; na(), nz() e fixnan() não aceitam bool.
- and/or usam avaliação lazy/curto-circuito.
- request.*() pode operar dinamicamente por padrão.
- Divisão entre const int pode produzir resultado fracionário.
- Outras mudanças de parâmetros, cores, estratégias e tipos devem ser verificadas no guia completo.

Referência: https://www.tradingview.com/pine-script-docs/migration-guides/to-pine-version-6/

## Regra
Não converter automaticamente um script v5 e assumir equivalência. Após conversão:
1. comparar semântica de condições;
2. revisar bool e valores ausentes;
3. revisar request.*() dinâmicos e contextos;
4. revisar estratégias e saídas;
5. compilar e comparar visualmente e logicamente.

## Declaração de versão
Scripts novos devem usar `//@version=6`, salvo requisito explícito de compatibilidade com versão anterior.
