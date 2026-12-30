# California Housing Price Prediction (Linear Regression)

This is a basic project I made for learning purposes.

I used the California Housing dataset to predict the typical house price in a district from its income, housing, population, and location data. The notebook covers looking at the data, preparing it, training a model, and comparing its predictions with the actual values.

Dataset: California Housing, from scikit-learn's built-in datasets.

## The data

The dataset has 20,640 California districts, eight input features, and one target: median house value. The target is recorded in units of $100,000, so a value of 4.5 represents about $450,000. These are district-level figures, not prices for individual houses.

| Feature | What it describes |
| --- | --- |
| `MedInc` | Median income |
| `HouseAge` | Median house age |
| `AveRooms` | Average rooms per household |
| `AveBedrms` | Average bedrooms per household |
| `Population` | District population |
| `AveOccup` | Average people per household |
| `Latitude`, `Longitude` | Location |

The district's median house value is the middle value when its house values are ordered from lowest to highest. The model uses the other columns to estimate that value for a district.

## What I did

I first plotted each feature against house value to get a sense of the data. Income showed the clearest trend. The plots also showed a few extreme values and a visible cap at 5.0 ($500,000) for the target.

I removed 288 rows with extreme feature values, about 1.4% of the dataset. One example had 1,243 people per household. Before removing these rows, `SGDRegressor` produced unstable weights, including a weight near -66 for `AveOccup`.

Next, I standardized the features with `StandardScaler` and trained a linear regression model using `SGDRegressor`. The model learns a weight for each feature and an intercept, then uses them to predict house value. I compared its predictions with the recorded values in the notebook's plots.

Finally, I added squared terms for income, latitude, and longitude to check whether they improved the fit.

## Results

| Model | Training cost |
| --- | ---: |
| Original eight features | 0.2244 |
| Original features plus three squared terms | 0.2237 |

The cost here is half the average squared error. Adding the squared terms made only a small difference, about 0.3%. The predictions follow the main pattern of the recorded prices, although they miss some of the variation.

Some of the largest weights from the model using standardized features were:

| Feature | Weight |
| --- | ---: |
| `MedInc` | +0.84 |
| `Latitude` | -0.92 |
| `Longitude` | -0.85 |
| `AveOccup` | -0.26 |

The intercept was 2.064. Higher income generally pushed the prediction up in this model. The location weights also had a large effect, but a single weight does not tell the whole story of how prices vary across California.

## A few things to keep in mind

These costs were calculated on the training data. I did not use a separate test set, so they do not show how well the model would perform on new districts. House values are capped at $500,000 in the dataset, which hides differences among more expensive districts. Linear regression also has trouble capturing sharp changes in price across locations.

The outlier cutoffs came from inspecting the plots. Features such as rooms and bedrooms are related to each other, so their weights should not be read as independent effects.

## How to run

```bash
pip install numpy matplotlib scikit-learn jupyter
```

Open `california_housing_regression.ipynb` in Jupyter and run the cells.

**Tools:** Python, NumPy, Matplotlib, scikit-learn.
