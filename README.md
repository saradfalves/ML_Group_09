# ML Group 09 – Repeat Purchase Prediction

We predict whether a wholesale customer will buy again within 90 days of a purchase. The project compares five classifiers on later purchases and averages predictions from logistic regression, random forest and gradient boosting for the final submission.

## Running the project

Run `conda env create -f environment.yml` from the repository root to create the class environment. For an existing environment, run `conda env update -n machine_learning -f environment.yml`. Open Jupyter from the `notebooks` folder, select the kernel for `machine_learning` and run the numbered notebooks in order.

| Notebook | What it covers |
| --- | --- |
| [NB1 – Data exploration](notebooks/nb1_data_exploration.ipynb) | Project abstract, business question and patterns in the purchase data. |
| [NB2 – Cleaning](notebooks/nb2_cleaning_data.ipynb) | Tests cleaning choices and writes `data/interim/train_cleaned.csv` and `logs/train_cleaning_log.json`. |
| [NB3 – Feature preparation](notebooks/nb3_feature_work.ipynb) | Compares categorical encoders and numeric scalers. |
| [NB4 – Feature selection](notebooks/nb4_logistic_regression_feature_selection.ipynb) | Compares logistic regression with all predictors and with several selection methods on five time-ordered splits. |
| [NB5 – Model comparison](notebooks/nb5_model_comparison.ipynb) | Compares five classifiers on the same splits. |
| [NB6 – Model optimisation](notebooks/nb6_model_optimisation.ipynb) | Tunes the strongest models and tests L1 feature selection with the random forest. |
| [NB7 – Combining models](notebooks/nb7_combining_models.ipynb) | Compares voting and blending with the tuned forest. |
| [NB8 – Final model and predictions](notebooks/nb8_final_model_and_predictions%20copy.ipynb) | Evaluates the soft vote and its members on the final holdout, refits the soft vote on all cleaned training purchases and writes the submission. |

Two additional notebooks use the cleaned data from NB2. The [customer join experiment](notebooks/nb_clients_join_experiment.ipynb) tests three customer attributes. The [open-ended section](notebooks/open_ended_section.ipynb) examines purchase predictors, predicted repeat rates and customer segments.

The [final prediction file](submissions/Group09_submission.csv) contains one row per test purchase, in the order of `data/sample_submission.csv`.
