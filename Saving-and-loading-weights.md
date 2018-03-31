# Saving / Loading weights

Saving weights is easy as this:

``` javascript
mlp.saveWeigths('./weights.json');
```

Loading weights is a little more complicated. First, you need to make sure that your model is the same architecture as the model that saved those weights. If that's the case, loading the weights is done like this:

``` javascript
mlp.loadWeights('./weights.json');
```

And now you're ready to use the model!
