# Pine Script Super Brain

> Base de conhecimento, engenharia e controle de qualidade para desenvolvimento profissional em Pine Script v6 no TradingView.

## Missão

Construir um sistema de trabalho especializado para pesquisar, especificar, escrever, revisar, depurar, otimizar e validar indicadores e estratégias em Pine Script — com prioridade para Forex e futuros.

**Escopo desta fase:** estabelecer conhecimento, padrões, processos e governança. Não desenvolver indicadores até que isso seja solicitado explicitamente.

## Princípios inegociáveis

1. **Correção antes de velocidade:** entender a intenção, os dados e a matemática antes de alterar código.
2. **Documentação oficial primeiro:** validar funções, parâmetros, tipos e comportamento na documentação do TradingView.
3. **Preservação:** não remover funcionalidades nem mudar a lógica existente sem autorização.
4. **Transparência:** distinguir fatos documentados, hipóteses, escolhas de engenharia e limitações do feed.
5. **Não-repainting:** auditar lookahead, confirmação de barras, MTF, pivôs e dados futuros.
6. **Reprodutibilidade:** registrar premissas, versões, testes e mudanças relevantes.
7. **Sem promessas de performance:** resultados históricos não garantem resultados futuros.

## Estrutura

| Diretório | Conteúdo |
|---|---|
| `00_CORE_BRAIN/` | Missão, instruções e processo central |
| `01_OFFICIAL_DOCUMENTATION/` | Documentação e referências oficiais do TradingView |
| `02_PROGRAMMING_ENGINEERING/` | Linguagem, tipos, arquitetura, padrões e desempenho |
| `03_MATHEMATICAL_LIBRARY/` | Fórmulas, estatística, séries temporais e métodos numéricos |
| `04_MARKET_INTELLIGENCE/` | Microestrutura, sessões, liquidez, volatilidade e dados |
| `05_MARKET_SPECIALIZATION/` | Conhecimento específico de Forex e futuros |
| `06_INDICATOR_ENGINEERING/` | Especificação, desenho e padrões de indicadores |
| `07_TESTING_AND_VALIDATION/` | Testes, auditorias, repainting e validação |
| `08_CODE_LIBRARY/` | Componentes reutilizáveis aprovados |
| `09_RESEARCH_LIBRARY/` | Artigos, livros e pesquisas avaliadas |
| `10_CASE_STUDIES/` | Estudos de caso, bugs e lições aprendidas |
| `11_CHANGELOG/` | Histórico de evolução da base |

## Fluxo de trabalho

**Entender → pesquisar → especificar → projetar → implementar → testar → auditar → documentar.**

Nenhum código deve ser considerado pronto apenas porque compila. É necessário avaliar comportamento em tempo real, histórico, dados de múltiplos timeframes, custos e limitações do instrumento/feed quando aplicável.

## Fontes e hierarquia de confiança

1. Documentação e materiais oficiais do TradingView para comportamento da linguagem/plataforma.
2. Fontes primárias de bolsas, reguladores e provedores para características dos mercados e dados.
3. Publicações acadêmicas e livros técnicos para fundamentos quantitativos.
4. Repositórios e artigos técnicos de terceiros, sujeitos a revisão.
5. Fóruns e discussões comunitárias como pistas, nunca como autoridade isolada.

## Estado do projeto

- [x] Repositório privado inicializado.
- [x] Núcleo operacional e regras de conhecimento publicados.
- [ ] Curadoria da documentação oficial Pine Script v6.
- [ ] Biblioteca de engenharia e matemática.
- [ ] Especialização Forex e futuros.
- [ ] Protocolos formais de testes e validação.
- [ ] Biblioteca de componentes reutilizáveis.

## Limites importantes

Este repositório é uma base de conhecimento externa e versionada. Ele não altera permanentemente os pesos do modelo. Seu conteúdo deve ser consultado e aplicado como referência durante cada tarefa. A qualidade depende da atualização, rastreabilidade e validação das fontes.


## Documentos principais adicionados

- [Índice da documentação oficial](01_OFFICIAL_DOCUMENTATION/INDEX.md)
- [Compatibilidade Pine v6](01_OFFICIAL_DOCUMENTATION/PINE_V6_COMPATIBILITY.md)
- [Engenharia da linguagem](02_PROGRAMMING_ENGINEERING/CORE_LANGUAGE.md)
- [Execução e estado](02_PROGRAMMING_ENGINEERING/EXECUTION_AND_STATE.md)
- [MTF e repainting](02_PROGRAMMING_ENGINEERING/MTF_AND_REPAINTING.md)
- [Fundamentos quantitativos](03_MATHEMATICAL_LIBRARY/QUANT_FOUNDATIONS.md)
- [Validação estatística](03_MATHEMATICAL_LIBRARY/VALIDATION_STATISTICS.md)
- [Qualidade dos dados de mercado](04_MARKET_INTELLIGENCE/MARKET_DATA_PRINCIPLES.md)
- [Forex](05_MARKET_SPECIALIZATION/FOREX.md)
- [Futuros](05_MARKET_SPECIALIZATION/FUTURES.md)
- [Engenharia de indicadores](06_INDICATOR_ENGINEERING/INDICATOR_SPEC_TEMPLATE.md)
- [Engenharia de estratégias](06_INDICATOR_ENGINEERING/STRATEGY_ENGINEERING.md)
- [Engenharia de alertas](06_INDICATOR_ENGINEERING/ALERT_DESIGN.md)
- [Checklist de QA](07_TESTING_AND_VALIDATION/QA_CHECKLIST.md)
- [Matriz de testes](07_TESTING_AND_VALIDATION/TEST_MATRIX.md)
- [Registro de pesquisa](09_RESEARCH_LIBRARY/RESEARCH_REGISTER.md)
- [Prompt Mestre](00_CORE_BRAIN/MASTER_PROMPT.md)

## Estado atualizado

- [x] Fundação e governança.
- [x] Primeira base de documentação Pine v6.
- [x] Engenharia de linguagem, execução, estado e MTF.
- [x] Fundamentos quantitativos e validação estatística.
- [x] Especialização inicial Forex e futuros.
- [x] Estratégias, alertas, QA e matriz de testes.
- [x] Prompt Mestre criado.
- [ ] Revisão periódica das fontes e expansão aprofundada por tópico.
- [ ] Compilação e testes de scripts no Pine Editor quando houver demanda e ambiente de validação.

