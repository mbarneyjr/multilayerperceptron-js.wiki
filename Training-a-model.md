# Training a model

When you're ready to train your model, you need to collect your dataset. If you were solving the XOR problem, for instance, this step is easy, but more complex problems require much more data.

``` javascript
let dataset = {
  inputs: [
    [0, 0],
    [0, 1],
    [1, 0],
    [1, 1]
  ],
  targets: [
    [0],
    [1],
    [1],
    [0]
  ]
};
```

You need to make sure the number of inputs is equal to the number of labels. The arrays should line up so that your data is correctly labeled by the targets.

Training your model requires the training data, your validation data, the number of epochs, the learning rate, and whether or not you want to see the progress of the model as it's training.

``` javascript
mlp.train({
  trainData: dataset.inputs,
  trainLabels: dataset.targets,
  validationData: dataset.inputs,
  validationLabels: dataset.targets,
  numEpochs: 100000,
  learningRate: 0.1,
  verbose: true
});
```
