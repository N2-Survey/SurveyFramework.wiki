After initializing the survey object **s** as described [here](https://github.com/N2-Survey/SurveyFramework/wiki/Data-structure-&-survey-object) we can have a look at the survey structure and respones

**Investigate the survey structure**

Display all survey questions  
`s.questions`

or only the once in Section A (starting with A)  
`s.questions[s.questions.index.str.startswith("A")]`

Get information (question text, type, answer options,...) about a specific question (here question "A6")  
`s.get_question("A6")`

Get the answer options for a specific questions (here question "A6")  
`s.get_choices("A6")`

**Investigate the survey responses**

Display all survey responses  
`s.responses`

Display the responses to a single questions.
`s.get_responses("A6",labels=True)`
with the options:
* `labels=True`: to see the labels for each answer and question and not just the code (False for only code)
* `drop_other=True`: to drop the "Other" (often free text) option

Check the question type:
`s.get_question_type("A6")`
We have 3 main question types (+free and numeric types): single-choice, multiple-choice and array

Display the counts for a question:
`s.count("A6")`
with the options:
* `labels=True`: to see the labels for each answer and question and not just the code (False for only code)
* `add_totals=True` : To show the total responses for the question as well 
* `percents=True` : To show percentage instead of counts

**Filtering the survey responses**

To select only people that answered "A1" on the question "A11" (use methods above to find question an answer codes)
`s_filtered = s.query("A11 == 'A1'")`
The s_filtered survey object can now be used with all functions in the same way as the s object.

To filter out the "No Answer" (nan values are converted to it) for a specific question (here for question "A11") use:
`s_filtered = s.filter_na("A11")`
