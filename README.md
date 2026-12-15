# What Drives the Price of a Car?

Practical Application II for the UC Berkeley Professional Certificate in Machine Learning and Artificial Intelligence. The goal is to find what makes a used car more or less expensive and give recommendations to a used car dealership.

**Notebook:** [prompt_II.ipynb](prompt_II.ipynb)

The analysis follows the CRISP-DM framework and uses a Kaggle dataset of 426,880 used car listings.

## Data Cleaning

- Removed duplicate listings of the same car (repeated VINs).
- Kept prices from \$1,000 to \$100,000, model years from 1990, and odometer readings from 100 to 300,000 miles.
- Dropped `id`, `VIN`, `model`, `region`, `state` and `size`, and filled missing categories with `unknown`.
- Created `age` from `year` and used the log of price as the target. This left 198,590 cars.

## Models

All models predict the log of price. The grid searches use 5-fold cross-validation, and the models are compared on a 20% test set.

| Model | Test MSE (log price) | Average error |
|---|---|---|
| Baseline (mean price) | 0.707 | \$9,207 |
| Linear regression: age + odometer | 0.362 | \$6,346 |
| Linear regression: all features | 0.189 | \$4,146 |
| **Ridge + polynomial features (GridSearchCV)** | **0.177** | **\$4,037** |
| Lasso + polynomial features (GridSearchCV) | 0.177 | \$4,037 |

## Summary of Findings

- **Age and mileage are the biggest drivers of price.** A car loses about 6% of its price for each year of age and about 4% for each 10,000 miles.
- **Trucks and 4wd vehicles are worth more.** Pickups and trucks are priced about 40% higher than sedans, and 4wd about 30% higher than fwd.
- **Bigger engines are worth more.** 6 cylinders are about 20% higher than 4 cylinders, and 8 cylinders about 49% higher.
- **Brand matters.** Toyota and Lexus hold their price well. Nissan, Hyundai and Kia are priced 14% to 18% below a similar Ford.
- **Poor condition and bad titles are expensive.** Fair condition lowers the price by about 41%, and a rebuilt or salvage title by 20% to 23%.
- **Color does not matter.** All colors are within about 6% of each other.

![Feature importance](images/feature_importance.png)

## Recommendations

1. When buying inventory, look at age and mileage first.
2. Stock more pickups, trucks and 4wd vehicles if local demand supports it.
3. Prefer brands that hold their price, such as Toyota, Lexus and Honda.
4. Avoid cars in fair condition or with rebuilt or salvage titles, unless they can be bought at a large discount.
5. Do not pay more for a car because of its color.

## Next Steps

- Clean the `model` column so cars can be compared at the model and trim level.
- Add the dealership's own cost and sale data to study profit and not only price.
- Repeat the analysis with newer listings, because this data is from 2021 and the prices are asking prices, not sale prices.
