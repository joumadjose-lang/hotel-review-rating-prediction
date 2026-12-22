# Hotel Review Rating Prediction (HotelRec / TripAdvisor)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/joumadjose-lang/hotel-review-rating-prediction/blob/main/hotel_review_rating_prediction.ipynb)

A Python notebook that makes hotel ratings more reliable for travellers: it gives more weight to reviews written by experienced travellers and predicts the rating a given user would give a given hotel before booking.

| | |
|---|---|
| **Objective** | Make hotel ratings more reliable by giving more weight to reviews from reputable authors, and predict the rating a user would give a hotel. |
| **Result** | Ratings weighted by each author's reputation, and a prediction of a user's rating for a hotel. On all authors, SVD is the only model that beats a simple guess of the average rating. |
| **Tools** | Python (pandas, NumPy), scikit-surprise, matplotlib, seaborn, Gradio, Google Colab |
| **Methods** | Reputation scoring, collaborative filtering (KNN, SVD, NMF), RMSE / MAE |

---

## 1. Business problem

On a booking platform, every review counts the same: a one-off reviewer weighs as much as a traveller who has stayed in dozens of hotels. The project answers two questions:

1. **Reputation weighting:** which reviews should a traveller trust most for a given hotel?
2. **Rating prediction:** what rating is *this* user likely to give *this* hotel? (for example: "based on your profile, you would probably rate this hotel 4/5")

## 2. Data

**[HotelRec](https://github.com/diegoantognini/HotelRec)**: more than 50 million TripAdvisor reviews with a 1–5 star rating, an author, a date, a title and a text. The full file is too large for a standard Colab machine, so the notebook downloads it, decompresses it on the fly and keeps only the first *N* reviews (a form field in the notebook).

Cleaning: rows without an author or a rating and placeholder authors (`/undefined`, `null`) are removed, and the hotel name and location are extracted from each TripAdvisor URL.

## 3. Method

### Reputation weighting: the user level

Each author gets a **level** that rewards variety. For a hotel reviewed *n* times by the same author, that author earns 1 + 1/2 + … + 1/n points; the level is the sum over all hotels.

| Author | Level |
|---|---|
| 5 reviews of 5 different hotels | 5.00 |
| 5 reviews of the same hotel | 2.28 |

The reviews of a hotel are then ranked by their author's level, so experienced, varied travellers appear first.

### Rating prediction: collaborative filtering

Three models from the `scikit-surprise` library are trained on 70 % of the reviews and tested on the other 30 %:

- **KNN**: predicts from the ratings of the most similar hotels.
- **SVD**: learns hidden "taste" factors for users and hotels.
- **NMF**: like SVD, with factors that cannot be negative.

They are scored with **RMSE** (root mean squared error; large mistakes count more) and **MAE** (mean absolute error: the average mistake in stars). Lower is better. Each model is also trained on datasets that keep only authors with at least 1, 2, … 10 reviews, to see how much a longer history helps.

## 4. Results

Figures from a run on the first 5,000,000 reviews (4,851,138 kept, 3,736,804 authors), as written in the notebook's conclusion:

**Data**
- Ratings are strongly positive: 52.9 % of reviews are 5 stars, 26.9 % are 4 stars, 4.5 % are 1 star.
- One-review authors wrote 64 % of all reviews; only 4,896 authors wrote 10 or more.

**Reputation weighting**
- Experienced travellers rate slightly lower (4.20 stars for one-review authors, 4.05 for authors with 10+ reviews) and give far fewer 1-star ratings (5.6 % against 1.3 %). This is a pattern, not proof of cause.

**Rating prediction**

| Model (all authors) | RMSE | MAE |
|---|---|---|
| Simple guess: always the average rating (4.19) | 1.10 | 0.86 |
| **SVD** | **1.03** | **0.78** |
| KNN | 1.13 | 0.86 |
| NMF | 1.17 | 0.91 |

- SVD is the only model that beats the simple guess.
- The error falls when only authors with a longer history are kept (SVD RMSE 1.03 at ≥ 1 review, 0.84 at ≥ 10 reviews), but the data shrinks from 3,736,804 authors to 4,896.

> **Note:** the notebook saved here was last run on a 50,000-review sample to run in seconds, so the outputs shown in it differ from the figures above. The conclusion also states that the prediction figures were produced before a correction of the hotel-name extraction; re-running on 5,000,000 reviews refreshes them.

![Rating distribution (50,000-review sample)](images/rating_distribution.png)

## 5. Interactive dashboards

The notebook ends with two Gradio dashboards that run inside Colab:

- **Review Ranker:** pick a hotel and see its reviews sorted by author level.
- **Rating Predictor:** compare the models and see the predicted versus actual rating for any user and hotel.

## 6. Next steps

- Use the review text (natural language processing) and hybrid recommendation models.
- Feed the user level into the predictions.
- Re-run on 5,000,000 reviews with the corrected hotel extraction and refresh the model results.

## 7. How this project was built

The idea, the objectives and the analytical choices are mine: what to measure, how to score a reviewer's reputation, which models to compare and how to read the results. The code was written with the help of an AI assistant, under my supervision: I defined each step, reviewed and ran the code, and checked that every result answered the project's objectives.

## 8. Repository contents

```
hotel_review_rating_prediction.ipynb   the full notebook: loading, cleaning, level, models, charts, dashboards
requirements.txt                       Python libraries used
images/                                chart used in this README
```

## 9. How to run it

The easiest way is the **Open in Colab** button above: run the cells from top to bottom. The first cell downloads the data; choose the number of reviews in its form field (50,000 runs in seconds, 5,000,000 takes several minutes).

To run it locally instead:

```bash
pip install -r requirements.txt
jupyter notebook hotel_review_rating_prediction.ipynb
```

The data-loading cell uses Colab paths (`/content/...`) and shell commands (`curl`, `zcat`); on a local machine, change the path or run it on Linux / macOS.
