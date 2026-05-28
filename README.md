# **A/B Test: Improved Recommendation System**

This project focuses on the rigorous statistical analysis of an A/B test conducted in an international e-commerce store during December 2020 - January 2021. The main objective is to evaluate whether an improved personalized recommendation system increases the conversion rate in the purchase funnel (product_page → product_card → purchase) for new users from the European Union, determining if the improvement is statistically significant and practically relevant to justify its global implementation.

**Objective**

The project is structured into the following main phases:

1. **Project Introduction:** Context, motivation, and experimental design.
2. **Initialization and Data Loading:** Import of libraries and loading of datasets.
3. **Data Preprocessing and Cleaning:** Preparation and validation of data.
4. **Exploratory Data Analysis (EDA):** Exploration of distributions and balance validation.
5. **Construction of the Conversion Funnel:** Definition and calculation of rates by stage.
6. **Statistical A/B Evaluation:** Z-tests of proportions and significance analysis.
7. **Final Project Conclusions:** Synthesis of findings.
8. **General Analysis Conclusion:** Reflection and recommendations.

**🛠️ Technologies Used**

* **Python:** Main language for data analysis.
* **Pandas:** For data manipulation, cleaning, and aggregation.
* **NumPy:** For numerical operations and array handling.
* **Matplotlib and Seaborn:** For data visualization, including funnel charts, temporal distributions, and A/B comparisons.
* **SciPy:** For performing statistical tests (Z-test of proportions).
* **Jupyter Notebook:** Interactive environment for analysis development.

**Key Steps**

1. **Project Introduction:**
   - The business context, the importance of recommendation systems, and the experimental design are described.
   - Null and alternative hypotheses are formulated, along with key funnel metrics.

2. **Initialization and Data Loading:**
   - Necessary libraries are imported and datasets for events, users, and A/B assignment are loaded.
   - Initial exploration of the data structure is performed.

3. **Data Preprocessing and Cleaning:**
   - Dates are converted; null values and duplicates are handled.
   - Eligible users (EU, registered on 2020-12-07) are filtered and A/B assignment is validated.

4. **Exploratory Data Analysis (EDA):**
   - Distribution of users and events per group is analyzed.
   - A/B balance is validated and temporal anomalies are detected.

5. **Construction of the Conversion Funnel:**
   - Stages are defined: product_page, product_card, purchase.
   - Conversion rates per stage are calculated and Group A and Group B are compared.

6. **Statistical A/B Evaluation:**
   - Z-tests of proportions are applied for each stage and for full conversion.
   - Statistical significance (p-value < 0.05) and practical threshold (≥10% improvement) are evaluated.

7. **Final Project Conclusions:**
   - Key findings from the EDA, funnel, and statistics are synthesized.

8. **General Analysis Conclusion:**
   - The reliability of the experiment is reflected upon, and implementation recommendations are formulated.

**Results**

The analysis reveals that:

- **Experiment Validation:** Clean dataset with unique users, balanced groups (~50% A, ~50% B), controlled observation period (25 days).
- **Conversion Funnel:** Rates vary by stage; Group B shows improvements in some stages, but it is evaluated against the 10% threshold.
- **Statistical Evaluation:** Z-tests are applied with α=0.05; the implementation decision depends on whether statistical significance and ≥10% improvement in full conversion are met.
- **Final Decision:** Conditional on specific data; if both criteria are met, it is recommended to implement the recommendation system. Otherwise, do not implement or iterate. The experiment is reliable under the studied parameters (new EU users, seasonal period), but with limitations such as homogeneous audience and short time window.

**How to Run the Project**

1. Clone this repository to your local machine.
   ```bash
    git clone (https://github.com/ferchi4/Proyecto_spring_12)   ```

2. Ensure you have the necessary dependencies installed:
   ```bash
   pip install pandas numpy matplotlib seaborn scipy jupyter
   ```

3. Place the data files (events.csv, users.csv, ab_test_assignment.csv) in the same directory as the notebook.

4. Open and run the file `Test AB.ipynb` in Jupyter Notebook.
   ```bash
   jupyter notebook Test AB.ipynb
   ```
