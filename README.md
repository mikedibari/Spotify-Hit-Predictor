# Spotify Popularity Predictor: Can ML Find the "Hit" Formula?

## Executive Summary
On *American Bandstand*, the metric for a hit was simple: "It’s got a good beat and you can dance to it." Record producers, however, often admit that the formula for a hit song is elusive. This project attempts to solve that puzzle using Machine Learning: Can we predict a song's popularity based solely on its audio features?

The original goal was to predict the specific popularity score (0–100) via regression. However, exploratory analysis revealed that reframing this as a classification problem—distinguishing "Good" (>50) from "Not Good" (0–50)—yielded more actionable insights.

## The Data
* **Source:** [TidyTuesday / Spotify Songs](https://raw.githubusercontent.com/rfordatascience/tidytuesday/master/data/2020/2020-01-21/spotify_songs.csv)
* **Dataset:** Audio features (danceability, acousticness, loudness, etc.) for thousands of tracks.

## Methodology & Findings
I utilized Logistic Regression and clustering techniques to analyze the data.

* **Model Performance:** The classification models achieved between **62% and 66% accuracy**. While this beats the baseline (63% majority class prediction) only marginally, it highlights the complexity of consumer taste—algorithmically replacing a producer's gut instinct is difficult.
* **Key Drivers:**
    * **Energy & Acousticness:** EDA showed meaningful distributional shifts in these features between hit and non-hit songs.
    * **Loudness:** A strong positive correlation was found between loudness and energy.
* **Clustering:** Unsupervised learning identified 4 distinct clusters roughly aligning with genres (Pop/Rock vs. Rap), reinforcing the influence of energy and valence.

## Dependencies & Setup
This project was developed using **Python 3.8.20** and requires the following libraries:

* `pandas`, `numpy`, `scikit-learn`
* `matplotlib`, `seaborn`
* `statsmodels`, `scipy`

To run the analysis locally:
1. Clone the repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Run `Spotify_Analysis_Main.ipynb`.

## Conclusion & Application
While the model outperforms a coin toss, it suggests that "hit status" is driven by factors beyond just audio waveforms (likely marketing, artist fame, and cultural timing).

**Relevance to Financial Modeling:**
From a broader lens, this project sharpened skills directly applicable to my background in financial trading. The process of transforming a target variable (Regression to Classification), handling noisy data, and interpreting probability distributions is identical to modeling market breakouts. Whether predicting a chart-topping song or a stock trend, the foundational risk analysis remains the same.

---
*Created by Mike DiBari*