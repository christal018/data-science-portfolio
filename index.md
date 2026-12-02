# 👋 Hi, I'm Sihan Gao (高思涵)

**Master's student in Precision Medicine** at the **University of Macau**,
with a BSc in Biomedical Science. I am passionate about turning biomedical and
real-world data into clear, reproducible insights using Python.

## 🔧 Technical Skills

- **Programming:** Python, Git/GitHub
- **Data analysis:** pandas, NumPy
- **Visualization:** matplotlib, seaborn
- **Machine learning:** scikit-learn (regression, classification, model evaluation)
- **Bioinformatics / omics:** single-cell RNA-seq analysis with Scanpy (RNA velocity)

## 🚀 Project Showcase

### California Housing Price Prediction

**Research question:** Can we predict a district's median house value from
features such as income, house age, rooms, and population? Which features drive
house prices most strongly?

**Approach:** Exploratory analysis + regression modelling (Linear Regression vs.
Random Forest) on the public California Housing dataset (20,640 districts,
BSD-3-Clause license).

**Key finding:** Median income is the strongest predictor, and Random Forest
outperforms Linear Regression (test R² = **0.806** vs **0.576**).

**Limitation:** The dataset comes from the 1990 U.S. census, so the learned
relationships may not reflect today's housing market, and it lacks contextual
features such as schools, crime, or neighbourhood amenities.

![Random Forest predictions](fig_actual_vs_predicted.png)

*Random Forest actual-vs-predicted plot. Points cluster along the perfect
prediction line, confirming a strong fit, though high-value districts show more
scatter.*

🔗 **[View the project repository →](https://github.com/christal018/data-science-project)**

**Project status:** ✅ Completed
