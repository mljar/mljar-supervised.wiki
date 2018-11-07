To validate your model following techniques are available:
### K-Fold Validation
It is running k-fold cross validation. It accepts parameters: 
* k_folds - number of folds in cross validation. Default is set to 5.
* stratify (available only for classification tasks). Default is set to False.
* shuffle - 

### Split Validation
It accepts parameters: 
* train_ratio - what ratio of samples should be used for training. Should be in 0 - 1 range.
* stratify (available only for classification tasks)
* shuffle

### Validation with Dataset