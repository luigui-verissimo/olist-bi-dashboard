# 📊 Olist Marketplace Performance Dashboard

> Dashboard interativo de Business Intelligence utilizando dados reais do e-commerce brasileiro da Olist.

🔗 **Dashboard Online:** [Power BI Service](https://app.powerbi.com/view?r=eyJrIjoiMWQyZTM4MTAtOGMxNy00Njg0LWE5YjgtYmNlNmRhYTJiNTM2IiwidCI6ImVhYmU2NGM1LTY4ZjUtNGE3Ni04MzAxLTk1NzdhNjc5ZTQ0OSIsImMiOjR9)

![Dashboard Preview](reports/dashboard_preview.png)

---

# 🇧🇷 Português

## 📖 Sobre

Este projeto apresenta um dashboard interativo desenvolvido no Power BI para análise de desempenho do marketplace da Olist.

O objetivo é transformar dados transacionais de e-commerce em informações estratégicas sobre receita, sellers, categorias de produtos e evolução das vendas.

---

## 🎯 Problema de Negócio

Marketplaces precisam monitorar a distribuição de receita, identificar sellers estratégicos e compreender quais categorias possuem maior impacto no faturamento para apoiar decisões comerciais.

Este dashboard busca responder essas necessidades através de indicadores e análises visuais que auxiliam na tomada de decisão.

---

## 📈 Principais Insights

- A receita do marketplace apresenta concentração significativa em determinados sellers.
- Alguns vendedores possuem impacto relevante no faturamento total.
- Categorias específicas possuem maior participação na geração de receita.
- A evolução temporal permite identificar crescimento e comportamento das vendas.
- Filtros interativos permitem análises por período, categoria e localização.

---

## 📊 KPIs

| KPI | Descrição |
|---|---|
| Receita Total | Valor total gerado pelas vendas |
| Ticket Médio | Receita média por pedido |
| Pedidos | Quantidade total de pedidos realizados |
| Clientes | Quantidade de clientes únicos |
| Sellers | Quantidade de vendedores analisados |

---

## 🛠️ Tecnologias

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

![DAX](https://img.shields.io/badge/DAX-Data%20Analysis-blue?style=for-the-badge)

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

## 🗄️ Dataset

Dataset utilizado:

**Brazilian E-Commerce Public Dataset by Olist**

O conjunto de dados contém informações sobre pedidos, clientes, produtos, pagamentos, avaliações e vendedores de um marketplace brasileiro.

Principais tabelas utilizadas:

- Customers
- Orders
- Order Items
- Products
- Sellers
- Product Categories

---

## ⭐ Modelo de Dados

![Modelo de Dados](docs/data_model.png)

O projeto utiliza um modelo relacional estruturado para análise de vendas:

- Tabela principal de vendas (`olist_order_items_dataset`)
- Dimensões de clientes, pedidos, produtos, categorias e sellers
- Relacionamentos 1:N para análises de negócio

---

## 🚀 Acessar o Projeto

🌐 **Dashboard Online**

[Power BI Service](https://app.powerbi.com/view?r=eyJrIjoiMWQyZTM4MTAtOGMxNy00Njg0LWE5YjgtYmNlNmRhYTJiNTM2IiwidCI6ImVhYmU2NGM1LTY4ZjUtNGE3Ni04MzAxLTk1NzdhNjc5ZTQ0OSIsImMiOjR9)

📂 **Repositório GitHub**

[Olist Marketplace Performance Dashboard](https://github.com/luigui-verissimo/olist-bi-dashboard)

💻 **Arquivo Power BI**

O arquivo `.pbix` está disponível no repositório.

---

## 📁 Estrutura do Projeto

```text
olist-bi-dashboard/

├── data/
│
├── docs/
│   └── data_model.png
│
├── reports/
│   ├── olist-marketplace-performance-dashboard.pbix
│   └── dashboard_preview.png
│
├── LICENSE
├── README.md
└── .gitignore
```

---

## 🔮 Próximas Melhorias

- Mobile Layout
- Drill Through
- Tooltips personalizados
- Novos indicadores de desempenho
- Análises adicionais de clientes e logística

---

## 👤 Autor e Contato

**Luigui Veríssimo**

Desenvolvendo projetos em:

- Business Intelligence
- Data Analytics
- Automação

E atualmente buscando oportunidades como Jovem Aprendiz em áreas de Administrativas, Humanas, Financeiras e Tecnologia!

🔗 [![Linkedin](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/luigui-verissimo) [![Gmail Badge](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:luigui.vbb01@gmail.com)
