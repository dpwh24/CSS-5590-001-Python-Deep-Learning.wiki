# ICP6

## Add and plot loss/accuracy to TensorBoard

```python
from keras import regularizers

# call back function initialization
tbCallBack = keras.callbacks.TensorBoard(log_dir='./Graph', histogram_freq=1, write_graph=True, write_images=True)

# include loss and accuracy in the model compiler
autoencoder.compile(optimizer='adadelta', loss='binary_crossentropy', metrics=['accuracy'])

# add tensorboard callback function to the model fitting
autoencoder.fit(x_train, x_train,
                epochs=20,
                batch_size=256,
                shuffle=True,
                validation_data=(x_test, x_test),
                callbacks=[tbCallBack])
```
![](https://github.com/Viral1101/CSS-5590-001-Python-Deep-Learning/blob/master/DeepLearning_SourceCode6/acc_loss.PNG)
![](https://github.com/Viral1101/CSS-5590-001-Python-Deep-Learning/blob/master/DeepLearning_SourceCode6/TB_map.PNG)

## Add hidden layer and sparsity constraint
```python
# "encoded" is the encoded representation of the input
# increased the node size of the first hidden layer
# added activity regularizer
encoded = Dense(encoding_dim*2, activation='relu', activity_regularizer=regularizers.l1(10e-8))(input_img)
# added hidden layer
encoded2 = Dense(encoding_dim, activation='relu')(encoded)
```

Another layer was added prior to the layer with 32 nodes using double the nodes so it can reduce to the number of features.
The regularizer had to be tuned fairly low as higher settings (those closer to 1) caused the output images to be fuzzy and all look like 8's.