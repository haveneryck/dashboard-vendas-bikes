# Dashboard de Vendas de Bikes | Power BI

**Quem puxou o crescimento das vendas em 2023?**

Dashboard em Power BI com 61.252 registros de venda, de janeiro de 2021 a abril de 2024.

![Visão geral do dashboard](assets/visao-geral.png)

## Principais conclusões

1. **O crescimento de 2023 não veio dos maiores vendedores.** As vendas subiram 38%, mas os cinco que mais venderam em 2022 ficaram praticamente estáveis (-1%). Os demais cresceram 113%.
2. **As vendas ficaram menos concentradas.** Esses cinco vendedores passaram de 65% para 47% do total.
3. **Uma das líderes perdeu ritmo.** Jillian Carson, 3ª maior vendedora de 2022, caiu 15% em 2023.

|Mesmos meses, sem dezembro|2022|2023|Variação|
|-|-|-|-|
|5 maiores vendedores de 2022|R$ 17,3 mi|R$ 17,1 mi|-1%|
|Demais vendedores|R$ 9,1 mi|R$ 19,5 mi|+113%|
|**Total**|**R$ 26,4 mi**|**R$ 36,5 mi**|**+38%**|

Dezembro ficou fora da comparação porque a base não tem dezembro de 2023. Essa análise foi feita sobre a base e não aparece em um gráfico próprio no dashboard.

**Recomendação:** entender o que os vendedores em crescimento fizeram de diferente e investigar a queda de Jillian Carson.

## O que o dashboard mostra

* Faturamento total (R$ 84,5 mi) e por ano
* Top 3 vendedores, com a participação de cada um no faturamento
* Vendas por vendedor, categoria e cargo
* Evolução mensal das vendas
* Página de detalhamento, com filtros por vendedor, produto, categoria e cargo

![Página de detalhamento](assets/detalhamento.png)

## Tratamento dos dados

|O que foi feito|Por quê|
|-|-|
|Criação da coluna `VendedorCompleto`|Havia vendedores diferentes com o mesmo primeiro nome, e as vendas deles eram somadas como se fossem de uma pessoa|
|Remoção de 1 linha|Tinha nomes de colunas no lugar do produto e do sobrenome|
|Retirada da data de expedição do detalhamento|Todas as expedições são anteriores à data do pedido|

## Medida em destaque

```dax
% do Faturamento =
DIVIDE(
    [TotalVendas],
    CALCULATE(
        [TotalVendas],
        REMOVEFILTERS('Bike Base Aula'[VendedorCompleto])
    )
)
```

Calcula a participação de cada vendedor no faturamento total. Sem o `REMOVEFILTERS`, o percentual do Top 3 seria calculado só entre os três e somaria 100%.

## Limitações

* **Base de estudo:** fornecida no curso, com vendedores e produtos do AdventureWorks, banco de exemplo da Microsoft. Não representa uma empresa real.
* **Meses ausentes:** não há junho e julho em nenhum ano, e faltam outros meses em 2021. A linha do tempo liga os pontos vizinhos nesses intervalos.
* **2024 parcial:** a base tem só 352 registros nesse ano, até abril. Não deve ser comparado com os anteriores.
* **Categoria pouco confiável:** mais da metade dos produtos aparece em mais de uma categoria.

## Ferramentas

Power BI Desktop, Power Query (linguagem M), DAX e Figma (layout).

## Como abrir

Baixe o arquivo `dashboard-vendas-bikes.pbix` e abra no Power BI Desktop.

## Sobre o projeto

Dashboard iniciado em um curso de Excel, SQL e Power BI da Udemy, com correções, tratamento e análise próprios.

**Vinícius Oliveira Brito** | [LinkedIn](https://linkedin.com/in/haveneryck) | [GitHub](https://github.com/haveneryck)

