# Desafio Power BI — Relatório Criativo (Financial Sample)

Relatório desenvolvido no Power BI Desktop a partir da base **Financial Sample**, com foco em
storytelling visual: navegação entre páginas, KPIs, segmentação e análise geográfica.

## Visão geral

| Página | Conteúdo |
|---|---|
| Página 1 | Cartões de KPI, navegação lateral, área de tendência, gráficos de barras/rosca, mapa e treemap |
| Página 2 | Árvore de decomposição, cascata (waterfall), radar, treemap e segmentação por chiclet |
| Página 3 | Distribuição de Lucro, Vendas e Unidades Vendidas por país e segmento |

### Página 3

![Página 3 do relatório](imagens/pagina3.png)

- Gráfico de pizza — Soma de `Profit` por `Segment` (rótulos com valor e percentual)
- Mapa de bolhas — Soma de `Sales` por `Country`, com `Units Sold` na dica de ferramenta
- Mapa de bolhas — Soma de `Profit` por `Country`

## Estrutura do repositório

```
.
├── src/       # arquivo .pbix e base de dados
├── imagens/   # capturas de tela do relatório
├── assets/    # logos e ícones usados no layout
└── README.md
```

## Como reproduzir

1. Instale o [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Abra `src/relatorio_criativo_pagina3.pbix`.
3. Habilite os visuais de mapa em **Arquivo → Opções e configurações → Opções → Segurança → Visuais de mapa**.
4. Atualize os dados se quiser reapontar para `src/Financial_Sample.xlsx`.

## Dados

Base pública **Financial Sample** da Microsoft, com colunas de `Segment`, `Country`, `Product`,
`Units Sold`, `Sales`, `COGS`, `Discounts`, `Profit` e `Date`.

## Tecnologias

Power BI Desktop · Power Query (M) · DAX · Excel

## Autor

Daniel da Silva Cruz
