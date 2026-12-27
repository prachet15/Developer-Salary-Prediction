# Developer Salary Prediction

What actually drives developer pay? I used the 2026 Stack Overflow Developer Survey to predict salaries, then checked how much a single skill is really worth once you compare similar developers.

## Main findings
- **Best model:** Lasso regression, with a test R² of 0.58 on log salary. It beat random forest, a neural network, KNN and a decision tree. Plain linear regression was almost as good.
- **More information helped:** adding job, skill and AI tool data to the basics (country, education, age, experience) raised linear regression's test R² from 0.50 to 0.58.
- **Raw pay gaps are misleading:** Snowflake users earn about 55% more than everyone else. Compared with similar developers, the gap drops to about 10%.

![Raw pay gap vs gap between similar developers](fig4_raw_vs_similar.png)

## Data
The survey has 30,903 responses. I kept people who are employed and reported a yearly salary between $5,000 and $1,000,000, which left 10,206. I predicted the log of salary because a few very high salaries skew the data.

## Method
1. Split the data 80/20 into training and test sets.
2. Compared 6 methods on two feature sets: basic (49 features) and full (181 features).
3. Tuned each method with 5-fold cross-validation on the training data only.
4. Scored each one once on the test set.

| Method | Test R² (basic) | Test R² (full) |
|---|---|---|
| Linear regression | 0.498 | 0.576 |
| **Lasso** | 0.498 | **0.579** |
| KNN | 0.487 | 0.429 |
| Decision tree | 0.465 | 0.474 |
| Random forest | 0.500 | 0.553 |
| Neural network | 0.488 | 0.535 |

![Model comparison](fig2_model_comparison.png)

## Limits
- These are associations, not proof that learning a skill raises your pay.
- The survey is self-reported, and only people who shared a salary are included.
- Some skill effects change a lot when I look at US developers only.

## What's in the folder
- `salary.ipynb`: all the code, with outputs
- `fig1` to `fig4`: the charts
- `table_model_results.csv`: scores and best settings for every model
- `table_skill_effects.csv`: pay difference by skill, all countries and US only
- `table_raw_vs_similar.csv`: raw gap vs gap between similar developers

## How to run it
1. Download the 2026 results from [survey.stackoverflow.co](https://survey.stackoverflow.co/). The file is too big for GitHub, so it isn't included here.
2. Put `survey_results_public.csv` in the same folder as the notebook.
3. Run `pip install numpy pandas matplotlib scikit-learn jupyter`
4. Open `salary.ipynb` and run all the cells.
