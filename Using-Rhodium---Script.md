The script below assumes that you have already defined ```lake_problem``` ([source](model-function)).  The full code for Using Rhodium:

```python
# Define the model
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

lake_model.constraints = [Constraint("reliability >= 0.95")]