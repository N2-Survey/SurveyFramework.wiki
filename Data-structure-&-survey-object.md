**Data files**

The data files needed are (example dummy files [here](https://github.com/N2-Survey/SurveyFramework/tree/main/data))
* A xml file containing the survey structure. 
* A csv file containing the survey responses exported by using the question codes and answer codes only. 
They can be exported from limesurvey or will be provided by your survey coordinator.

**Initialize Survey Object**

Here we will load our survey structure and responses into a survey object **s**

1. Define file paths and names:

`input_path = "/home/lea/Documents/PhDNet/PhDSurvey2021/SurveyFramework/data/"`   
`xml_filename = "survey_structure_2021.xml"`  
`csv_filename = "dummy_data_2021_codeonly.csv"`  
`output_path = "/home/lea/Documents/PhDNet/PhDSurvey2021/figures/"`

2. Read in the survey structure via the xml file:

`s = LimeSurvey(input_path + xml_filename)`

3. Read in the survey responses via the csv file:

`s.read_responses(input_path + csv_filename)`

During this step different transformation can also be added to the framework as described [here](https://github.com/N2-Survey/SurveyFramework/wiki/Added-data-transformations)

4. Define the output path

`s.output_folder = output_path`