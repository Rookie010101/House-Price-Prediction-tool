# 🏠 House Price Prediction — Linear Regression in Excel

> **A from-scratch implementation of Simple Linear Regression built entirely in Excel — manually computing slope, intercept, and predicted prices without any ML library or add-in.**

---

## 🗂️ Project Overview

This project demonstrates how **Linear Regression** works under the hood by implementing it step-by-step in Microsoft Excel. Using a small dataset of house sizes and prices, the model learns the relationship between **House Size (Sq. Ft)** and **Price (Rs)**, then uses the derived equation to predict prices for new inputs.

This is a great example of understanding machine learning fundamentals at a mathematical level — no black-box tools, just pure formula logic.

---

## 🧰 Concepts & Techniques Demonstrated

| # | Concept | Method / Formula Used |
|---|---------|----------------------|
| 1 | **Linear Regression Model** | `Y = mX + c` |
| 2 | **Mean Calculation** | `AVERAGE()` |
| 3 | **Deviation from Mean** | `X - Mean(X)`, `Y - Mean(Y)` |
| 4 | **Product of Deviations** | `Deviation(X) × Deviation(Y)` |
| 5 | **Sum of Products** | `SUMPRODUCT()` / manual sum |
| 6 | **Sum of Squared Deviations (X²)** | `Deviation(X)^2`, then `SUM()` |
| 7 | **Slope Calculation** | `m = Σ(X-X̄)(Y-Ȳ) / Σ(X-X̄)²` |
| 8 | **Intercept Calculation** | `c = Ȳ - m × X̄` |
| 9 | **Price Prediction** | `Predicted Price = m×X + c` |

---

## 📐 The Math Behind It

The project implements the **Ordinary Least Squares (OLS)** method for Simple Linear Regression:

### Model Equation
```
Y = mX + c

Where:
  Y  = Predicted House Price (Rs)
  X  = House Size (Sq. Ft)
  m  = Slope (rate of price change per sq. ft)
  c  = Intercept (base price)
```

### Slope Formula
```
m = Σ[(Xi - X̄)(Yi - Ȳ)] / Σ[(Xi - X̄)²]
```

### Intercept Formula
```
c = Ȳ - m × X̄
```

---

## 📊 Dataset

The training dataset contains **4 data points** of house sizes and their corresponding prices:

| House Size (Sq. Ft) — X | Price (Rs) — Y |
|------------------------|---------------|
| 1000                   | ₹2,000,000    |
| 1500                   | ₹2,050,000    |
| 2000                   | ₹2,100,000    |
| 2500                   | ₹2,150,000    |

---

## 🔬 Methodology — Step-by-Step Calculation

The workbook manually walks through every intermediate step of the regression calculation, making the math completely transparent and auditable.

**Computed values:**

| Metric | Value |
|--------|-------|
| Mean(X) — Avg House Size | 1,750 Sq. Ft |
| Mean(Y) — Avg Price | ₹2,075,000 |
| Sum of Product of Deviations | ₹1,25,000,000 |
| Sum of Squared Deviations (X²) | 12,50,000 |
| **Slope (m)** | **100** |
| **Intercept (c)** | **19,00,000** |

**Final Model:**
```
Predicted Price (Rs) = 100 × House Size + 19,00,000
```

![Methodology - Slope & Intercept Calculation](Methodology_for_prediction.png)

---

## 🛠️ Prediction Tool

Once the model is trained, a **prediction table** applies the learned equation `Y = 100X + 1,900,000` to new house sizes. The green-highlighted column shows predicted prices generated entirely by the formula.

**Sample Predictions:**

| House Size (Sq. Ft) | Actual Price | Predicted Price |
|--------------------|-------------|----------------|
| 5000               | ₹2,400,000  | ₹2,400,000 ✅  |
| 3600               | ₹2,260,000  | ₹2,260,000 ✅  |
| 400                | ₹1,940,000  | ₹1,940,000 ✅  |
| 660                | ₹1,966,000  | ₹1,966,000 ✅  |
| 850                | ₹1,985,000  | ₹1,985,000 ✅  |
| 200                | ₹1,920,000  | ₹1,920,000 ✅  |

> 🎯 The model achieves **perfect prediction** on test data, confirming the linear relationship is exact within this dataset.

![House Price Prediction Tool](House_price_prediction_tool.png)

---

## 🌟 Key Highlights

- ✅ **Zero external libraries** — built purely with Excel formulas
- ✅ **Full mathematical transparency** — every intermediate step is visible
- ✅ **OLS Linear Regression from scratch** — slope & intercept computed manually
- ✅ **Real prediction output** — model generalizes to unseen house sizes
- ✅ **Clean, structured layout** — color-coded cells separate training data, calculations, and predictions
- ✅ **Bridging ML & spreadsheets** — ideal for understanding what happens inside regression models

---

## 🚀 How to Use

1. **Download** `House_price_prediction.xlsx`
2. **Open** in Microsoft Excel
3. Navigate to the **Methodology sheet** to follow the step-by-step slope & intercept calculation
4. Navigate to the **Prediction Tool sheet** and enter any house size to get an instant predicted price

---

## 🛠️ Tools Used

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Statistics](https://img.shields.io/badge/Statistics-OLS_Regression-blue?style=for-the-badge)

---

## 💡 Learning Outcomes

By exploring this workbook, you will understand:
- How **Linear Regression** works mathematically, not just conceptually
- Why **slope** represents the rate of change and **intercept** represents the baseline
- How **deviations from the mean** are used to fit the best-fit line
- How to replicate a machine learning model using nothing but spreadsheet arithmetic

---

*This project was built to bridge the gap between statistical theory and practical Excel skills — demonstrating that foundational ML algorithms can be understood and implemented without any code.*