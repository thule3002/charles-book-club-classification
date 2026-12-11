<div align="center">

# 📚 Charles Book Club: Who Will Buy?

### ✨ Predicting which members will buy *The Art History of Florence*, and why accuracy isn't enough.

![Python](https://img.shields.io/badge/Python-B9D9EB?style=for-the-badge&logo=python&logoColor=243B53)
![scikit-learn](https://img.shields.io/badge/scikit--learn-E8DDF5?style=for-the-badge&logo=scikitlearn&logoColor=333333)
![Classification](https://img.shields.io/badge/Classification-F9E6AC?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-FADADD?style=for-the-badge&logo=jupyter&logoColor=333333)

**Gonzaga University · Team project**

[📊 See the results](#-a-look-at-the-results) · [📓 Notebook](Charles_Book_Club_Classification.ipynb) · [🎤 Slides](Charles-Book-Club-Presentation.pptx) · [📂 Data](data/) · [🌐 Case study](https://vuanhthule.com/project-charles-book-club.html)

</div>

---

## 🌷 A little about this project

The Charles Book Club sells specialty books by direct mail. It wanted to promote ***The Art History of Florence*** to the right members, because mailing everyone wastes money when only about **1 in 12** buys.

Our team built **logistic regression, decision tree, and neural network** classifiers with `Florence` (1 = bought) as the outcome. We ran each technique on two predictor sets, tuned their parameters, and kept records of which settings worked best.

## ✨ Project at a glance

| 👥 Members | 📖 Bought Florence | 🧪 Models compared | 🎯 Best hit rate |
| :---: | :---: | :---: | :---: |
| **4,000** | **338 (8.45%)** | **6** | **45.5%** |

| Predictor set | Variables |
| --- | --- |
| **(a) Best subset** | `R`, `F`, `M`, `FirstPurch`, `Related Purchase`, `ArtBks`, `GeogBks`, `ItalCook`, `ItalAtlas`, `ItalArt` |
| **(b) RFM only** | `R` (recency), `F` (frequency), `M` (monetary) |

## 📊 A look at the results

<div align="center">

<img src="assets/cbc-models.svg" alt="Six models compared: the best-subset decision tree caught 5 of 135 buyers, the best-subset neural network 3, and the other four none, all near 91 percent accuracy" width="750">

*Buyers caught by each model on 1,600 validation customers.*

</div>

| Technique | Predictor set | Accuracy | Buyers caught | Precision | Recall |
| --- | --- | :---: | :---: | :---: | :---: |
| 🌳 **Decision tree** | **Best subset** | 91.5% | **5 / 135** | **45.5%** | 3.7% |
| 🌳 Decision tree | RFM only | 91.4% | 0 / 135 | – | 0% |
| 🧠 Neural network | Best subset | 90.9% | 3 / 135 | 18.8% | 2.2% |
| 🧠 Neural network | RFM only | 91.6% | 0 / 135 | – | 0% |
| 📈 Logistic regression | Best subset | 91.6% | 0 / 135 | – | 0% |
| 📈 Logistic regression | RFM only | 91.6% | 0 / 135 | – | 0% |

### 💡 What the results tell us
- **The accuracy trap:** only 8.45% of members bought, so a model that says "no" to everyone is already **91.6% accurate**. Four of our six models did exactly that.
- **Best model: decision tree with the best subset** (Gini, 10 leaves). It caught 5 buyers, and **45.5%** of the members it flagged really bought, about **5× the base rate**.
- **Category history beats RFM alone.** No RFM-only model found a single buyer.

<div align="center">

<img src="assets/cbc-signals.svg" alt="Florence purchase rates are higher for members who bought art books, bought recently, bought often, or bought related titles" width="750">

*Purchase rates for the groups our models leaned on (all 4,000 members).*

</div>

| Logistic regression (best subset) | Coefficient | Meaning |
| --- | :---: | --- |
| `F` frequency | **+0.21** | More past purchases → more likely to buy |
| `ArtBks` | **+0.19** | Bought art books before |
| `Related Purchase` | +0.12 | Bought related titles |
| `ItalArt` | +0.10 | Bought Italian art books |
| `R` recency | **−0.15** | The longer since the last purchase, the less likely |

<sub>Standardized coefficients. ROC AUC: 0.64 with the best subset, 0.61 with RFM only.</sub>

### 🎯 What the club should do

| Action | Why |
| --- | --- |
| ✉️ **Stop mass mailing** | Score members and mail only the most likely buyers to cut postage costs |
| 🎨 **Prioritize related-category buyers** | Art, Italian, and related-title buyers are the best prospects |
| 🎚️ **Lower the cutoff** | A 0.5 probability cutoff is too strict for an 8% response rate |
| 🔁 **Reuse the workflow for each title** | Pick the categories that match each new book and retrain after every campaign |

## 🪄 How it works

| Step | What happens |
| --- | --- |
| 🧹 **Prepare** | Check 4,000 rows × 24 columns (no missing values), drop ID columns, choose two predictor sets |
| ✂️ **Partition** | 60% training / 40% validation, stratified, `random_state = 1` |
| 📈 **Logistic regression** | `StandardScaler`, then compare solvers (liblinear, lbfgs, saga) and `C` |
| 🌳 **Decision tree** | Compare Gini vs. entropy and `max_leaf_nodes` from 5 to 30 |
| 🧠 **Neural network** | `MinMaxScaler`, then test 18 combinations of hidden layers and activations |
| ⚖️ **Compare** | Judge models on buyers caught, precision, and recall, not just accuracy |

## 📁 Explore the materials

| File | What's inside |
| --- | --- |
| [📓 Notebook](Charles_Book_Club_Classification.ipynb) | Data prep, tuning loops, all six models, confusion matrices, ROC curves, and discussion |
| [🎤 Slides](Charles-Book-Club-Presentation.pptx) | Our final presentation |
| [📂 Book club data](data/CharlesBookClub.csv) | 4,000 members and 24 columns |
| [📋 Model results](data/model_results.csv) | Parameters and validation metrics for each model |
| [🖼️ Charts](assets/) | The two charts above |

## 🌱 What I learned

This case changed how I read model results. Accuracy looked great for every model, but precision and recall on the buyer class told the real story. I also learned to keep careful records while tuning so we could defend the settings we chose.

## 🔍 A note on limitations

With so few buyers, every model leaned toward predicting "no." Balancing the classes (for example `class_weight='balanced'`) or lowering the probability cutoff would surface more buyers, at the cost of mailing more non-buyers. Results also depend on one 60/40 split, and the model should be retrained as buying patterns change.

---

<div align="center">

**Built with curiosity, scikit-learn, and a love for books. 💗**

*Team project · Gonzaga University*

[Personal Finance Health Checker](https://github.com/thule3002/personal-finance-health-checker) · [Spokane Housing Market Analysis](https://github.com/thule3002/spokane-housing-market-analysis) · [Enigma 2.0 Portfolio](https://github.com/thule3002/enigma-portfolio-optimization) · [Costco WACC](https://github.com/thule3002/costco-wacc-analysis) · [Coffee Shop Customer Analysis](https://github.com/thule3002/coffee-shop-customer-analysis) · [Back to my GitHub](https://github.com/thule3002)

</div>
