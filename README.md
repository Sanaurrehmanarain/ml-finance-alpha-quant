<div align="center">
  <a href="report.pdf">
    <img src="ml1.png" alt="banner" width="100%">
  </a>
  <p><em>Click the banner to view the full analysis report</em></p>
</div>

# 📈 Machine Learning in Finance: Alpha Quant Handbook

> **Team Alpha (Strategies Desk)**  
> *Navigating Modern Markets with Quantitative Precision*

## 🎯 Project Overview
Welcome to the Team Alpha Strategies Desk. In an era where financial markets are increasingly driven by algorithmic trading and high-frequency data, traditional fundamental analysis often struggles to capture the speed and complexity of market regimes. 

Our mandate is clear: to leverage cutting-edge machine learning (ML) methodologies to identify robust trading strategies and market structures for investment managers. This repository contains the analysis of four distinct ML categories applied to real-world financial data (SPY, VIX, and Sector ETFs from 2015-2023), moving beyond theoretical accuracy to actionable **"Marketing Alpha"**.

---

## 🧠 Methodologies & Key Findings

### 1️⃣ Regularization (Lasso, Ridge, Elastic Net)
Used to predict asset returns, handle multicollinearity, and perform feature selection by shrinking coefficients.
* **Key Finding:** Lasso (L1 penalty) aggressively reduced coefficients of noisy technical indicators to exactly zero, highlighting the noise in standard metrics. 
* **Tuning:** Optimal Alpha found at 0.01 via GridSearchCV, acting as a strict gatekeeper for weak signals.

### 2️⃣ Clustering (K-Means, Hierarchical)
Unsupervised learning grouped 9 Sector ETFs based on Risk/Return profiles to ensure structural diversification.
* **Key Finding:** Using the Elbow Method, we determined `k=3` is the optimal mathematical sweet spot. Energy (XLE) and Tech (XLK) form completely distinct clusters from the broader market (Financials, Utilities, Staples). True diversification requires picking assets from different clusters.

### 3️⃣ Dimensionality Reduction (PCA)
Extracted principal components from sector returns to reduce dimensionality while preserving maximum information.
* **Key Finding:** PC1 (The "Market Factor") explains **71.43%** of total variance. All 9 sectors had positive loadings, proving that a rising tide lifts all boats. Focusing on the top 3 components filters out market noise.

### 4️⃣ Classification Trees
A supervised learning algorithm mimicking human decision-making to predict market direction (Up/Down).
* **Key Finding:** The model revealed that Volatility (`VIX_Change`) is the #1 predictor of market regimes (61.9% feature importance), vastly outweighing simple price trends (10.8%). 
* **Tuning:** Max depth limited to 3 to prevent overfitting (which dropped out-of-sample accuracy significantly when deeper).

---

## 💼 Marketing Alpha: The Strategic Edge

To the Chief Investment Officer, our analysis suggests that the true "Alpha" in Machine Learning lies in characterizing the present with superior clarity:
1. **Regime Management:** Instead of chasing daily price ticks, we use classification trees to detect "Volatility Regimes", automating risk control when fear increases.
2. **Structural Diversification:** K-Means clustering prevents "fake diversification". We allocate capital to mathematically distinct sources of risk (e.g., pairing XLK with XLE).
3. **Signal Purification:** Utilizing PCA to strip out the "Market Factor", we can hedge broad market exposure and focus alpha strategies on specific idiosyncratic sector rotations.

---

## 📂 Repository Structure

* `Final_Project_Notebook.ipynb`: Single executable file with all computations.
* `Report_Team_Alpha.pdf`: Professional marketing handbook and technical report.
* `README.md`: Project description and findings.
* `requirements.txt`: Python dependency list for reproducing the environment.
* `images/`: Generated plots (Elbow method, Dendrograms, Biplots, Decision Trees).

---

## 💡 Conclusion
Machine Learning is not a crystal ball; it is a microscope. Our analysis underscores that ML is a powerful lens for risk management and regime detection. By integrating Supervised and Unsupervised learning tools, Team Alpha successfully transitions the desk from reactive stock-picking to proactive, data-driven regime management.

---

## Citation

If you use this project in academic research, publications, educational
materials, or derivative works, please cite the project.

This repository includes a `CITATION.cff` file, so GitHub provides a
**"Cite this repository"** button in the repository sidebar. You can use it
to obtain citations in BibTeX, APA, and other supported formats.

**Suggested citation:**

Arain, S. U. R. (2026). ml-finance-alpha-quant (Version 1.0) [Software].
<https://github.com/sanaurrehmanarain/ml-finance-alpha-quant>

**Author:** Sana Ur Rehman Arain

**Profession:** Data Scientist

**GitHub:** <https://github.com/sanaurrehmanarain>

**Contact:** <sana.arain.work@gmail.com>

If you build upon this work, attribution is appreciated and helps others
discover the original project.

> **Note:** The MIT License requires that the original copyright
> notice be retained in copies of the Software.

---

## License

This project is licensed under the MIT License. See the
[LICENSE](LICENSE) file for details.
