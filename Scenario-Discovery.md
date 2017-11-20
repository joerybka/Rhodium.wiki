In the previous section [Optimizing the Model](optimizing-the-model), we used the model that we defined in [Using Rhodium](using-rhodium) to search for optimal policies that had a high-probably of desired results.  

Scenario Discovery is different in that we will define a policy that we want to test, identify factors in our model that are uncertain as to their value, generate different States of the World (SOWs) for these uncertainties, and then evaluate our model against these states.

#### Defining Policy
Defining a policy is as simple as creating a dataset of values for our model to reference.  In our example, we will define a policy where we allow a yearly pollution level of 0.02:

```python
# 0.02 is repeated 100 times
fixed_policy = { pollution_limit: [0.02, 0.02, 0.02, ...] }
```

Above, we created a dictionary with the key ```pollution_limit``` and assigned that key's value to be a 100-element array, where each element contains the value 0.02.

A more concise way to write this in Python would be the following:
```python
fixed_policy = { pollution_limit: [0.02] * 100 }
```

In Python, the statement ```[0.02] * 100``` creates a 100-element array, where each element contains the value 0.02, exactly the same as the more verbose syntax in the previous block.

If we had more levers in our model, we would create a dictionary with one key-value pair for each, named exactly the same as the ```Parameter```s and ```XLever```s that we defined in the Rhodium model, like so:

```python
multi_lever_policy = {
  lever1: [1, 2, 3, ...],
  lever2: "Some Category",
  lever3: 10
}
```

#### Uncertainties
It would be possible to evaluate the model with a fixed policy, as defined above, with the following statement:
```python
fixed_result = evaluate(lake_model, fixed_policy)
```
The results of this are, however, uninteresting, since we 