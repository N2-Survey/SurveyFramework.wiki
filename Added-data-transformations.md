Here is a summary of added calculations/transformations that have been applied to the data and are saved as new questions.
For the structure part of the limesurvey object they will be automatically added during the initialization and will appear in `s.questions`
The responses will only be calculated if requested by the used. They can be activated by defining a transformation dictionary added to the initialization steps described [here](https://github.com/N2-Survey/SurveyFramework/wiki/Data-structure-&-survey-object).  
  
For example: If we want to add the Mental Health transformations, we have to define which question labels should be used for the calculations:  
`dict_trafo = {"state_anxiety":"D1", "trait_anxiety":"D2", "depression":"D3"}`  
Similarly, we can add Supervision Rating transformations:  
`dict_trafo = {"supervision":["E7a", "E7b"]}`  
The requested transformations will be performed and are saved in the resulting limesurvey object:  
`s.read_responses(input_path + csv_filename, dict_trafo)`

***
**Mental Health Scores and Classifications**

We use the PHQ-8 [1] and a short form of the STAI [2] questionnaire to evaluate symptoms of depressive and anxiety symptoms among our participants.

Evaluated are
* State Anxiety: as the overall level of anxiety symptoms
* Trait Anxiety: as the current level of anxiety symptoms
* Depression: as the overall level of depressive symptoms

For each of them the answers are transformed into scores as described in the references above and are summed up.
One difference introduced to the earlier calculations is:
Entries with at least half of the subquestions answered will be processes and the score will be scaled up based on how many subquestions are answered, e.g. score will be scaled by 8/5 if 5 out of 8 subquestions answered.

There are then saved as Mental health scores in `"state_anxiety_score", "trait_anxiety_score", "depression_score"` in the limesurvey object.

Additionally, a classification in Mental Health levels is done converting the scores:

* Anxiety: high anxiety (45-80 points), moderate anxiety (38-44 points), no or low anxiety (0-37 points)
* Depression: severe depression (20-24 points), moderately severe depression (15-19 points), moderate depression (10-14 points), mild depression (5-9 points), no to minimal depression (0-4 points)

And saved as `"state_anxiety_class", "trait_anxiety_class", "depression_class"` in the limesurvey object.

The dictionary entries for the dict_trafo should look like this, if e.g. question "D3" contains the questions related to depression and so forth...
`dict_trafo = {"state_anxiety":"D1", "trait_anxiety":"D2", "depression":"D3"}`

Explanation of the same calculations can be also found in our previous survey reports [3,4,5]

***
**PhD Duration**

We use the questions `A8a`, `A8b`, `A9a` and `A9b` to calculate the length of PhD duration. Responses that are "I don't know", "I don't want to answer this question" or "No Answer" in 'year' columns (A8b and A9b) are treated as missing values while the same responses in 'months' columns (A8a and A9a) are imputed as June (i.e. 06).

Output of calculated PhD durations are saved in 3 formats, `"phd_duration_days", "phd_duration_months" and "phd_duration_years"`. Additionally, the output phd_duration_months is also binned in the following categories and saved in the format `"phd_duration_category"` for plotting: "<12 months", "13-24 months", "25-36 months", "37-48 months" and ">48 months".

The dictionary entries for the dict_trafo should look like this, 
`dict_trafo = {"duration":("A8a","A8b"),("A9a","A9b")}`

***
**Conversion of Range to Numerical**

Several questions are answered with numeric ranges:
| Question | B1b | B2 | B3 | B4 | B10 | C4 | C8 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Topic | time without pay | income | living costs | contract duration | vacation days | working hours | vacation days taken |
| Variable | "noincome_duration" | "income_amount" | "costs_amount" | "contract_duration" | "holiday_amount" | "hours_amount" | "holidaytaken_amount" |

For the calculation of statistical values (e.g. median), these ranges need to be converted to numerical values.
For this purpose, the ranges are approximated by the mean of the corresponding range.

The resulting numeric values are saved in the limesurvey object in corresponding variables (cf. Table above).

The dictionary entries should look like this: `dict_trafo = {"range": ["B2", "B3", "B4", "B10", "C4", "C8"]}`.

***
**Overall Satisfaction Scores and Classifications**

We use question `C1` to calculate a general satisfaction score summarizing different aspects (e.g. supervision, salary, vacation days, ...) of the work as a doctoral researcher. Each subquestion (e.g. `C1_SQ001`) is a single-choice question that can be answerwed with:

| Answer possibility | Very satisfied | Rather satisfied | Neither satisfied nor dissatisfied | Rather dissatisfied | Very dissatisfied |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Answer rating | 5 | 4 | 3 | 2 | 1 |

The mean of the answer ratings (of all corresponding subquestions) is calculated and the result is rounded to the next integer. Responses including "I don't know", "I don't want to answer this question" or "No Answer" are ignored. The resulting score `"satisfaction_score"` and the class `"satisfaction_class"` are saved in the limesurvey object.  

| Satisfaction score | 5 | 4 | 3 | 2 | 1 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Supervision class | A1: very satisfied | A2: rather satisfied | A3: neither satisfied nor dissatisfied | A4: rather dissatisfied | A5: very dissatisfied |

The dictionary entries should look like this: `dict_trafo = {"satisfaction":"C1"}`.

***
**Supervision Rating Scores and Classifications**

We use questions `E7a` and `E7b` to calculate two different supervision satisfaction scores:
* Formal supervision: supervision satisfaction by formal supervisor (`E7a`)
* Direct supervision: supervision satisfaction by direct supervisor (`E7b`)

Both questions contain multiple single-choice subquestions (e.g. `E7a_SQ001, ..., E7a_SQ013`) that can be answered with:  
| Answer possibility | Fully agree | Rather agree | Neither agree nor disagree | Rather disagree | Fully disagree |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Answer rating | 5 | 4 | 3 | 2 | 1 |

For each supervision score, the mean of the answer ratings (of all corresponding subquestions) is calculated and the result is rounded to the next integer. Responses including "I don't know", "I don't want to answer this question" or "No Answer" are ignored. 
The resulting supervision scores `"formal_supervision_score", "direct_supervision_score"` are saved in the limesurvey object.  
These scores are also transformed to classes `"formal_supervision_class", "direct_supervision_class"` which are also saved in the limesurvey object.
| Supervision score | 5 | 4 | 3 | 2 | 1 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Supervision class | A1: very satisfied | A2: rather satisfied | A3: neither satisfied nor dissatisfied | A4: rather dissatisfied | A5: very dissatisfied |

The dictionary entries should look like this: `dict_trafo = {"supervision":["E7a", "E7b"]}`.


***
[1] Kroenke, K./Spitzer, R. L./Williams, J. B./Löwe, B. (2010): The patient health questionnaire somatic, anxiety, and depressive symptom scales: a systematic review. In: General hospital psychiatry, 32 (4), pp. 345-359. DOI: https://doi.org/10.1016/j.genhosppsych.2010.03.006  
[2] Marteau, T. M./Bekker, H. (1992): The development of a six-item short-form of the state scale of the spielberger state-trait anxiety inventory (STAI). In: British Journal of Clinical Psychology, 31 (3), pp. 301-306. DOI: https://doi.org/10.1111/j.2044-8260.1992.tb00997.x  
[3] Peukert, K./Jacobi, L./Geuer, J. et al. (2020): Survey report 2019. Bonn: Helmholtz Juniors. https://www.helmholtz.de/fileadmin/user_upload/06_jobs_talente/Helmholtz-Juniors/Survey_Report2019_update.pdf (08.11.2021)  
[4] Beadle, B./Do, S./El Youssoufi, D. et al. (2020): Being a Doctoral Researcher in the Leibniz Association: 2019 Leibniz PhD Network Survey Report. Berlin: Leibniz PhD Network. PID: https://nbn-resolving.org/urn:nbn:de:0168-ssoar-69403-1  
[5] Olsthoorn, L. H., Heckmann, L. A., Filippi, A., Vieira, R. M., Varanasi, R. S., Lasser, J., et al. (2020). PhDnet Report 2019. doi:10.17617/2.3243876 (http://hdl.handle.net/21.11116/0000-0006-B81B-D)