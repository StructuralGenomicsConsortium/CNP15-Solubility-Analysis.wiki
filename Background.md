This project aims to explore how accurate it is to use available software to predict the solubility of small organic (drug-like) molecules using available software. 

To do this we will calculate solubility values for molecules where the solubility has been measured experimentally. We will place the conclusions in the context of what is already known in the literature about this measured:experimental correlation.

## Literature on Predicted vs Measured Solubility

A recent blog post on this subject by Pat Walters is [here](https://practicalcheminformatics.blogspot.com/2023/06/getting-real-with-molecular-property.html?m=1). 

Some recent publications can be found [here](https://jcheminf.biomedcentral.com/articles/10.1186/s13321-023-00752-6#:~:text=Solubility%20prediction%20remains%20a%20critical,used%20to%20fulfill%20this%20requirement.) and [here](https://www.nature.com/articles/s41467-020-19594-z).

Dec 2023 article on machine learning approaches to this problem, which is relevant. [Paper](https://onlinelibrary.wiley.com/doi/10.1002/minf.202300216)

A nice review can be found [here](https://pdf.sciencedirectassets.com/271189/1-s2.0-S0378517318X00040/1-s2.0-S0378517318300632/main.pdf?X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHwaCXVzLWVhc3QtMSJHMEUCIQC8SxmM0qdq65MjcKDS3%2BeZv780s8w06brGH14k2iMNfgIgR36wffaEuidIUOHyEZfCLkdXlqXJsIdMPabYij78GnkqsgUIdBAFGgwwNTkwMDM1NDY4NjUiDPCuq1HfwJip2LGAfiqPBZ1aZJI8RRgpAr9QB7sOoIGlF5Zl44HsgdNVN4K1k4NgBYDuwqUEfWc7s8ahZnJ2Mm9n%2BItSJNFRMPzoJxYGJeiJU4R4IdDfnrvuHlaeFZcuMqzeIIFJ19QGNbz6pI56ygOdqhGwnVeonZdBYN9ToxxzJv2aSKvqfNOzMuxK7W9OXMMFP9V9dFxrAc0fPm%2F3G8MlnEKsMW5YeU4R7qnXEyY%2BH9%2Fd2%2Fp3I%2F7bGh4YwCzkhMMoLC63Bm8TLv6lJ4qB9hGjCqvaBnoI8Y4dUMxDzeB6zUyrrHC%2FdFGL%2F8cRIyL3CB08z19R1qIwbc5vCMzyy9xJAZSgi7lpsbArG88k8GVdTeZIfgVbsVkia4ndq40wkTPMk2SMtCGEXJnym%2BNBYbx64t%2Bk6JlIu5Wd2pIlp3PcZRUm1s6sQr14DGrj9ARV4hNfEtBgabMthUKzJc8XvKE5OWsd%2FNhvGqKeuKMIk61lf38djnhpEULV%2FtYUkF7kN8M1k9vt52lY%2F9mFb5qy2PfvcbJ3L80xJ%2Bbg8CNAKXLkX%2BJ8xukS6ZupR7uNW02f2wuL%2BkAxrzTZ7X7TaSIlgXPjdlrw7LOjgxxWEcTrVi9%2FwSB%2BTJC6ylRQ0cftSMCBAp8ESTdu9O%2BtHIrDbWtBs2ZZEy2yJa2w%2FDgmvgqJ5fIPXX8MV445D2P6OoopNK0i7%2Fm%2Bixib5CF8J9U8EbDIbB%2FqOmwUaRPWz2rRwhd7Pn92TDD7XWBW5lqPIhs2vy839rPFIZse5xkszEfcFxqDldRjwdX72cpPuroBCxJdJ4GCtN1MCGd02nfUyRAnrKxielPH37GeSg2CZmZU6ZeAOoNYVhfHfCDmLpBknn9rKAhCC1cQWZaNSIsikLiNw84w59WWrwY6sQGkQGvzyFz%2B8%2B9IAtLq3qqVDHMEHuoQ%2BQ68jpEJHasYTesXcXNPjlvBTUBvcMBSnpCXDZHvX%2Fr1s7FhyBdzQ%2FK2UEZz47P81OzIyTeEHOCSnW3g6Y9b8bamH8DR0XD5VZdPrwKd17eGot7s0hpTAcGCqroeB7jGp8JwTluc1%2FMx0tAAl0xTyZPzhKfTVdIIx5iWNFvUuFd0haweatN%2FHc1%2Bohyo75nf994Dd8LjmdkJbG8%3D&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20240304T115009Z&X-Amz-SignedHeaders=host&X-Amz-Expires=300&X-Amz-Credential=ASIAQ3PHCVTY5XFRVESY%2F20240304%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=d04a49298f5e2cff4bd3cb66d8c5492203c7c4b1798fedfe289a98e0223fe3a0&hash=541d1b151ec4713d906622edf28d5aa757388acc77625fa707b9fd41c9421ce6&host=68042c943591013ac2b2430a89b270f6af2c76d8dfd086a07176afe7c76c2c61&pii=S0378517318300632&tid=spdf-ad841e90-a83d-4537-9ac1-49292d1d8c0a&sid=b1424507927f45427359c742d6974ff9e250gxrqb&type=client&tsoh=d3d3LnNjaWVuY2VkaXJlY3QuY29t&ua=01045d5a00560e51065d&rr=85f1a5a2bf926408&cc=gb).

Tt is important to bear in mind that the experimental solubility data may not be very accurate, a recent study can be found [here](https://pubs.acs.org/doi/10.1021/mp500103r).

There are also studies exploring the relationship between drug solid state properties and solubility：[here](https://www.sciencedirect.com/science/article/pii/S0928098706001643) and [here](https://pubs.acs.org/doi/epdf/10.1021/jm701587d)  


## Solubility prediction challenges - RI addition
Over the past few decades there has been an increased focus on trying to identify models to accurately predict solubility of molecules - it is a key physiochemical property impacting on drug development. A major issue for establishing a predictive models has long been the consistency and reliability of solubility data in the literature - since solubility can be evaluated in many different ways that cannot always be correlated to one another, and the accuracy can vary between laboratories. One approach to try to progress in this area has been open science challenges using specifically curated, high-quality datasets. 

In [2008, A. Llinàs et al.](https://doi.org/10.1021/ci800058v) presented the first challenge, called Solubility Challenge 1 (SC1). SC1 asked the participants to predict the solubility of 32 molecules using 100 compounds that had been evaluated using the potentiometric technique CheqSol and the Potentiometric Cycling for Polymorph Creation [PC]<sup>2</sup> method. 

A decade later, in [2019, A. Llinàs and A. Avdeef](https://doi.org/10.1021/acs.jcim.9b00345) revisited the SC1 challenge and concluded that while the challenge had been widely recognized and sparked discussions, none of the participants were able to build a model that worked on all molecules (despite employing a whole spectrum of methods and approaches to do so). They also noted that the predictive quality of the model presented is not necessarily limited by the quality of the data, but rather the limitations of the available models. In fact, the commonly held belief that interlaboratory reproducibility is poor has been contradicted, as outlined by [D. Palmer and J. Mitchell in 2014](https://doi.org/10.1021/mp500103r). A. Llinàs and A. Avdeef. also announced the new Solubility Challenge 2 (SC2) with two datasets provided for prediction - one with 100 molecules of high-consensus, and one set of 32 molecules with low-consensus. The community was invited to use *the participants own training sets* and methods to build a model and predict the solubility of the compounds provided by the authors. Despite this new approach in SC2, and the advancements made in machine learning, none of [the models developed performed better than the once that were used in the original SC1 challenge](https://doi.org/10.1021/acs.jcim.0c00701).   

In 2022, a new solubility challenge was [presented by Wang et al.](https://doi.org/10.1016/j.slasd.2024.100155): the 1<sup>st</sup> EU-OPENSCREEN/SLAS mining competition. This challenge, the background, and some of the results were reported in a [SLAS Discovery Special Issue](https://www.sciencedirect.com/special-issue/10C33JZK93V). Two machine learning models were presented: a model by [Brea et al.](https://doi.org/10.1016/j.slasd.2024.100149) and one by [Hunklinger et al.](https://doi.org/10.1016/j.slasd.2024.01.005). 





Some of the ML models have been published in recent years (not an exhaustive list):  
* [Sodaei et al., Scientific Reports 2025](https://doi.org/10.1038/s41598-025-11392-1);  
* [Ulrich et al., JChemInf 2025](https://doi.org/10.1186/s13321-025-01000-9)
* [Conn et al., JCIM 2023](https://doi.org/10.1021/acs.jcim.2c01189);  
* [Tayyebi et al., JChemInf 2023](https://doi.org/10.1186/s13321-023-00752-6);  
* [Lee et al., ACS Omega 2022](https://doi.org/10.1021/acsomega.2c00697)
* [Boobier et al., NatComm 2020](https://doi.org/10.1038/s41467-020-19594-z).   






## Background
Drug-like molecules can be defined as molecules or compounds exhibiting specific characteristics and properties which are crucial to the development of potential pharmaceutical drugs. These properties determine the pharmacokinetics of the drug, where favorable absorption, distribution, metabolism, and elimination (ADME) properties are required. Among these properties, aqueous solubility and hydrophobicity have a profound impact on the drug-like properties of a molecule as they determine a drug's bioavailability or its ability to dissolve in physiological fluids and achieve its desired concentration in the systemic circulation for pharmacological response. The solubility of a drug-like molecule depends on its lipophilicity and the number of hydrogen bonds that can be formed with the solvent. The golden rule of solubility states that like dissolves like, i.e. polar materials will dissolve in polar solvents while non-polar materials tend to dissolve in non-polar solvents. Hydrophilic drugs dissolve readily in water and hence they are more soluble in physiological fluids whereas hydrophobic drugs repel water and tend to form aggregation.

## Lipinski's Rule of 5
The Lipinski's rule of 5 formulated by Christopher Lipinski and colleagues in 1997, is valuable in determining the drug-likeness of a molecule for oral administration. According to this rule, poor absorption and permeation occurs when there are more than 5 hydrogen bond donors and 10 hydrogen bond acceptors, the molecular weight is greather than 500 Daltons, and the calculated log P is greater than 5. Compounds that fall into one or more of these categories may have difficulty crossing the cell membranes, thereby having lower bioavailability and effectiveness as orally active drugs. 

## Log P
Log P is defined as the logarithm of the partition coefficient of unionized compound between organic solvent, typically octanol, and water. It is a measure of the hydrophobicity of a compound by assessing the distribution of a molecule between hydrophobic and hydrophilic environments. Compounds with a positive log P value are hydrophobic and tend to partition into non-polar environments whereas compounds with a negative log P value are hydrophilic and has a higher affinity for aqueous phase. 

## Kinetic Solubility
Kinetic solubility refers to the rate at which the solute dissolves, typically in the early stages of dissolution. In most cases, the kinetic solubility of a compound is determined using a stock solution dissolved in an organic solvent, typically dimethyl sulfoxide (DMSO). It may be affected by factors such as stirring rate, temperature and particle size.

## Thermodynamic Solubility
In thermodynamic solubility, also known as equilibrium solubility, the dissolved compound is in equilibrium with the undissolved material in excess, and this usually happens at the end of the dissolution process. It can be influenced by factors such as temperature, pressure and the energy changes associated with the dissolution process. 

