# **Predicting World Happiness (2015-2024)**

See the complete project and code in nbviewer: [World Happiness Predictive Model](https://nbviewer.org/github/JacoboGL/World-Happiness-Predictive-Model/blob/master/World_Happiness_2015_2024.ipynb)

**Objective**

Building a machine learning model to predict a country's Happiness Score based on economic, social, and health factors\. I'll use a Random Forest Regressor, a powerful and popular model that combines hundreds of decision trees to make accurate predictions.

# Setup and Data Cleaning

**Key Insight:**
The raw dataset contains a critical formatting issue: numerical values (like GDP and Happiness Score) are stored as strings using European-style commas (e.g., `7,587`) instead of standard dots (`7.587`).

**Analysis:**
Before any modeling can occur, we must convert these columns to floats. If left as strings, the machine learning model would treat specific GDP values as unique text labels rather than continuous numbers, rendering the regression impossible. We also drop rows with missing regional data to ensure stability.

# Exploratory Data Analysis (EDA)

**Key Insight:**
Happiness is not random; it shows strong, measurable correlations with economic and health metrics.

**Analysis of the Heatmap:**
* **Strong Positive Correlations (Red/Orange):** We observe that `GDP per capita`, `Social support`, and `Healthy life expectancy` have the highest correlation coefficients (closest to 1.0) with the `Happiness score`. This suggests that wealth, health, and community are the foundational pillars of national happiness.
* **Weak/Negative Correlations (Blue):** Factors like `Perceptions of corruption` often show a negative correlation (as corruption goes up, happiness goes down), though the relationship is typically weaker than economic factors.

![Correlation Matrix](https://i.imgur.com/6AccfoZ.png)

# Building the Random Forest Model

**Key Insight:**
We are using a **Random Forest Regressor**, an ensemble learning method that constructs multiple decision trees during training.

**Analysis:**
* **Why Random Forest?** Unlike a single Decision Tree, which can easily memorize the training data (overfitting), a Random Forest averages the predictions of 100 different trees.
* **Handling Complexity:** This allows the model to capture non-linear relationships—for example, the way money impacts happiness might be different in very poor countries versus very rich ones. The "Forest" captures these nuances better than a simple straight-line regression.

# Model Evaluation

**Key Insight:**
The model demonstrates high predictive accuracy, with the vast majority of predictions falling close to the actual values.

**Analysis of the Scatterplot:**
* **The Diagonal Line:** The red dashed line represents a "perfect prediction" (where Predicted = Actual).
* **Cluster Tightness:** The fact that our blue data points are clustered tightly around this red line indicates a **high R² score**.
* **Outliers:** Points that are far from the line represent countries where the model "failed." These are interesting cases—countries that are significantly happier (or sadder) than their economic and health data would suggest, pointing to unmeasured cultural or political factors.

![Actual vs Predicted Happiness](https://i.imgur.com/mDbfd1C.png)

# Feature Importance

**Key Insight:**
Not all factors are created equal. The model reveals that economic stability and social safety nets are the most powerful predictors of a nation's happiness.

**Analysis of the Bar Chart:**
* **Top Predictors:** `GDP per capita` and `Social support` typically dominate the top of the chart. This implies that for the algorithm to accurately guess a country's happiness, knowing its economic output is more valuable than knowing its generosity levels.
* **Regional Impact:** If `Regional indicator` variables appear high on this list, it suggests that "where you live" matters just as much as "what you earn," highlighting the role of geopolitics and culture in well-being.

![What matters most for happiness](https://i.imgur.com/oUy2lSG.png)

## Forecasting Happiness in 2030

**Objective:**
We want to predict the happiness score for 20 random countries in the year 2030.

**Methodology:**
Since we cannot know the future GDP or Social Support stats for these countries, we apply the **"Ceteris Paribus" (All else being equal)** assumption. We take the latest 2024 data for these countries and only modify the `Year` variable to `2030`.

**Analysis:**
* **The Trend Effect:** This test isolates the impact of *time*. If the model predicts an increase, it implies that, historically, there is an underlying positive trend in global happiness that isn't explained by the other variables.
* **The Results:** The chart below shows the "Delta" (Change). A bar to the right means the model expects that country to get happier purely due to the passage of time; a bar to the left suggests a predicted decline.

![2030 Predicted Change in Happiness](https://i.imgur.com/Z2uc4hW.png)
