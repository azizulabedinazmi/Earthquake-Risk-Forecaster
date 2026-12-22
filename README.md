<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Banner: Earthquake Risk Forecaster, a seismograph trace running into a globe of risk cells"/>
</p>

<p align="center">
  <a href="https://www.kaggle.com/code/azizulabedinazmi/earthquake-risk-forecaster"><img src="assets/badges/kaggle.svg" alt="Kaggle notebook"/></a>
  <a href="Earthquake-Risk-Forecaster-Paper.pdf"><img src="assets/badges/paper_pdf.svg" alt="Paper PDF (two-column)"/></a>
  <a href="https://www.python.org/"><img src="assets/badges/python.svg" alt="Python"/></a>
  <a href="https://scikit-learn.org/"><img src="assets/badges/scikit-learn.svg" alt="scikit-learn"/></a>
  <a href="LICENSE"><img src="assets/badges/license.svg" alt="MIT licence"/></a>
  <a href="https://orcid.org/0009-0003-5269-6900"><img src="assets/badges/orcid.svg" alt="ORCID 0009-0003-5269-6900"/></a>
</p>

**I trained a model to say which parts of the world will probably have a strong earthquake next year. In eight years it had never seen, the
riskiest 5% of its map held 80.7% of the places that were hit. Then I ranked the same places by counting their past earthquakes, with no
machine learning: 80.2%.**

<p align="center">
  <a href="https://earthquake-risk-forecaster.vercel.app"><b>Spin the globe</b></a> ·
  <a href="https://www.kaggle.com/code/azizulabedinazmi/earthquake-risk-forecaster"><b>Run the notebook</b></a> ·
  <a href="Earthquake-Risk-Forecaster-Paper.pdf"><b>Read the paper</b></a>
</p>

<p align="center">
  <img src="figures/globe.gif" width="62%" alt="A spinning globe with the forecast risk of a magnitude 5.5+ earthquake in 2027"/>
</p>

This is a risk forecast, not a prediction. It can't give the day or place of the next earthquake, and a low number does not mean a place is
safe. For official information use the [USGS](https://earthquake.usgs.gov) or your national agency.

## What I found

The world is cut into 16,200 cells of 2 by 2 degrees. A cell is "hit" in a year if it has at least one M5.5+ earthquake. The models learned
from 2000 to 2014, were tuned on 2015 to 2017, and were tested on 2018 to 2025.

| Map | Hits inside the riskiest 5% | ROC AUC | Bits per hit cell |
|---|---|---|---|
| Every place equal | 5.0% | 0.708 | 0 |
| Counting past earthquakes | 80.2% (75.4 to 84.0) | 0.957 | 3.22 |
| Smoothed counting | 80.8% (75.7 to 84.7) | 0.973 | 3.43 |
| Logistic regression | 80.9% (75.8 to 85.0) | 0.970 | 3.36 |
| **Boosted trees (main model)** | **80.7%** (75.9 to 84.5) | 0.973 | 3.49 |
| Boosted trees with small earthquakes | 81.4% (76.6 to 85.1) | **0.975** | **3.55** |

- **Machine learning barely beats counting.** The trees catch 0.5 points more, and the interval (-0.1 to 1.0) includes zero. They do give
  better probabilities, which is what the bits column measures.
- **The map remembers, it does not foresee.** Places hit in at least one of every ten past years are caught 98 to 100% of the time. In places
  with no M5.5+ since 1973 there were 105 hits, and the riskiest 5% held none of them.
- **It missed some of the worst.** The cell of the 2023 Türkiye earthquake ranked 1,270th, and the cut is at 810. Of 111 earthquakes of
  M7 or more, 17 fell outside.
- **The degree grid flatters the score.** Cells shrink towards the poles, so 5% of the cells is 6.7% of the Earth's surface. With exactly 5%
  of the surface the trees catch 73.7%.

I fixed six hypotheses and their pass rules before training ([RESEARCH_PLAN.md](RESEARCH_PLAN.md)). Two passed and four failed. All six are in
the paper as they came out.

<p align="center">
  <img src="figures/fig_groups.png" width="70%" alt="Hit cells by how often the cell had been hit before, and the share caught by the map"/>
</p>

## The map for 2027

[`forecast/forecast_2027.csv`](forecast/forecast_2027.csv) gives the chance for every cell. It was published in December 2026, before the
year began, so it can fail in public. It expects about 273 hit cells. If fewer than 75% of the hit cells fall in its top 810, it failed.

```
SHA-256  674760951b1244c196220a75c53fa3eb246110e88ff28d03bfd0650b8d0ad4af
```

The notebook has the function that scores it. Anyone can run it in January 2028.

<p align="center">
  <img src="figures/fig_map2027.png" width="92%" alt="World map of the chance of an M5.5+ earthquake per cell in 2027"/>
</p>

## The app

Play the years 2018 to 2026 and watch the earthquakes land on a map made from earlier years only. Zoom in, check your city, or hide the map,
place ten pins yourself and see who catches more. **[Open the app](https://earthquake-risk-forecaster.vercel.app)**. It works on a phone
too, and there is a copy on [Hugging Face](https://huggingface.co/spaces/azizulabedinazmi/earthquake-risk-forecaster).

## Run it yourself

The whole study is **one notebook**, [`earthquake-risk-forecaster.ipynb`](earthquake-risk-forecaster.ipynb): data checks, features, models,
statistics, figures, the 2027 map, the app's data and every number in the paper. Only the app's web page lives outside it.

**Looking for the model code?** It is in that notebook too: the logistic regression and the boosted trees
(scikit-learn's `HistGradientBoostingClassifier`), their training, tuning and test. The app only shows the results, so it has no model code.

1. Open it [on Kaggle](https://www.kaggle.com/code/azizulabedinazmi/earthquake-risk-forecaster) and press **Copy & Edit**. The
   [data](https://www.kaggle.com/datasets/azizulabedinazmi/earthquake-risk-forecaster-data) is already attached.
2. Turn the internet on, so that it can install the scikit-learn version the numbers were made with. A CPU is enough.
3. Run all cells. It takes about two minutes.

| Folder | What is in it |
|---|---|
| [`forecast/`](forecast) | the 2027 map and its checksum |
| [`data/`](data) | the frozen USGS catalogue, 89,839 earthquakes of M5.0+ from 1973 to 22 December 2026 |
| [`figures/`](figures), [`results/`](results) | figures and all scores, written by the notebook |
| [`paper/`](paper) | LaTeX source of the paper and the [reference check](paper/references_check.md) |
| [`huggingface/`](huggingface) | the app |

## Limits

- Fifty years is short. Many faults rest for centuries between large earthquakes.
- A hit is any M5.5+ epicentre, at any depth, on land or under the sea. It says nothing about shaking or damage.
- The models see past epicentres only, no strain rates or faults, and a yearly map can't follow an aftershock sequence.

## Cite

```bibtex
@misc{azmi2026earthquakerisk,
  author       = {Azmi, Azizul Abedin},
  title        = {The Map Remembers, It Does Not Foresee: Machine Learning Barely Beats Counting in Yearly Earthquake Risk Maps},
  year         = {2026},
  howpublished = {\url{https://github.com/azizulabedinazmi/Earthquake-Risk-Forecaster}},
  note         = {Preprint. Author ORCID: 0009-0003-5269-6900},
  orcid        = {0009-0003-5269-6900}
}
```

## Licence and thanks

Code: MIT. Earthquakes: USGS ANSS Comprehensive Catalog, public domain. Countries: Natural Earth, public domain. Plate boundaries in the app:
Bird (2003), converted by Hugo Ahlenius (ODC-By). Satellite and relief images: NASA. Globe: [Globe.gl](https://github.com/vasturiano/globe.gl)
(MIT). Font: Chakra Petch (OFL).

How AI tools were used is stated in the paper.
