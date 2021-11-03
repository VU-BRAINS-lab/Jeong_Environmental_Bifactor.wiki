##  Item Selection
* There is a vast number of questionnaires available on the ABCD datasets related to stressors. We first narrowed down the questionnaires based on the review paper (Hoffman, E. A., Clark, D. B., Orendain, N., Hudziak, J., Squeglia, L. M., & Dowling, G. J. (2019). Stress exposures, neurodevelopment and health measures in the ABCD study. Neurobiology of stress, 10, 100157.) and added as needed by going through all questionnaires.
* Once a list of questionnaires is prepared, check the number of responses through DEAP (https://deap.nimhda.org/) to see if questionnaires have dataset for roughly the full sample. Better to check at the questionnaire level, rather than at the item level because the number of responses are roughly same for items within one questionnaire
  * When the same measure was administered to both parents and children, parental responses were selected
  * When only the subset of participants responded, the measure was excluded
* Extract the dataset from the ABCD.

## Item checking
* Sometimes, items have weird coding of responses (e.g. 1=yes;0=no;999=don't know;7=refuse to answer). Check weird coding and recode them as NA.
* Check for low endorsement for binary and ordinal variables (<.5%) (## exclusion criteria 1: Endorsement < .5% in R)
  * Exclude if the item is binary
  * If the item is 
