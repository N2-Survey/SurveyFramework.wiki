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
* `save=True`: Whether to save the figure with the default name of the question label. If a string is given, it will be used as a filename. Default is True.
* `theme`: Colour theme of the plot. For examples, see https://seaborn.pydata.org/generated/seaborn.set_theme.html.

If multiple-choice question, specific options include:
* `sort="descending"`: to sort the results in descending or ascending order. Default is "descending".
* `display_title`: Whether to display title of the plot. Default is True.
* `bar_thickness`: Thickness of the bars. Default is 1. 
* `bar_spacing`: Spacing between the bars. Default is 1.2.
* `display_threshold`: A threshold below or equal to which bars are hidden. Default is 0.
* `wrap_text`: Whether to wrap text if it is too long to fit in a single line. Default is True.

***
**Comparison Plots**

To compare the answers of different questions with each other use:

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
- `plot_title_position = (x,y)` changes x and y position of the plot_title, if not given the position is calculated from the number of entries and columns of the legend so it does not interfere.
- `save=True` or `save=myfilename.png` or `save=myfilename.pdf` saves the comparison plot either as question_label.png, or as myfilenam as a png or as myfilename as a pdf (for better scalability)
- `fileformat = png` or `fileformat = pdf` changes format of the savefile, standard is png
- `dpi =` change resolution of saved figure, only important for png, standard is same as figure while plotting
- `answer_sequence = [...,...,...]` getting the answers in the right order (as they are in the `question`) made the inclusion of an `answer_sequence` variable necessary, which also can be used if you want to give the order of bars yourself, just add in a list with the answers as entries in the order you want
- `legend_title = True` or `legend_title='my own legend title'` will add the `compare_with` question or "my own legend title" as title above the legend
- `legend_sequence = [...,...,...]` change order of legend entries
- `calculate_aspect_ratio = False` takes the aspect ratio from rc Parameters, standard is `calculate_aspect_ratio=Falseaspect` ratio is calculated from number of bars, `barwidth` and positioning of the bars
- `maximum_length_x_axis_answers =` sets the maximum number of letters before x-axis entry gets a line break, standard is 20
`show_zeros = False` will remove the broader lines that are plotted for 0% bars
![multi_multi_2](https://user-images.githubusercontent.com/60603101/168572338-02000e3a-3f4e-408c-a201-8710e8105ac8.png)

- `bubbles=100` will change the bar plot to a bubbles plot with answers to `question` as x-Axis and answers to `compare_with` as y-Axis. bubble size modificator is changed by setting another value for `bubbles=`. Bubbles have size according to percentage on the bar-plot. Only works at the moment for multiple-choice-multiple-choice and multiple-choice-single-choice comparison.
![multi_multi_2_bubbles](https://user-images.githubusercontent.com/60603101/168572366-1b423ab8-3c26-41be-829d-ddadb9669f8f.png)

