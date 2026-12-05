# Can You Hear the Genre?
### Predicting Musical Genres Using Spotify Audio Features

**UC San Diego — DSC 80 Final Project**

## Introduction

Can a song's musical genre be predicted using only numerical audio characteristics?

Although musical genres are commonly identified through instrumentation, rhythm, and cultural context, many genres share similar characteristics. This project investigates whether audio features such as energy, danceability, speechiness, and acousticness can distinguish between classical, electronic, hip-hop, jazz, and rock.

I used a Spotify dataset containing 114,000 track entries across 114 genres, initially selecting 5,000 entries from five genres. The investigation explores both the differences between genres and the limitations of assigning songs to mutually exclusive categories.

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

I selected five genres and investigated missing values and duplicate recordings. The original subset contained 5,000 rows and 22 columns.

The `tempo` column contained 1,195 missing values, approximately 23.9% of the original subset. Rather than immediately removing these rows, I investigated the relationship between missing tempo and musical genre.

I also discovered 98 repeated track-ID occurrences. After removing seven exact duplicate records (excluding the original CSV index), I investigated repeated recordings within and across genres. Some recordings had identical numerical audio features but different release dates. Others appeared under multiple genres, suggesting that musical categories can overlap.

For the single-label classification task, I removed repeated recordings and excluded track IDs assigned to multiple genres to avoid contradictory labels and data leakage.

| track_name             | track_genre   |   energy |   danceability |   speechiness |   acousticness |
|:-----------------------|:--------------|---------:|---------------:|--------------:|---------------:|
| Zara Zara              | classical     |    0.268 |          0.643 |        0.09   |          0.593 |
| Kajra Re               | classical     |    0.898 |          0.484 |        0.164  |          0.365 |
| Zara Zara - Lofi       | classical     |    0.638 |          0.608 |        0.0292 |          0.581 |
| Vaseegara              | classical     |    0.293 |          0.695 |        0.0431 |          0.596 |
| Zara Zara - LoFi Chill | classical     |    0.308 |          0.583 |        0.0465 |          0.581 |

### Univariate Analysis

I explored the distributions of danceability and energy across the selected genres.

The danceability distribution showed that many songs had moderate-to-high danceability, with a concentration around 0.4–0.8.

The energy distribution had a median of approximately 0.559. Its relatively wide spread suggested that different musical genres might have distinguishable energy characteristics.


#### Danceability Distribution

<iframe src="assets/danceability.html"
width="100%" height="500" frameborder="0"></iframe>

Most tracks have moderate-to-high danceability, with
many scores concentrated between 0.4 and 0.8.

#### Energy Distribution

<iframe src="assets/energy-distribution.html"
width="100%" height="500" frameborder="0"></iframe>

Energy has a median of approximately 0.559, with
substantial variation across tracks.


### Bivariate Analysis

Comparing energy across genres revealed substantial differences. Classical music generally had much lower energy, while hip-hop, electronic, and rock had relatively similar energy distributions.

A comparison of danceability showed that hip-hop generally had higher danceability than electronic and rock. Although this helped distinguish some genres, their distributions still overlapped.

These results suggested that combining several numerical features might be more effective than using any single feature.

#### Energy by Musical Genre

<iframe src="assets/energy-by-genre.html"
width="100%" height="500" frameborder="0"></iframe>

Classical music has substantially lower energy than
electronic, hip-hop, and rock. However, the latter
three genres have overlapping energy distributions.

#### Danceability by Musical Genre

<iframe src="assets/danceability-by-genre.html"
width="100%" height="500" frameborder="0"></iframe>

Hip-hop has the highest median danceability.
Danceability helps distinguish some genres that
have similar energy distributions.

### Interesting Aggregates

I calculated average numerical audio characteristics for each genre using pandas `groupby()`.

| Genre | Energy | Danceability | Speechiness | Acousticness |
|---|---:|---:|---:|---:|
| Classical | 0.195 | 0.382 | 0.051 | 0.917 |
| Electronic | 0.695 | 0.653 | 0.082 | 0.177 |
| Hip-hop | 0.682 | 0.736 | 0.130 | 0.195 |
| Jazz | 0.353 | 0.510 | 0.055 | 0.716 |
| Rock | 0.679 | 0.544 | 0.050 | 0.209 |

Hip-hop and electronic had similar average energy but differed in speechiness and danceability. Classical and jazz both had relatively high acousticness, while classical had substantially lower energy.

These similarities and differences support the idea that multiple audio features may be needed for reliable genre prediction.

#### Average Audio Characteristics by Genre

<iframe src="assets/genre-heatmap.html"
width="100%" height="500" frameborder="0"></iframe>

The heatmap reveals that some genres share similar
average characteristics but differ in specific
features such as speechiness and acousticness.


## Assessment of Missingness

I investigated whether missingness in the `tempo` column was associated with musical genre and musical mode.

### Tempo Missingness Permutation Test

<iframe src="assets/missingness-test.html"
width="100%" height="500" frameborder="0"></iframe>

The observed TVD of 0.1949 lies far beyond the
simulated null distribution, providing evidence
that tempo missingness is associated with genre.

### NMAR Analysis

Tempo missingness may be **NMAR (Not Missing At Random)** if the likelihood that a tempo value is missing depends on the unobserved tempo itself, even after accounting for the available variables. A possible explanation is that some rhythmic characteristics make tempo estimation more difficult.

However, the available data cannot establish the missingness mechanism. Additional information about the audio-analysis process, failed measurements, and rhythmic characteristics would help investigate this possibility.

### Missingness Dependency Tests

I performed permutation tests using Total Variation Distance (TVD).

For the relationship between tempo missingness and genre, the observed TVD was approximately 0.1949. None of 1,000 permutations produced a statistic as large, providing strong evidence that tempo missingness is associated with genre.

For the relationship between tempo missingness and musical mode, the observed TVD was approximately 0.0187, with a p-value of 0.241. At a 0.05 significance level, I failed to reject the null hypothesis.

These findings suggest that tempo missingness is not completely random with respect to the observed genre labels, but they do not establish whether the missingness is MAR or NMAR.

## Hypothesis Testing

I investigated whether hip-hop songs have higher average speechiness scores than electronic songs.

**Null Hypothesis:** Hip-hop and electronic songs have equal mean speechiness.

**Alternative Hypothesis:** Hip-hop songs have higher mean speechiness than electronic songs.

I used the difference in mean speechiness (hip-hop minus electronic) as the test statistic and a significance level of 0.05.

<iframe src="assets/hypothesis-test.html"
width="100%" height="500" frameborder="0"></iframe>

After excluding a duplicated recording, the observed mean speechiness was approximately 0.1304 for hip-hop and 0.0818 for electronic music, producing a difference of 0.04861.

I conducted a one-sided permutation test with 1,000 simulations. None of the simulated differences was at least as large as the observed difference, resulting in zero simulated exceedances out of 1,000 (an adjusted Monte Carlo p-value of approximately 0.001).

I rejected the null hypothesis. These results provide strong evidence that hip-hop tracks in this dataset have higher average speechiness than electronic tracks.

This finding also suggests that speechiness may help distinguish genres with otherwise similar audio characteristics.

## Framing a Prediction Problem

The prediction task is **multiclass classification**, with `track_genre` as the target variable.

The model predicts one of five categories: classical, electronic, hip-hop, jazz, or rock.

The input features are numerical audio measurements that could be available from an audio-analysis process before the genre label is known. Song titles, artist names, and genre labels are not used as predictors.

The primary evaluation metric is macro F1-score because it gives equal weight to performance across the five genres. I also report accuracy to measure the overall proportion of correctly classified tracks.

## Baseline Model

My baseline model is a multiclass Logistic Regression classifier using two quantitative features: `energy` and `danceability`.

Both features were standardized using `StandardScaler` within an sklearn Pipeline. No nominal or ordinal predictors were used, so categorical encoding was unnecessary.

I used a stratified 80/20 training-test split and evaluated the model on held-out observations.

**Baseline results:**

| Metric | Score |
|---|---:|
| Accuracy | 54.15% |
| Macro F1-score | 0.5329 |

These results demonstrate that energy and danceability contain useful information about musical genre. However, the model still misclassified nearly 46% of test tracks, suggesting that two numerical features were insufficient for reliable genre prediction.

## Final Model

To improve performance, I expanded the feature set to include `speechiness`, `acousticness`, `instrumentalness`, and `loudness`, in addition to energy and danceability.

I also engineered two interaction features:

- **Energy × Danceability:** Captures songs that are simultaneously energetic and danceable.
- **Acousticness × Instrumentalness:** Captures songs that are both acoustic and primarily instrumental.

These interactions were chosen because musical characteristics may be more informative in combination than individually.

I used a Random Forest classifier, which can model nonlinear relationships and interactions between features.

I performed hyperparameter tuning using `GridSearchCV` with three-fold cross-validation, optimizing macro F1-score. The search considered the number of trees, maximum tree depth, and minimum number of samples per leaf.

The best configuration was 100 trees, unrestricted maximum depth, and a minimum of one sample per leaf.

**Model comparison:**

| Metric | Baseline | Final |
|---|---:|---:|
| Accuracy | 54.15% | 78.92% |
| Macro F1-score | 0.5329 | 0.7902 |

The final model achieved a cross-validation macro F1-score of approximately 0.7614 and a held-out test macro F1-score of 0.7902.

Compared with the baseline, accuracy improved by approximately **24.77 percentage points**, and macro F1-score increased by approximately 0.2573.

This suggests that a richer combination of audio features and a more flexible classification algorithm can distinguish the selected musical genres more effectively. Since both the algorithm and features changed, the improvement cannot be attributed to any individual engineered feature alone.

## Fairness Analysis

I investigated whether my final model performed equally well on songs with different acousticness levels.

I divided the held-out test data into two groups:

- **High acousticness:** Scores greater than 0.5.
- **Low acousticness:** Scores less than or equal to 0.5.

**Null Hypothesis:** Classification accuracy is equal across the two acousticness groups.

**Alternative Hypothesis:** Classification accuracy differs between the groups.

My evaluation metric was accuracy, and the test statistic was the absolute difference in group accuracy.

| Group | Tracks | Accuracy |
|---|---:|---:|
| High acousticness | 402 | 84.08% |
| Low acousticness | 575 | 75.30% |

The observed difference was approximately **8.78 percentage points**.

Using a permutation test with 1,000 simulations, I obtained a p-value of 0.001. At a significance level of 0.05, I rejected the null hypothesis.

The model performed significantly better on high-acousticness tracks. One possible explanation is that these groups have different genre compositions, and some genres may be easier to classify than others.

This analysis evaluates consistency across musical characteristics, rather than demographic fairness.

### Classification Accuracy Difference

<iframe src="assets/fairness-test.html"
width="100%" height="500" frameborder="0"></iframe>

## Conclusion

This project demonstrates that numerical audio characteristics can predict musical genre with meaningful accuracy, although the boundaries between genres are not perfectly defined.

My baseline model achieved 54.15% accuracy using only energy and danceability, while the final Random Forest model achieved **78.92% accuracy** using additional audio features and engineered interactions.

The exploratory analysis showed that genres often share individual characteristics. For example, hip-hop, electronic, and rock had similar energy distributions, but their differences in danceability and speechiness provided additional information.

The project also revealed limitations in the data, including missing tempo measurements, repeated recordings, and songs associated with multiple genres.

Finally, the fairness analysis found that classification accuracy differed significantly between high- and low-acousticness tracks.

Overall, these findings suggest that numerical audio characteristics can capture important distinctions between genres, but genre classification remains imperfect because music is diverse, overlapping, and not always well represented by mutually exclusive labels.
