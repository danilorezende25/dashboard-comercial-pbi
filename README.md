# 📊 Dashboard Comercial — Power BI

> Projeto de Business Intelligence desenvolvido no **Power BI Desktop** com modelagem Star Schema, 36 medidas DAX avançadas e visuais HTML customizados com animações CSS.

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com)
[![DAX](https://img.shields.io/badge/DAX-36-blue?style=for-the-badge)](./docs/medidas-dax.md)
[![Star Schema](https://img.shields.io/badge/Star%20Schema-Constellation-purple?style=for-the-badge)](./docs/modelagem-star-schema.md)

---

## 📋 Sumário

- [Visão Geral](#visão-geral)
- [Screenshots do Report](#screenshots-do-report)
- [Insights Principais](#insights-principais)
- [Modelagem — Star Schema](./docs/modelagem-star-schema.md)
- [Medidas DAX](./docs/medidas-dax.md)

---

## Visão Geral

| Item | Detalhe |
|---|---|
| **Ferramenta** | Power BI Desktop |
| **Arquivo** | Dashboard Comercial.pbix |
| **Período dos dados** | 2018 – 2021 |
| **Tabelas** | 10 (2 fatos + 7 dimensões + 1 medidas) |
| **Relacionamentos** | 10 (9 ativos + 1 inativo) |
| **Medidas DAX** | 36 organizadas em 4 pastas |
| **Compatibility Level** | 1600 (Power BI V3) |
| **Idioma** | pt-BR |

### Destaques Técnicos

- **Constellation Schema** — dois fatos (`fVendas` e `fMetas`) compartilhando 7 dimensões
- **Time Intelligence** com padrão `VAR + FILTER(VALUES(...))` limitando YTD/LY à última data real com dados
- **Visuais HTML** — medidas DAX que retornam HTML+CSS com animações de hover renderizados no Power BI
- **Formatação condicional dinâmica** via medida `Meta Cor` retornando hex colors por KPI (azul/amarelo/vermelho)
- **Dual relacionamento** em `dCalendario` ↔ `fVendas`: ativo por `Data Pedido`, inativo por `Data Envio`
- **Coluna calculada** `Datas com Venda` em `dCalendario` para evitar acúmulo de dias futuros no YTD
- **Cards abreviados** com `SWITCH(TRUE(), ...)` formatando valores em k/Mi/Bi

---

## Screenshots do Report

### Página 1 — Performance Comercial

![Performance Comercial](./docs/screenshots/01-performance-comercial.png)

**O que esta tela mostra:**
Dashboard executivo com KPIs consolidados de faturamento, resultado e margem, todos comparados ao ano anterior (YoY%). Inclui ranking de desempenho por cidade com medalhas (1º, 2º, 3º lugar), análise de faturamento por mês, por subcategoria de produto, por tipo de pagamento e por gerente. O ticker na parte superior exibe o faturamento por filial em tempo real com variação percentual.

---

### Página 2 — Análises Evolutivas

![Análises Evolutivas](./docs/screenshots/02-analises-evolutivas.png)

**O que esta tela mostra:**
Visão temporal com gráfico combinado (barras + linha) exibindo Faturamento, Resultado e Margem % mês a mês. Permite identificar sazonalidade, picos de vendas (Out–Nov) e quedas de margem ao longo do ano. Complementado por gráficos de área para Qtde de Vendas e Positivação de Clientes por mês.

---

### Modelagem — Star Schema

![Modelagem Star Schema](./docs/screenshots/03-modelagem-star-schema.png)

**O que esta imagem mostra:**
Diagrama do modelo de dados no Power BI Desktop implementando um **Constellation Schema** — dois fatos compartilhando as mesmas dimensões:

- **`fVendas`** (fato principal): granularidade por item de pedido; contém colunas de valor unitário, custo, impostos, comissão e despesa, além das FKs para todas as dimensões
- **`fMetas`** (fato de metas): granularidade mensal por vendedor; conectado a `dCalendario` pela data e a `dVendedores` pelo `Id Vendedor`
- **`dCalendario`**: dimensão de tempo gerada via DAX com `CALENDAR()`, marcada como tabela de datas; inclui a coluna calculada `Datas com Venda` que limita o YTD à última data real com dados (evita acúmulo de dias futuros)
- **`dProdutos`**: hierarquia Categoria → Produto, com campo `Marca`
- **`dVendedores`**: cadastro de vendedores com URL de foto — usado para exibir avatares nos visuais HTML
- **`dClientes`**: segmentação geográfica por Cidade e Estado
- **`dUnidades`**, **`dStatus`**, **`dPagamento`**: dimensões de suporte para filtragem por filial, status do pedido e forma de pagamento

Todos os 9 relacionamentos ativos são N:1 no sentido fato → dimensão, com cross-filter single-direction (exceto onde `CROSSFILTER` é aplicado explicitamente via DAX).

---

### Medidas DAX

![Painel de Medidas DAX](./docs/screenshots/04-medidas-dax.png)

**O que esta imagem mostra:**
Visão do painel de campos no Power BI Desktop com as 36 medidas organizadas nas pastas `_Principais`, `_Temporais`, `Tooltips` e `HTML`.

---

### Exemplo de Medida DAX

![Exemplo de Medida DAX](./docs/screenshots/05-medida-exemplo.png)

**O que esta imagem mostra:**
Exemplo do editor DAX com o código de uma medida avançada, demonstrando o uso de variáveis (`VAR`), funções de time intelligence e lógica condicional.

---

## Insights Principais

### 💡 Insight 1 — Sazonalidade Concentrada no Q4

Analisando o gráfico de **Faturamento por Mês** na página de Análises Evolutivas, observa-se que os meses de **outubro e novembro** concentram os maiores volumes de faturamento do ano — chegando a superar R$ 0,3 Bi em um único mês. Isso indica forte sazonalidade no Q4, possivelmente impulsionada por promoções de fim de ano e Black Friday. Para o negócio, isso significa que estratégias de estoque, logística e comissionamento precisam ser reforçadas nesses dois meses para capturar a demanda sem gargalos operacionais.

---

### 💡 Insight 2 — Petrópolis Lidera em Faturamento com Margem Acima da Média

Na página **Performance Comercial**, o ranking por cidade mostra **Petrópolis** como líder com R$ 186,68 Mi e margem de **27,82%** — acima de cidades como Varginha (30,29%) e Contagem (26,12%) em relação de faturamento x margem. Enquanto Varginha apresenta margem superior à de Petrópolis, seu volume é menor (R$ 158,81 Mi). Isso sugere que **Petrópolis é o mercado de maior impacto absoluto**, enquanto **Varginha é mais eficiente percentualmente** — indicando oportunidade de expansão em Varginha para maximizar tanto volume quanto rentabilidade.

---

## Estrutura do Repositório

```
dashboard-comercial-pbi/
├── README.md                          ← este arquivo
└── docs/
    ├── modelagem-star-schema.md       ← tabelas, colunas e relacionamentos
    ├── medidas-dax.md                 ← código completo das 36 medidas
    └── screenshots/
        ├── 01-performance-comercial.png
        ├── 02-analises-evolutivas.png
        ├── 03-modelagem-star-schema.png
        ├── 04-medidas-dax.png
        └── 05-medida-exemplo.png
```

---

## Documentação Técnica

| Documento | Conteúdo |
|---|---|
| [Modelagem Star Schema](./docs/modelagem-star-schema.md) | Todas as tabelas, colunas, cardinalidades e diagrama do Constellation Schema |
| [Medidas DAX](./docs/medidas-dax.md) | Código completo das 36 medidas organizadas por pasta e complexidade |

---

*Projeto desenvolvido por **Danilo Rezende** · Engenheiro & Analista de Dados*
