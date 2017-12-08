This page assumes that you have read [Setting Up Rhodium](setting-up-rhodium).  

Rhodium is able to use any of the optimization algorithms that are available in the following project:

https://github.com/RANDCorporation/Platypus

For the examples below, we will be using [NSGA-II](http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=996017).

#### Defining Levers
When using the model for analysis, we must tell Rhodium which parameters are the [Levers](https://www.rand.org/methods/rdmlab/glossary.html#lever-or-decision-lever-) that we are interested in to make our policy.  Our model is designed such that the only policy that we can make is the yearly limit on pollution for the next 100 years.  Inside of the model, ```pollution_limit``` is defined as an array of decimal numbers for the amount of pollution that we allow to be released into the lake each year.  In Rhodium, we define the model as having one Lever that passes 100 values to our model between 0.0 and 0.1 for every evaluation that we perform:

```python
lake_model.levers = [RealLever("pollution_limit", 0.0, 0.1, length=100)]
```

The reason that this is called a "```RealLever```" is that it is passing in a set of numbers derived from the set of real numbers between 0.0 and 0.1.  If we wanted to pass in an integer between 0 and 5 we would use an ```IntegerLever``` or if we had a list of categories to pass to the model, we would use a ```CategoricalLever```.

#### Optimization
Next, we use the ```optimize``` function to run the model to try to find optimal policies using the NSGA-II algorithm:

```python
optimal_policies = optimize(lake_model, "NSGAII", 1000)
```

The above statement will run the NSGA-II algorithm over the model 1000 times in an attempt to find an optimal solution for the inputs and outputs.  It will return all of the optimal policies that it can find for the model, minimizing and maximizing ```Response``` outputs as set during the definition of the Rhodium model.  The optimization algorithm iteratively adjusts the Levers that are defined, looking for optimal policies.  If more than one ```Response``` is defined, then there will typically be many [Pareto optimal](https://en.wikipedia.org/wiki/Pareto_efficiency) combinations.  None of these optimal policies is better or worse than another optimal policy; they represent a trade-off between the outputs that we defined, performing well in some outputs while performing worse in others.  

A sample row from the data set returned by the optimize function is:

| pollution_limit | max_P | utility | inertia | reliability |
| - | - | - | - | - |
| [0.02, 0.099, 0.05, ... ]  {array contains 100 values} | 0.2648 | 0.3283 | 0.7979 | 0.997 |

Now that we have a data set that contains the optimal policies (```optimal_policies```) we can run other operations using dot notation to explore the policies that Rhodium found.  Some examples are:

```python
# selects the policy in the dataset with the highest reliability
optimal_policies.find_max("reliability")

# selects the policies in the dataset whose utility is greater than 0.5
optimal_policies.find("utility > 0.5")
```

The following will add a field named ```total_pollution``` to each row in the data that sums all pollution released into the lake in the 100-year period evaluated by the model:
```python
optimal_policies.apply("total_pollution = sum(pollution_limit)")
```

#### Trade-off Analysis - Visualizations
More interestingly, we can generate graphs and figures based upon the optimal policies directly within Python:
```python
fig = scatter2d(lake_model, optimal_policies)
```
will generate a graph that is similar to the following:

![default scatter](https://github.com/joerybka/Rhodium/blob/master/images/default_scatter.png)

Rhodium contains functions that allow you to quickly generate different kinds of graphs and tweak the data points that are shown on the graphs to allow for rapid iteration and information interpretation from the data that it produces.

For example, could explicitly set that we want the reliability data point to colorize the plot, instead of using inertia:
```python
fig = scatter2d(lake_model, optimal_policies, c="reliability")
```
will generate:

![reliability scatter](https://github.com/joerybka/Rhodium/blob/master/images/reliability_scatter.png)

We can also generate pairwise scatter plots and parallel coordinates plots, using custom-defined colorizers (```Brush```es) to easily distinguish the distribution of the data:
![pairs graph](https://github.com/joerybka/Rhodium/blob/master/images/pairs_graph.png)
![parallel graph](https://github.com/joerybka/Rhodium/blob/master/images/parallel_graph.png)

For a full list of the types of graphs that Rhodium can produce, please see the documentation.

### Iterating
A major power of Rhodium is that it allows us to iterate quickly through different configurations for our model.  If, for instance, we wanted to know the outcome of expanding the value range for the ```Lever```s, we need only to redefine the lever, and rerun the optimization:

```python
# redefine the lever
lake_model.levers = [RealLever("pollution_limit", 0.0, 0.2, length=100)]

# run the optimization algorithm
optimal_policies_0_2 = optimize(lake_model, "NSGAII", 1000)

# generate the figure
fig = scatter2d(lake_model, optimal_policies_0_2, c="reliability")
```
![0.2 lever figure](https://github.com/joerybka/Rhodium/blob/master/images/figure_0.2_lever.png)

We can see a precipitous drop-off in reliability of the model when the pollution limit is allowed to vary more widely.

This flexibility will allow us to test questions about the model rapidly and iterate in order to refine either our algorithm or our decision making based upon the algorithm.

### Code
Due to the explanations and results, it is easy to lose track of how little code we had to write to generate these analyses, due to the fact that Rhodium automates so much of our evaluation. [This link](optimizing-the-model---script) will take you to a page that contains all of the code we wrote, including the preparatory code in [Setting Up Rhodium](using-rhodium), to generate this analysis.

### Finalizing Optimization
As you can see, we can quickly and easily create a model, define parameters, get results, and visualize those results.  Rhodium allows an analyst to iterate over a model quickly, easily tweaking inputs or algorithms and iterating again.  