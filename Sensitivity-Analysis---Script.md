Full code to regenerate [Vulnerability Analysis](vulnerability-analysis) (includes [Using Rhodium](using-rhodium)):

```python
from rhodium import *

# Define the model, assumes lake_problem is already defined
lake_model = Model(lake_problem)

# Define the inputs
lake_model.parameters = [
    Parameter("pollution_limit"),
    Parameter("b"),
    Parameter("q"),
    Parameter("mean"),
    Parameter("stdev"),
    Parameter("delta")
]

# Define the outputs
lake_model.responses = [
    Response("max_P", Response.MINIMIZE),
    Response("utility", Response.MAXIMIZE),
    Response("inertia", Response.MAXIMIZE),
    Response("reliability", Response.MAXIMIZE)
]

# 0.02 is repeated 100 times
fixed_policy = { pollution_limit: [0.02] * 100 }

# Define uncertainties in the model
lake_model.uncertainties = [
  UniformUncertainty("b", 0.1, 0.45),
  UniformUncertainty("q", 2.0, 4.5),
  UniformUncertainty("mean", 0.01, 0.05),
  UniformUncertainty("stdev", 0.001, 0.005),
  UniformUncertainty("delta", 0.93, 0.99)
]

# Morris Method analysis
morris_result = sa(lake_model, "reliability", policy=fixed_policy, method="morris", nsamples=1000, num_levels=4, grid_jump=2)
print(morris_result)

# Sobol Method analysis
sobol_result = sa(lake_model, "reliability", policy=policy, method="sobol", nsamples=10000)
print(sobol_result)

# Sobol Method graphs
# bar plot
fig = sobol_result.plot()

# ungrouped radial plot
fig = sobol_result.plot_sobol(threshold=0.01)
fig = sobol_result.plot_sobol(threshold=0.0001)

# grouped radial plot
plot_groups={
  "Lake Parameters" : ["b", "q"],
  "Natural Pollution" : ["mean", "stdev"],
  "Discounting" : ["delta"]
}

fig = result.plot_sobol(threshold=0.01, groups=plot_groups)

# OAT analysis
fig = oat(lake_model, "reliability", policy=fixed_policy, nsamples=1000)