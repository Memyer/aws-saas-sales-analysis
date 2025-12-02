# 📊 AWS SaaS Sales Analysis

> **Analisis mendalam data penjualan SaaS untuk mengidentifikasi penyebab kerugian dan strategi peningkatan profitabilitas**

[![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green.svg)](https://pandas.pydata.org/)

---

## 🎯 Business Problem

AWS sebagai perusahaan SaaS menghadapi paradox profitabilitas: **beberapa transaksi dengan volume penjualan tinggi justru menghasilkan profit negatif**. 

### Pertanyaan Bisnis Utama:
> *"Region, produk, atau pelanggan mana yang mengalami profit negatif meskipun volume penjualan tinggi — dan apa penyebab utamanya?"*

### Tujuan Analisis:
- 🔍 Identifikasi region, produk, dan customer dengan profit negatif
- 📉 Analisis korelasi antara discount dan profitabilitas
- 💡 Memberikan rekomendasi actionable untuk meningkatkan profit margin

---

## 🔑 Key Findings

### 1. **Skala Masalah Profitabilitas**
- 📊 **18.72%** dari total transaksi mengalami kerugian (1,870 dari 9,994 transaksi)
- 🌏 Region **APJ** memiliki profit margin terendah hanya **2.77%** (vs AMER & EMEA ~14-15%)
- 🛍️ **Marketing Suite** adalah satu-satunya produk dengan total profit negatif: **-$3,472**

### 2. **Root Cause: Excessive Discount** ⚠️
| Profit Status | Rata-rata Discount |
|--------------|-------------------|
| Transaksi Rugi | **48.1%** 🔴 |
| Transaksi Untung | **8.1%** 🟢 |

**Insight Kritis:** 
- Perbedaan **6x lipat** dalam discount strategy
- Discount >30% hampir selalu menghasilkan kerugian
- Discount tidak meningkatkan sales secara signifikan (korelasi -0.03)

### 3. **High Sales, Negative Profit Paradox**
- 💰 **584 transaksi** high-value (top 25% sales) justru rugi
- 🌍 **EMEA**: 240 transaksi rugi → loss **-$57K**
- 📦 **ContactMatcher**: kerugian terbesar **-$58K** (avg discount 42.9%)

### 4. **Korelasi Variabel Kunci**
```
Sales vs Profit:    +0.48  (positif sedang)
Discount vs Profit: -0.22  (negatif - masalah!)
Discount vs Sales:  -0.03  (hampir tidak berpengaruh)
```

---

## 💡 Rekomendasi Bisnis

### 🎯 **Immediate Actions**

1. **Revisi Kebijakan Discount**
   - ✅ Batasi discount maksimal **20-25%** untuk produk margin tipis
   - ✅ Approval berlapis untuk discount >30%
   - ✅ Hapus opsi discount >50%

2. **Regional Strategy - Fokus APJ**
   - 🔄 Review pricing strategy untuk market APJ
   - 📊 Analisis kompetitor dan willingness to pay
   - 🎯 Target profit margin minimal 10%

3. **Product Pricing Review**
   - 🔍 Re-evaluasi pricing: Marketing Suite, ContactMatcher, Big Ol Database
   - 💰 Analisis cost structure vs selling price
   - 🚫 Consider discontinuing atau repositioning produk unprofitable

4. **Customer Profitability Management**
   - 📋 Identifikasi dan segment customer berdasarkan profitability
   - 🤝 Renegosiasi terms dengan unprofitable large customers
   - 🎯 Fokus resources pada high-value profitable customers

### 📈 **Expected Impact**
- Reduce loss transactions dari 18.72% → **<10%**
- Increase overall profit margin by **3-5%**
- Improve APJ region profitability by **5-8%**

---

## 📁 Project Structure

```
📂 Capstone/
│
├── 📓 Analysis-aws.ipynb          # Main analysis notebook (lengkap dengan visualisasi)
├── 📊 SaaS-Sales.csv              # Dataset (9,994 transaksi)
├── 📖 README.md                   # Project documentation
│
└── 📂 (Supporting Files - Optional)
    ├── generate_visualizations.py
    ├── create_presentation.py
    └── presentation_images/
```

---

## 🚀 Getting Started

### Prerequisites
```bash
Python 3.7+
Jupyter Notebook / JupyterLab
```

### Installation

1. **Clone repository:**
```bash
git clone https://github.com/yourusername/aws-saas-sales-analysis.git
cd aws-saas-sales-analysis
```

2. **Install dependencies:**
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

Atau dengan requirements:
```bash
pip install -r requirements.txt
```

3. **Launch Jupyter Notebook:**
```bash
jupyter notebook Analysis-aws.ipynb
```

---

## 📊 Dataset Overview

| Column | Description |
|--------|-------------|
| `Order ID` | Unique transaction identifier |
| `Order Date` | Transaction date |
| `Customer` | Customer name |
| `Segment` | Customer segment (Enterprise, SMB, Strategic) |
| `Region` | Geographic region (AMER, EMEA, APJ) |
| `Industry` | Customer industry |
| `Product` | Product name |
| `Sales` | Revenue amount |
| `Quantity` | Units sold |
| `Discount` | Discount percentage (0-1) |
| `Profit` | Profit amount |

**Total Records:** 9,994 transactions  
**Date Range:** Sales data across multiple periods  
**Geographic Coverage:** Global (3 regions)

---

## 🔬 Analysis Methodology

### 1️⃣ **Data Understanding**
- Load dan eksplorasi struktur dataset
- Validasi tipe data dan missing values

### 2️⃣ **Data Cleaning & Quality Check**
- Cek missing values, duplicates, anomalies
- **Hasil:** Data 100% clean, tidak perlu preprocessing

### 3️⃣ **Exploratory Data Analysis (EDA)**
- Distribusi kategorikal (Region, Segment, Industry, Product)
- Distribusi numerik (Sales, Profit, Discount)
- Correlation heatmap antar variabel

### 4️⃣ **Profitability Analysis**
- ✅ Region-based loss analysis
- ✅ Product-level profitability
- ✅ Customer segmentation by profit
- ✅ Discount impact analysis

### 5️⃣ **Root Cause Analysis**
- 🔎 Identify loss drivers (discount as primary cause)
- 🎯 High sales + negative profit breakdown
- 📊 Discount threshold analysis

---

## 📈 Key Visualizations

Notebook includes:
- 📊 Regional sales & profit comparison bar charts
- 🎨 Correlation heatmap (Sales, Profit, Discount, Quantity)
- 📉 Discount vs Profit scatter plot
- 📦 Product profitability analysis (horizontal bar charts)
- 👥 Customer profitability distribution
- 🎯 High sales negative profit breakdown by region/product

---

## 🛠️ Technologies Used

| Technology | Purpose |
|-----------|---------|
| ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) | Programming language |
| ![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white) | Data manipulation |
| ![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white) | Numerical computing |
| ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?logo=python&logoColor=white) | Data visualization |
| ![Seaborn](https://img.shields.io/badge/Seaborn-3776AB?logo=python&logoColor=white) | Statistical visualization |
| ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white) | Interactive analysis |

---

## 📚 Project Context

**Program:** Data Science Bootcamp - Capstone Project Module 2  
**Focus:** Business Intelligence & Analytics  
**Domain:** SaaS Sales & Profitability Analysis

---

## 👤 Author

**[Your Name]**  
Data Science Student | Capstone Project 2024

📧 Email: your.email@example.com  
🔗 LinkedIn: [Your LinkedIn Profile]  
💼 Portfolio: [Your Portfolio Website]

---

## 📝 License

This project is created for educational purposes as part of a Data Science bootcamp capstone project.  
Dataset is synthetic/sample data provided for learning purposes.

---

## 🙏 Acknowledgments

- 🎓 Bootcamp instructors and mentors
- 📊 Dataset providers
- 🤝 Peer reviewers and collaborators
- 💡 Inspired by real-world SaaS business challenges

---

## 📞 Contact & Feedback

Questions or feedback? Feel free to:
- 🐛 Open an issue
- 💬 Start a discussion
- 📧 Email directly

---

<div align="center">

**⭐ If you found this analysis helpful, please give it a star! ⭐**

Made with ❤️ and lots of ☕ for Data Science

</div>
