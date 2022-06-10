## Item Selection and Adjustment
###  Item Selection
* There is a vast number of questionnaires available on the ABCD datasets related to stressors. We first narrowed down the questionnaires based on the review paper (Hoffman, E. A., Clark, D. B., Orendain, N., Hudziak, J., Squeglia, L. M., & Dowling, G. J. (2019). Stress exposures, neurodevelopment and health measures in the ABCD study. _Neurobiology of stress_) and added as needed by going through all questionnaires.
* Once a list of questionnaires is prepared, check the number of responses through DEAP (https://deap.nimhda.org/) to see if questionnaires have dataset for roughly the full sample. Better to check at the questionnaire level, rather than at the item level because the number of responses are roughly same for items within one questionnaire
  * When the same measure was administered to both parents and children, parental responses were selected
  * When only the subset of participants responded, the measure was excluded
* Extract the dataset from the ABCD.
* Sometimes, items have weird response coding (e.g. Has ANY blood relative of your child ever attempted or committed suicide?1=yes;0=no;**999=don't know;7=refuse to answer**; If your child wanted to get some cigarettes, how easy would it be for her/him to get some? 0 = Very hard; 1 = Sort of hard; 2 = Sort of easy; 3 = Very easy; **4 = Don't know**). Check weird coding and recode them as NA.
* The final list of variables went through adjustment can be found in [Variable List.xlsx](https://github.com/VU-BRAINS-lab/Jeong_Environmental_Bifactor/blob/main/Variable%20List.xlsx)

### Item Checking and Adjustment in R
R script used for data preprocessing can be found in [ABCDEnvironmentalStressDataPreprocessing.R](https://github.com/VU-BRAINS-lab/Jeong_Environmental_Bifactor/blob/main/ABCDEnvironmentalStressDataPreprocessing.R)

#### Binary and ordinal variables
* Check for low endorsement for binary and ordinal variables (<.5%)
  * Exclude if the item is binary
  * If the item is ordinal, combine responses with low endorsement. Exclude if response is still low (<.5%)
* Make contingency table for all pairs of binary and ordinal variables and check for cell with 0. If the cell contains 0, it will not be possible to estimate polychromic correlations with other items. Exclude items causing the 0 cell
  * All nested items followed by a prompt item are excluded because they make contingency cell of 0 with the prompt item
#### Continuous variables
Once moved to Mplus, factor analyses may not run if an item's variance is high which can happen with continuous variables with big ranges. Before adjusting variance, log-transforming highly skewed variables will lower the variance by pulling in the extreme values toward the mean so that outliers have less influence.
* Check skewness of continuous items in R through 
  * Histogram
  * Double checking with skewness function
* Log transform skewed items
  * For negatively skewed items, need to reverse the score first before log transformation. Without reversing, log-transformation will pull in the mode toward the intermediate values without affecting the outliers, thereby worsening skew. Make a note on these items because the direction will be changed for interpretation in the factor analysis.
  * For variables of which the lowest value is 0, add 1 before log transformation because log(0) will cause error
* For non-skewed items with high variance, adjust the variance (e.g., dividing by 100)

### Checking Correlation and Doublets in R
Pairs of items with high correlation or high inter-item correlation can cause redundancy in factor analysis. We used _r_ > .9 and ICLUST scores > .85 as criterion for high correlation.
* Check for correlation > .9 or < -.9 for every pair of items in R. For the identified pairs, retain a variable with more spread in response or greater representativeness.
* Run ICLUST to identify doublets (i.e., two redundant items forming cluster). For the identified pairs of doublets with ICLUST scores > .85, retain a variable with more spread in response or greater representativeness

## Exploratory Structural Equation Modeling (ESEM)
* Once you have the final list of items ready to go through the exploratory analysis, check scree plot in R to determine the number of factors that can be extracted from the final items by looking for the elbow (i.e. where the eigenvalues seem to level off. Select the factors to the left of the elbow)
* Randomly select participants (e.g. 9000) to run for ESEM analysis in R
* Save as .dat for Mplus running
* In Mplus, use [Environmental_Bifactor_ESEM.inp](https://github.com/VU-BRAINS-lab/ABCD_Environmental_Bifactor/blob/main/Environmental_Bifactor_ESEM.inp) to run ESEM. Details below.
  * Load the subject data from the .dat file
  * Specifies variable names in the .dat file in the correct order
  * Specifies which variables will be used in the analyses
  * Specifies which variables are categorical
  * Specifies notation for missing variables
  * Applies post-stratification weights to account for the stratification of the sample in data collection sites
  * Specifies ID variable
  * Accounts for clustering within families
  * Specifies the analysis estimator, iterations, and type
  * Specifies rotation as OBLIMIN
  * Runs ESEM with environmental stressor variables
    * In the command, "Model: f1-f4", can change the number of factors as obtained from the scree plot. (e.g., f1-f2, f1-f3)
* In the output, under STANDARDIZED MODEL RESULTS, standardized loadings of all items on each factor are available. Variables with a loading of ≥ ± 0.4 are retained for confirmatory bifactor analysis. If a variable loaded onto multiple factors with a loading ≥ 0.40, then that variable is assigned to a factor with higher loading.

## Bifactor Modeling 
* In Mplus, use [Environmental_Bifactor.inp](https://github.com/VU-BRAINS-lab/ABCD_Environmental_Bifactor/blob/main/Environmental_Bifactor.inp) to run Bifactor Modeling. Details below. 
  * Load the subject data from the .dat file
  * Specifies variable names in the .dat file in the correct order
  * Specifies which variables will be used in the analyses
  * Specifies which variables are categorical
  * Specifies notation for missing variables
  * Applies post-stratification weights to account for the stratification of the sample in data collection sites
  * Specifies ID variable
  * Accounts for clustering within families
  * Specifies the analysis estimator, iterations, and type
  * Runs bifactor with environmental stressor variables
    * General factor is defined by all items with standardized loadings ≥ 0.4 obtained from ESEM 
    * Specific factors are defined by items loaded on each specific factor by ≥ 0.4
    * Set all factors to be orthogonal to each other
  * Specify residual correlation
    * The main thing to look for in bifactor results are fit indices. If fit indices are poor, it means the model could have been misidentified. Adding mod(all) in the output syntax will give modification indices which are commands (i.e., constraints) that can be added in the model to improve fit indices. How much these commands will improve fits are given by M.I. in the output. However, there needs to be justification for applying these constraints. Maximum of 2 residual correlation is acceptable given that some nuisance covariance between items might not have been caught in previous steps.
* Model fit criteria
  * Chi-square ≥ .05, CFI ≥ .90, TLI ≥ .90, RMSEA ≤ .06, SRMR ≤ .08
  * _Note_ With large sample size, it is unlikely to achieve good fit for chi-square. TLI goes with CFI. So we only reported CFI, RMSEA, and SRMR in the paper.

## Second-Order Modeling 
* In Mplus, use [Environmental_SecondOrder.inp](https://github.com/VU-BRAINS-lab/Jeong_Environmental_Bifactor/blob/main/Environmental_SecondOrder.inp) to run Second-Order Modeling. Details below. 
  * Load the subject data from the .dat file
  * Specifies variable names in the .dat file in the correct order
  * Specifies which variables will be used in the analyses
  * Specifies which variables are categorical
  * Specifies notation for missing variables
  * Applies post-stratification weights to account for the stratification of the sample in data collection sites
  * Specifies ID variable
  * Accounts for clustering within families
  * Specifies the analysis estimator, iterations, and type
  * Runs bifactor with environmental stressor variables
    * Specific factors are defined by items loaded on each specific factor by ≥ 0.4
    * General factor is defined by the common variance across the subfactors
  * Specify residual correlation

## Structural Equation Modeling (SEM) with Brain Structures and Environmental Stressors obtained through Bifactor Modeling
* In Mplus, use [Environmental_Bifactor_SEMAnalysisVol.inp](https://github.com/VU-BRAINS-lab/ABCD_Environmental_Bifactor/blob/main/Environmental_Bifactor_SEMAnalysisVol.inp), [Environmental_Bifactor_SEMAnalysisCT.inp](https://github.com/VU-BRAINS-lab/ABCD_Environmental_Bifactor/blob/main/Environmental_Bifactor_SEMAnalysisCT.inp) to test associations between regional CT/GMV and environmental factors derived from a bifactor model controlling for the primary covariates (age, sex, race/ethnicity, MRI model). Details below.
  * Load the subject data from the .dat file
  * Specifies variable names in the .dat file in the correct order
  * Specifies which variables will be used in the analyses
  * Specifies which variables are categorical
  * Specifies notation for missing variables
  * Applies post-stratification weights to account for the stratification of the sample in data collection sites
  * Specifies ID variable
  * Accounts for clustering within families
  * Specifies the analysis estimator, iterations, and type
  * Runs a bifactor analysis with environmental stressor variables
  * Runs SEM models for regional CT/GMV according to the following formula: regional CT/GMV = age + sex + race/ethnicity + MRI model + average CT/total GMV + general environmental stressor + family dynamics + interpersonal support + neighborhood deprivation + urbanicity
* Use R scripts [FDR_Desikan_Bifactor_Volume.R](https://github.com/VU-BRAINS-lab/Jeong_Environmental_Bifactor/blob/main/FDR_Desikan_Bifactor_Volume.R), [FDR_Desikan_Bifactor_CT.R](https://github.com/VU-BRAINS-lab/Jeong_Environmental_Bifactor/blob/main/FDR_Desikan_Bifactor_CT.R) to run FDR to correct for multiple tests

## Structural Equation Modeling (SEM) with Brain Structures and Environmental Stressors obtained through Second-Order Modeling
* In Mplus, use [Environmental_Bifactor_SEMAnalysisVol_SecondOrder_General.inp](https://github.com/VU-BRAINS-lab/Jeong_Environmental_Bifactor/blob/main/Environmental_Bifactor_SEMAnalysisVol_SecondOrder_General.inp), [Environmental_Bifactor_SEMAnalysisCT_SecondOrder_General.inp](https://github.com/VU-BRAINS-lab/Jeong_Environmental_Bifactor/blob/main/Environmental_Bifactor_SEMAnalysisCT_SecondOrder_General.inp) to test associations between regional CT/GMV and general environmental stressor derived from a second-order model controlling for the primary covariates (age, sex, race/ethnicity, MRI model). Use [Environmental_Bifactor_SEMAnalysisVol_SecondOrder_Subfactors.inp](https://github.com/VU-BRAINS-lab/Jeong_Environmental_Bifactor/blob/main/Environmental_Bifactor_SEMAnalysisVol_SecondOrder_Subfactors.inp), [Environmental_Bifactor_SEMAnalysisCT_SecondOrder_Subfactors.inp](https://github.com/VU-BRAINS-lab/Jeong_Environmental_Bifactor/blob/main/Environmental_Bifactor_SEMAnalysisCT_SecondOrder_Subfactors.inp) to test associations between regional CT/GMV and specific environmental stressors derived from a second-order model controlling for the primary covariates (age, sex, race/ethnicity, MRI model). Note that general factor and subfactors should be run with separate scripts due to collinearity in the second-order model. Details below.
  * Load the subject data from the .dat file
  * Specifies variable names in the .dat file in the correct order
  * Specifies which variables will be used in the analyses
  * Specifies which variables are categorical
  * Specifies notation for missing variables
  * Applies post-stratification weights to account for the stratification of the sample in data collection sites
  * Specifies ID variable
  * Accounts for clustering within families
  * Specifies the analysis estimator, iterations, and type
  * Runs a second-order analysis with environmental stressor variables
    * General Factor Script: Runs SEM models for regional CT/GMV according to the following formula: regional CT/GMV = age + sex + race/ethnicity + MRI model + average CT/total GMV + general environmental stressor + family dynamics + interpersonal support + neighborhood deprivation + urbanicity
    * Subfactor Script: Runs SEM models for regional CT/GMV according to the following formula: regional CT/GMV = age + sex + race/ethnicity + MRI model + average CT/total GMV + family dynamics + interpersonal support + neighborhood deprivation + urbanicity
* Use R scripts [FDR_Desikan_SecondOrder_General.R](https://github.com/VU-BRAINS-lab/Jeong_Environmental_Bifactor/blob/main/FDR_Desikan_SecondOrder_General.R), [FDR_Desikan_SecondOrder_SubFactors.R](https://github.com/VU-BRAINS-lab/Jeong_Environmental_Bifactor/blob/main/FDR_Desikan_SecondOrder_SubFactors.R) to run FDR to correct for multiple tests

## Structural Equation Modeling (SEM) with Psychopathology factors
* In Mplus, use [Environmental_Bifactor_SEM_with_PsychBifactor.inp](https://github.com/VU-BRAINS-lab/ABCD_Environmental_Bifactor/blob/main/Environmental_Bifactor_SEM_with_PsychBifactor.inp) to run SEM with Psychopathology factors. The scripts above analyzes associations between environmental stress factors and psychopathology factors derived from bifactor analyses. Details below.
  * Load the subject data from the .dat file
  * Specifies variable names in the .dat file in the correct order
  * Specifies which variables will be used in the analyses
  * Specifies which variables are categorical
  * Specifies notation for missing variables
  * Applies post-stratification weights to account for the stratification of the sample in data collection sites
  * Specifies ID variable
  * Accounts for clustering within families
  * Specifies the analysis estimator, iterations, and type
  * Runs a bifactor analysis with environmental stressor variables
  * Runs SEM models according to the following formula: psychopathology factor = general environmental stressor + family dynamics + interpersonal support + neighborhood deprivation + urbanicity
* Use R script [FDR_Regression.R](https://github.com/VU-BRAINS-lab/Jeong_Environmental_Bifactor/blob/main/FDR_Regression.R) to run FDR to correct for multiple tests
