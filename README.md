    # Student Performance Analytics

    ## Project Overview

    This project analyses student performance data to investigate factors associated with final academic performance.

    The analysis uses student data containing information about study habits, absences, previous failures, parental education, school, and final grades.

    The project progresses through data understanding, exploratory data analysis, statistical hypothesis testing, SQL analysis, and machine learning.

    ## Research Questions

    This project investigates five questions:

    1. Is study time associated with final grade?
    2. Are absences associated with final grade?
    3. Are previous failures associated with final grade?
    4. Is parental education associated with final grade?
    5. Does final grade differ between the two schools?

    ## Outcome Measure

    The primary outcome is **final grade, `G3` (0–20 scale)**.

    ## Dataset

    The project uses the **UCI Student Performance dataset**, which contains student information from two Portuguese secondary schools.

    The dataset contains separate files for:

    - Mathematics (`student-mat.csv`)
    - Portuguese (`student-por.csv`)

    The **Portuguese dataset (`student-por.csv`)** is used as the main dataset because it contains 649 students, providing a larger sample for the analysis.

    The Mathematics dataset is also preserved in `data/raw/` as part of the original dataset and may be considered for a future extension.

    ## Analysis Workflow

    The project covers the following stages:

    - Data understanding and cleaning
    - Exploratory data analysis
    - Descriptive statistics
    - Statistical hypothesis testing
    - SQL analysis
    - Machine learning

    ## Key Findings (Exploratory Analysis)

    | Factor | What the charts suggest |
    |---|---|
    | Previous failures | Strongest pattern: students with any past failure average below 10, vs 12.7 for those with none |
    | Study time | More weekly study time goes with higher grades (levels off above 10 hours) |
    | Parental education | Higher parental education, especially mother's, goes with higher grades |
    | School | GP students average higher than MS students (12.6 vs 11.4) |
    | Absences | Weak negative relationship (correlation ≈ -0.20) |

    These are associations from charts only; they are tested statistically below.

    ![Final grade by previous failures](reports/figures/g3_by_failures.png)

    ![Final grade by parental education](reports/figures/g3_by_parent_education.png)

    All charts: [`reports/figures/`](reports/figures/) · Full analysis: [`notebooks/03_eda.ipynb`](notebooks/03_eda.ipynb)

    ## Statistical Testing Results

    Each pattern was tested with a main test plus a rank-based backup test (α = 0.05, Bonferroni-corrected to 0.0083 for 6 tests). Effect sizes show how much each factor matters.

    | Factor | Test (backup) | p-value | Effect size | Size |
    |---|---|---|---|---|
    | Previous failures | ANOVA (Kruskal-Wallis) | 2.0e-26 | η² = 0.18 | Large |
    | Mother's education | ANOVA (Kruskal-Wallis) | 1.7e-11 | η² = 0.09 | Medium |
    | Study time | ANOVA (Kruskal-Wallis) | 1.1e-09 | η² = 0.07 | Medium |
    | School (GP vs MS) | Welch's t-test (Mann-Whitney U) | 6.3e-08 | d = 0.48 | Small–medium |
    | Father's education | ANOVA (Kruskal-Wallis) | 1.3e-05 | η² = 0.04 | Small |
    | Absences | Pearson (Spearman) | 6.5e-07 | r = -0.20 | Small |

    **All 6 associations are statistically significant**, and main and backup tests agree every time. But they are not equally important: previous failures stand out, while absences and father's education are real but weak. These are associations, not causes, and each factor was tested on its own.

    Full analysis: [`notebooks/04_hypothesis_testing.ipynb`](notebooks/04_hypothesis_testing.ipynb)

    ## SQL Analysis

    The same data was loaded into a SQLite database and queried with SQL (`SELECT`, `GROUP BY`, `CASE`, `HAVING`, CTEs, window functions and `JOIN`).

    - **SQL reproduces the earlier stages exactly:** the cleaning (649 → 634) and every Stage 3 group average, checked automatically against pandas.
    - **MS has about twice the share of students with a past failure** (21% vs 11%). Since failures are the strongest factor, this may explain part of the school gap.
    - **Students who took both subjects score about 1.2 points higher in Portuguese** than in maths (12.8 vs 11.6), and the two grades are fairly strongly linked (r ≈ 0.57). The maths dataset has no student ID, so students were matched on 13 personal columns, which is not perfect.

    Full analysis: [`notebooks/05_sql_analysis.ipynb`](notebooks/05_sql_analysis.ipynb)

    ## Machine Learning

    A Linear Regression model was developed to predict students' final Portuguese grades (`G3`) using the available student characteristics.

    ### Modelling Approach

    The machine learning workflow included:

    - Removing records where the final grade (`G3`) was zero, leaving 634 observations.
    - Selecting features while excluding `G1` and `G2` to avoid using earlier period grades as predictors.
    - Splitting the data into training (80%) and testing (20%) sets.
    - Identifying numerical and categorical features.
    - Applying one-hot encoding to categorical features.
    - Building a preprocessing and Linear Regression pipeline.
    - Training the model and evaluating its predictions.

    ### Model Performance

    The Linear Regression model achieved the following results on the test dataset:

    | Metric | Result |
    |---|---:|
    | Mean Absolute Error (MAE) | 2.02 |
    | Mean Squared Error (MSE) | 6.38 |
    | Root Mean Squared Error (RMSE) | 2.53 |
    | R² Score | 0.22 |

    ### Baseline Comparison

    A `DummyRegressor` using the mean strategy was used as a baseline.

    | Model | MAE |
    |---|---:|
    | Mean baseline | 2.42 |
    | Linear Regression | 2.02 |

    Linear Regression achieved a lower MAE than the baseline, indicating an improvement over simply predicting the average training grade.

    The R² score indicates that the model explains approximately 22% of the variation in final grades in the test dataset. This suggests that the model has limited predictive power and that further improvements are possible.

    ### Limitations and Future Improvements

    - Linear Regression may not capture complex relationships in student performance data.
    - The model was evaluated using a single train-test split.
    - Other regression algorithms could be explored.
    - Cross-validation and additional feature engineering could help improve model evaluation and performance.

    Full analysis: [`notebooks/06_model.ipynb`](notebooks/06_model.ipynb)

    ## Dataset Source

    Cortez, P. (2008). *Student Performance* [Dataset].  
    UCI Machine Learning Repository.

    Dataset: https://archive.ics.uci.edu/dataset/320/student%2Bperformance

    Licence: CC BY 4.0

    ## Project Status

    - [x] Stage 1: Data understanding
    - [x] Stage 2: Data cleaning (649 → 634 students)
    - [x] Stage 3: Exploratory data analysis
    - [x] Stage 4: Statistical hypothesis testing
    - [x] Stage 5: SQL analysis
    - [x] Stage 6: Machine learning