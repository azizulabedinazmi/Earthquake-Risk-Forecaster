# Research plan

Written on 2026-12-23, after checking the catalogue and before any model was trained or scored. Later changes are listed at the end, with the
reason.

## Question

Nobody can predict the day and place of an earthquake. A yearly risk map is a smaller promise: which parts of the world will probably have a
magnitude 5.5+ earthquake next year? Such maps can look very good, because most of the planet almost never has one. So the question is not only
how well a machine learning map does, but how much of that is more than counting where earthquakes have already been.

## Data

USGS catalogue (ANSS ComCat), event type "earthquake", magnitude 5.0 and above, whole world, 1 January 1973 to 22 December 2026, downloaded on
2026-12-23 and frozen as `data/usgs_m5_1973_2026.csv.gz` (89,839 earthquakes, SHA-256 `07858d3b1bef66e23d1304630237668f227f61592c15eee1b0822378600eea57`).

Known before any model was trained:

- Between 312 and 714 of them a year are M5.5+ (full years).
- On a grid of 2 x 2 degree cells (16,200 cells), 189 to 299 cells a year had at least one M5.5+ between 1973 and 2017: under 2% of the grid.
- 1,864 cells had one at any time in 1973 to 2017. In 2000 to 2017, 8 to 32 cells a year had their first since 1973.
- The kind of magnitude changed over time (mb and Ms in the 1970s, moment magnitudes later), so old and new M5.5 are not exactly the same.
- Yearly totals of the test years were seen in the check above. No hit cells, maps or scores of 2018 or later were looked at.
- The project idea came with a result from someone else: the riskiest 5% of cells held 79% of the cells hit in 2018 to 2025. H1 is therefore a
  replication.

## Setup

- **Label:** did the cell have an M5.5+ earthquake (any depth) in that calendar year?
- **Features for year Y use only years before Y.** The history starts in 1973.
- **Split by time:** train 2000 to 2014, choose settings on 2015 to 2017, test once on 2018 to 2025. 2026 is not over (nine days missing), so
  it is scored separately and decides nothing.

## Models

1. **Area:** every place equally likely, so a cell counts by its surface.
2. **Counting:** the cell's own average number of M5.5+ per year so far. No learning.
3. **Smoothed counting:** the same counts spread over the neighbours with one Gaussian kernel, the classic seismology baseline. Its width is
   chosen from 50, 75, 100, 150, 200 and 300 km by log loss on 2000 to 2014.
4. **Logistic regression** on the features of model 5, after a log transform.
5. **Boosted trees (main model):** `HistGradientBoostingClassifier`, 90 trees, on nine features: average per year so far, last year, and last five
   years, each for the cell itself and smoothed over about 250 km and 700 km.
6. **Boosted trees with small earthquakes:** model 5 plus the same nine features for M5.0 to 5.4.

Models 2 and 3 are turned into probabilities by a logistic regression on the log rate, fitted on 2000 to 2014, so that all models can be
compared by log loss. This does not change their ranking of cells. Learning rate, leaf count and leaf size of model 5 are chosen by log loss on 2015 to 2017,
and model 6 uses the same settings.

## Scores

Main score: **capture**, the share of hit cells that fall inside the riskiest 5% of cells (810 of 16,200), ranked separately each year and
pooled over the test years. Also ROC AUC, average precision, log loss, capture at other map sizes, and calibration.

Intervals: 2,000 bootstrap samples of 10 x 10 degree blocks, keeping all years of a block together, because neighbouring cells and successive years
are not independent. Differences between models use the same samples for both.

## Hypotheses and pass rules

All on 2018 to 2025.

| | Hypothesis | Passes if |
|---|---|---|
| H1 | The riskiest 5% of cells hold most of the hits | Capture of model 5 >= 75% |
| H2 | The model beats counting | Capture, model 5 minus model 2, >= 2 points, paired interval above 0 |
| H3 | The model beats smoothed counting | Capture, model 5 minus model 3, >= 1 point, paired interval above 0 |
| H4 | Small earthquakes help | Capture, model 6 minus model 5, >= 1 point, paired interval above 0 |
| H5 | Aftershocks flatter the score | Capture of all hits minus capture of cells hit by a mainshock, >= 5 points |
| H6 | The degree grid flatters the score | Capture in 5% of the cells minus capture in 5% of the Earth's surface, >= 2 points |

For H5, aftershocks and foreshocks are removed with the Gardner and Knopoff (1974) windows applied to the M5.0+ catalogue; the model is not retrained. For H6, cells
are ranked by risk per square kilometre and added until they cover 5% of the surface.

A failed hypothesis is reported as failed.

## The 2027 map

After the test, the model with the lowest log loss on 2015 to 2017 (of models 3 to 6) is refitted on 2000 to 2025 and used to make a map for 2027, published
before 2027 starts, with a checksum. It will be scored with the same rules when the year is over. Its features miss 23 to 31 December 2026.

## Changes after 2026-12-23

All made on 2026-12-23, after the first scoring run. None of them changed the outcome of a hypothesis.

- **scikit-learn is pinned to 1.6.1**, the version on Kaggle. The first run on my computer used 1.10.0. There the settings search picked a leaf size of 50, not 200, and the
  main model's capture was 80.5%, not 80.7%. With 1.10.0 the same two hypotheses pass and the same four fail.
- **Smoothed features are rounded to nine decimals**, because rounding noise in the last digits differed between computers and moved a few numbers by 0.1 points.
  Kaggle and my computer now give the same numbers and the same 2027 file.
- **Added after seeing the results:** the breakdown by how often a cell was hit before, the list of missed M7+ earthquakes, and the ablations. The paper calls them
  exploratory.
