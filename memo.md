```python
train_size = 1024
test_size = 128
trainData, trainLabel = lc.dset("mnist_train", train_size)
testData, testLabel = lc.dset("mnist_test", test_size)

trainData = trainData.reshape(train_size, trainData.shape[1] * trainData.shape[2])
testData = testData.reshape(test_size, testData.shape[1] * testData.shape[2])
trainLabel = np.identity(10)[trainLabel]
testLabel = np.identity(10)[testLabel]
```