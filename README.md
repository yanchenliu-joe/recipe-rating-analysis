**By Joe Liu**  
DSC 80 | UC San Diego


### Table of Contents

- [Introduction](#introduction)
- [Data Cleaning and Exploratory Data Analysis](#data-cleaning-and-exploratory-data-analysis)
- [Assessment of Missingness](#assessment-of-missingness)
- [Hypothesis Testing](#hypothesis-testing)
- [Framing a Prediction Problem](#framing-a-prediction-problem)
- [Baseline Model](#baseline-model)
- [Final Model](#final-model)
- [Fairness Analysis](#fairness-analysis)
- [Overall Conclusion](#overall-conclusion)


---


## Introduction

When choosing a recipe, people often consider how much time and effort it requires. But do quick and simple recipes actually receive higher ratings, or do more complicated recipes lead to greater user satisfaction?

**Research Question: How does the time and effort required to prepare a recipe relate to its average user rating?**

This project uses the [Recipes and Ratings dataset from Food.com](https://www.kaggle.com/datasets/shuyangli94/food-com-recipes-and-user-interactions), originally available on Kaggle. I use the subset provided by DSC 80, containing recipes and interactions recorded between 2008 and 2018.

The original data consists of two tables:

- **Recipes:** 83,782 rows, each representing an individual recipe.
- **Interactions:** 731,927 rows, each representing a user interaction, including ratings and reviews.

The following columns are particularly relevant to my research question:

| Column | Description |
|---|---|
| `id` | Unique recipe identifier |
| `recipe_id` | Recipe identifier in the interactions dataset |
| `minutes` | Total preparation time in minutes |
| `n_steps` | Number of preparation steps |
| `n_ingredients` | Number of ingredients |
| `submitted` | Recipe submission date |
| `nutrition` | Calories and six nutritional percent daily values |
| `rating` | Individual user rating |
| `average_rating` | Mean of valid ratings for each recipe, calculated during data cleaning |

Understanding these relationships could help users make more informed recipe choices and help recipe creators understand how recipe characteristics relate to user satisfaction.

I also investigate whether preparation time, complexity, and nutritional information can predict a recipe's average rating before it receives any user feedback.

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

I performed the following steps to prepare the data for recipe-level analysis:

1. **Merge the datasets:** I left-joined the recipes and interactions datasets using `id` and `recipe_id`. This preserved all 83,782 recipes, including one recipe without any matching interactions. Of the 731,927 interactions, 234,428 matched recipes in the recipes dataset.

2. **Handle missing ratings:** Following the dataset-specific instructions, I replaced ratings of 0 with missing values (`NaN`) after merging. A zero represents the absence of a valid rating rather than a rating of zero stars.

3. **Calculate average ratings:** I grouped the merged data by recipe ID and calculated the mean of valid ratings. I then added `average_rating` to the original recipes dataset. This ensures that each recipe contributes equally to the recipe-level analysis, regardless of how many reviews it received.

4. **Handle invalid preparation times:** I replaced one preparation time of zero minutes with `NaN`. I retained unusually large positive values because some recipes legitimately require extended periods of fermentation, marinating, or aging.

The final cleaned dataset contains **83,782 rows and 13 columns**, with one row per recipe. Of these recipes, 81,173 have valid average ratings and 2,609 have missing average ratings.

The following table shows the first five rows of the cleaned dataset, displaying the columns most relevant to the analysis.

| name | id | minutes | n_steps | n_ingredients | average_rating |
|---|---:|---:|---:|---:|---:|
| 1 brownies in the world best ever | 333281 | 40 | 10 | 9 | 4 |
| 1 in canada chocolate chip cookies | 453467 | 45 | 11 | 11 | 5 |
| 412 broccoli casserole | 306168 | 40 | 6 | 9 | 5 |
| millionaire pound cake | 286009 | 120 | 7 | 7 | 5 |
| 2000 meatloaf | 475785 | 90 | 17 | 13 | 5 |

### Univariate Analysis

#### Distribution of Preparation Times

<iframe
  src="assets/preparation-time.html"
  width="100%"
  height="470"
  frameborder="0"
  title="Distribution of Recipe Preparation Times"
></iframe>

Preparation times are strongly right-skewed, with a median of 35 minutes and a 75th percentile of 65 minutes. The histogram focuses on recipes requiring between 1 and 180 minutes, covering 93.03% of recipes with valid preparation times.

#### Distribution of Average Ratings

<iframe
  src="assets/average-ratings.html"
  width="100%"
  height="470"
  frameborder="0"
  title="Distribution of Average Recipe Ratings"
></iframe>

Average ratings are concentrated near the maximum rating of 5, with a mean of approximately 4.63. Among recipes with valid ratings, 58.87% have a perfect average rating, indicating a pronounced ceiling effect.

### Bivariate Analysis

#### Average Ratings by Preparation Time

<iframe
  src="assets/ratings-by-time.html"
  width="100%"
  height="470"
  frameborder="0"
  title="Average Recipe Ratings by Preparation Time"
></iframe>

The rating distributions overlap substantially across preparation-time groups. Although some differences exist, ratings are generally high regardless of preparation time.

<iframe
  src="assets/mean-rating-by-time.html"
  width="100%"
  height="470"
  frameborder="0"
  title="Mean Recipe Rating by Preparation Time"
></iframe>

Recipes requiring 30 minutes or less have the highest mean rating, approximately 4.645, while recipes requiring more than 120 minutes have the lowest mean rating, approximately 4.594. However, the relationship is not strictly monotonic, and the differences are relatively small.

#### Number of Steps and Average Ratings

<iframe
  src="assets/ratings-by-steps.html"
  width="100%"
  height="470"
  frameborder="0"
  title="Mean Recipe Rating by Number of Steps"
></iframe>

Mean ratings remain relatively stable around 4.6 across different numbers of preparation steps. The displayed range of 1–30 steps covers 98.87% of rated recipes, suggesting that the number of steps alone may have limited predictive value.

#### Rating Counts and the Ceiling Effect

<iframe
  src="assets/rating-count.html"
  width="100%"
  height="470"
  frameborder="0"
  title="Perfect Ratings by Rating Count"
></iframe>

Approximately 50.30% of rated recipes have only one valid rating. The percentage of recipes with a perfect average rating decreases from 68.96% among recipes with one rating to 8.69% among recipes with at least 21 ratings.

This pattern suggests that limited user feedback may contribute to the ceiling effect. Rating count is useful for understanding the data but will not be used as a predictive feature because it is unavailable when a recipe is first published.

### Interesting Aggregates

To investigate preparation time and recipe complexity jointly, I created a pivot table showing mean average ratings across combinations of preparation time and number of steps.

| Preparation Time | 1–5 steps | 6–10 steps | 11–15 steps | 16+ steps |
|---|---:|---:|---:|---:|
| 1–30 min | 4.661 | 4.634 | 4.629 | 4.660 |
| 31–60 min | 4.587 | 4.599 | 4.607 | 4.632 |
| 61–120 min | 4.617 | 4.628 | 4.623 | 4.635 |
| >120 min | 4.537 | 4.566 | 4.615 | 4.656 |

For recipes requiring 30 minutes or less, mean ratings remain relatively stable across step-count groups. However, among recipes requiring more than 120 minutes, mean ratings increase from 4.537 for recipes with 1–5 steps to 4.656 for recipes with at least 16 steps.

This suggests that the relationship between preparation time and ratings may vary with recipe complexity, motivating the use of multiple characteristics in the predictive model. These descriptive differences do not establish causation or statistical significance.

## Assessment of Missingness

### NMAR Analysis

The `average_rating` column contains 2,609 missing values, representing approximately 3.11% of all recipes.

| Recipe Status | Count |
|---|---:|
| No matching interactions | 1 |
| Interactions but no valid ratings | 2,608 |
| At least one valid rating | 81,173 |

I believe that `average_rating` could exhibit **Not Missing At Random (NMAR)** missingness. For example, users who are dissatisfied with a recipe may be less willing to submit a rating. In this case, the probability of a missing rating could depend on the underlying, unobserved rating itself.

Additional information about recipe exposure, page views, the number of users who attempted a recipe, and users' decisions not to submit ratings could help explain the missingness. If these observed variables sufficiently explained the missingness, a Missing At Random (MAR) assumption might become more plausible.

However, the available data cannot establish whether the missingness mechanism is NMAR.

### Missingness Dependency

I conducted six permutation tests to investigate whether missing average ratings are associated with observable recipe characteristics.

For each test:

- **Null Hypothesis:** The missingness of `average_rating` is independent of the selected characteristic.
- **Alternative Hypothesis:** The missingness of `average_rating` is associated with the selected characteristic.
- **Test Statistic:** Absolute difference in group means or medians.
- **Significance Level:** 0.05.
- **Number of Permutations:** 1,000.

I used median differences for preparation time and calories because these variables have right-skewed distributions. The remaining tests used mean differences.

| Variable | Statistic | Observed Difference | p-value |
|---|---|---:|---:|
| Number of Steps | Mean difference | 1.4930 | 0.0010 |
| Number of Ingredients | Mean difference | 0.2542 | 0.0020 |
| Preparation Time | Median difference | 10.0000 | 0.0010 |
| Submission Year | Mean difference | 0.7297 | 0.0010 |
| Calories | Median difference | 33.5000 | 0.0010 |
| Sodium PDV | Mean difference | 0.3504 | 0.8771 |

#### Missingness and Number of Steps

<iframe
  src="assets/missingness-steps.html"
  width="100%"
  height="470"
  frameborder="0"
  title="Rating Missingness and Number of Steps"
></iframe>

Recipes with missing ratings have approximately 11.55 steps on average, compared with 10.06 steps for recipes with observed ratings.

The observed difference of 1.493 produces a p-value of approximately 0.001. I reject the null hypothesis and conclude that there is evidence of an association between rating missingness and the number of steps.

#### Missingness and Sodium PDV

<iframe
  src="assets/missingness-sodium.html"
  width="100%"
  height="470"
  frameborder="0"
  title="Rating Missingness and Sodium PDV"
></iframe>

The observed difference in mean sodium PDV is approximately 0.3504 percentage points, with a p-value of 0.8771. I fail to reject the null hypothesis, as there is insufficient evidence of an association based on the selected test statistic.

As a robustness check, I applied a Bonferroni correction for the six tests, resulting in an adjusted significance level of approximately 0.00833. All five significant results remain significant.

These findings provide evidence against the assumption that average ratings are Missing Completely At Random (MCAR), but they do not distinguish between MAR and NMAR. Consequently, recipes with observed ratings may not be representative of all recipes.

## Hypothesis Testing

The exploratory analysis suggests that shorter recipes tend to receive slightly higher ratings. I investigate whether this difference is statistically significant.

I define short recipes as those requiring 30 minutes or less and long recipes as those requiring more than 30 minutes. This threshold provides a practical distinction between quick and more time-consuming recipes.

**Null Hypothesis:** The distribution of average ratings is the same for short and long recipes.

**Alternative Hypothesis:** The distribution of average ratings differs between short and long recipes.

**Test Statistic:** Absolute difference in mean average ratings between the two groups.

**Significance Level:** 0.05.

The absolute difference in means directly measures differences in overall rating levels and allows differences in either direction to be detected.

I performed a permutation test with 1,000 repetitions by randomly shuffling ratings while preserving the original group sizes. Recipes with missing ratings or preparation times were excluded.

| Recipe Group | Sample Size | Mean Rating | Median Rating |
|---|---:|---:|---:|
| Short Recipes | 36,418 | 4.6446 | 5.0000 |
| Long Recipes | 44,754 | 4.6097 | 5.0000 |

<iframe
  src="assets/hypothesis-test.html"
  width="100%"
  height="470"
  frameborder="0"
  title="Permutation Test: Preparation Time and Average Rating"
></iframe>

The observed difference is approximately **0.035 rating points**, with a **p-value of 0.001** after applying a +1 correction to the permutation p-value calculation.

Since the p-value is below 0.05, I reject the null hypothesis. There is statistically significant evidence that average ratings differ between short and long recipes, as measured by the difference in group means.

However, the difference is small relative to the 1–5 rating scale. Statistical significance does not necessarily imply practical significance, and this result does not establish that shorter preparation times cause higher ratings.

Because the hypothesis was motivated by exploratory analysis of the same dataset, the result should be interpreted as exploratory evidence.

## Framing a Prediction Problem

My prediction problem is to predict a recipe's average user rating using characteristics available when the recipe is first published.

This is a **regression problem** because the response variable, `average_rating`, is numerical and can take fractional values between 1 and 5.

I chose average rating because it directly relates to my research question and preserves more information than converting ratings into binary categories.

### Evaluation Metric

I use **Mean Absolute Error (MAE)** as the primary evaluation metric.

MAE measures the average absolute difference between predicted and observed ratings. It is expressed in rating points, making it easy to interpret, and is less sensitive to large prediction errors than Mean Squared Error (MSE).

For example, an MAE of 0.4 means that predictions differ from observed ratings by 0.4 rating points on average.

### Time of Prediction

The intended prediction time is when a recipe is published, before it receives any ratings or reviews.

Preparation time, number of steps, number of ingredients, and nutritional information are available at this time. User ratings, reviews, and rating counts are excluded to prevent data leakage.

The model predicts observed average ratings rather than the underlying quality of a recipe. Only recipes with valid average ratings can be used for supervised training and evaluation.

## Baseline Model

I use a Linear Regression model with two quantitative features:

| Feature | Type | Description |
|---|---|---|
| `minutes` | Quantitative | Total preparation time |
| `n_steps` | Quantitative | Number of preparation steps |

The baseline model contains two quantitative features, zero ordinal features, and zero nominal features. Therefore, no categorical encoding is necessary.

All preprocessing and model training are implemented within a single scikit-learn Pipeline containing:

- `SimpleImputer` with median imputation.
- `StandardScaler` for numerical standardization.
- `LinearRegression` for prediction.

I split the 81,173 rated recipes into an 80% training set and a 20% testing set using `random_state=42`. The training set contains 64,938 recipes, and the testing set contains 16,235 recipes.

Because the rating distribution exhibits a ceiling effect, I also evaluate a constant reference predictor that always predicts the median rating of the training data, which is 5.

| Model | Training MAE | Testing MAE |
|---|---:|---:|
| Linear Regression | 0.4663 | 0.4651 |
| Constant Median Reference | 0.3745 | 0.3751 |

Although the baseline model has similar training and testing errors, I do not consider it a strong predictor because it performs worse than the constant median reference.

This may reflect the weak relationships between the selected features and average ratings, as well as the fact that Linear Regression minimizes squared errors rather than absolute errors.

## Final Model

### Feature Engineering

To improve upon the baseline model, I introduced seven additional features, resulting in nine quantitative features in total.

| Added Feature | Motivation |
|---|---|
| `n_ingredients` | Captures ingredient-related complexity and preparation effort |
| `calories` | May reflect differences in recipe composition and richness |
| `protein` | May capture nutritional preferences |
| `sugar` | Provides information about sweetness and recipe composition |
| `sodium` | Provides information about seasoning and nutritional characteristics |
| `log_minutes` | Compresses the highly right-skewed preparation time distribution |
| `minutes_per_step` | Captures the relationship between total preparation time and the number of steps |

The nutritional features are extracted from the original `nutrition` column. Protein, sugar, and sodium are measured as percent daily values.

The two engineered features are calculated as:

- **Log-transformed preparation time:** log(1 + minutes).
- **Preparation time per step:** minutes / n_steps.

The logarithmic transformation represents relative differences in preparation time, although it may provide limited additional information for tree-based models because it preserves the ordering of observations.

Preparation time per step provides a proxy for recipe complexity, but it does not directly measure active cooking time because preparation time may include waiting or fermentation.

### Model Selection and Hyperparameter Tuning

I evaluated two candidate models: Random Forest and Histogram-based Gradient Boosting.

Random Forest can capture nonlinear relationships and interactions between recipe characteristics. However, its default squared-error training criterion is not directly aligned with MAE.

I therefore also investigated a `HistGradientBoostingRegressor` using absolute error loss. This training objective is particularly relevant because the conditional median minimizes expected absolute error.

For both models, I used `GridSearchCV` with three-fold cross-validation and negative MAE as the scoring metric.

| Model | Hyperparameter | Values Tested | Selected Value |
|---|---|---|---|
| Random Forest | max_depth | 8, 16 | 8 |
| Random Forest | min_samples_leaf | 5, 20 | 20 |
| Gradient Boosting | max_iter | 100, 200 | 100 |
| Gradient Boosting | max_leaf_nodes | 15, 31 | 15 |

For Random Forest, I fixed the number of trees at 100 and `max_features` at 0.7. For Gradient Boosting, I fixed the learning rate at 0.05 and used absolute error loss.

These hyperparameters control model complexity, computational cost, and the potential for overfitting.

| Candidate Model | Best Cross-Validation MAE |
|---|---:|
| Random Forest | 0.4644 |
| HistGradientBoosting | 0.3744 |

Based on cross-validation performance, I selected the **HistGradientBoostingRegressor** as my final model.

All feature engineering, median imputation, and model training are implemented within a single scikit-learn Pipeline. The final model uses the same training and testing split as the baseline model.

### Model Performance

| Model | Train MAE | Test MAE |
|---|---:|---:|
| Linear Regression | 0.4663 | 0.4651 |
| Random Forest | 0.4599 | 0.4634 |
| HistGradientBoosting | 0.3743 | 0.3751 |
| Constant Median Reference | 0.3745 | 0.3751 |

<iframe
  src="assets/model-comparison.html"
  width="100%"
  height="470"
  frameborder="0"
  title="Test MAE Across Models"
></iframe>

The final model reduces testing MAE from 0.4651 to 0.3751, representing an improvement of approximately **19.35%** over the baseline Linear Regression model.

However, its performance is nearly identical to the constant median reference. This suggests that improving MAE does not necessarily imply strong individualized predictive performance.

### Prediction Distribution

<iframe
  src="assets/prediction-distribution.html"
  width="100%"
  height="470"
  frameborder="0"
  title="Observed vs. Predicted Ratings"
></iframe>

Approximately 97.79% of the final model's predictions are within 0.01 rating points of 5. This behavior is consistent with the ceiling effect identified during exploratory analysis.

### Feature Ablation

To investigate the contribution of the additional features, I compared two Gradient Boosting models using the same selected hyperparameters and three-fold cross-validation on the training data.

| Feature Set | Number of Features | Mean CV MAE |
|---|---:|---:|
| Baseline Features | 2 | 0.374470 |
| Complete Feature Set | 9 | 0.374393 |

Adding seven features reduces cross-validation MAE by only approximately 0.000077 rating points.

This suggests that the additional features provide limited incremental predictive value under the selected model. The improvement over Linear Regression is more consistent with the combined effects of changing the modeling algorithm and using an absolute error training objective.

The experiment uses fixed hyperparameters selected for the nine-feature model, so it does not establish that the additional features are uninformative under every possible model configuration.

### Limitations

The concentration of ratings near 5, limited user feedback, potential selection bias, and unobserved user preferences restrict the model's predictive ability.

Additionally, the test set was examined during exploratory model development. Although hyperparameters and the final candidate were selected using training-set cross-validation, a new independent test set would provide a stronger evaluation of generalization.

## Fairness Analysis

I investigate whether the final model performs worse for recipes requiring more than 30 minutes than for recipes requiring 30 minutes or less.

The two groups are:

- **Group X (Long Recipes):** Preparation time greater than 30 minutes.
- **Group Y (Short Recipes):** Preparation time of 30 minutes or less.

I selected these groups because preparation time is central to the research question.

**Evaluation Metric:** Root Mean Squared Error (RMSE), which measures prediction error in rating points while assigning greater weight to larger errors.

**Null Hypothesis:** The model's prediction error distributions are the same for long and short recipes.

**Alternative Hypothesis:** The model has a higher RMSE for long recipes than for short recipes.

**Test Statistic:** RMSE(Long Recipes) − RMSE(Short Recipes).

**Significance Level:** 0.05.

I conducted a one-sided permutation test with 1,000 repetitions, keeping the final fitted model and its predictions fixed while randomly shuffling preparation-time group labels.

One recipe was excluded because its preparation time was missing, leaving 16,234 recipes for the fairness analysis.

| Recipe Group | Sample Size | RMSE |
|---|---:|---:|
| Short Recipes | 7,268 | 0.7006 |
| Long Recipes | 8,966 | 0.7652 |

<iframe
  src="assets/fairness-analysis.html"
  width="100%"
  height="470"
  frameborder="0"
  title="Fairness Analysis: RMSE Differences"
></iframe>

The observed RMSE difference is approximately **0.0647**, with a **p-value of 0.001** after applying a +1 correction.

Since the p-value is below 0.05, I reject the null hypothesis. There is statistically significant evidence that the final model performs worse for long recipes under the selected evaluation metric.

However, the practical difference is relatively small. Differences in the actual rating distributions may contribute to this performance disparity, particularly because the model predicts ratings near 5 for most recipes.

Fairness in this analysis refers to predictive performance across recipe groups rather than discrimination against demographic or protected groups.

### Overall Conclusion

This project found that preparation time and recipe complexity have some association with average user ratings, but these relationships do not necessarily translate into strong predictive performance.

Although the final model improves upon the Linear Regression baseline, its performance remains close to a constant median predictor. The ceiling effect, limited rating information, and unobserved user preferences remain important challenges.

Future research could investigate richer recipe characteristics, ingredient combinations, and additional information about user rating behavior to better understand what makes a recipe highly rated.
