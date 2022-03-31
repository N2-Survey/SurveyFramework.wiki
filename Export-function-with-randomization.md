To share data among different institutions without violating anonymity, we introduced an export function that permutes the different answers and removes free text answers.
**The exported csv can be used again in limesurvey, but only for investigating single questions, not comparing them** (correlations between question have been destroyed on purpose by the permutation)

To export the data:

`s.export_to_file(organisation='MPS',drop_columns='A2',rename_columns={"A5":"A7"},directory=output_path)`
with the options:
* `organisation`: A column for the organization that is exported is added, in the example "MPS" is added as an answer to all rows in the column 
* `drop_columns`: to specify columns that should be deleted because they make it too easy to identify people, in the example "A2" is deleted which asked for the specific institute participants work at
* `rename_columns`: takes a dictionary to rename certain columns (question labels) which might be needed to synchronize labels between organizations. In the example question "A5" is renamed to be "A7"
* `directory`: specify the path to where the file should be saved
