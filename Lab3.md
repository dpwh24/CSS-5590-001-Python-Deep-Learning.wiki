# Lab 3
## Introduction
This lab will use machine learning and deep learning to classify a variety of tasks. The methods focused on will be linear regression, logistic regression, Convoluted Neural Network, and Long Short Term Memory. TensorBoard is also used in this exercise to visualize the process.

Problems 1-3 are done by Josh Reeves, 4-6 are done by Dave Walsh.

## Linear Regression

## Logistic Regression

## Image Classification

## Text Classification (CNN)

### Objective
Construct a CNN to classify the movie reviews dataset found on Kaggle https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data.

### Approach
The data is loaded in as a tab-delimited CSV into a panda dataframe. Only the phrase and sentiment columns are needed, so they are selected.
```python
train = pd.read_csv('./train.tsv', delimiter='\t', encoding='utf-8')
train = train[['Phrase', 'Sentiment']]
```

The phrases then need to be tokenized and then encoded into a numerical sequence. Then, each sequence is padded to match the max length of any given sequence. In this example, the length is 46.
```python
max_features = 2000
tokenizer = Tokenizer(num_words=max_features, split=' ')
tokenizer.fit_on_texts(train['Phrase'].values)
X = tokenizer.texts_to_sequences(train['Phrase'].values)
X = pad_sequences(X)
```

The sentiments are then also encoded.
```python
labelencoder = LabelEncoder()
integer_encoded = labelencoder.fit_transform(train['Sentiment'])
y_train = to_categorical(integer_encoded)
num_classes = y_train.shape[1]
```

The dataset is then split into training and test data sets.
```python
seed = 42
numpy.random.seed(seed)
X_train, X_test, Y_train, Y_test = train_test_split(X, y_train, test_size=0.33, random_state=seed)
```

The CNN is then constructed from Conv1D and MaxPooling1D layers since text data is 1-dimensional. The skeleton is loosely based on ICP projects.
```python
epochs = 10
batch = 30
lrate = 0.01
decay = lrate/epochs

def create_model():
    sgd = SGD(lr=lrate, momentum=0.9, decay=decay, nesterov=False)
    model = Sequential()
    model.add(Embedding(max_features, embed_dim, input_length=X_train.shape[1]))
    model.add(Conv1D(128, kernel_size=5, activation='relu', kernel_constraint=maxnorm(3)))
    model.add(MaxPooling1D())
    model.add(Conv1D(128, kernel_size=5, activation='relu', kernel_constraint=maxnorm(3)))
    model.add(MaxPooling1D())
    model.add(Flatten())
    model.add(Dense(num_classes, activation='softmax'))
    model.compile(loss='categorical_crossentropy', optimizer=sgd, metrics=['accuracy'])
    return model

model = create_model()
model.fit(X_train, Y_train, validation_data=(X_test, Y_test), epochs=epochs, batch_size=batch, callbacks=[tbCallBack])
scores = model.evaluate(X_test, Y_test, verbose=1)
print("Accuracy: %.2f%%" % (scores[1]*100))
model.save('./model' + '.h5')
```
### Model evaluation
The current model has an accuracy of 51.47%

## Text Classification (LSTM)

### Objective
Construct a LSTM model to classify the movie reviews dataset modeled with CNN earlier. Dataset can be found on Kaggle https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data.

### Approach
The text preprocessing is identical to that performed in CNN and won't be reiterated.

The model is based on the LSTM skeleton in the ICP project. Features are embedded into the text sequences and the output layer is set with the number of expected outputs (sentiments 0-4).

```python
epochs = 10
batch = 30
embed_dim = 128
lstm_out = 196


def create_model():
    model = Sequential()
    model.add(Embedding(max_features, embed_dim,input_length = X.shape[1]))
    model.add(SpatialDropout1D(0.4))
    model.add(LSTM(lstm_out, dropout=0.2, recurrent_dropout=0.2))
    model.add(Dense(5,activation='softmax'))
    model.compile(loss = 'categorical_crossentropy', optimizer='adam',metrics = ['accuracy'])
    return model


model.fit(X_train, Y_train, epochs = epochs, batch_size=batch, verbose = 1)
score,acc = model.evaluate(X_test,Y_test,verbose=2,batch_size=batch)
```

## CNN vs LSTM and Tuning

### Objective
Compare the CNN model against the LSTM model and tune the hyperparameters.

### Comparison
I tried a few different implementations of the CNN: adding more Conv1D layers with increasing neurons and other Pooling layers, more Dense layers to bring the neurons back down to the number of classes present, but the best accuracy I could get is 51.47%.

The LSTM gave better results without much of a hassle, which makes some sense as it seems like LSTM is naturally better suited to text. This model gave an accuracy of 63.96% with the same epochs and batch size of 10 and 30 respectively.

Since I don't have a compatible GPU to allow for faster processing, I needed to undertune to allow the GridSearch to finish.

CNN tuning:
```python
model2 = KerasClassifier(build_fn=create_model)
epochs2 = [1, 2, 3]
batch2 = [10, 20, 30]
param_grid = dict(batch_size=batch2, epochs=epochs2)
from sklearn.model_selection import GridSearchCV
grid = GridSearchCV(estimator=model2, param_grid=param_grid, n_jobs=-1)
grid_result = grid.fit(X_train, Y_train)
```
Which resulted in parameters of Epoch: 3 and Batch: 10.

LSTM tuning:
```python
model2 = KerasClassifier(build_fn=create_model)
epochs2 = [5, 10]
batch2 = [200, 300]
param_grid = dict(batch_size=batch2, epochs=epochs2)
from sklearn.model_selection import GridSearchCV
grid = GridSearchCV(estimator=model2, param_grid=param_grid, n_jobs=1)
grid_result = grid.fit(X_train, Y_train)
```
Which resulted in parameters of Epoch: 10 and Batch: 200

## Conclusion
Neural networks are a powerful tool for classifications. They have large returns for relatively little setup. They also appear to have a steep learning curve in order to wield with high accuracy and success. Clearly, I have more to learn about using neural networks and look forward to doing so.
