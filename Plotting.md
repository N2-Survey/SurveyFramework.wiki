[Describe all the different plotting function and their parameters.]

It contains **Simple Plots** for displaying the results of single questions and **Comparison Plots** for enabling a display of comparison between two or more questions.  
  
Mainly we have three different question types 'single-choice', 'multiple choice' and 'array'. The usage of the function below might depend on the question type.     
  
***
**rc Parameters**

Many plot feature can be controlled by changing the rc paramters using s.theme in the environment, for example:

Set the Figure Size `s.theme["rc"]["figure.figsize"] = (9,7)`  
For all rc parameters see [here](https://matplotlib.org/stable/api/matplotlib_configuration_api.html#matplotlib.rcParams)

or:
Set the Color palette `s.theme["palette"] = "Reds"`  
Set the font size: `s.theme["font_scale"]=1.5`  


***
**Simple Plots**

To plot a single question use  

`s.plot('C3')`  
  
with the options  
* `save=True`: to save the figure with the default name of the question label. If a string is given, it will be used as a filename.
* ...
*

***
**Comparison Plots**

`s.plot('A1', compare_with = 'A6')`

Implemented for: 
- single-choice-single-choice-comparisons

- multiple-choice-single-choice-comparisons

`compare_with` is the only mandatory argument

optional arguments:

[Describe comparison plotting function and its mandatory and optional arguments here].