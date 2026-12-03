# E-Commerce Order Performance & EDA Dataset

A comprehensive e-commerce order dataset featuring transaction-level records, key performance indicator (KPI) summaries, and an interactive Exploratory Data Analysis (EDA) dashboard.

## 📊 Dataset Overview

The Excel workbook (`orders_data(1).xlsx`) is structured into three distinct worksheets:

1. **`Sheet1` (Raw Order Data):** Contains **171 order records** across **12 columns**, detailing customer orders, shipping locations, product SKUs, pricing, and delivery statuses.
2. **`Visualizations` (KPI & Trend Summary):** Provides high-level metrics including delivery/return rates, Cash-on-Delivery (COD) share, top shipping cities, top-performing SKUs, and monthly order trends.
3. **`EDA Dashboard` (Interactive Analysis):** An interactive Excel dashboard allowing dynamic filtering by **Shipping City** and **Order Status** to inspect localized metrics and insights.

---

## 🗂️ Data Dictionary (`Sheet1`)

| Column Name | Data Type | Description | Non-Null Count |
| :--- | :--- | :--- | :--- |
| `order_no` | String | Unique order identifier (e.g., `405-9763961-5211537`) | 171 / 171 |
| `order_date` | String / Datetime | Timestamp of the order placement (IST) | 171 / 171 |
| `buyer` | String | Customer name or title | 171 / 171 |
| `ship_city` | String | Destination city for shipping | 171 / 171 |
| `ship_state` | String | Destination state/union territory | 171 / 171 |
| `sku` | String | Stock Keeping Unit identifier for the product | 171 / 171 |
| `description` | String | Detailed product title and specifications | 171 / 171 |
| `quantity` | Integer | Number of units ordered (Total: 186 items) | 171 / 171 |
| `item_total` | String (Currency) | Item price formatted in Indian Rupees (`₹`) | 153 / 171 |
| `shipping_fee` | String (Currency) | Shipping cost formatted in Indian Rupees (`₹`) | 145 / 171 |
| `cod` | String | Payment method indicator (`Cash On Delivery` if applicable) | 47 / 171 |
| `order_status` | String | Current fulfillment status (`Delivered to buyer` or `Returned to seller`) | 171 / 171 |

---

## 📈 Key Insights & Metrics

* **Total Orders:** 171 orders (186 total units sold)
* **Delivery Rate:** **93.6%** (160 orders delivered to buyer)
* **Return Rate:** **6.4%** (11 orders returned to seller)
* **Payment Mix:** **27.5%** Cash on Delivery (47 orders) vs. **72.5%** Prepaid/Other (124 orders)
* **Top Performing Cities:** Mumbai (17), Bengaluru (15), Kolkata (11), Hyderabad (9), and Chennai (7)
* **Top Performing States:** Maharashtra (31), West Bengal (19), Tamil Nadu (17), Karnataka (16), and Telangana (13)
* **Peak Sales Month:** December 2021 (37 orders)
* **Best-Selling SKU:** `DN-0WDX-VYOT` (33 orders)

---

## 🛠️ Usage

### Excel Interactive Dashboard
1. Open `orders_data(1).xlsx` in Microsoft Excel.
2. Navigate to the **`EDA Dashboard`** tab.
3. Modify the blue filter cells (`FILTER CITY` and `FILTER STATUS`) to dynamically update the KPIs and breakdowns.

### Python Analysis
You can load and clean the raw data using `pandas`:

```python
import pandas as pd

# Load the raw order data
df = pd.read_excel("orders_data(1).xlsx", sheet_name="Sheet1")

# Clean currency columns
for col in ["item_total", "shipping_fee"]:
    df[col] = (
        df[col]
        .astype(str)
        .str.replace("₹", "", regex=False)
        .str.replace(",", "", regex=False)
    )
    df[col] = pd.to_numeric(df[col], errors="coerce")

print(df.info())
