[← Nathan Vieira](https://github.com/nnathanvieira) · [Todos os projetos](https://nnathanvieira.github.io/gestao-operacional-bi/portfolio/)

[![Modelo visual de Meu Horizonte](capa.svg)](https://nnathanvieira.github.io/gestao-operacional-bi/portfolio/meu-horizonte/)

# Meu Horizonte

**Como conferir o mês sem contar uma compra duas vezes?**

Criei um fluxo de conferência de extratos e faturas. A pessoa revisa lançamentos em um rascunho e pode retomar a revisão antes de confirmar as despesas.

**[Experimentar a demonstração →](https://nnathanvieira.github.io/gestao-operacional-bi/portfolio/meu-horizonte/)**

Abra **Faturas e extratos** e inclua tudo para localizar as divergências. Revise os itens e confirme a seleção para comparar o saldo com o planejamento.

> Dados fictícios. A simulação foi criada para o portfólio e funciona localmente no navegador. Para testar sem internet, salve [demo.html](demo.html) e abra o arquivo.

## Decisão de projeto

Um pagamento de fatura e as compras que ele liquida aparecem em fontes diferentes. Separei a movimentação da conta da análise de despesas para evitar uma segunda contagem.

### Conferência do cenário fictício

| Movimento | Valor | Tratamento |
| --- | ---: | --- |
| Mercado e transporte | R$ 240 | Compras no cartão |
| Livraria | R$ 90 | Compra no débito |
| Mercado repetido | R$ 180 | Conferir antes de incluir |
| Pagamento de fatura | R$ 240 | Liquidação das compras |

A seleção inicial soma R$ 330 em despesas. Ao incluir tudo, o total sobe para R$ 750. A diferença de R$ 420 ajuda a localizar os dois itens que exigem revisão.

**Gestão de produto.** Separei revisão e confirmação para reduzir o risco de alterar o saldo por engano. A pessoa consegue testar a decisão e reabrir a conferência sem duplicar o efeito no orçamento.

## O que mudou

A conferência ficou reversível. Itens suspeitos podem ser avaliados separadamente, sem alterar os lançamentos já confirmados.

**Indicadores de acompanhamento**  
Duplicidades confirmadas, itens que exigem intervenção e tempo para fechar o mês.

**Ferramentas do projeto**  
JavaScript · Apps Script · HTML e CSS

---

[Próximo projeto · Programa 5S →](https://github.com/nnathanvieira/programa-5s)
