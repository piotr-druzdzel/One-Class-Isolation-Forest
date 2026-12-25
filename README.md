# Isolation forest: how quickly can a point be cut off?

**Split the data at random, again and again. A lonely point is alone after a few cuts, a point in a crowd needs many. This notebook tests the idea on 10 outliers among normal points, and shows how much the answer depends on chance.**

![Left: map of the anomaly score, light inside the cloud and darker outside, with cross-shaped bands. Right: share of outliers found for each contamination level, with a wide band over 20 forests.](images/isolation-forest.png)

## What it shows

- **The seed can decide the result.** With `contamination = 0.01`, twenty forests that differ only in the random seed find between 1 and 8 of the 10 outliers, 2.5 on average. From 0.05 on, all of them find 8, at the price of about 260 alarms.
- **Good ranking, poor alarms.** The ROC AUC is 0.91, which sounds fine, yet the average precision is 0.04: many normal points at the edge of the cloud score higher than the outliers.
- **The reason is visible in the map.** Every cut is parallel to an axis, so the score forms a cross instead of following the diagonal cloud. The outliers sit in one of its lighter arms.
- **On these data a [one-class SVM](https://github.com/piotr-druzdzel/One-Class-SVM) does better**: it follows the shape of the cloud and finds 8 of 10 with 42 alarms.

The code is in [IsolationForest.ipynb](IsolationForest.ipynb).

## Run it

```bash
pip install -r requirements.txt
jupyter lab
```

## Source

The data set and the starting point follow Jason Brownlee's tutorial [One-Class Classification Algorithms for Imbalanced Datasets](https://machinelearningmastery.com/one-class-classification-algorithms/).
