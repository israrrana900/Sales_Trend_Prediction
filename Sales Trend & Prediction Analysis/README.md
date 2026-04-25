# 📊 Sales Trend & Prediction Analysis

A **data science project** that analyzes retail sales data, identifies trends, and predicts future revenue using **Linear Regression** and **interactive Plotly dashboards**. Built with Python in Google Colab.

---

## 🌐 Live Preview on GitHub

> After uploading to GitHub, your project will be accessible at:
> `https://github.com/<your-github-username>/<repository-name>`

---

## ✨ Project Highlights

- 🧹 **Data Cleaning** — handles missing values, duplicates, outliers (IQR method)
- 📈 **EDA** — monthly revenue trends, top products, revenue distribution
- 🤖 **ML Prediction** — Linear Regression to forecast next month's revenue
- 📊 **Interactive Charts** — Plotly dashboards (line, pie, bar charts)
- 📄 **Professional PDF Report** — 12-page detailed analysis report
- 💰 **Predicted Revenue (Next Month):** $348,940.17

---

## 📁 Project Structure

```
Sales Trend & Prediction Analysis/
│
├── Sale Trend & Pridicyion Analysis.ipynb   # Main Jupyter Notebook (Google Colab)
├── sales_dataset_with_missing.csv           # Dataset (500+ rows)
├── Final_Sales_Report_Cleaned.pdf           # Full project report (12 pages)
└── README.md                                # This guide
```

---

## 📂 Dataset Overview

| Field | Description |
|---|---|
| Date | Transaction date |
| Product | Product name (e.g., Charger, Laptop) |
| Units Sold | Number of units sold |
| Unit Price | Price per unit ($) |
| Revenue | Units Sold × Unit Price |

- **Total Records:** 500+ rows
- **Format:** CSV

---

## 🔬 Analysis Steps

1. **Data Cleaning** — fill missing values (median), remove duplicates, handle outliers
2. **Feature Engineering** — extract Month-Year, calculate Revenue
3. **EDA** — visualize monthly trends, product performance, revenue distribution
4. **Regression Model** — fit LinearRegression on monthly revenue
5. **Prediction** — forecast next month's revenue
6. **Interactive Dashboard** — Plotly charts for management reporting

---

## 📊 Key Results

| Metric | Value |
|---|---|
| Top Product by Revenue | Charger |
| Top Product by Units Sold | Charger |
| Average Monthly Revenue | $336,485.39 |
| Revenue Trend | Increasing ↑ |
| Predicted Next Month Revenue | **$348,940.17** |

---

## 🚀 How to Upload to GitHub (Step-by-Step)

### ✅ STEP 1 — Create a GitHub Account
1. Go to [https://github.com](https://github.com)
2. Click **Sign Up** → create your free account
3. Verify your email address

---

### ✅ STEP 2 — Create a New Repository
1. After login, click the **"+"** icon (top-right) → **New repository**
2. Fill in the details:
   - **Repository name:** `sales-trend-prediction-analysis`
   - **Description:** `Sales Trend & Prediction Analysis using Python, Regression & Plotly`
   - **Visibility:** ✅ **Public**
   - Leave checkboxes unchecked
3. Click **"Create repository"**

---

### ✅ STEP 3 — Upload Your Files

#### Method A — Drag & Drop (Easiest for Beginners)
1. On your repository page → click **"uploading an existing file"**
2. Drag and drop ALL these files:
   - `Sale Trend & Pridicyion Analysis.ipynb`
   - `sales_dataset_with_missing.csv`
   - `Final_Sales_Report_Cleaned.pdf`
   - `README.md`
3. Scroll down → Write commit message: `Initial project upload`
4. Click **"Commit changes"** ✅

#### Method B — GitHub Desktop (Recommended)
1. Download [GitHub Desktop](https://desktop.github.com/)
2. Sign in with your GitHub account
3. Go to **File → Clone Repository** → choose your new repo
4. Copy all project files into the cloned folder
5. GitHub Desktop will detect the changes
6. Write commit message → Click **"Commit to main"** → **"Push origin"** ✅

---

### ✅ STEP 4 — Add a Notebook Viewer Badge (Optional but Professional)
To make your `.ipynb` file viewable online, add this badge to your README:

```
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/<your-username>/<repo-name>/blob/main/Sale%20Trend%20%26%20Pridicyion%20Analysis.ipynb)
```

Replace `<your-username>` and `<repo-name>` with your actual values.

---

### ✅ STEP 5 — Enable GitHub Pages (Optional — to show README as website)
1. Go to your repository → **Settings** tab
2. Left sidebar → **Pages**
3. Under **Branch** → Select `main` → `/ (root)` → **Save**
4. Wait 1–2 minutes → your README will be live as a webpage!

---

## ▶️ How to Run the Notebook

### Option A — Google Colab (Recommended, no install needed)
1. Go to [https://colab.research.google.com](https://colab.research.google.com)
2. Click **File → Open Notebook → GitHub**
3. Paste your GitHub repo URL → Select the `.ipynb` file
4. When the notebook runs, it will ask you to upload a CSV file
5. Upload `sales_dataset_with_missing.csv` when prompted
6. Run all cells → Charts and predictions will appear ✅

### Option B — Jupyter Notebook (Local)
```bash
# Install required libraries
pip install pandas numpy matplotlib seaborn scikit-learn plotly

# Run Jupyter
jupyter notebook "Sale Trend & Pridicyion Analysis.ipynb"
```
> ⚠️ Note: Remove the `from google.colab import files` line if running locally.
> Replace the file upload section with: `df = pd.read_csv('sales_dataset_with_missing.csv')`

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Core programming language |
| Pandas | Data manipulation & cleaning |
| NumPy | Numerical computations |
| Matplotlib | Static charts & visualizations |
| Seaborn | Statistical visualizations |
| Scikit-learn | Linear Regression model |
| Plotly Express | Interactive dashboards |
| Google Colab | Cloud notebook environment |

---

## 📋 Requirements

```
pandas
numpy
matplotlib
seaborn
scikit-learn
plotly
```

---

## 📞 Contact

**Rana Israr**
- 📧 Email: israrrana900@gmail.com
- 💼 Role: Data Scientist & AI Engineer
- 🏢 Organization: CodexCrafters

---

## 📄 License

This project is open source and free to use for personal and educational purposes.

---

> Made with ❤️ and 🐍 Python by Rana Israr
