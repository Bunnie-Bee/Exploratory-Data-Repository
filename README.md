# Exploratory-Data-Repository
Exploratory Data Analysis (EDA) of retail e-commerce sales (2023–2025) using Microsoft Excel. Includes data cleaning, descriptive statistics (mean, median, count), trend analysis via Pivot Tables, and outlier detection.
## 🧹 Data Cleaning & Preparation Steps
Before running statistical summaries and Pivot Tables, several data quality issues were identified and resolved non-destructively:
1. **Standardized Mixed Date Formats:** The `Date` column contained mixed formats—full dates (`DD/MM/YYYY`), month-year entries, and year-only entries (`2023`). Created separate `Order_Year` and `Order_Month_Year` helper columns using conditional Excel formulas (`IF`, `YEAR`, `TEXT`) so annual trends include all valid records without fabricating missing days or skewing monthly seasonality.
2. **Handled Missing `CouponCode` Values:** Blank cells in `CouponCode` represented full-price purchases rather than missing errors. Replaced empty cells with **`"No Coupon"`** using `Find & Replace` (`Ctrl + H`) to preserve all order records and enable promo vs. non-promo comparison.
3. **Validated Financial Fields:** Verified `TotalPrice` consistency against `Quantity * UnitPrice` and ensured numeric columns remained free of text strings so `AVERAGE`, `MEDIAN`, and `COUNT` functions calculated accurately.
https://1drv.ms/x/c/a16ee0d3f24b79dd/IQB09vw6PqdrSp1u4cysu7wtAWq3GaXQKvl2rY6g4rxj668
****Key Findings & Observations**
   1. Descriptive Statistics (`TotalPrice`)
* **Total Order Count:** `900` orders
* **Total Revenue:** `$1,264,761.96`
* **Mean (Average) Order Value:** `$1,053.968`
* **Median Order Value:** *(823.615$`)*
* **Order Value Range:** Orders ranged from a minimum of *(11.39)* to a maximum of *(3456.4)*, with the middle 50% of orders (IQR) falling between **~$450 and ~$1,500**.
### 2. Product Performance (Revenue vs. Order Volume)
<img width="606" height="225" alt="image" src="https://github.com/user-attachments/assets/d4a0063f-ae6c-485a-82cc-38502972b4aa" />
* **Top Revenue Generator:** **Chair** ranked #1 in total sales revenue at **`$195,620.11`** across `178` orders, narrowly outperforming **Printer** (`$195,612.61`) by just `$7.50`.
* **Highest Order Volume:** **Printer** recorded the highest number of individual orders (`181` orders), followed closely by **Tablet** (`179` orders) and **Chair** (`178` orders).
* **Lowest Performing Product:** **Phone** generated the lowest revenue (`$151,722.39`) and lowest order count (`156` orders).
* **Balanced Catalog:** Revenue across all 7 product categories (`Chair`, `Printer`, `Laptop`, `Tablet`, `Monitor`, `Desk`, `Phone`) remained well-distributed, with no single item dominating total sales.
* . Time Trends (`2023–2025`)
* <img width="581" height="212" alt="image" src="https://github.com/user-attachments/assets/356565e0-d055-4bbb-b259-388fa0a21287" />
******Payment Method & Order Status **
* **Preferred Payment Method:** **Online** payments led all transactions with **`258` orders (`21.5%`)**, followed by **Cash** (`246` orders, `20.5%`), **Credit Card** (`234` orders, `19.5%`), **Debit Card** (`232` orders, `19.3%`), and **Gift Card** (`230` orders, `19.2%`).
* **Order Fulfillment Distribution (`1,200` Total Orders):**
  * **Cancelled:** `250` orders (`20.8%`)
  * **Returned:** `247` orders (`20.6%`)
  * **Pending:** `237` orders (`19.8%`)
  * **Shipped:** `235` orders (`19.6%`)
  * **Delivered:** `231` orders (`19.3%`)
* **Key Cross-Tab Insight:** **Online** payments recorded the highest number of **Delivered** orders (`63` orders) and lowest **Returned** count (`38` orders), whereas **Cash** had the highest **Returned** count (`57` orders). Overall, order statuses were fairly evenly distributed across all five payment channels.
<img width="910" height="241" alt="image" src="https://github.com/user-attachments/assets/7465bb36-6d59-488b-aae2-5796abafff8c" />
# 4. Outlier Detection
* Using a **Box and Whisker plot** on `TotalPrice`, **1 high-value statistical outlier** was detected just above the upper whisker threshold (~`$3,600`).
* Overall, `99.9%` of transactions fell within normal statistical bounds, indicating consistent customer purchasing behavior with minimal extreme anomalies.
* <img width="328" height="196" alt="image" src="https://github.com/user-attachments/assets/d0ec3591-7db4-4915-a879-98722caa3f23" />
## 🛠️ Tools & Excel Techniques Used
* **Data Cleaning:** Conditional Formulas (`IF`, `YEAR`, `TEXT`), `Find & Replace` (`Ctrl + H`)
* **Descriptive Statistics:** `COUNT`, `AVERAGE`, `MEDIAN`, `MIN`, `MAX`
* **Exploratory Analysis & Visuals:** Pivot Tables, Combo Charts (Dual-Axis Column & Line Chart), Line Charts, and Box & Whisker Statistic Plots.


