# ml-from-scratch

Machine learning models built from scratch in NumPy, each checked against scikit-learn.

## Linear regression

Trained with gradient descent, for any number of features.

| Diabetes dataset (442 patients) | Test MSE |
|---|---|
| Baseline: always guessing the average | 5361.5 |
| My model | 2889.9 |
| scikit-learn | 2900.2 |

My model matches scikit-learn. The small gap is there because I stopped after 1,000 steps, just before it fully converged.

### What I learned

- The gradient tells each weight which way to move, and the learning rate sets how far
- If the learning rate is too high, the loss explodes instead of falling
- Without feature scaling, no single learning rate suits every weight

## Files

- `linear_regression.ipynb`: the model, the scaling experiment and the comparison with scikit-learn
