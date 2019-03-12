To validate your model following techniques are available:
### K-Fold Validation
It is running k-fold cross-validation. It accepts parameters: 
* k_folds - the number of folds in cross-validation. The default is set to 5.
* stratify - decides if samples will be distributed equally in classes between training and validation subsets.  It is available only for classification tasks. The default is set to False.
* shuffle - decides if shuffle samples before training, The default set to True.
* random_seed - a seed

### Split Validation
It accepts parameters: 
* train_ratio - what ratio of samples should be used for training. Should be in 0 - 1 range.
* stratify (available only for classification tasks)
* shuffle

### Validation with Dataset