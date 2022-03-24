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

**Filtering the survey responses**