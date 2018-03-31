# Creating a neural network model

To create a model, just instantiate a `MultiLayerPerceptron` object with the desired input dimension. Your input dimension must fit exactly what you will feed into your network.

``` javascript
let mlp = new MultiLayerPerceptron({inputDimension: 2})
```

Before you add a layer, you must create an activation function that the layer's outputs will be mapped through and used for trainign. When creating an activation function, you'll need to include the function itself and it's derivative.

> The activations are already mapped through the function, so when defining the derivative, it should expect activation function-mapped inputs.

``` javascript
let sigmoid = new ActivationFunction(
  x => 1 / (1 + Math.exp(-x)), // sigmoid
  y => y * (1 - y) // dsigmoid
);
```

This example uses sigmoid:

![sigmoid](https://wikimedia.org/api/rest_v1/media/math/render/svg/9537e778e229470d85a68ee0b099c08298a1a3f6)

![dsigmoid](https://raw.githubusercontent.com/wiki/mbarneyjr/multilayerperceptron-js/CodeCogsEqn.png)

Once you have your activation functions created, adding a layer requires specifying the desired number of neurons in each layer and the activation of each function, like this:

``` javascript
mlp.addLayer({nodes: 2, activation: sigmoid})
  .addLayer({nodes: 2, activation: sigmoid})
  .addLayer({nodes: 1, activation: sigmoid})
  .randomizeWeights();
```
