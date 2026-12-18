# Single-Layer Perceptron on Iris

A coursework notebook implementing a sigmoid single-layer classifier manually for binary classification of Iris setosa and Iris versicolor.

## Method

- NumPy-based forward computation and per-sample weight updates.
- Squared-error loss and sigmoid activation.
- Fixed training/validation split of 80 and 20 samples, respectively.
- Five training epochs with explicit intermediate calculations.
- Comparison with the course spreadsheet and plots of training/validation accuracy and loss.

The notebook adjusts three feature values to match the spreadsheet used in the assignment. The results therefore describe that specific exercise, rather than a benchmark on the unmodified Iris dataset.

## Run

Install Jupyter and the required Python libraries:

```bash
python -m pip install jupyter numpy pandas matplotlib scikit-learn
jupyter notebook slp_iris.ipynb
```

Open [slp_iris.ipynb](slp_iris.ipynb) and run the cells in order.
