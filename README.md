# 🎬 Movie Rental Data Analysis (Sakila Database)

An end-to-end exploratory data analysis (EDA) and business intelligence project built on the **Sakila Movie Rental Database**, combining structured problem framing (MECE), SQL exploration in Excel, star-schema data modeling & DAX in Power BI, and an executive presentation.

---

## 📌 Project Overview

This project analyzes operational, financial, customer, and inventory performance for a multi-store DVD rental business. Following a **MECE (Mutually Exclusive, Collectively Exhaustive)** framework across 15 core business questions, the workflow moves from raw relational tables to an interactive 5-page Power BI dashboard and stakeholder presentation.

### Key Objectives
- Evaluate monthly revenue trends, payment tiers, and rental volume across operating periods.
- Analyze catalog composition across 16 film categories, MPAA ratings, rental durations, and rental rates.
- Segment customers by lifetime spend and activity status to understand retention and return behavior.
- Compare store-level performance (Store 1 vs. Store 2) and staff transaction throughput.
- Map geographic demand across countries and cities alongside store inventory coverage and unstocked catalog gaps.

---

## 🗄️ Data Overview

The analysis uses the relational **Sakila** dataset spanning **16 interconnected tables** across transactions, catalog metadata, staff, stores, and geography:

| Domain | Tables | Key Scope & Metrics |
| :--- | :--- | :--- |
| **Transactions** | `rental`, `payment` | **16,044** rentals & payments totaling **$67,406.56** in revenue (Avg ticket: **$4.20**) |
| **Catalog & Stock** | `film`, `category`, `film_category`, `language`, `actor`, `film_actor`, `film_text`, `inventory` | **1,000** films (avg length **115.3 mins**, avg rate **$2.98**), **16** genres, **4,581** inventory copies covering **958** stocked titles |
| **Customers & Geography** | `customer`, `address`, `city`, `country` | **599** customers across **109** countries and **600** cities (Avg spend: **$112.53/customer**) |
| **Operations** | `store`, `staff` | **2** retail stores and **2** staff members managing rentals and payments |

### Data Modeling & Feature Engineering Highlights
- **Role-Playing Date Tables:** Created two active, independent date dimensions—`Date_of_Payment` (linked to `payment[Pay Date]`) and `Date_Revenue` (linked to `rental[Rent Date]`)—sorted chronologically via `YearMonthSort` to prevent date filter ambiguity.
- **Custom Segmentation Columns:**
  - `Payment Tier` (`payment`): Categorized transactions into **High ($5.00+)**, **Standard ($2.00–$4.99)**, and **Low (<$2.00)** since raw payment methods are not recorded.
  - `Customer Segment` (`customer`): Grouped customers by lifetime spend into **VIP ($150+)**, **Regular ($100–$149)**, and **Occasional (<$100)**.
- **Centralized `_Measures` Table:** Consolidated canonical DAX measures (`Total Revenue`, `Total Rentals`, `Total Payments`, `Avg Actual Rental Days`, `Staff Rentals` via `USERELATIONSHIP`, etc.) over a clean star-schema model.

## 📊 5-Page Power BI Dashboard Architecture

1. **Executive Summary:** High-level KPIs (`Total Revenue`, `Total Rentals`, `Avg Payment Amount`, `Avg Actual Rental Days`, `Unreturned Rentals`), monthly revenue line trend (`Date_of_Payment`), and monthly rental volume (`Date_Revenue`).
2. **Catalog, Genres & Rental Terms:** Genre demand and rental rate comparisons across all 16 categories, MPAA rating inventory breakdown, and allowed rental duration windows (`3–7` days).
3. **Customer Behavior & Retention:** Spend and rental frequency by `Customer Segment`, active vs. inactive customer distribution, and allowed vs. actual holding duration by genre.
4. **Revenue & Operations:** Store 1 vs. Store 2 combo comparison, staff transaction throughput and handling duration, and payment tier revenue share.
5. **Geography & Inventory:** Top countries and cities by revenue and customer count, geographic footprint map/scatter, and store-level stock vs. rental coverage (`958` stocked vs. `42` unstocked films).

---

## 💡 Key Analytical Takeaways

- **Clean Date Separation Eliminates Filter Conflicts:** Separating `Date_of_Payment` and `Date_Revenue` ensures payment revenue trends and rental counts evaluate accurately without cross-filtering distortion.
- **Core Revenue Drivers:** Revenue totals **$67.41K** across **16,044** transactions, anchored primarily by **Standard ($2.00–$4.99)** and **High ($5.00+)** payment tiers.
- **Catalog & Pricing Balance:** Popular genres like **Sports**, **Animation**, **Action**, and **Comedy** drive steady rental volume, while **Games**, **Travel**, and **Sci-Fi** command the highest average rental rates (`$3.22–$3.25`).
- **Inventory Optimization Opportunity:** Out of **1,000** catalog titles, **958** are actively stocked across **4,581** copies, leaving **42 unstocked films** for targeted catalog review.

---

## 🛠️ Tools & Technologies

- **SQL (PostgreSQL / pgAdmin):** Exploratory querying, joins, and aggregations
- **Microsoft Excel:** Pivot tables, EDA validation, and summary charts
- **Microsoft Power BI:** Star-schema data modeling, DAX measures, and 5-page interactive reporting
- **Microsoft PowerPoint & Word:** MECE framing, documentation, and executive presentation

---

## 📂 Repository Structure

```text
├── 1_MECE_Breakdown.docx          # Structured MECE analytical framework & 15 business questions
├── 2_EDA_SQL_Insights.xlsx        # SQL query outputs, pivot tables, and exploratory insights
├── 3_PowerBI_Insights.docx        # Power BI data model documentation, DAX measures & visual insights
├── 4_Dashboard.pbix               # Interactive 5-page Power BI dashboard
├── 5_Presentation.pptx            # 16-slide presentation
└── README.md                      # Project overview, data architecture, and key findings
