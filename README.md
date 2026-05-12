# 🛒 Amazon Pricing Intelligence Tool

A market intelligence tool that scrapes Amazon product data, analyzes pricing, and helps new brands enter the market with data-driven pricing strategy.

---

## 💡 Problem It Solves

When a new brand wants to enter a market, they need to answer:
- What is the right price for my product?
- Who are my strongest competitors?
- Which price segment should I target?

This tool answers all three questions automatically.

---

## ⚙️ How It Works

1. **Scrapes Amazon** for a given product keyword (via BeautifulSoup + SerpAPI)
2. **Collects** product title, price, rating, review count, and Best Seller status
3. **Calculates** three types of price centroids:
   - Simple centroid (mean price)
   - **Weighted centroid** (price weighted by review count) ← recommended for pricing
   - Trimmed centroid (outliers removed)
4. **Segments** products into Budget / Mid-Range / Premium
5. **Identifies** top 5 competitors by review count
6. **Visualizes** the data in 3 ways

---

## 📊 Visualizations

| Chart | Description |
|---|---|
| 3D Scatter Plot | Price × Rating × Reviews — colored by segment + centroid marker |
| Heatmap | Product count per price segment per data source |
| Network Graph | Product relationship map across data sources |

---

## 🚀 Getting Started

### 1. Install dependencies
```bash
pip install requests beautifulsoup4 google-search-results pandas numpy matplotlib seaborn networkx ipywidgets
```

### 2. Add your SerpAPI key
Open the notebook and replace:
```python
SERPAPI_KEY = "YOUR_SERPAPI_KEY_HERE"
```

### 3. Run the notebook
```bash
jupyter notebook amazon_pricing_intel.ipynb
```

### 4. Use the GUI
- Enter a product keyword (e.g. `running shoes`)
- Select data sources
- Click **Scrape**
- Choose a chart and click **Show Chart**

---

## 🗂️ Project Structure

```
amazon-pricing-intelligence/
│
├── amazon_pricing_intel.ipynb   # Main notebook
└── README.md                    # This file
```

---

## 🛠️ Tech Stack

- `requests` + `BeautifulSoup4` — Web scraping
- `SerpAPI` — Amazon product API
- `pandas` + `numpy` — Data processing
- `matplotlib` + `seaborn` — Visualization
- `networkx` — Graph analysis
- `ipywidgets` — Interactive GUI

---

## 📌 Example Output

```
=============================================
  Products loaded     : 47
  Simple centroid     : $34.20
  Weighted centroid   : $29.85  ← use this for pricing
  Trimmed centroid    : $31.10  (outliers removed)
  Price range         : $8.99 – $129.99
=============================================

  🏆 Top 5 Competitors (by review count):
  Nike Revolution 6   $54.99   4.6   28500   False
  Adidas Runfalcon    $44.99   4.5   21300   True
  ...
=============================================
```

---

## 👤 Author

**Omar Motaz** — [@omarmutazz](https://github.com/omarmutazz)  
Student at Zewail City of Science and Technology  
Faculty of Computers and Information
