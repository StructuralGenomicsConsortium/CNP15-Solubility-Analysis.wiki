@ucnvwqt started the analysis by plotting either predicted solubility or cLogP (from various software) vs. measured solubility, and predicted LogS vs. cLogS (calculated using measured solubility) 

Summary:

1. generally the correlation seems to be very poor, but better correlation was observed when using LogS. 
          
2. More accurate prediction was observed when predicting molecules with lower solubility.

@ucnvwqt also found that despite the low accuracy, Chemaxon emerges as the most consistent tool for predicting logS, while Datawarrior exhibits reliability in predicting LogP. The full report can be found [here](https://github.com/StructuralGenomicsConsortium/CNP15-Solubility-Analysis/blob/main/Reports%20Papers%20Theses/2024%20Wee%20Qi%20MPharm%20UCL/Wee%20Qi%20Solubility%20thesis.pdf) and "live" discussions remain in the Issues.

Remaining questions:

1) Is this lack of correlation generally agreed? i.e. are there many other examples in the literature that describe this?
2) Is there still value to the medicinal chemist of keeping cLogP in mind when designing compounds?
3) Are there tools out there that will do better (e.g. in industry)?
