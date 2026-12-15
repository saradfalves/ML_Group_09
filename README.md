# ML Group 09 – Repeat Purchase Prediction

We predict whether a wholesale customer will buy again within 90 days of a purchase. The project compares five classifiers on later purchases and averages the predictions of the random forest and gradient boosting for the final submission.

## Running the project

Run `conda env create -f environment.yml` from the repository root to create the class environment. For an existing environment, run `conda env update -n machine_learning -f environment.yml`. Open Jupyter from the `notebooks` folder, select the kernel for `machine_learning` and run the numbered notebooks in order.

| Notebook | What it covers |
| --- | --- |
| [NB1 – Data exploration](notebooks/nb1_data_exploration.ipynb) | Project abstract, business needs and patterns in the purchase data. |
| [NB2 – Cleaning](notebooks/nb2_cleaning_data.ipynb) | Tests cleaning choices and writes `data/interim/train_cleaned.csv` and `logs/train_cleaning_log.json`. |
| [NB3 – Feature preparation and selection](notebooks/nb3_feature_work.ipynb) | Compares categorical encoders and numeric scalers, then logistic regression with all predictors and with several selection methods on five time-ordered splits. |
| [NB4 – Model comparison](notebooks/nb4_model_comparison.ipynb) | Compares five classifiers on the same splits. |
| [NB5 – Model optimisation](notebooks/nb5_model_optimisation.ipynb) | Tunes logistic regression, random forest and gradient boosting, and tests L1 feature selection with the random forest. |
| [NB6 – Combining models](notebooks/nb6_combining_models.ipynb) | Compares voting and blending with the tuned forest and chooses the soft vote of the random forest and gradient boosting. |
| [NB7 – Open-ended section](notebooks/nb7_open_ended_section.ipynb) | Examines groups of purchase predictors, the customer attributes in `clientes.csv`, predicted repeat rates and customer segments. |
| [NB8 – Final model and predictions](notebooks/nb8_final_model_and_predictions.ipynb) | Evaluates that soft vote and its two members on the final holdout, refits the soft vote on all cleaned training purchases and writes the submission. |

The [final prediction file](submissions/Group09_submission.csv) contains one row per test purchase, in the order of `data/sample_submission.csv`.
