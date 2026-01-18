# Global Sales & Revenue Analytics Dashboard 📊

## Project Overview
This is my first end-to-end Power BI project where I analyzed the **Global Superstore** dataset. The goal was to build a dashboard that helps stakeholders track sales performance, understand regional trends, and forecast future revenue.

I didn't just want to create charts; I wanted to solve actual business problems like:
* "Are we growing compared to last year?"
* "Which products are driving the most revenue?"
* "What can we expect for sales in the next 12 months?"

## 📸 Dashboard Preview
![Dashboard Screenshot](dashboard_screenshot.png)
*(A glimpse of the final report focusing on KPI tracking and forecasting)*

## 🛠️ What I Did (The Process)
Here’s how I built this from scratch:

**1. Data Cleaning (Power Query):**
* Connected raw Excel data to Power BI.
* Fixed data types (converted dates and currency columns).
* Created a dedicated **Date Table** to support time-intelligence functions.

**2. Data Modeling:**
* Established a **One-to-Many relationship** between the Orders table and the Date table.
* Ensured the data flow was clean for accurate filtering.

**3. Advanced Analysis (DAX):**
* Instead of standard sums, I wrote custom measures:
    * `Total Sales`: To get accurate revenue figures.
    * `PY Sales`: Calculated using `SAMEPERIODLASTYEAR` to compare with previous performance.
    * `YoY Growth %`: A dynamic measure to show growth or decline in percentage.

**4. Forecasting:**
* Used Power BI’s analytics engine to generate a **12-month sales forecast** with a 95% confidence interval.

## 💡 Key Insights
* **Total Sales:** The company generated **2.26M** in revenue.
* **Growth:** We saw a healthy **46.9% YoY growth**, indicating strong market expansion.
* **Top Performers:** 'Phones' and 'Chairs' are the highest revenue-generating sub-categories.
* **Seasonality:** Sales trends show significant spikes towards the end of the year, likely due to holiday seasons.

## 📂 How to View
You can download the `.pbix` file from this repository and open it in **Power BI Desktop** to interact with the slicers and graphs.

---
*Created by [Ashish Ranjan](https://www.linkedin.com/in/ashish-ranjan-001450274/)*
