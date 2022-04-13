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
- `add_questions=['A6']`: add further questions to the plot that are compared with `compare_with`, have to be the same question type as the first question, so if 'A1' is a single-choice question, the entries in `add_questions` have to be single choice as well.
- `bar_width` changes the width of the bars in the plot, standard is 0.8
- `totalbar=True` will calculate and add a total bar to the comparison plot
- `suppress_answers=['Yes','Male']` will filter out the given answers from the plot
- `ignore_no_answer = False` will plot the bar of people who gave no answer, which is standard filtered out
- `threshold_percentage = ` will remove the labels on bars that are lower percentage then given here
- `bar_positions = [0,1.5,4,13]` will position the first four bars where specified and adjust the position of additional non-specified bars accordingly.
- `legend_columns =` will change the number of columns of the legend: if set too high (so legend is broader then the plot) the plot might be pressed to the side and mushed to unrecognizable
- `plot_title = True` or `plot_title = 'my own title'` will add the `question` as title or "my own title" as title of the plot

[Describe comparison plotting function and its mandatory and optional arguments here].