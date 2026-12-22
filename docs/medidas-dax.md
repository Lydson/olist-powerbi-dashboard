# Medidas, colunas calculadas e preparação dos dados

Referência técnica do dashboard. Os nomes das tabelas são os que o Power BI cria ao importar os CSVs (`olist_orders_dataset`, `olist_order_items_dataset` etc.).

## 1. Preparação no Power Query

| Tabela | Ajuste |
|--------|--------|
| `olist_orders_dataset` | `order_purchase_timestamp`, `order_delivered_customer_date` e `order_estimated_delivery_date`: converter **texto → Data/Hora → Data** |
| `olist_order_items_dataset` | `price` e `freight_value`: **Alterar tipo > Usando localidade**, Número decimal, **Inglês (Estados Unidos)** |
| `olist_order_payments_dataset` | `payment_value`: mesma conversão, com localidade Inglês (EUA) |
| `olist_order_reviews_dataset` | Remover `review_comment_title` e `review_comment_message` (texto livre, não usado) |
| `product_category_name_translation` | **Usar a primeira linha como cabeçalho** |

## 2. Tabela calendário

```dax
Calendario = CALENDAR(DATE(2017, 1, 1), DATE(2018, 8, 31))
```

Colunas calculadas em `Calendario`:

```dax
Ano = YEAR(Calendario[Date])
Mes = MONTH(Calendario[Date])
Mes_Nome = FORMAT(Calendario[Date], "MMM")
Mes_Ano = DATE(Calendario[Ano], Calendario[Mes], 1)
```

Depois: marcar como tabela de datas, ordenar `Mes_Nome` por `Mes` e relacionar `Calendario[Date]` com `orders[order_purchase_timestamp]`.

## 3. Colunas calculadas de apoio

Em `olist_customers_dataset`:

```dax
Pais = "Brazil"

Estado Nome =
SWITCH(
    olist_customers_dataset[customer_state],
    "AC", "Acre", "AL", "Alagoas", "AP", "Amapá", "AM", "Amazonas",
    "BA", "Bahia", "CE", "Ceará", "DF", "Distrito Federal", "ES", "Espírito Santo",
    "GO", "Goiás", "MA", "Maranhão", "MT", "Mato Grosso", "MS", "Mato Grosso do Sul",
    "MG", "Minas Gerais", "PA", "Pará", "PB", "Paraíba", "PR", "Paraná",
    "PE", "Pernambuco", "PI", "Piauí", "RJ", "Rio de Janeiro", "RN", "Rio Grande do Norte",
    "RS", "Rio Grande do Sul", "RO", "Rondônia", "RR", "Roraima", "SC", "Santa Catarina",
    "SP", "São Paulo", "SE", "Sergipe", "TO", "Tocantins",
    "Outro"
)
```

`Pais` com categoria de dados **País/Região** e `Estado Nome` com **Estado ou Província**. No mapa, a localização é `Pais` > `Estado Nome`.

Em `olist_products_dataset`:

```dax
Categoria =
SWITCH(
    olist_products_dataset[product_category_name],
    "beleza_saude", "Beleza e Saúde",
    "relogios_presentes", "Relógios e Presentes",
    "cama_mesa_banho", "Cama, Mesa e Banho",
    "esporte_lazer", "Esporte e Lazer",
    "informatica_acessorios", "Informática e Acessórios",
    "moveis_decoracao", "Móveis e Decoração",
    "utilidades_domesticas", "Utilidades Domésticas",
    "cool_stuff", "Gadgets e Curiosidades",
    "automotivo", "Automotivo",
    "ferramentas_jardim", "Ferramentas e Jardim",
    SUBSTITUTE(olist_products_dataset[product_category_name], "_", " ")
)
```

Em `olist_order_payments_dataset`:

```dax
Tipo de Pagamento =
SWITCH(
    olist_order_payments_dataset[payment_type],
    "credit_card", "Cartão de crédito",
    "boleto", "Boleto",
    "voucher", "Voucher",
    "debit_card", "Cartão de débito",
    "Não definido"
)
```

## 4. Medidas

```dax
Receita = SUM(olist_order_items_dataset[price])

Pedidos = DISTINCTCOUNT(olist_orders_dataset[order_id])

Ticket Medio = DIVIDE([Receita], [Pedidos])

Nota Media = AVERAGE(olist_order_reviews_dataset[review_score])

Valor Pago = SUM(olist_order_payments_dataset[payment_value])
```

### Entrega no prazo

```dax
Entregues =
CALCULATE(
    DISTINCTCOUNT(olist_orders_dataset[order_id]),
    olist_orders_dataset[order_delivered_customer_date] <> BLANK()
)

Entregues no Prazo =
CALCULATE(
    DISTINCTCOUNT(olist_orders_dataset[order_id]),
    FILTER(
        olist_orders_dataset,
        NOT(ISBLANK(olist_orders_dataset[order_delivered_customer_date]))
            && olist_orders_dataset[order_delivered_customer_date]
                <= olist_orders_dataset[order_estimated_delivery_date]
    )
)

% no Prazo = DIVIDE([Entregues no Prazo], [Entregues])
```

A checagem de data não vazia é obrigatória: no DAX, uma data vazia se comporta como zero numa comparação, e pedidos ainda não entregues entrariam como "no prazo".

### Nota média por situação da entrega

```dax
Nota Media Atrasados =
CALCULATE(
    AVERAGE(olist_order_reviews_dataset[review_score]),
    FILTER(
        olist_orders_dataset,
        NOT(ISBLANK(olist_orders_dataset[order_delivered_customer_date]))
            && olist_orders_dataset[order_delivered_customer_date]
                > olist_orders_dataset[order_estimated_delivery_date]
    )
)

Nota Media no Prazo =
CALCULATE(
    AVERAGE(olist_order_reviews_dataset[review_score]),
    FILTER(
        olist_orders_dataset,
        NOT(ISBLANK(olist_orders_dataset[order_delivered_customer_date]))
            && olist_orders_dataset[order_delivered_customer_date]
                <= olist_orders_dataset[order_estimated_delivery_date]
    )
)
```

## 5. Valores de referência usados na validação

| Verificação | Esperado |
|-------------|----------|
| Pedidos, sem filtros | 99.441 |
| Receita, sem filtros | cerca de R$ 13,6 milhões |
| Ticket médio | cerca de R$ 137 |
| % no prazo | cerca de 93% |
| Nota média geral | cerca de 4,1 |

## 6. Filtros de página

- `order_status` = `delivered`
- `Calendario[Ano]` = 2017 e 2018
