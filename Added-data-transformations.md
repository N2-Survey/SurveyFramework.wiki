Here is a summary of added calculations/transformations that have been applied to the data and are saved as new questions.
For the structure part of the limesurvey object they will be automatically added during the initialization and will appear in `s.questions`
The responses will only be calculated if requested by the used. They can be activated by defining a transformation dictionary added to the initialization steps described [here](https://github.com/N2-Survey/SurveyFramework/wiki/Data-structure-&-survey-object).  
  
For example: If we want to add the Mental Health transformations, we have to define which question labels should be used for the calculations:  
`dict_trafo = {"state_anxiety":"D1","trait_anxiety":"D2","depression":"D3"}`  
`s.read_responses(input_path + csv_filename,dict_trafo)`

***
**Mental Health Scores and Classifications**

We use the PHQ-8 [1] and a short form of the STAI [2] questionnaire to evaluate symptoms of depressive and anxiety symptoms among our participants.

Evaluated are
* State Anxiety: as the overall level of anxiety symptoms
* Trait Anxiety: as the current level of anxiety symptoms
* Depression: as the overall level of depressive symptoms

For each of them the answers are transformed into scores as described in the references above and are summed up.
There are then saved as Mental health scores in `"state_anxiety_score","trait_anxiety_score","depression_score"` in the limesurvey object.

Additionally, a classification in Mental Health levels is done converting the scores:

* Anxiety: high anxiety (45-80 points), moderate anxiety (38-44 points), no or low anxiety (0-37 points)
* Depression: severe depression (20-24 points), moderately severe depression (15-19 points), moderate depression (10-14 points), mild depression (5-9 points), no to minimal depression (0-4 points)

And saved as `state_anxiety_class", "trait_anxiety_class", depression_class"` in the limesurvey object.

The dictionary entries for the dict_trafo should look like this, if e.g. question "D3" contains the questions related to depression and so forth...
`dict_trafo = {"state_anxiety":"D1","trait_anxiety":"D2","depression":"D3"}`

Explanation of the same calculations can be also found in our previous survey reports [3,4,5]

***
**PhD Duration**


***
**Overall Satisfaction Scores**


***
**Supervision Rating Scores**


***
[1] Kroenke, K./Spitzer, R. L./Williams, J. B./Löwe, B. (2010): The patient health questionnaire somatic, anxiety, and depressive symptom scales: a systematic review. In: General hospital psychiatry, 32 (4), pp. 345-359. DOI: https://doi.org/10.1016/j.genhosppsych.2010.03.006  
[2] Marteau, T. M./Bekker, H. (1992): The development of a six-item short-form of the state scale of the spielberger state-trait anxiety inventory (STAI). In: British Journal of Clinical Psychology, 31 (3), pp. 301-306. DOI: https://doi.org/10.1111/j.2044-8260.1992.tb00997.x  
[3] Peukert, K./Jacobi, L./Geuer, J. et al. (2020): Survey report 2019. Bonn: Helmholtz Juniors. https://www.helmholtz.de/fileadmin/user_upload/06_jobs_talente/Helmholtz-Juniors/Survey_Report2019_update.pdf (08.11.2021)  
[4] Beadle, B./Do, S./El Youssoufi, D. et al. (2020): Being a Doctoral Researcher in the Leibniz Association: 2019 Leibniz PhD Network Survey Report. Berlin: Leibniz PhD Network. PID: https://nbn-resolving.org/urn:nbn: de:0168-ssoar-69403-1  
[5] Olsthoorn, L. H., Heckmann, L. A., Filippi, A., Vieira, R. M., Varanasi, R. S., Lasser, J., et al. (2020). PhDnet Report 2019. doi:10.17617/2.3243876 (http://hdl.handle.net/21.11116/0000-0006-B81B-D)