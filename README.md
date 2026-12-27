[← Nathan Vieira](https://github.com/nnathanvieira) · [Todos os projetos](https://nnathanvieira.github.io/gestao-operacional-bi/portfolio/)

[![Modelo visual de Meu Horizonte](capa.svg)](https://nnathanvieira.github.io/gestao-operacional-bi/portfolio/meu-horizonte/)

# Meu Horizonte

**Como conferir o mês sem contar uma compra duas vezes?**

Criei um fluxo de conferência de extratos e faturas. A pessoa revisa lançamentos em um rascunho e pode retomar a revisão antes de confirmar as despesas.

**[Experimentar a demonstração →](https://nnathanvieira.github.io/gestao-operacional-bi/portfolio/meu-horizonte/)**

## Experimente o fechamento do mês

1. Na **Visão geral**, abra **Retomar conferência**. Compare a seleção sugerida com **Incluir tudo**.
2. Veja quais registros vieram do extrato e quais vieram da fatura. Revise as categorias, salve o rascunho e retome a conferência.
3. Volte à seleção sugerida e confirme. Compare o efeito no caixa e nas despesas. É possível reabrir uma importação intacta e rever a decisão.
4. Em **Cadastros e edições**, crie uma compra parcelada. Confira na projeção como o compromisso se distribui pelos próximos meses.

> Dados fictícios. A demonstração funciona no navegador, com referência em 18 de junho de 2027. A importação usa exemplos prontos de extratos e faturas. Nenhum arquivo bancário ou senha é solicitado. Recarregar restaura o cenário. Para testar offline, salve [demo.html](demo.html).

## Seis áreas para acompanhar as decisões

| Área | O que explorar |
| --- | --- |
| Visão geral | Caixa, aplicações, categorias, evolução mensal e projeções |
| Movimentações e planejamento | Previsto e realizado, vínculos, correções, busca e exportação CSV |
| Objetivos | Metas anuais, progresso, contribuições e valor restante por mês |
| Cadastros e edições | Registros individuais, recorrência, parcelas, saldos, importação e ajustes em lote |
| Conferência | Alertas de duplicidade, revisão, rascunhos e recuperação de registros |
| Ajuda | Orientações e atalhos para testar o fluxo |

## Decisão de projeto

Um pagamento de fatura e as compras que ele liquida aparecem em fontes diferentes. Separei a movimentação da conta da análise de despesas para evitar uma segunda contagem.

### Conferência do cenário fictício

| Movimento | Valor | Tratamento |
| --- | ---: | --- |
| Mercado e transporte | R$ 240 | Compras no cartão |
| Livraria | R$ 90 | Compra no débito |
| Mercado repetido | R$ 180 | Conferir antes de incluir |
| Pagamento de fatura | R$ 240 | Liquidação das compras |

A seleção sugerida registra R$ 330 em despesas, dos quais R$ 90 saem diretamente da conta. Ao incluir tudo, a soma bruta chega a R$ 750. A despesa fica em R$ 510 por causa da compra repetida. O pagamento de R$ 240 entra apenas no caixa.

**Gestão de produto.** Separei revisão e confirmação para reduzir o risco de alterar o saldo por engano. A pessoa consegue testar a decisão e reabrir a conferência sem duplicar o efeito no orçamento.

## O que mudou

A conferência ficou reversível. Itens suspeitos podem ser avaliados separadamente, sem alterar os lançamentos já confirmados.

**Indicadores de acompanhamento**  
Duplicidades confirmadas, itens que exigem intervenção e tempo para fechar o mês.

**Ferramentas do projeto**  
JavaScript · Apps Script · HTML e CSS

---

[Próximo projeto · Programa 5S →](https://github.com/nnathanvieira/programa-5s)
