# 📊 Implementasi Business Intelligence pada Dataset Brazilian E-Commerce Menggunakan Data Warehouse dan Tableau

```
KELOMPOK 16 - SISTEM INFORMASI C 2024

Zyrus Alfredo Randan Malinggato (2409116120)
Indah Maramin Al Inayah (2409116086)
Tsabitah Kawiswara (2409116099)
Luthfi Daffa Purbaya (2409116102)
```

## 📌 Deskripsi Project

Project ini merupakan implementasi Business Intelligence menggunakan dataset **Brazilian E-Commerce Public Dataset by Olist** dari Kaggle.

Pada project ini dilakukan proses:
- ETL (Extract, Transform, Load)
- Data Cleaning
- Data Transformation
- Pembangunan Data Warehouse menggunakan pendekatan Star Schema
- Visualisasi Dashboard menggunakan Tableau

Tujuan project adalah untuk menghasilkan insight bisnis berdasarkan data transaksi e-commerce seperti:
- tren penjualan,
- kategori produk terlaris,
- metode pembayaran customer,
- dan analisis transaksi lainnya.

---

# 🗂 Dataset

Dataset yang digunakan:
- **Brazilian E-Commerce Public Dataset by Olist**
- Sumber:
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

Dataset terdiri dari beberapa tabel seperti:
- orders
- order_items
- customers
- products
- sellers
- payments
- reviews

---

# 🛠 Tools dan Teknologi

| Tools | Fungsi |
|---|---|
| Google Colab | ETL Process |
| Python | Data Processing |
| Pandas | Data Cleaning & Transformation |
| Tableau Public | Dashboard Visualization |
| Kaggle | Dataset Source |

---

# 🔄 ETL Process

Tahapan ETL pada project ini meliputi:

## 1. Extract
Membaca dataset CSV menggunakan Pandas pada Google Colab.

## 2. Transform
Melakukan:
- data cleaning
- handling missing value
- data integration
- feature engineering
- payment aggregation

## 3. Load
Menyusun data warehouse menggunakan:
- Fact Table
- Dimension Table

---

# 🏗 Data Warehouse Design

Project ini menggunakan pendekatan **Star Schema**.

## Fact Table
- fact_sales

## Dimension Table
- dim_customer
- dim_product
- dim_seller
- dim_time

---

# 📈 Dashboard Visualization

Dashboard dibuat menggunakan Tableau Public dan menampilkan beberapa visualisasi seperti:

- KPI Total Sales
- Monthly Sales Trend
- Top Product Categories
- Payment Method Analysis

---

# 📊 Business Insight

Beberapa insight yang diperoleh dari project ini:

- Penjualan mengalami fluktuasi setiap bulan
- Kategori produk health_beauty memiliki penjualan tertinggi
- Metode pembayaran credit_card menjadi yang paling dominan
- Dashboard membantu proses analisis data menjadi lebih efektif

---

# 📁 Struktur Repository

```bash
📦 business-intelligence-ecommerce
 ┣ 📂 dataset
 ┣ 📂 notebook
 ┣ 📂 dashboard
 ┣ 📂 images
 ┣ 📜 README.md
 ┣ 📜 fact_sales.csv
 ┣ 📜 dim_customer.csv
 ┣ 📜 dim_product.csv
 ┣ 📜 dim_seller.csv
 ┗ 📜 dim_time.csv
```

---

# 🚀 Cara Menjalankan Project

1. Download dataset dari Kaggle
2. Upload dataset ke Google Colab
3. Jalankan notebook ETL
4. Export data warehouse ke CSV
5. Import CSV ke Tableau
6. Bangun dashboard visualisasi

---

# 👨‍💻 Author

Project ini dibuat untuk memenuhi tugas mata kuliah **Business Intelligence**.

---

# 📌 Dashboard Preview

<img width="1695" height="928" alt="Dashboard" src="https://github.com/user-attachments/assets/3cc64511-f95b-4515-b68c-c26754130099" />


---

# 📄 License

Project ini dibuat untuk kebutuhan pembelajaran dan akademik.
