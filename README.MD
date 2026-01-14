
## 📊 Project Overview

This project simulates **30 days of hourly fuel sales data** and provides:

* Hourly fuel sales analysis (liters sold)
* Hourly revenue trends
* Transaction volume analysis
* Identification of **Top 5 peak demand hours**
* A comprehensive, publication-ready dashboard

The final output is a visually rich dashboard saved as an image.

---

## 🗂️ Project Structure

```
.
├── fuel_sales_analysis.py   # Main analysis & visualization script
├── generate_data.py         # Synthetic fuel sales data generator
├── fuel_sales_data.csv      # Generated dataset (created at runtime)
├── fuel_sales_analysis.png  # Output dashboard visualization
└── README.md                # Project documentation
```

---

## ⚙️ Requirements

Ensure you have **Python 3.8+** installed along with the following libraries:

```bash
pip install pandas numpy matplotlib
```

---

## 🚀 How to Run the Project

### 1️⃣ Generate Sample Data

Run the data generator to create 30 days of hourly fuel sales data:

```bash
python generate_data.py
```

This will:

* Create `fuel_sales_data.csv`
* Print summary statistics to the console

---