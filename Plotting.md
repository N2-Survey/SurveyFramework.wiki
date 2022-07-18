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

Optional arguments:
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


***
**Numeric Comparison Plots**

To filter and plot a numeric question ("B1b", "B2", "B3", "B4", "B10", "C4", "C8") with up to two single-choice questions.
The numerical question can be filtered using a dictionary with keys as single-choice questions and values as the answers to these single-choice questions.

Possible function calls for single comparison (performs filtering for each answer possibility separately):
* `s.plot_numeric_comparison("B2", {"A6": "all"})`
* `s.plot_numeric_comparison("B2", {"A6": ["A1", "A3"], "A7": ["A1", "A2"]})`

Possible function calls for multiple comparisons (performs multiple filtering combining the answer possibilities from two questions):
* `s.plot_numeric_comparison("B2", {"A6": ["A1", "A3"], "A7": ["A1", "A2"]}, simple_filtering=False)`

`question`: mandatory, numeric question

`questions_to_filter`: mandatory, dict with keys being single-choice questions

Optional arguments:
- `simple_filtering = True`: Perform simple filtering for each answer possibility separately. If False, `questions_to_filter` needs to have exactly two dict keys.
- `valid_questions = None`: List of valid numeric questions for `question`. If None, use ["B1b", "B2", "B3", "B4", "B10", "C4", "C8"].
- `display_title = True`: Display question as title in resulting plot.
- `display_unfiltered_data = True`: Display distribution of total data (without filtering) as first topmost subplot.
- `display_median = True`: Display median of the (total and filtered) distributions in each subplot.
- `display_no_answer = True`: Hide invalid answers.
- `display_percents = True`: Display percentages for each bar in each subplot.
- `percent_threshold = 5`: Minimum percentage value to be displayed. Lower percentages will be hidden.
- `fig_size_inches = None`: Size of the resulting figure in inches. If None, use default values that work well for all `valid_questions`.
- `save = True`: Save the resulting figure, naming is the following: e.g. 'Numeric_simple_comparison_B2_with_A6.png', 'Numeric_multiple_comparison_B2_with_A6_A7.png'
- `wrap_text = True`: Wrap title (55 characters) and label (20 characters) text.
- `y_axis_max = None`: Maximum of y-axis either for all subplots (when `int` is passed) or for each subplot (when `array` with correct size is passed). If None, use 160% of maximum value of subplot.

`s.theme["style"] = "white"`

`s.theme["palette"] = "tab10"`

`s.plot_numeric_comparison("B2", {"A6": "all"})`
![Numeric_simple_comparison_B2_with_A6](https://user-images.githubusercontent.com/96238884/179578683-3b97cfc2-48da-4e00-ba4d-5b97b39fbc90.png)

`s.plot_numeric_comparison("B2", {"A6": ["A1", "A3"], "A7": ["A1", "A2"]})`
![Numeric_simple_comparison_B2_with_A6_A7](https://user-images.githubusercontent.com/96238884/179578893-08dc646e-2b80-4f90-b552-a42a0412cf92.png)

`s.plot_numeric_comparison("B2", {"A6": ["A1", "A3"], "A7": ["A1", "A2"]}, simple_filtering=False)`
![Numeric_multiple_comparison_B2_with_A6_A7](https://user-images.githubusercontent.com/96238884/179578897-8e1a6648-2dc1-4f13-8367-f5cb2b6b18ce.png)

