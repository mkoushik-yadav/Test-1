"""
End-to-End Analysis Case Study — Capstone Project
Week 4: Data Visualization & Capstone Project

Steps covered:
1. Clean and explore the dataset in Python (Pandas)
2. Analyze data using SQL (via sqlite3) and Pandas
3. Visualize results (matplotlib charts; export to Excel for Power BI/Tableau)
4. Compile a summary report

USAGE:
Replace DATA_FILE with the path to your dataset (CSV export of the Google Sheet).
Adjust COLUMN NAMES in the "CONFIG" section to match your actual dataset.
"""

import pandas as pd
import sqlite3
import matplotlib.pyplot as plt

# ---------------------------------------------------------
# CONFIG — edit these to match your dataset
# ---------------------------------------------------------
DATA_FILE = "dataset.csv"        # path to your downloaded CSV
DATE_COL = "Date"
CATEGORY_COL = "Region"          # e.g. Region, Product, Category
METRIC_COL = "Sales"             # the main numeric business metric
SECOND_METRIC_COL = "Profit"     # optional second metric

# ---------------------------------------------------------
# 1. LOAD & CLEAN
# ---------------------------------------------------------
df = pd.read_csv(DATA_FILE)

print("Initial shape:", df.shape)
print(df.info())
print(df.head())

# Drop exact duplicate rows
df = df.drop_duplicates()

# Standardize column names (no spaces, consistent case)
df.columns = [c.strip() for c in df.columns]

# Handle missing values: numeric -> fill with median, text -> fill with "Unknown"
for col in df.columns:
    if pd.api.types.is_numeric_dtype(df[col]):
        df[col] = df[col].fillna(df[col].median())
    else:
        df[col] = df[col].fillna("Unknown")

# Parse date column if present
if DATE_COL in df.columns:
    df[DATE_COL] = pd.to_datetime(df[DATE_COL], errors="coerce")

print("\nCleaned shape:", df.shape)
print("Missing values after cleaning:\n", df.isna().sum())

# ---------------------------------------------------------
# 2. EXPLORE
# ---------------------------------------------------------
print("\nSummary statistics:")
print(df.describe(include="all"))

if CATEGORY_COL in df.columns and METRIC_COL in df.columns:
    print(f"\n{METRIC_COL} by {CATEGORY_COL}:")
    print(df.groupby(CATEGORY_COL)[METRIC_COL].sum().sort_values(ascending=False))

# ---------------------------------------------------------
# 3. ANALYZE WITH SQL (via in-memory SQLite)
# ---------------------------------------------------------
conn = sqlite3.connect(":memory:")
df.to_sql("business_data", conn, index=False, if_exists="replace")

sql_query = f"""
SELECT {CATEGORY_COL},
       SUM({METRIC_COL}) AS total_{METRIC_COL.lower()},
       AVG({METRIC_COL}) AS avg_{METRIC_COL.lower()}
FROM business_data
GROUP BY {CATEGORY_COL}
ORDER BY total_{METRIC_COL.lower()} DESC;
"""
sql_result = pd.read_sql_query(sql_query, conn)
print("\nSQL analysis result:")
print(sql_result)

conn.close()

# ---------------------------------------------------------
# 4. VISUALIZE
# ---------------------------------------------------------
plt.figure(figsize=(8, 5))
sql_result.plot(kind="bar", x=CATEGORY_COL, y=f"total_{METRIC_COL.lower()}", legend=False)
plt.title(f"Total {METRIC_COL} by {CATEGORY_COL}")
plt.ylabel(METRIC_COL)
plt.xlabel(CATEGORY_COL)
plt.tight_layout()
plt.savefig("chart_total_by_category.png")
plt.close()

if DATE_COL in df.columns:
    trend = df.groupby(df[DATE_COL].dt.to_period("M"))[METRIC_COL].sum()
    plt.figure(figsize=(8, 5))
    trend.plot(kind="line", marker="o")
    plt.title(f"{METRIC_COL} Trend Over Time")
    plt.ylabel(METRIC_COL)
    plt.xlabel("Month")
    plt.tight_layout()
    plt.savefig("chart_trend_over_time.png")
    plt.close()

print("\nCharts saved: chart_total_by_category.png"
      + (", chart_trend_over_time.png" if DATE_COL in df.columns else ""))

# ---------------------------------------------------------
# 5. EXPORT CLEANED DATA + SQL RESULT (for Excel / Power BI / Tableau)
# ---------------------------------------------------------
with pd.ExcelWriter("capstone_output.xlsx") as writer:
    df.to_excel(writer, sheet_name="Cleaned Data", index=False)
    sql_result.to_excel(writer, sheet_name="Summary by Category", index=False)

print("\nExported capstone_output.xlsx — load this into Power BI/Tableau for the dashboard.")

# ---------------------------------------------------------
# 6. SUMMARY REPORT (stakeholder-facing text)
# ---------------------------------------------------------
top_category = sql_result.iloc[0][CATEGORY_COL]
top_value = sql_result.iloc[0][f"total_{METRIC_COL.lower()}"]

summary = f"""
CAPSTONE PROJECT SUMMARY
=========================
Dataset: {DATA_FILE}
Rows analyzed: {len(df)}

Key Insight:
- '{top_category}' is the top-performing {CATEGORY_COL.lower()} by {METRIC_COL},
  with a total of {top_value:,.2f}.

Recommendation:
- Investigate what is driving {top_category}'s performance and consider
  reallocating resources toward similar high-performing segments.
- Monitor lower-performing categories for improvement opportunities.
"""
print(summary)

with open("summary_report.txt", "w") as f:
    f.write(summary)
