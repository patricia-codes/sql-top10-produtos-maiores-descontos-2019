# 📊 Análise de Dados com SQL — TOP 10 Produtos com Maiores % de Desconto (2019)

Este repositório apresenta um **case de análise de dados desenvolvido em SQL**, utilizando o **Metabase** como ferramenta de visualização, com foco em identificar os **10 produtos que tiveram, em média, os maiores percentuais de desconto no ano de 2019**.

---

## 🎯 Objetivo da Análise

Identificar quais produtos receberam os **maiores percentuais médios de desconto** ao longo de 2019, apoiando análises estratégicas como:

- Avaliação de políticas de desconto  
- Identificação de produtos com maior esforço promocional  
- Apoio à tomada de decisão comercial e de pricing  

---

## 🗂️ Ambiente de Dados

- **Plataforma:** Metabase  
- **Base de dados:** DEX – Data Expert Network  
- **URL:** https://dex.dnc.group/browse  
- **Tabela analisada:** `Orders`

---

## 🧾 Descrição da Tabela Utilizada

A tabela `Orders` contém informações transacionais de pedidos, incluindo:

- `Product_ID` — Identificador do produto  
- `Discount` — Valor de desconto aplicado  
- `Total` — Valor total do pedido  
- `Created_at` — Data de criação do pedido  

---

## 🛠️ Query SQL Utilizada

```sql
SELECT 
    Product_ID, 
    AVG(Discount / Total) AS Percentual 
FROM Orders 
WHERE YEAR(Created_at) = 2019 
GROUP BY Product_ID 
ORDER BY Percentual DESC 
LIMIT 10;
```
---

## 📌 Lógica da Query

- Filtragem dos pedidos realizados em **2019**
- Cálculo do **percentual médio de desconto** (`Discount / Total`)
- Agrupamento por produto (`Product_ID`)
- Ordenação do maior para o menor percentual
- Retorno dos **10 produtos com maiores médias de desconto**

---

## 📈 Visualização dos Resultados

O resultado da query foi visualizado no **Metabase** em formato de **gráfico de barras horizontais**, facilitando a comparação entre os produtos.
![Dashboard](top10_produtos_com_maiores_descontos_2019.png)

### 🔍 Destaque

O produto com **Product_ID = 51** apresenta um percentual médio de desconto significativamente superior aos demais, indicando:

- Uma possível **estratégia agressiva de descontos**
- Ou um **comportamento atípico** que merece investigação adicional

---

## 🧠 Principais Insights

- Existe uma **grande disparidade** entre o produto com maior desconto médio e os demais do TOP 10
- A maioria dos produtos apresenta percentuais relativamente próximos, entre **~2% e ~4%**
- O resultado pode indicar:
  - Estratégias promocionais específicas  
  - Queima de estoque  
  - Produtos com menor margem ou maior concorrência  

---

## 🧑‍💻 Tecnologias Utilizadas

- SQL
- Metabase

---

## ✨ Autoria

Análise desenvolvida de forma independente como parte de um estudo prático em **Análise de Dados com SQL**.

📌 *Este projeto faz parte do meu portfólio de dados.*
