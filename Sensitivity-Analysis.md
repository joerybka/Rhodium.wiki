In this page, we will be using the model that we defined in [Setting Up Rhodium](setting-up-rhodium) to test which of the parameters in the model are the most sensitive.

We will define the [uncertainties](https://www.rand.org/methods/rdmlab/glossary.html#uncertainty-) in the model, and then demonstrate a few of the visualizations that we can generate to aid us in understanding the sensitivities of the model.

### Defining Policy
For our sensitivity analysis, we are going to define a set [policy](https://www.rand.org/methods/rdmlab/glossary.html#strategy-) allowing 0.02 units of pollution to enter our lake every year for 100 years, similar to our analysis in [Scenario Discovery](scenario-discovery).

Defining a policy is as simple as creating a dataset of values for our model to reference.  In our example, we will define a policy where we allow a yearly pollution level of 0.02:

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

### Defining Uncertainties
The following is the same code that we used in [Scenario Discovery](scenario-discovery) to define the uncertainties using dot notation.  We are telling the model that ```b```, ```q```, ```mean```, ```stdev```, and ```delta``` are all uncertain in our model, and what the upper and lower bound of those uncertainties are:

```python 
lake_model.uncertainties = [
  UniformUncertainty("b", 0.1, 0.45),
  UniformUncertainty("q", 2.0, 4.5),
  UniformUncertainty("mean", 0.01, 0.05),
  UniformUncertainty("stdev", 0.001, 0.005),
  UniformUncertainty("delta", 0.93, 0.99)
]
```

We have told the Rhodium model that we want it to uniformly distribute the values for our ```Parameter```s when evaluating the uncertainties.

### Analysis

#### Sampling
To do sampling for sensitivity, Rhodium offers the following methods:
* Sobol ([Sobol 2001](http://www.sciencedirect.com/science/article/pii/S0378475400002706), [Saltelli 2002](http://www.sciencedirect.com/science/article/pii/S0010465502002801), [Saltelli et al. 2010](http://www.sciencedirect.com/science/article/pii/S0010465509003087))
* Morris ([Morris 1991](http://www.tandfonline.com/doi/abs/10.1080/00401706.1991.10484804), [Campolongo et al. 2007](http://www.sciencedirect.com/science/article/pii/S1364815206002805))
* FAST ([Cukier et al. 1973](http://scitation.aip.org/content/aip/journal/jcp/59/8/10.1063/1.1680571), [Saltelli et al. 1999](http://amstat.tandfonline.com/doi/abs/10.1080/00401706.1999.10485594))
* FFSA ([Saltelli et al. 2008](http://www.wiley.com/WileyCDA/WileyTitle/productCd-0470059974.html))
* DGSM ([Sobol and Kucherenko 2009](http://www.sciencedirect.com/science/article/pii/S0378475409000354))
* Delta ([Borgonovo 2007](http://www.sciencedirect.com/science/article/pii/S0951832006000883), [Plischke et al. 2013](http://www.sciencedirect.com/science/article/pii/S0377221712008995))

In order to perform this analysis, we will need to tell Rhodium's ```sa``` function:
* Which model we want to sample that has uncertainties defined (```lake_model```)
* The ```Response``` in which we are interested ("reliability")
* The policy that we want to use (```fixed_policy```)
  * Technically, the policy is not required, but since we do not have a default for our ```pollution_limit```, we must give Rhodium values for that
* Information on the sampling method that we want to use

Below, we will demonstrate the Morris and Sobol Methods.

##### Morris Method
To generate samples using the Morris Method, we can run the following command in Rhodium:
```python
morris_result = sa(lake_model, "reliability", policy=fixed_policy, method="morris", nsamples=1000, num_levels=4, grid_jump=2)
```

We have given the ```sa``` function the required information in the first three parameters (```lake_model```, ```"reliability"```, ```policy=fixed_policy```), and then described the sampling method that we want to use for it:
* ```method="morris"``` - we identified the Morris Method as our sampling method
* ```nsamples=1000``` - we set that we wanted to use 1000 samples to generate the information
* ```num_levels=4``` - we set that we want the Morris Method to use 4 levels
* ```grid_jump=2``` - we set that we want to jump 2 levels at a time when computing elementary effects

To see the outcome of this, we can run:
```python
print(morris_result)
```
```
Morris Method's mu:
        b: +0.793240
        q: +0.491263
     mean: -0.226283
    stdev: -0.001401
    delta: +0.000088
Morris Method's mu* (confidence interval):
        b: +0.793240 (+0.083989)
        q: +0.491263 (+0.079408)
     mean: +0.226283 (+0.055353)
    stdev: +0.003146 (+0.001605)
    delta: +0.001092 (+0.000557)
Morris Method's sigma:
        b: +0.565293
        q: +0.533756
     mean: +0.355756
    stdev: +0.011053
    delta: +0.003803
```
Concurring with the PRIM analysis in [Scenario Discovery](scenario-discovery), we can see that ```b```, ```q```, and ```mean``` show the largest sensitivities when we are interested in the reliability.  

##### Sobol Method
The Morris Method only calculates the sensitivities for each ```Parameter``` in isolataion, whereas the Sobol Method will allow us to compute the second-order and total-order sensitivities as well.  We can run the Sobol Method using the following command:

```python
sobol_result = sa(lake_model, "reliability", policy=policy, method="sobol", nsamples=10000)
```
We have given the ```sa``` function the required information in the first three parameters (```lake_model```, ```"reliability"```, ```policy=fixed_policy```), and then described the sampling method that we want to use for it:
* ```method="sobol"``` - we identified the Sobol Method as our sampling method
* ```nsamples=10000``` - we set that we wanted to use 10,000 samples to generate the information

We can see textual results of this by running:
```python
print(sobol_result)
```
```
First order sensitivity indices (confidence interval):
        b: +0.522326 (+0.076853)
        q: +0.231881 (+0.068508)
     mean: +0.083772 (+0.037466)
    stdev: -0.000003 (+0.000562)
    delta: +0.000109 (+0.000243)
Total order sensitivity indices (confidence interval):
        b: +0.726612 (+0.066552)
        q: +0.421003 (+0.050506)
     mean: +0.204377 (+0.038823)
    stdev: +0.000038 (+0.000027)
    delta: +0.000006 (+0.000003)
Second order sensitivity indices (confidence interval):
            b - q: +0.050851 (+0.082890)
         b - mean: -0.000307 (+0.085593)
        b - stdev: +0.001434 (+0.074470)
        b - delta: +0.001517 (+0.074538)
         q - mean: +0.000903 (+0.087282)
        q - stdev: +0.025724 (+0.079989)
        q - delta: +0.025465 (+0.080092)
     mean - stdev: -0.019293 (+0.049712)
     mean - delta: -0.019390 (+0.049649)
    stdev - delta: -0.000148 (+0.000728)
```

We can also visualize these results as a bar chart with [confidence intervals](https://en.wikipedia.org/wiki/Confidence_interval) by running the following on the Sobol Method result using dot notation:
```python
fig = sobol_result.plot()
```
![sobol bar](https://github.com/joerybka/Rhodium/blob/master/images/sobol_bar_plot.png)

To better visualize the second-order indices in the Sobol Method, we can also run a different command to generate a radial graph:
```python
fig = sobol_result.plot_sobol(threshold=0.01)
```
![sobol radial 0.01](https://github.com/joerybka/Rhodium/blob/master/images/sobol_radial_plot_01.png)

In the figure above, the first and total-order indices for each parameter are indicated by the solid circle and the outer ring, respectively, where a larger radius indicates larger effects. The gray lines connecting the circles represents the second-order indices, with thicker lines corresponding to larger second-order effects.

The mean is floating on its own, since we told the plotting function to form relationships only between uncertain ```Parameter```s whose sensitivity index was greater than 0.01.

If we wanted instead to show the figure with a threshold of 0.0001, we would be able to see the effects between those with a lower sensitivity index:
```python
fig = sobol_result.plot_sobol(threshold=0.0001)
```
![sobol radial 0.0001](https://github.com/joerybka/Rhodium/blob/master/images/sobol_radial_plot_0001.png)

If we had a large number of uncertain ```Parameter```s, this type of graph could become difficult to read and confusing.  In order to facilitate somewhat easier interpretation, we can tell the plotting function to group certain ```Parameter```s together:
```python
plot_groups={
  "Lake Parameters" : ["b", "q"],
  "Natural Pollution" : ["mean", "stdev"],
  "Discounting" : ["delta"]
}

fig = result.plot_sobol(threshold=0.01, groups=plot_groups)
```
![sobol radial grouped](https://github.com/joerybka/Rhodium/blob/master/images/sobol_radial_grouped.png)

Above, we used the named parameter ```groups``` to tell the function that we wanted the algorithm to group certain parameters together, and it automatically color-coded them to ease our interpretation.

#### One-at-a-Time
One limitation in global sensitivity analysis is that it does not show where the sensitivities occur. For example, the analysis above shows that ```b```, ```q```, and ```mean``` are the three sensitive parameters, but it doesn't tell us where the parameters are having effect. We can use one-at-a-time (OAT) or regional sensitivity analysis to explore each parameter in detail. In OAT sensitivity analysis, we fix all parameters at their default value except one. For this one parameter, we then sample across its entire range and observe how the response of interest changes.

Similar to the ```sa``` function, Rhodium provides the ```oat``` function to facilitate this type of analysis.  We can generate an OAT visualization by running the ```oat``` function, providing the following values:
* The model on which to run the analysis (```lake_model```)
* The response of interest (```"reliability"```)
* The policy that we have defined (```fixed_policy```)
  * As before, the policy is not technically required, but since we do not have a default for our ```pollution_limit```, we must give Rhodium values for that

We are also going to provide a value indicating that we want to use 1000 samples for a better result, since the default is 100:
```python
fig = oat(lake_model, "reliability", policy=fixed_policy, nsamples=1000)
```
![oat plot](https://github.com/joerybka/Rhodium/blob/master/images/oat_plot.png)

Above, the plot on the left shows the percentage of total variance caused by each parameter.  We see that ```b``` and ```mean``` contribute most to the variance.  On the right we see a line plot showing how the response of interest (```"reliability"```) changes as the sampled ```Parameter``` changes.  Take ```b```, for example, shown in blue. ```b``` approaches 100% reliability as its value increases.  On the other hand, the mean level of pollution, ```mean```, causes a substantial reduction in reliability as the value increases.

You may have also noticed that ```q``` has no effect here, contrary to what we saw from global sensitivity analysis.  Recall that OAT sensitivity analysis fixes all but one ```Parameter``` at their default value.  This indicates that ```q``` has little to no effect when the other ```Parameter```s are fixed at their default.  One can expect that ```q``` will become more significant as the other ```Parameter```s deviate from their default.

### Code
Due to the explanations and results, it is easy to lose track of how little code we had to write to generate these analyses, due to the fact that Rhodium automates so much of our evaluation. [This link](sensitivity-analysis---script) will take you to a page that contains all of the code we wrote, including the preparatory code in [Setting Up Rhodium](using-rhodium), to generate this analysis.

### Finalizing Sensitivity Analysis
On this page, we have demonstrated how to identify uncertainties in our model, and then use the ```sa``` and ```oat``` functions provided by Rhodium to facilitate Sensitivity Analysis.  This allowed us to quickly and easily generate visualizations of our model, allowing us to identify and explore multiple qualities, such as the sensitivity of ```b```, ```q```, and ```mean```, and ```q```'s lack of instability when ```b``` and ```mean``` were held to defaults.