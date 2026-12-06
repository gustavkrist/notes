## Data Partitioning Methods

1. Resubstitution
    - Train classifier $D$ on $Z$ and test it on all of $Z$ - Makes it biased to $Z$ (resubstitution error)
2. Hold-out
    - Split $Z$ into three parts - two for training, one for testing
3. $k$-fold Cross Validation
    1. Pick $k$, divide $Z$ randomly into $k$ evenly sized splits
    2. Train on $k-1$ splits, test on the one not trained on
    3. Report average scores
4. Leave-one-out
    - $k$-fold but with $k=|Z|$
    - Train on all except one point, test on that poi
    - Good for very small data sets
5. Bootstrap
    - Randomly sample data with replacement
    - Generate training set of desired size
    - Test set is what is not in training set

## Evaluation Metrics

- Accuracy
- Sensitivity (Recall): True positive rate
    - Proportion of positive classes correctly identified
- Specificity: True negative rate
    - Proportion of negative classes correctly identified
- Precision
    - Proportion of classified positive classes that are actually positive
- TP rate: Recall
- FP rate: Proportion of negative classes that were classified as positive

> [!NOTE]
> Use recall to correctly identify every positive class
> Use precision to avoid false positives

### ROC Curve

- Shows trade-off between TPR and FPR
- Area under the curve is a measure of accuracy
    - Closer to 0.5 is less accurate

## Classification Issues

### Data preparation issues

- Data cleaning
- Relevance analysis (feature selection)
- Data transformation (generalize, normalize)

### Evaluating Classification Methods

- Prediction accuracy
- Speed and scalability
    - Time to train/predict with model
- Robustness (handling noise, missing values)
- Interpretability
- Goodness of rules
    - Decision tree size
    - Compactness of rules
- Overfitting

## Approaches for classification

> [!NOTE] Lazy vs Eager learning
> - Lazy learning: Stores training data (possibly minor processing) and uses them for classification
>     - Less training time, more prediction time
>     - Example: Classifying points using instances of points
> - Eager learning: Constructs classification model from training data before receiving new (test) data to classify
>     - More training time, less prediction time
>     - Example: Classifying points using decision boundaries

### 1R Classification

- Learns 1-level decision tree
- One attribute may do all the work
- Error rate: proportion of instances that do not belong to the majority class of their corresponding branch.
- Choose attribute with lowest error rate
- Algorithm:
    1. For each attribute, make a rule:
        1. Count how often each class appears
        2. Find most frequent class
        3. Make the rule assign that class to this attribute-value
    2. Calculate the error rate of the rules
    3. Choose rules with smallest error rate

![[Pasted image 20261205012454.png]]
### Decision Tree

- Node is a test
- Branch is an outcome of a test
- Leafs are labels
- Two phases:
    - Tree construction
        - All samples at the root at the start, partition based on selected attributes and criterion
    - Pruning
        - Identify and remove branches that reflect noise or outliers

![[Pasted image 20261205012737.png]] ![[Pasted image 20261205012746.png]]
- Attributes are categorical (continuous attributes are discretized in advance)
- Attributes for tests selected based on metric i.e. ==information gain==
- Stop when:
    - All samples in node belong to same class
    - No more attributes for further partitioning
    - No more samples left
- Can extract classification rules from tree of IF-THEN form
    - One rule for each path from the root
    - Each attribute-value pair along each path from root to leaf form a conjunction

#### Strengths

- Easy to understand
- Maps nicely to set of rules
- No prior assumptions about data
- Process both numerical and categorical data
- Faster than neural networks

#### Weaknesses

- Output attribute must be categorical
- Limited to one output attribute
- Unstable algorithms
- Can be complex trees when created from numeric datasets

### Bayes

- Probabilistic prediction
- Predicts class membership probabilities (not just yes/no)
- NB has comparable performance to DT
- Conditional probabilities
- Pros:
    - Easy to implement
    - Good results in most cases
    - No separate train/test data needed
- Cons:
    - Assumes all variables are independent (rarely true)

### ANN

- One neuron sets up a straight-line decision boundary
- Only works for linearly separable datasets
- Need a network -> multi-perceptron
- Any boolean function can be represented with NN with one layer
- Any bounded continuous (doesn't go to infinity) function can be represented with multiple layers

### SVM

- Nonlinear mapping to transform original data to higher dimension (kernel)
- Searches for linear optimal separating hyperplane
- Uses support vectors (points) and margins to find hyperplane

### KNN

- Stores training samples and delays processing until a new instance must be classified (lazy)
- All data points in euclidian space
- Nearest neighbor in form of euclidian distance