# E-commerce Sales & Profit Analytics

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

A NumPy-based analysis of an e-commerce store's sales data. The project finds which products and months drive revenue and profit, where margins are weak, and which product is losing ground.

---

## 📌 Business Problem

An online electronics store sells six products. The management wants clear answers to these questions:

1. Which products and months bring the most revenue and profit?
2. Do high-selling products also earn a high margin?
3. Is growth coming from higher volume or from better margins?
4. Which products need attention?

---

## 🗃 Dataset

| Item | Details |
| --- | --- |
| **Products** | Laptop, Mobile, Tablet, Monitor, Keyboard, Headphones |
| **Period** | 4 months (January to April) |
| **Fields** | Units sold, selling price, cost price |
| **Derived metrics** | Revenue, profit, profit margin (%) |

**Formulas used**

```
Revenue        = Units Sold x Selling Price
Profit         = Units Sold x (Selling Price - Cost Price)
Profit Margin  = Profit / Revenue x 100
```

---

## 🔍 Approach

```
Load data  →  Calculate revenue, profit, margin  →  Rank and filter  →  Compare months  →  Insights
```

| Step | What was done | NumPy technique |
| --- | --- | --- |
| 1 | Revenue and profit for every product and month | Broadcasting |
| 2 | Totals per product and per month | Axis-wise aggregation (`sum`) |
| 3 | Best product by revenue and by profit | `argmax` |
| 4 | Full revenue ranking of products | `argsort` |
| 5 | Products with high revenue but low margin | Boolean masking (multi-condition) |
| 6 | Month-over-month unit trend labels | `np.select` |
| 7 | January vs April change (absolute and %) | Array arithmetic |

---

## 📊 Key Insights

| # | Insight | Evidence |
| --- | --- | --- |
| 1 | **Revenue is concentrated in two products** | Laptop and Mobile together give about **68% of revenue** and about **65% of profit** |
| 2 | **Margin and volume do not match** | Keyboard has the **highest margin (40%)** but only about **2% of revenue**. Tablet has the **lowest margin (13.6%)** yet is the **third-largest** product by revenue |
| 3 | **Growth is driven by volume, not margin** | Monthly revenue rose from **₹65.8L (Jan)** to **₹82.8L (Apr)**, a gain of about **25.8%**, while the monthly margin stayed near **17%** |
| 4 | **One product is declining** | **Monitor** is the only product whose revenue fell from January to April (**-8.57%**) |

---

## 💡 Suggested Actions

| Finding | Suggested action |
| --- | --- |
| Laptop and Mobile carry most of the revenue | Keep stock and pricing for these two stable, since a drop here affects the whole business |
| Keyboard earns the best margin but sells little | Promote it with bundle offers (for example with Laptop purchases) to raise total profit |
| Tablet sells well on a thin margin | Review its cost price or selling price to improve profit per unit |
| Monitor revenue is falling | Check pricing, stock availability and demand before the decline continues |
| Margin is flat while revenue grows | Look for cost savings or price changes to turn volume growth into higher profit |

---

## 🧮 Questions Solved

- Total units, revenue, profit and profit margin for each product
- Monthly revenue and profit
- Top product by revenue and by profit, with the full revenue ranking
- Products with high revenue but low margin (multi-condition filtering)
- Best sales month for each product, and best product for each month
- January vs April revenue: absolute and percentage change
- March to April unit trend classification (increase, decrease, no change)
- Monthly profit margin

---

## 🚀 How to Run

```bash
pip install numpy jupyter
jupyter notebook "E-commerce Sales & Profit Analytics System.ipynb"
```

Run the cells from top to bottom to reproduce every result above.

---

## 📁 Project Files

```
Data-Analyst-Projects/
├── E-commerce Sales & Profit Analytics System.ipynb
└── README.md
```

---

## 🛠 Tools Used

- **Python 3**
- **NumPy** for all calculations
- **Jupyter Notebook** for analysis and documentation

---

## 👤 Author

**Ranjeet Yadav**, Junior Data Analyst

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/64yadav)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ranjeet-yadav-4b76a43b5)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yadav64data@gmail.com)
