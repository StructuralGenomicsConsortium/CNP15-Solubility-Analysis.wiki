This project aims to explore how accurate it is to use available software to predict the solubility of small organic (drug-like) molecules using available software. 

To do this we will calculate solubility values for molecules where the solubility has been measured experimentally. We will place the conclusions in the context of what is already known in the literature about this measured:experimental correlation.


***
RI modified sections
***


## Literature on Predicted vs Measured Solubility

There are several papers in the literature outlining the challenges and issues with predictive solubility models. A [2024 paper by P Llompart et al. in Scientific Reports](https://doi.org/10.1038/s41597-024-03105-6) titled "**Will we ever be able to accurately predict solubility**" discusses this field and links to various challenges and datasets or databases that try to solve the problem of solubility prediction. There is also the [2023 review from C. Bergström and P Larsson](https://doi.org/10.1016/j.ijpharm.2018.01.044) nicely outlines approaches to computational prediction of solubility in water-based systems. In a 2023 blog post, [Pat Walters](https://practicalcheminformatics.blogspot.com/2023/06/getting-real-with-molecular-property.html?m=1) discusses the need for having appropriate data to train machine learning algorithms, and highlight that careful consideration needs to be placed on the development of the training dataset.  


Over the past few years, machine learning has been applied in many research endeavors to try to build a predictive model, all still have drawbacks. These are some of the ML models have been published in recent years (not an exhaustive list):  

* [Sodaei et al., Scientific Reports 2025](https://doi.org/10.1038/s41598-025-11392-1);  
* [Ulrich et al., JChemInf 2025](https://doi.org/10.1186/s13321-025-01000-9);  
* [Conn et al., JCIM 2023](https://doi.org/10.1021/acs.jcim.2c01189);  
* [Tayyebi et al., JChemInf 2023](https://doi.org/10.1186/s13321-023-00752-6);  
* [Baybekov et al., MolInf 2023](https://doi.org/10.1002/minf.202300216);  
* [Lee et al., ACS Omega 2022](https://doi.org/10.1021/acsomega.2c00697);  
* [Boobier et al., NatComm 2020](https://doi.org/10.1038/s41467-020-19594-z).    


## Solubility prediction challenges
Over the past few decades there has been an increased focus on trying to identify models to accurately predict solubility of molecules - it is a key physiochemical property impacting on drug development. A major issue for establishing a predictive models has long been the consistency and reliability of solubility data in the literature - since solubility can be evaluated in many different ways that cannot always be correlated to one another, and the accuracy can vary between laboratories. One approach to try to progress in this area has been open science challenges using specifically curated, high-quality datasets. 

In [2008, A. Llinàs et al.](https://doi.org/10.1021/ci800058v) presented the first challenge, called Solubility Challenge 1 (SC1). SC1 asked the participants to predict the solubility of 32 molecules using 100 compounds that had been evaluated using the potentiometric technique CheqSol and the Potentiometric Cycling for Polymorph Creation [PC]<sup>2</sup> method. 

A decade later, in [2019, A. Llinàs and A. Avdeef](https://doi.org/10.1021/acs.jcim.9b00345) revisited the SC1 challenge and concluded that while the challenge had been widely recognized and sparked discussions, none of the participants were able to build a model that worked on all molecules (despite employing a whole spectrum of methods and approaches to do so). They also noted that the predictive quality of the model presented is not necessarily limited by the quality of the data, but rather the limitations of the available models. In fact, the commonly held belief that interlaboratory reproducibility is poor has been contradicted, as outlined by [D. Palmer and J. Mitchell in 2014](https://doi.org/10.1021/mp500103r). A. Llinàs and A. Avdeef. also announced the new Solubility Challenge 2 (SC2) with two datasets provided for prediction - one with 100 molecules of high-consensus, and one set of 32 molecules with low-consensus. The community was invited to use *the participants own training sets* and methods to build a model and predict the solubility of the compounds provided by the authors. Despite this new approach in SC2, and the advancements made in machine learning, none of [the models developed performed better than the once that were used in the original SC1 challenge](https://doi.org/10.1021/acs.jcim.0c00701).   

In 2022, a new solubility challenge was [presented by Wang et al.](https://doi.org/10.1016/j.slasd.2024.100155): the 1<sup>st</sup> EU-OPENSCREEN/SLAS mining competition. This challenge, the background, and some of the results were reported in a [SLAS Discovery Special Issue](https://www.sciencedirect.com/special-issue/10C33JZK93V). This dataset contained 101.017 compounds collected from various libraries (ECBL-Diversity subset; ECBL-Pilot subset; FDBL) and ranged from compounds suitable for HTS to fragments. Two machine learning models were presented: a model by [Brea et al.](https://doi.org/10.1016/j.slasd.2024.100149) and one by [Hunklinger et al.](https://doi.org/10.1016/j.slasd.2024.01.005), both focused on aqueous solubility prediction. 




## Datasets in the public domain

**BigSolDB 2.0**: Contains 103,944 compounds, extracted from 1595 peer-reviewed papers. [Link to 2025 paper presenting it](https://doi.org/10.1038/s41597-025-05559-8).





***
End RI modified sections
***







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





There are also studies exploring the relationship between drug solid state properties and solubility：[here](https://www.sciencedirect.com/science/article/pii/S0928098706001643) and [here](https://pubs.acs.org/doi/epdf/10.1021/jm701587d)  

***
