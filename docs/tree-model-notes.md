# Tree Model Baseline Notes

## Decision Tree (`DecisionTreeClassifier`)

**What it is:** A single interpretable tree using recursive feature splits.

**Pros**
- Fast to train on small/medium datasets.
- Easy to explain and visualize.
- Good first sanity-check baseline.

**Cons**
- Unstable and high-variance.
- Often lower accuracy than ensembles.
- Can overfit quickly without constraints.

## Random Forest (`RandomForestClassifier`)

**What it is:** Bagged ensemble of many trees with feature randomness.

**Pros**
- Strong default baseline for tabular data.
- More stable than one tree.
- Handles nonlinear feature interactions.

**Cons**
- Larger model size and slower inference.
- Less interpretable than a single tree.
- May underperform boosting on structured tabular tasks.

## XGBoost (`XGBClassifier`)

**What it is:** Gradient-boosted decision trees with optimized training and regularization.

**Pros**
- Strong predictive performance on tabular datasets.
- Rich regularization and tuning options.
- Mature ecosystem and feature importance tooling.

**Cons**
- More hyperparameters to tune.
- Can overfit if unconstrained.
- Longer training than simpler baselines.

## LightGBM (`LGBMClassifier`)

**What it is:** Histogram-based gradient boosting with leaf-wise growth for speed.

**Pros**
- Very fast training on large datasets.
- High performance with good defaults.
- Efficient memory usage.

**Cons**
- Can overfit small datasets with aggressive leaf-wise growth.
- Some settings are less intuitive for beginners.
- Requires careful categorical handling depending on workflow.

## CatBoost (`CatBoostClassifier`)

**What it is:** Gradient boosting with strong handling for categorical features and ordered boosting.

**Pros**
- Excellent handling for categorical-heavy data.
- Good default performance with less tuning.
- Robust to many preprocessing pitfalls.

**Cons**
- Training can be slower than LightGBM in some settings.
- Larger dependency footprint.
- Less commonly used in some production stacks than XGBoost/LightGBM.
