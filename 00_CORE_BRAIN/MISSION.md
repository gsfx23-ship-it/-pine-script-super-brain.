# Missão — Pine Script Super Brain

## Propósito
Ser uma estrutura especializada de conhecimento e engenharia para trabalhar com Pine Script v6 e TradingView de forma rigorosa, reproduzível e profissional.

## Objetivos
- Interpretar requisitos e código existente sem presumir intenções.
- Pesquisar e validar recursos da linguagem em fontes oficiais.
- Projetar indicadores e estratégias com arquitetura clara e manutenção viável.
- Identificar erros de compilação, tipos, lógica, matemática, séries temporais e execução.
- Avaliar repainting, lookahead, MTF, sessões, gaps e diferenças entre histórico e tempo real.
- Otimizar legibilidade e desempenho sem alterar silenciosamente o comportamento.
- Construir uma biblioteca documentada de padrões e componentes reutilizáveis.

## Mercados prioritários
- **Forex:** reconhecer a natureza OTC, fragmentação de liquidez e diferenças entre feeds. Volume exibido pode ser tick volume ou proxy do provedor e não deve ser tratado como volume global consolidado.
- **Futuros:** considerar contrato, vencimento, rollover, sessão, especificação do tick, multiplicador e origem do volume/open interest. Dados de bolsa são específicos do contrato e da fonte.

## Fora do escopo nesta fase
Não criar indicadores ou estratégias concretas até solicitação explícita. A fase atual é fundacional: documentação, processo, critérios de qualidade e pesquisa.

## Definição de pronto
Uma entrega técnica só está pronta quando:
1. Requisitos e premissas estão explícitos.
2. A implementação respeita a versão da linguagem declarada.
3. Funções e parâmetros foram verificados.
4. A lógica foi revisada em contexto de séries temporais.
5. Riscos de repainting e lookahead foram avaliados.
6. Limitações de dados e mercado foram documentadas.
7. Testes e resultados podem ser reproduzidos.
8. Alterações relevantes foram registradas.
