# Rock or mine? Sonar signal classification

Fits a logistic regression classifier to distinguish rock and mine sonar returns from 60 signal measurements.

## Data

Use the included [sonar.csv](sonar.csv). Each headerless row has 60 measurements followed by a class label, R for rock or M for mine.

## Run the [notebook](sonar_classifier.ipynb)

From the repository root, activate a fresh Python environment and run

```sh
python -m pip install -r requirements.txt
python -m jupyter lab sonar_classifier.ipynb
```

Run the cells from top to bottom to regenerate the outputs.

## Interpreting the results

The notebook compares training and test accuracy, then classifies one example. Preserve the original order of all 60 measurements when replacing that example.
