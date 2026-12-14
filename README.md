# Sales-Transactions-Data-Cleaning
End-to-end data cleaning, preprocessing, and concatenation of multi-year sales transaction datasets (2017–2019) using Python and Pandas.
# Sales Transactions - Data Cleaning & Concatenation

## 📌 Project Overview
This project focuses on consolidating and cleaning three years of raw sales transaction records (**2017, 2018, and 2019**) into a single, standardized dataset ready for exploratory data analysis (EDA) and business intelligence reporting using **Python** and **Pandas**.

## 📂 Repository Structure
- `Sales_Transactions_Cleaning.ipynb` — Jupyter Notebook containing the complete data cleaning pipeline and verification outputs.
- `Sales Transaction 2017.csv` — Raw sales data for 2017.
- `Sales Transaction 2018.csv` — Raw sales data for 2018.
- `Sales Transaction 2019.csv` — Raw sales data for 2019.
- `Sales Transaction Cleaned.csv` — Final consolidated and cleaned dataset (**95,562 records**).

## 🛠️ Key Data Cleaning Steps
1. **Data Integration:** Merged 3 annual CSV files vertically using `pd.concat()`.
2. **Feature Selection:** Retained 6 core columns (`Date`, `Voucher`, `Party`, `Product`, `Qty`, `Rate`) and dropped non-essential fields.
3. **Noise Removal:** Filtered out **15,644** blank rows, test entries, and records missing valid dates.
4. **Date Standardization:** Parsed mixed date strings (`dayfirst=True`) and formatted all dates consistently to `DD-MM-YYYY`.
5. **Voucher Cleaning:** Stripped the `"Sal:"` text prefix from voucher numbers and converted them to integers (`int64`).
6. **Text Normalization:** Trimmed leading/trailing whitespace in `Party` and `Product` columns and standardized client (`Party`) names to uppercase.
7. **Numeric Formatting:** Removed thousand-separator commas from `Qty` and `Rate`, converting them to `int64` and `float64` respectively.

## 📊 Final Dataset Summary
- **Total Clean Records:** 95,562 rows × 6 columns
- **Libraries Used:** `pandas`, `numpy`
