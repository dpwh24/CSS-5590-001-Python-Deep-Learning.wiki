# In Class Programming 4

## Cross-Validation
Using the iris dataset, the features, in iris.data, are assigned to X and the classes, in iris.target, are assigned to Y for both training and test data. The data is split 60-40 training to testing data.

```python
# import the iris dataset
iris = datasets.load_iris()

# split the data into training and test data
X_train, X_test, y_train, y_test = train_test_split(iris.data, iris.target, test_size=0.4, random_state=0)
```

## Naive Bayes
A reference to the Naive Bayes model is obtained and a model is fit to the training data. The accuracy of the model is then assessed against the training and test data.

```python
# get a reference to the Naive Bayes method and fit a model using the training data
nb = GaussianNB()
nb.fit(X_train, y_train)
# print the accuracy scores of the model when evaluated against the training and test datasets
print("Accuracy of Naive Bayes classifier on training set: {:.2f}".format(nb.score(X_train, y_train)))
print("Accuracy of Naive Bayes classifier on test set: {:.2f}".format(nb.score(X_test, y_test)))
```

## SVM
A model is fit using both a linear and Radial Basis Function kernels on the training data. The accuracy of each version is then assessed using the testing data.

```python
# fit an SVM model using a linear kernel to the training data
clf = SVC(kernel='linear', C=1).fit(X_train, y_train)
# print the accuracy scores of the model when evaluated against the training and test datasets
print("Accuracy of SVM classifier on training set: {:.2f}".format(clf.score(X_train, y_train)))
print("Accuracy of SVM classifier on test set: {:.2f}".format(clf.score(X_test, y_test)))

# NB performs worse than SVM as it assumes independence between features. SVMs determine a linear
# decision boundary between classes in higher dimensions.

# fit an SVM model using a linear kernel to the training data
clf2 = SVC(kernel='rbf', C=1).fit(X_train, y_train)
# print the accuracy scores of the model when evaluated against the training and test datasets
print("Accuracy of SVM-RBF classifier on training set: {:.2f}".format(clf2.score(X_train, y_train)))
print("Accuracy of SVM-RBF classifier on test set: {:.2f}".format(clf2.score(X_test, y_test)))
```

## Output
| Method | Accuracy |
| --- | --- |
| NB - Training | 98% |
| NB - Test | 93% |
| SVM-Linear - Training | 99% |
| SVM-Linear - Test | 97% |
| SVM-RBF - Training | 98% |
| SVM-RBF - Test | 95% |

![](https://github.com/Viral1101/CSS-5590-001-Python-Deep-Learning/blob/master/ICP4/Capture.PNG)

## Naive Bayes vs. SVM
Naive Bayes assumes that the features are independent of each other when they may not be, it is _naive_ of this interaction. SVM models the data on higher dimensions and looks for a linear boundary between classes, which may be represented non-linearly at lower dimensions.

## RBF vs. Linear
The linear SVM kernel uses parametric model, the RBF kernel is non-parametric. The iris data appears to have a strong linear component, making the parametric method more appropriate.