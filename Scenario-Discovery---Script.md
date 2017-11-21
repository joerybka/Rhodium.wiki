The following is the full code for Scenario Discovery (includes Using Rhodium):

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

# Define a constraint
lake_model.constraints = [Constraint("reliability >= 0.95")]

# 0.02 is repeated 100 times
fixed_policy = { pollution_limit: [0.02] * 100 }

# Add the uncertainties
lake_model.uncertainties = [
  UniformUncertainty("b", 0.1, 0.45),
  UniformUncertainty("q", 2.0, 4.5),
  UniformUncertainty("mean", 0.01, 0.05),
  UniformUncertainty("stdev", 0.001, 0.005),
  UniformUncertainty("delta", 0.93, 0.99)
]

# Generate the SOWs
SOWs = sample_lhs(lake_model, 1000)

# Evaluate the SOWs
merged_states = update(SOWs, fixed_policy)
uncertainty_results = evaluate(lake_model, merged_states)

# Classify the results
result_classification = uncertainty_results.apply("'Reliable' if reliability > 0.9 else 'Unreliable'")

### PRIM
p = Prim(uncertainty_results, result_classification, include=["b", "q", "mean", "stdev", "delta"], coi="Reliable")
box = p.find_box()

# Generates figure
figure = box.show_tradeoff()

# Prints Text
box.select(1)
print(box)

### CART
c = Cart(uncertainty_results, result_classification, include=["b", "q", "mean", "stdev", "delta"])

# Generates figure
c.show_tree()

# Prints text for "Reliable" cases
c.print_tree(coi="Reliable")