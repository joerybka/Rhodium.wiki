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
It s possible to evaluate the model with a fixed policy, as defined above, with the following statement:
```python
fixed_result = evaluate(lake_model, fixed_policy)
```
The results of this are, however, uninteresting, since we have only run one scenario with known inputs.  Rhodium allows us to tell it which inputs in our model are uncertain, and gives us methods to generate SOWs to evaluate.

In our example, we are going to define our uncertainties as uniform, however normal, log-normal, and others are possible.  To do this, we will use dot notation to set the ```lake_model.uncertainties``` property, annotating which ```Parameter```s are uncertain, and what their range is:

```python
lake_model.uncertainties = [
  UniformUncertainty("b", 0.1, 0.45),
  UniformUncertainty("q", 2.0, 4.5),
  UniformUncertainty("mean", 0.01, 0.05),
  UniformUncertainty("stdev", 0.001, 0.005),
  UniformUncertainty("delta", 0.93, 0.99)
]
```

Using these uncertainties, we can tell Rhodium to construct many possible SOWs, each representing some combination of the untertainty ```Parameter```s.  The following line will generate 1000 SOWs using Latin Hypercube Sampling:

```python
SOWs = sample_lhs(lake_model, 1000)
```

To evaluate the results for each of these SOWs, we can run the following line:
```python
merged_states = update(SOWs, fixed_policy)
uncertainty_results = evaluate(lake_model, merged_states)
```

The ```update``` function merges each of the SOWs with the fixed policy that we defined setting the ```pollution_limit``` to 0.02 per year. Each of those states is then run through the model with the ```evaluate``` function.