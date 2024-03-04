@ucnvwqt started the analysis by plotting either predicted solubility or cLogP(from various Software) vs. measured solubility, and predicted LogS vs. cLogS (calculated using measured solubility) 

Summary:

1. generally the correlation seems to be very poor, but better correlation was observed when using logS. 
          
2. More accurate prediction was observed when predicting molecules with lower solubility.

@ucnvwqt also found that despite the low accuracy, chemaxon emerges as the most consistent tool for predicting log S, while Datawarrior exhibits reliability in predicting log P. 

These findings in align with many studies are based on the LogS of the drug like molecules.

But I believe many medicinal chemists may simply use the value of cLogP to triage molecules at the very early stage of drug discovery. And my question is despite the various factors that affect solubility, whether it is possible to find out a best cutoff cLogP to triage molecules with the highest accuracy? It is what I am trying to find out.

More details of what's been done can be found [here](https://github.com/StructuralGenomicsConsortium/CNP15-Solubility-Analysis/issues/6).