# Avazu Click-Through Rate Prediction

**Which ads are worth paying for?** This project predicts the chance that someone clicks a mobile ad, so an advertiser can spend more on ads likely to get clicks and less on the rest.

## The problem

Advertisers pay to show ads, but most ads are never clicked, and it is hard to know in advance which ones will be. Money goes to poor placements, while good ones may not get enough budget.

## How this model helps

It gives every ad a click probability **before** money is spent on it. An advertiser can use that to:

- **Spend more** on the ads most likely to be clicked
- **Bid less or skip** the ads that rarely get clicks
- **Choose better placements**, because it shows which sites and apps matter
- **Set a fair bid** for each ad, based on its chance of a click

A short summary is in the [slides](slides/avazu_ctr_slides.pdf).

## Key results

Tested on 606K ad impressions from **later dates** that the model had not seen.

- **The top 40% of ads bring 71% of all clicks.**
- **The bottom 20% bring only 3.5% of clicks**, so this is the first place to cut spend.
- **ROC AUC is 0.744**, compared with 0.727 for logistic regression.
- **There is no sign of overfitting**: AUC is 0.744 on both the training data and the later dates.

![Actual click rate by decile](results/click_rate_by_decile.png)

## What this means for the business

| Ads, ranked by the model | Share of all clicks | Click rate | What to do |
|---|---|---|---|
| Top 10% | 25% | 39.8% | Bid the highest |
| Top 40% | 71% | 27.8% | Spend most of the budget here |
| All ads | 100% | 15.7% | Average, with no model |
| Bottom 20% | 3.5% | 2.8% | Bid low or skip |

**Example:** to get 1,000 clicks, an advertiser needs about 6,360 average impressions, but only about 3,590 from the model's top 40%. That is around **43% fewer impressions for the same clicks**, if every impression costs the same.

**Placement matters more than timing.** Past click rate of the website and the app are the strongest signals. Time of day adds very little. So *where* the ad is shown should be decided before *when*.

**The probabilities can guide bids.** In every decile, the actual click rate is inside the predicted range. A simple bid is: chance of a click x value of a click.

## Model comparison

| Model | ROC AUC | Log loss (lower is better) |
|---|---|---|
| Average click rate for every ad | 0.500 | 0.436 |
| Logistic regression | 0.727 | 0.391 |
| **XGBoost (final)** | **0.744** | **0.383** |

Even logistic regression does well using only the click rate features, so most of the value comes from the features. XGBoost adds a further improvement.

Accuracy is not used, because only 16% of ads are clicked. A model that always says "no click" would be 84% accurate and still useless.

## How it works

1. **Data:** a 5% sample (about 2 million rows) of the Avazu data. The older 70% is for training and the latest 30% for testing.
2. **EDA:** click rate by site, app, device and banner position.
3. **Features:** past click rate of each site and app (out-of-fold, so a row never sees its own click), and grouping of rare values.
4. **Model:** XGBoost on the 23 most useful features.
5. **Evaluation:** ROC AUC, log loss, lift and KS (0.365).

## What I tried that did not work

I added device features, more detailed ad features and deeper trees. AUC went up in my trials, but on later dates it fell from 0.744 to 0.741 and the model started to overfit. **I kept the simpler model because it works better on new data.** The experiment is in `src/avazu_ctr_improve.ipynb`.

## Limitations

- These are offline results. A live A/B test is needed to measure the real effect on cost and clicks.
- Avazu subsampled the data, so the 15.7% click rate is not a real-world rate. The probabilities need recalibration before real bidding.
- Ads and sites change quickly, so the model would need regular retraining.
- XGBoost settings were chosen by hand.

## How to run

1. Download the data from [Kaggle: Avazu CTR Prediction](https://www.kaggle.com/c/avazu-ctr-prediction). It is not included here.
2. Install the libraries: `pip install -r requirements.txt`
3. Change the file paths in the notebooks. They were run on Databricks.
4. Run `src/avazu_ctr.ipynb`, then `src/avazu_ctr_improve.ipynb`.

**Tools:** Python, Polars, Pandas, Scikit-learn, XGBoost, Matplotlib, Databricks
