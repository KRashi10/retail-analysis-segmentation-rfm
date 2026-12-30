# 🛍️ Retail Data Analysis & Customer Segmentation (RFM)

An end-to-end exploratory data analysis (EDA) and behavioral customer segmentation project analyzing over 500,000 e-commerce transactions from a UK-based online retail business. This project explores sales anomalies, temporal seasonality, and product performance, and implements the **RFM (Recency, Frequency, Monetary)** framework to turn messy transactional data into actionable marketing strategies.

> **Project Reference:** Solution for the [roadmap.sh E-commerce Data Analysis Project](https://roadmap.sh/projects/ecommerce-data-analysis)

---

## 📌 Table of Contents
- [Project Overview](#-project-overview)
- [Dataset](#-dataset)
- [Key Business Insights](#-key-business-insights)
- [Customer Segments & Strategic Playbook](#-customer-segments--strategic-playbook)
- [Project Structure](#-project-structure)
- [How to Run](#-how-to-run)
- [Technologies Used](#-technologies-used)

---

## 📖 Project Overview

E-commerce businesses generate vast transaction logs, but raw records rarely show who their most valuable customers are or who is about to churn. This project tackles three key stages:

1. **Data Cleaning & Auditing:** Resolving cancelled orders, negative unit prices, missing customer IDs, and formatting inconsistencies.
2. **Exploratory Data Analysis (EDA):** Investigating revenue spikes, monthly seasonality (Q4 holiday surge), and high-volume vs. high-revenue product lines.
3. **RFM Segmentation:** Ranking buyers into quartiles across **Recency**, **Frequency**, and **Monetary Value** to classify them into distinct behavioral tiers (*Champions*, *Loyal Customers*, *Big Spenders*, and *At-Risk*).

---

## 📊 Dataset

- **Source:** [UCI Machine Learning Repository - Online Retail Dataset](https://archive.ics.uci.edu/dataset/352/online+retail)
- **Timeframe:** December 1, 2010 – December 9, 2011 (~1 year)
- **Scale:** 541,909 raw rows across 8 features (`InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`).

---

## 🔍 Key Business Insights

1. **The 80/20 Rule in Action (Value Inversion):**
   - **Champions** represent only **10.1%** of the customer base (383 accounts) but generate **41.8%** of total revenue (£383k+).
   - Combined, the top 3 tiers (**Champions**, **Loyal Customers**, and **Big Spenders**) account for **32.7% of customers** yet drive **83.6% of total revenue**.

2. **The Churn Threat (At-Risk Segment):**
   - **41.4%** of all registered customers (1,569 accounts) sit in the **At-Risk** tier, with an average recency of **~185 days**.
   - These buyers have demonstrated prior interest but are on the verge of permanent churn without targeted win-back campaigns.

3. **Seasonality & Product Concentration:**
   - Sales exhibit extreme Q4 seasonality with a major revenue surge in October and November ahead of the holiday season.
   - Volume drivers (e.g., novelty party items) do not always correlate with revenue drivers (e.g., premium home decor like cake stands and storage jars).

---

## 🎯 Customer Segments & Strategic Playbook

![Customer Count and Revenue Share by Segment](customer_count_revenue_segmentation.png)

| Segment | % Customers | % Revenue | Average Recency | Recommended Marketing Strategy |
| :--- | :---: | :---: | :---: | :--- |
| **Champions** | 10.1% | 41.8% | ~14 days | VIP loyalty tiers, early access to new collections, exclusive recognition (no heavy discounts). |
| **Loyal Customers** | 12.3% | 23.4% | ~35 days | Cross-selling complementary categories, value bundles, and referral reward programs. |
| **Big Spenders** | 10.3% | 18.4% | ~75 days | High-threshold incentives, bulk/wholesale offers, and premium shipping perks. |
| **At-Risk** | 41.4% | 9.3% | ~185 days | Automated 60/90/120-day win-back sequences, category-specific replenishment reminders, and targeted re-engagement offers. |
| **Others** | 25.9% | 7.1% | ~120 days | Low-cost automated email onboarding and seasonal promotional blasts. |

---

## 📁 Project Structure

```text
├── README.md                                              <- Project summary and instructions
├── requirements.txt                                       <- Python dependencies
├── CustCntandRevBySeg.png                                 <- Segment distribution chart
├── Retail_Data_Analysis_and_Customer_Segmentation.ipynb   <- Complete Colab notebook
└── data/                                                  <- (Optional) Sample datasets / exports
```

---

## 🚀 How to Run

### Option 1: Google Colab (Recommended)

1. Click the Retail_Data_Analysis_and_Customer_Segmentation.ipynb file in this repository.
   
2. Click the Open in Colab badge at the top of the notebook (or download and upload the .ipynb file to Google Colab).

3. Run all cells sequentially via Runtime > Run all. (Download the dataset from the link given in Dataset section, you will have to upload it when you run the first cell)

### Option 2: Run Locally

Run the following commands in your terminal (Command Prompt `cmd` or PowerShell on Windows, or Terminal on Mac/Linux)

1. **Download the project from GitHub to your computer**:

```
git clone https://github.com/KRashi10/retail-analysis-segmentation-rfm.git

```

2. **Move inside the newly downloaded project folder**:

```
cd retail-customer-segmentation-rfm

```

3. **Create an isolated virtual environment** (so project packages don't mess up your computer's global Python):

```
python -m venv venv

```

4. **Activate the virtual environment**:
  * On **Windows (** **cmd** **)**:

```
venv\Scripts\activate

```

* On **Windows (PowerShell)**:

```
.\venv\Scripts\Activate.ps1

```

* On **Mac / Linux**:

```
source venv/bin/activate

```

*(Once activated, you will see* *(venv)* *appear at the beginning of your terminal prompt line).*

5. **Install the required libraries** (`pandas`, `matplotlib`, `seaborn`, etc.) using your `requirements.txt`:

```
pip install -r requirements.txt

```

6. **Launch Jupyter Notebook**:

```
jupyter notebook

```

*(This automatically opens a tab in your web browser where you can open and run your* *.ipynb* *file locally).*

---

## 🧰 Technologies Used

* **Language**: Python 3.x
* **Libraries**: `pandas`, `numpy`, `matplotlib`, `seaborn`, `openpyxl`
* **Techniques**: Exploratory Data Analysis (EDA), Time-Series Decomposition, Feature Engineering, RFM Behavioral Segmentation
