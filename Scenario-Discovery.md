In this section, we will use the model that we defined in [Setting Up Rhodium](using-rhodium).

In Scenario Discovery, we will define a policy that we want to test, identify factors in our model that are [uncertain](https://www.rand.org/methods/rdmlab/glossary.html#uncertainty-) as to their value, generate different [States of the World](https://www.rand.org/methods/rdmlab/glossary.html#future-or-plausible-future-fut-) (SOWs) for these uncertainties, and then evaluate our model against these states.

### Defining Policy
Defining a [policy](https://www.rand.org/methods/rdmlab/glossary.html#strategy-) is as simple as creating a dataset of values for our model to reference.  In our example, we will define a policy where we allow a yearly pollution level of 0.02:

```python
# 0.02 is repeated 100 times
fixed_policy = { pollution_limit: [0.02, 0.02, 0.02, ...] }
```

Above, we created a [dictionary](https://en.wikibooks.org/wiki/Python_Programming/Dictionaries) with the key ```pollution_limit``` and assigned that key's value to be a 100-element array, where each element contains the value 0.02.

A more concise way to write this in Python would be the following:
```python
fixed_policy = { pollution_limit: [0.02] * 100 }
```

In Python, the statement ```[0.02] * 100``` creates a 100-element array, where each element contains the value 0.02, exactly the same as the more verbose syntax in the previous block.

If we had more ```Parameter```s in our model that were certain, or that we wanted to hold static, we would create a dictionary with one key-value pair for each, named exactly the same as the ```Parameter```s that we defined in the Rhodium model, like so:

```python
multi_static_policy = {
  parameter1: [1, 2, 3, ...],
  parameter2: "Some Category",
  parameter3: 10
}
```

### Defining Uncertainties
It is possible to evaluate the model with a fixed policy, as defined above, with the following statement:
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

Above, we defined 5 uncertain ```Parameter```s in the model (```b```, ```q```, ```mean```, ```stdev```, and ```delta```) telling Rhodium the minimum value and the maximum value for the uncertainty; for ```b```, the minimum is ```0.1``` and the maximum is ```0.45```.

Using these uncertainties, we can tell Rhodium to construct many possible SOWs, each representing some combination of the uncertainty ```Parameter```s.  The following line will generate 1000 SOWs using [Latin Hypercube Sampling](https://en.wikipedia.org/wiki/Latin_hypercube_sampling):

```python
SOWs = sample_lhs(lake_model, 1000)
```

To evaluate the results for each of these SOWs, we can run the following lines:
```python
merged_states = update(SOWs, fixed_policy)
uncertainty_results = evaluate(lake_model, merged_states)
```

The ```update``` function appends the fixed policy that we defined setting the ```pollution_limit``` to 0.02 per year to each of the SOWs. Each of those states is then run through the model with the ```evaluate``` function.  This results in a data set similar to the following:

| pollution_limit | b | q | mean | stdev | delta | max_P | utility | inertia | reliability |
| - | - | - | - | - | - | - | - | - | - |
[0.02, 0.02, 0.02, 0.02, 0.02, 0.02, 0.02, 0.0... | 0.371963 | 2.463242 | 0.035136 | 0.004883 | 0.955279 | 0.197899 | 0.177044 | 1.0 | 1.0000 |
[0.02, 0.02, 0.02, 0.02, 0.02, 0.02, 0.02, 0.0... | 0.170638 | 2.676704 | 0.036824 | 0.001905 | 0.964613 | 6.149084 | 0.219912 | 1.0 | 0.0900 |

The pollution limit is static, with the inputs varying based upon the ranges we gave them in the ```UniformUncertainty```, affecting the outputs, and consequently the reliability, of the model.

Now that we have evaluated each of the states against the model, and have our results, we can create an array using ```uncertainty_results.apply``` to identify which states contain a reliable result, and which do not.  Due to the way that the tool we are going to use to visualize these results works, we are going to create a new array of values, instead of updating ```uncertainty_results``` directly:

```python
result_classification = uncertainty_results.apply("'Reliable' if reliability > 0.9 else 'Unreliable'")
```

The statement above loops over each state, tests to see if the ```reliability``` ```Response``` is greater than 0.9 and evaluates it as "Reliable" if it is above the threshold, and "Unreliable" if it is not.  We will then have two data sets:
1. ```uncertainty_results```, a structure which contains the input and output values for each SOW we evaluated.
2. ```result_classification```, an array which contains an evaluation for each state of whether or not it is reliable, the index corresponding numerically to each uncertainty result.

#### Trade-off Analysis - PRIM
One method that we use in RDM to identify the key uncertainties that cause an SOW to fall within either class is the [Patient Rule Induction Method](http://www.primsrc.com/) (PRIM).  PRIM works by restricting the range of each uncertainty that contains the SOWs of interest (in this case, "Reliable" SOWs).  We refer to these restrictions as a "box".  

In order to create the visualizations that we want, we need to tell our implementation of PRIM about the results we have (```uncertainty_results```), their classification (```result_classification```), and which inputs we want to analyze (```b```, ```q```, ```mean```, ```stdev```, and ```delta```):
```python
p = Prim(uncertainty_results, result_classification, include=["b", "q", "mean", "stdev", "delta"], coi="Reliable")
```

Due to the fact that our classification was categorical, or text-based, we also had to identify our cases of interest (```coi```) so that ```Prim``` can properly calculate the density (defined below).

To find and display our first box, we can run the following code to generate a [peeling trajectory](https://www.sciencedirect.com/science/article/pii/S0040162516301238#p0040) graph:
```python
box = p.find_box()
figure = box.show_tradeoff()
```
![peeling 1](https://github.com/joerybka/Rhodium/blob/master/images/peeling_graph1.png)

The figure displays a graph with two numeric metrics, coverage and density, with both being 100% the ideal case:
* Coverage - the percentage of cases of interest contained within the box, that is, those whose states of the world fall within the more restricted uncertainty range
* Density - the percentage of cases within the box that are of interest, in this case, those states of the world whose reliability is greater than 0.90

The color of the points on the graph are shaded by the number of inputs (dimensions) that were restricted.

We can print text information for different trajectories on the graph, by first selecting the trajectory in the box using dot notation, and then telling Python to print the box:
```python
box.select(1)
print(box)
```
```
Box 3 [Peeling Trajectory 1]
    Stats
        Coverage: 0.214286
        Density:  0.258727
        Mass:     0.487000
        Res Dim:  1.000000
        Mean:     0.258727
    Limits
                min       max  qp values
        b  0.109166  0.449829   0.265963
```

#### Trade-off Analysis - CART
An alternate method to PRIM is [Classification and Regression Trees](http://www.stat.wisc.edu/~loh/treeprogs/guide/wires11.pdf) (CART).  Unlike PRIM, which produces a single box containing the cases of interest, CART can form disjoint partitions of the dataset.  As such, it tends to offer better classification rates at the expense of interpretability, since the partitions can become complex and difficult to trace.

NOTE: This method requires that the computer on which you are running your analysis has [GraphViz](http://www.graphviz.org/) installed.

Similar to PRIM, we will identify the results, classifications, and inputs that we are interested in analyzing to CART, and then tell it to generate the graph:
```python
c = Cart(uncertainty_results, result_classification, include=["b", "q", "mean", "stdev", "delta"])
c.show_tree()
```
![cart graph](https://github.com/joerybka/Rhodium/blob/master/images/cart_graph.png)

The figure above shows each recursive partition identified by CART, color-coded by its classification.  We can also generate text-based information, as we can in PRIM, by telling CART to print the tree with dot notation:
```python
c.print_tree(coi="Reliable")
```
```
Node 6: Reliable
    Density: 80.44%
    Coverage: 93.03%
    Rule: b > 0.212001
Node 8: Reliable
    Density: 88.24%
    Coverage: 89.29%
    Rule: b > 0.212001 and
          q > 2.313010
Node 9: Reliable
    Density: 68.39%
    Coverage: 20.24%
    Rule: 0.212001 <= b <= 0.280870 and
          q > 2.313010
...
```
Above, we also added a filter to select cases of interest (SOWs) where the outcome was considered "Reliable".  

### Iterating
We can use the techniques above to tweak our inputs and policies to iterate through different configurations to explore how they affect the model.  

The code below will generate a dataset that contains an array of numbers that linearly progress from 0.2 to 0.0 over 100 data points.  This will simulate a policy that allows a 0.2 pollution release in the first year, and then incrementally requires that those affected by the policy become pollution-free by the end of the 100-year period.  The full code for this is below, it uses constructs that may or may not be familiar to you, feel free to skip reading it in detail:

```python
# define function that will return linearly decreasing values from 0.02 to 0.0 over a 100-period (year 0 to year 99)
def pollution(year): return (-0.02 * year / 99) + 0.02

# generate a 100-element array with numbers decreasing linearly from 0.2 to 0.0
decreasing_numbers = []
for i in range(0, 100):
    decreasing_numbers.append(pollution(i))

# create a dictionary
decreasing_policy = {
    "pollution_limit": decreasing_numbers
}

## Use the same techniques as in iteration 1
# use our current SOWs for a better comparison (we could also generate new ones)
merged_decreasing_policy_SOWs = update(SOWs, decreasing_policy)

# evaluate the decreasing policy
decreasing_policy_results = evaluate(lake_model, merged_decreasing_policy_SOWs)

# classify the policy for graphing
decreasing_policy_classification = decreasing_policy_results.apply("'Reliable' if reliability > 0.9 else 'Unreliable'")

# generate the PRIM figure
p = Prim(decreasing_policy_results, decreasing_policy_classification, include=["b", "q", "mean", "stdev", "delta"], coi="Reliable")
box = p.find_box()
fig = box.show_tradeoff()
```
![figure decreasing policy](https://github.com/joerybka/Rhodium/blob/master/images/figure_decreasing_policy.png)

The above generates a new policy that, instead of being fixed (like in ```fixed_policy```), decreases the limit  on pollution over the 100-year time period from 0.02 to 0.0 (```decreasing_policy```).  We then use the same techniques and code as before to evaluate this new policy against the SOWs that we generated for the first iteration.  We can perform this process for any of the differing variables that we have defined, inputs, outputs, states of the world, policies, etc.

We can use Rhodium in this way to generate multiple analyses, changing individual or multiple components as we go, in a reliable and interpretable way.

### Code
Due to the explanations and results, it is easy to lose track of how little code we had to write to generate these analyses, due to the fact that Rhodium automates so much of our evaluation.  [This link](scenario-discovery---script) will take you to a page that contains all of the code we wrote, including the preparatory code in [Setting Up Rhodium](using-rhodium), to generate this analysis.

### Finalizing Discovery
In this section, we walked through how to add and analyze uncertainties in our model.  We added uncertainty ranges to our model, created states within those uncertainty ranges (states of the world or SOWs), evaluated each state, and then analyzed the results with both PRIM and CART.  Both PRIM and CART allow us to visually analyze our results immediately upon creation, and have interfaces to dive into and understand our results.