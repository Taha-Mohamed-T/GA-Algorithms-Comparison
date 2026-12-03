# Genetic Algorithm: Python vs NumPy vs PyTorch vs PyGAD

Comparing the same Genetic Algorithm implemented four ways, in accuracy and speed.

## Experiment 1: SVM hyperparameter tuning
Dataset: Breast Cancer (scikit-learn). The GA searches for the best SVM hyperparameters.

| Implementation | Accuracy | Time (s) |
|---|---|---|
| Pure Python | 0.9807 | 15.14 |
| NumPy | 0.9825 | 16.07 |
| PyTorch | 0.9825 | 15.27 |
| PyGAD | 0.9807 | 19.48 |

Most of the time goes into training the SVM, so the implementation differences are small here.

## Experiment 2: Speed benchmark (Rastrigin function)
| Implementation | Time (s) |
|---|---|
| Pure Python | 3.455 |
| NumPy | 0.174 |
| PyTorch (CPU) | 0.178 |

Vectorization gives about 20x speedup. PyTorch matches NumPy on CPU. GPU not tested yet.

## Run
```
pip install numpy torch pygad scikit-learn
python ga_comparison.py
```

## Author
Taha Mohamed
