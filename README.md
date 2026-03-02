# 📊 Outlier Detection Using Z-Score Method

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)
![Status](https://img.shields.io/badge/Status-Active-green.svg)

> A hands-on data science project for detecting outliers using the **Z-Score Method** on real-world datasets.

---

## 📁 Project Structure
```
Outlier-detection-Z-Score/
│
├── 2_outliers_z_score.ipynb          # Main tutorial notebook
├── 2_outliers_z_score_examp.ipynb    # Practice examples
├── bhp.csv                           # Boston Housing Prices dataset
├── heights.csv                       # Human heights dataset
└── zscore.png                        # Z-Score visualization
```

---

## 🧠 What is the Z-Score Method?

The **Z-Score** tells us how many standard deviations a data point is from the **mean**. It is one of the most popular statistical techniques for outlier detection.

> A data point is considered an **outlier** if its Z-Score is **greater than 3** or **less than -3**.

---

## 🔍 Z-Score Formula

$$Z = \frac{X - \mu}{\sigma}$$

| Symbol | Meaning |
|--------|---------|
| `X` | Individual data point |
| `μ` | Mean of the dataset |
| `σ` | Standard deviation |

### Threshold Rule:
| Z-Score | Classification |
|---------|---------------|
| `-3 < Z < 3` | ✅ Normal data point |
| `Z > 3` | ⚠️ Upper outlier |
| `Z < -3` | ⚠️ Lower outlier |

---

## 📦 Datasets

| File | Description |
|------|-------------|
| `bhp.csv` | Boston Housing Prices — detect price anomalies |
| `heights.csv` | Human height data — spot measurement errors |
| `zscore.png` | Visual diagram explaining the Z-Score concept |

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/Musawir456/Outlier-detection-Z-Score.git
cd Outlier-detection-Z-Score
```

### 2. Install Dependencies
```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

### 3. Launch Jupyter Notebook
```bash
jupyter notebook
```

Open **`2_outliers_z_score.ipynb`** and start learning! 🎯

---

## 📈 Z-Score Visualization

![Z-Score](zscore.png)

> The bell curve above shows how Z-Score works — data beyond ±3 standard deviations is flagged as an outlier.

---

## ✅ Learning Outcomes

After completing this project, you will be able to:

- [x] Understand the Z-Score formula and its intuition
- [x] Calculate Z-Scores using **NumPy** and **SciPy**
- [x] Detect outliers using the **±3 standard deviation** rule
- [x] Visualize the normal distribution and outlier regions
- [x] Apply Z-Score detection on real-world datasets

---

## 🆚 Z-Score vs IQR Method

| Feature | Z-Score | IQR / Percentile |
|---------|---------|-----------------|
| Assumes normal distribution | ✅ Yes | ❌ No |
| Works on small datasets | ❌ Less reliable | ✅ Better |
| Works on large datasets | ✅ Great | ✅ Great |
| Sensitive to extreme outliers | ⚠️ Yes | ✅ More robust |

---

## 👤 Author

**Musawir456**
🔗 [GitHub Profile](https://github.com/Musawir456)

---

---

⭐ *If you found this helpful, give the repo a star!*
