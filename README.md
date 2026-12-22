# Olist: vendas, entrega e satisfação (dashboard em Power BI)

![Dashboard Olist em Power BI](images/dashboard.png)

Dashboard de uma página sobre vendas, entrega e satisfação no e-commerce brasileiro, construído com o dataset público da Olist (Kaggle). Projeto de prática feito logo após o Intensivão de Power BI da Hashtag Treinamentos: em vez de refazer o exemplo do curso, usei dados reais para modelar, escrever medidas em DAX e desenhar o visual.

## O que os dados mostram

| # | Achado | Números |
|---|--------|---------|
| 1 | **Atraso derruba a nota.** Pedidos entregues com atraso recebem nota média muito menor. | 2,27 (atrasados) contra 4,29 (no prazo) |
| 2 | **Entrega no prazo é a regra, com exceções regionais.** | 93,2% no prazo no geral. Maranhão 82,5%, Ceará 86,2%, Bahia 87,8%. O Rio de Janeiro, com 12,3 mil pedidos, entrega 87,9% |
| 3 | **A receita mensal cresceu.** | De R$ 112 mil (jan/17) para R$ 988 mil (nov/17) |
| 4 | **O pagamento é concentrado.** | Cartão de crédito ≈ 78% do valor pago (inclui frete), boleto ≈ 18% |

> Os achados 2 consideram só estados com mais de 500 pedidos. O achado 1 mostra uma associação entre atraso e nota, não prova que o atraso é a única causa.

## O que tem no dashboard

- **KPIs:** receita, pedidos, ticket médio, % de entregas no prazo e nota média.
- **Receita mensal** (linha, jan/2017 a ago/2018).
- **Receita por categoria de produto** (top 10).
- **Pedidos por estado**, com a cor da bolha mostrando o % de entregas no prazo.
- **Valor pago por tipo de pagamento.**
- **Tabela dos 5 estados com menor % no prazo** (mais de 500 pedidos).
- **Painel de insights** com a leitura dos dados.

## Dados

- **Fonte:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), no Kaggle (cerca de 100 mil pedidos, 2016 a 2018).
- **Tabelas usadas (7 de 9):** `orders`, `customers`, `order_items`, `order_payments`, `order_reviews`, `products` e `product_category_name_translation`. As tabelas `geolocation` e `sellers` ficaram de fora.
- **Período analisado:** jan/2017 a ago/2018. 2016 e os últimos meses de 2018 têm poucos pedidos e distorceriam a tendência.
- **Os CSVs não estão neste repositório.** Baixe no Kaggle (link acima).

## Modelo de dados

`orders` é a tabela central. Os filtros fluem do lado "um" para o lado "muitos".

```mermaid
erDiagram
    CUSTOMERS ||--|| ORDERS : "customer_id"
    ORDERS ||--o{ ORDER_ITEMS : "order_id"
    ORDERS ||--o{ ORDER_PAYMENTS : "order_id"
    ORDERS ||--o{ ORDER_REVIEWS : "order_id"
    PRODUCTS ||--o{ ORDER_ITEMS : "product_id"
    CATEGORY_TRANSLATION ||--o{ PRODUCTS : "product_category_name"
    CALENDARIO ||--o{ ORDERS : "Date = order_purchase_timestamp"
```

`Calendario` é uma tabela criada em DAX, marcada como tabela de datas e ligada à **data da compra**.

## Medidas em DAX

| Medida | O que calcula |
|--------|---------------|
| `Receita` | Soma de `price` (sem frete) |
| `Pedidos` | Pedidos únicos |
| `Ticket Medio` | Receita ÷ Pedidos |
| `Nota Media` | Média de `review_score` |
| `Entregues` | Pedidos com data de entrega preenchida |
| `Entregues no Prazo` | Entregues até a data estimada |
| `% no Prazo` | Entregues no Prazo ÷ Entregues |
| `Valor Pago` | Soma de `payment_value` (inclui frete) |
| `Nota Media Atrasados` / `Nota Media no Prazo` | Nota média por situação da entrega |

O código completo, com as colunas calculadas e as etapas do Power Query, está em [`docs/medidas-dax.md`](docs/medidas-dax.md).

## Premissas e decisões

- **Só pedidos entregues** (`order_status = delivered`, cerca de 97% dos pedidos), para os KPIs ficarem consistentes. Pedidos em andamento ou cancelados ficam de fora.
- **Receita = `price`, sem frete.** O `Valor Pago` inclui frete e só é usado no visual de pagamentos.
- **% no prazo:** data de entrega menor ou igual à data estimada, calculada só sobre pedidos com data de entrega preenchida. As duas datas foram convertidas para tipo Data (sem hora), senão uma entrega no dia previsto contaria como atraso.
- **Valores nominais.** Não há correção pela inflação.
- **Mapa:** usa o nome completo do estado e o país como nível superior da localização.

## Problemas que encontrei no caminho

| Sintoma | Causa | Solução |
|---------|-------|---------|
| Receita de R$ 1 bi em vez de R$ 13 Mi | Os CSVs usam ponto como decimal. O Windows em português leu o ponto como separador de milhar | Converter `price`, `freight_value` e `payment_value` com **localidade Inglês (EUA)** no Power Query |
| Erro ao converter datas para tipo Data | A coluna vinha como texto com data e hora | Converter em duas etapas: texto → Data/Hora → Data |
| Calendário com 7.343 linhas em vez de 608 | `DATE(31, 8, 2018)` com argumentos na ordem errada | A ordem é `DATE(ano, mês, dia)` |
| Pará e Maranhão apareciam nos EUA | As siglas `PA` e `MA` também são estados americanos | Coluna com o nome completo do estado e o país como nível superior |
| Tabela de tradução com `Column1` e `Column2` | A primeira linha não virou cabeçalho | "Usar a primeira linha como cabeçalho" |
| Duas linhas separadas no gráfico mensal | `Ano` estava na legenda | Eixo com a coluna `Mes_Ano` e sem legenda |

## Limitações

- O texto do painel de insights é fixo. Se alguém filtrar o período, os números do texto não mudam.
- Estados com poucos pedidos têm percentuais instáveis, por isso a tabela usa o corte de 500 pedidos.
- Os dados são de 2016 a 2018 e não representam o e-commerce atual.

## Como abrir

1. Instale o **Power BI Desktop** (gratuito, somente Windows).
2. Baixe o arquivo olist_dashboard.pbix na [página de Releases](https://github.com/Lydson/olist-powerbi-dashboard/releases/latest) e abra no Power BI Desktop. Os dados já estão embutidos no arquivo.
3. Para atualizar a partir dos CSVs: baixe os dados no Kaggle, abra **Transformar dados > Configurações da fonte de dados** e aponte para a sua pasta.
4. Para usar só o visual, importe o tema em **Exibição > Temas > Procurar temas** e escolha `theme/olist_tema_escuro_v2.json`.

## Uso de IA

Usei o Claude (Anthropic) como tutor ao longo do projeto: para criar a tabela calendário, orientar a escrita das medidas em DAX, corrigir erros e gerar o tema em JSON. Conferi cada resultado contra valores de referência (por exemplo, 99.441 pedidos no total) antes de usá-lo.

## Créditos

- **Dados:** Olist, via Kaggle, licença [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
- **Inspiração visual:** dashboards da galeria de temas da comunidade Microsoft Fabric. O tema JSON deste repositório foi criado do zero.
- **Curso:** Intensivão de Power BI, Hashtag Treinamentos.

## Autor

**Lydson San Miguel**
[LinkedIn](https://www.linkedin.com/in/lydson/) · [GitHub](https://github.com/Lydson)

## Licença

Os arquivos originais deste repositório (documentação, medidas DAX e tema) estão sob a licença MIT (arquivo `LICENSE`). Os dados da Olist e o arquivo `.pbix`, que contém uma cópia deles, seguem a licença CC BY-NC-SA 4.0 do dataset, de uso não comercial e com atribuição.
