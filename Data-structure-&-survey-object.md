**Data files **

The data files needed are (example dummy files in https://github.com/N2-Survey/SurveyFramework/tree/main/data)
* A xml file containing the survey structure. 
* A csv file containing the survey responses exported by using the question codes and answer codes only. 
They can be exported from limesurvey or will be provided by your survey coordinator.

**Initialize Survey Object **

1. Define file paths and names:

`input_path = "/home/lea/Documents/PhDNet/PhDSurvey2021/SurveyFramework/data/"` \n
`xml_filename = "survey_structure_2021.xml"` \n
`csv_filename = "dummy_data_2021_codeonly.csv"` \n
`output_path = "/home/lea/Documents/PhDNet/PhDSurvey2021/figures/"`

2. Read in the survey structure via the xml file:

`s = LimeSurvey(input_path + xml_filename)`

3. Read in the survey responses via the csv file:

`s.read_responses(input_path + csv_filename)`

4. Define the output path

`s.output_folder = output_path`