The document below details how to use Rhodium to implement RDM methodologies.  You will notice that Rhodium has been designed to use plain English words, where possible, in order to facilitate ease of use.

## Decision Structuring

Before we start using Rhodium, we must construct a model for the policy that we are trying to evaluate.  We may define this model in any computer language with which Python can interface; these include C, FORTRAN, R, Stata, and Python itself.  We will then annotate the inputs and outputs of this model in Python, and use Rhodium to perform the RDM methodologies against it.

For the examples below, we will use the Lake Problem, please click the following link for more information on the Lake Problem:

https://github.com/OpenMORDM/OpenMORDM/wiki/Defining%20a%20Model#the-model

For the remainder of this document, we will assume that we have created a model in Python named ```lake_problem``` ([source](model-function)) with the following inputs and outputs:

#### Inputs
* ```pollution_limit``` - Lever for applying the policy that we want to test
* ```b``` - decay rate for P in the lake
* ```q``` - recycling exponent
* ```mean``` - mean of natural inflows
* ```stdev``` - standard deviation of natural inflows
* ```delta``` - future utility discount rate

By default, the model has the inputs set to the following, though we can override them at any time during our analysis:
* ```b``` - 0.42, the threshold for irreversible decay
* ```q``` - 2.0
* ```mean``` - 0.02
* ```stdev``` - 0.001
* ```delta``` - 0.98

#### Outputs
* ```max_P``` - amount of pollution in the lake
* ```utility``` - economic benefit from polluting lake
* ```inertia``` - how quickly the pollution policy can change year to year
* ```reliability``` - probability that lake becomes irreversibly polluted

We do not define a default for ```pollution_limit```, since that is the policy that we are interested in analyzing.

#### Parameters and Responses
Before we can run the model that we have defined for Rhodium, we must tell Rhodium what our model is, what the inputs (```Parameter```s) and outputs (```Response```s) in our model are, and what our desired result for them is (maximizing or minimizing).  The names that we use identify the inputs and outputs as ```Parameter```s and ```Response```s to Rhodium must match each other:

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
```

Above we have performed 5 tasks in Rhodium:
1. Identified our model, the ```lake_problem```, to Rhodium, and named it ```lake_model```
2. Annotated the inputs as ```Parameter```s
3. Annotated the outputs as ```Response```s
4. Identified that we want to minimize the pollution in the lake (```max_P```)
5. Identified that we want to maximize the economic utility of the policy, maximize the inertia of the policy (that is, change the policy very little over time), and maximize the number of cases in which the policy successfully resulted in an "acceptably polluted" lake (```utility```, ```inertia```, and ```reliability```)

In order to set the parameters and responses properties of our model, we used what is called "dot notation".  If you would like to learn more about this, please click the following link:

http://www.ling.helsinki.fi/kit/2009s/clt230/RUR-PLE/html/en/inter/30-dot.htm

For the moment, it is only important to understand that we can tell Rhodium about the ```lake_model``` by referring to properties it has through dot notation, e.g. ```lake_model.parameters```.


#### Constraints
Optionally, we can define a constraint that will tell Rhodium to only consider outputs that meet a certain threshold, like so:

```python
lake_model.constraints = [Constraint("reliability >= 0.95")]
```

Above, we told Rhodium that we only want to consider cases in the model that result in a reliability greater than or equal to 95%.  

#### Ready to Use
At this point, we have defined a model (```lake_problem```), created a reference to that model in Rhodium (```lake_model```), and configured inputs, outputs, and constraints for the Rhodium model (```lake_model.parameters```, ```lake_model.responses```, ```lake_model.constraints```).  At this point, we are ready to use the Rhodium model to help us make decisions.
