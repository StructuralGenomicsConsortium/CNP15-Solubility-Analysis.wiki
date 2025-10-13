
## Literature on Predicted vs Measured Solubility

There are several papers in the literature outlining the challenges and issues with predictive solubility models. A [2024 paper by P Llompart et al. in Scientific Reports](https://doi.org/10.1038/s41597-024-03105-6) titled "**Will we ever be able to accurately predict solubility**" discusses this field and links to various challenges and datasets or databases that try to solve the problem of solubility prediction. There is also the [2023 review from C. Bergström and P Larsson](https://doi.org/10.1016/j.ijpharm.2018.01.044) nicely outlines approaches to computational prediction of solubility in water-based systems. In a 2023 blog post, [Pat Walters](https://practicalcheminformatics.blogspot.com/2023/06/getting-real-with-molecular-property.html?m=1) discusses the need for having appropriate data to train machine learning algorithms, and highlight that careful consideration needs to be placed on the development of the training dataset.  


Over the past few years, machine learning has been applied in many research endeavors to try to build a predictive model, all still have drawbacks. These are some of the ML models have been published in recent years (not an exhaustive list):  

* [Attia et al., NatComm 2025](https://doi.org/10.1038/s41467-025-62717-7);
* [Sodaei et al., Scientific Reports 2025](https://doi.org/10.1038/s41598-025-11392-1);  
* [Ulrich et al., JChemInf 2025](https://doi.org/10.1186/s13321-025-01000-9);  
* [Conn et al., JCIM 2023](https://doi.org/10.1021/acs.jcim.2c01189);  
* [Tayyebi et al., JChemInf 2023](https://doi.org/10.1186/s13321-023-00752-6);  
* [Baybekov et al., MolInf 2023](https://doi.org/10.1002/minf.202300216);  
* [Lee et al., ACS Omega 2022](https://doi.org/10.1021/acsomega.2c00697);  
* [Boobier et al., NatComm 2020](https://doi.org/10.1038/s41467-020-19594-z).    


## Solubility measurements  
Solubility can be measured in a number of ways and there are several reviews and perspectives that outline the options and considerations to take into account. In 2019, C. Bergström and A. Avdeef published their paper [Perspectives in solubility measurement and interpretation](https://doi.org/10.5599/admet.686), that along with the 2018 paper from A Könczöl and G. Dragó titled [Brief overview of solubility methods: Recent trends in equilibrium solubility measurement and predictive models](https://doi.org/10.1016/j.ddtec.2018.06.001) are good starting points understanding the methods used when measuring solubility. 

This table is published in the 2018 paper by [A Könczöl and G. Dragó](https://doi.org/10.1016/j.ddtec.2018.06.001) gives an overview:  
<img width="946" height="662" alt="image" src="https://github.com/user-attachments/assets/daa2f0a2-2559-46d2-ac96-4863481dc514" />



## Solubility prediction challenges
Over the past few decades there has been an increased focus on trying to identify models to accurately predict solubility of molecules - it is a key physiochemical property impacting on drug development. A major issue for establishing a predictive models has long been the consistency and reliability of solubility data in the literature - since solubility can be evaluated in many different ways that cannot always be correlated to one another, and the accuracy can vary between laboratories. One approach to try to progress in this area has been open science challenges using specifically curated, high-quality datasets. 

In [2008, A. Llinàs et al.](https://doi.org/10.1021/ci800058v) presented the first challenge, called Solubility Challenge 1 (SC1). SC1 asked the participants to predict the solubility of 32 molecules using 100 compounds that had been evaluated using the potentiometric technique CheqSol and the Potentiometric Cycling for Polymorph Creation [PC]<sup>2</sup> method. 

A decade later, in [2019, A. Llinàs and A. Avdeef](https://doi.org/10.1021/acs.jcim.9b00345) revisited the SC1 challenge and concluded that while the challenge had been widely recognized and sparked discussions, none of the participants were able to build a model that worked on all molecules (despite employing a whole spectrum of methods and approaches to do so). They also noted that the predictive quality of the model presented is not necessarily limited by the quality of the data, but rather the limitations of the available models. In fact, the commonly held belief that interlaboratory reproducibility is poor has been contradicted, as outlined by [D. Palmer and J. Mitchell in 2014](https://doi.org/10.1021/mp500103r). A. Llinàs and A. Avdeef. also announced the new Solubility Challenge 2 (SC2) with two datasets provided for prediction - one with 100 molecules of high-consensus, and one set of 32 molecules with low-consensus. The community was invited to use *the participants own training sets* and methods to build a model and predict the solubility of the compounds provided by the authors. Despite this new approach in SC2, and the advancements made in machine learning, none of [the models developed performed better than the once that were used in the original SC1 challenge](https://doi.org/10.1021/acs.jcim.0c00701).   

In 2022, a new solubility challenge was [presented by Wang et al.](https://doi.org/10.1016/j.slasd.2024.100155): the 1<sup>st</sup> EU-OPENSCREEN/SLAS mining competition. This challenge, the background, and some of the results were reported in a [SLAS Discovery Special Issue](https://www.sciencedirect.com/special-issue/10C33JZK93V). This dataset contained 101.017 compounds collected from various libraries (ECBL-Diversity subset; ECBL-Pilot subset; FDBL) and ranged from compounds suitable for HTS to fragments. Two machine learning models were presented: a model by [Brea et al.](https://doi.org/10.1016/j.slasd.2024.100149) and one by [Hunklinger et al.](https://doi.org/10.1016/j.slasd.2024.01.005), both focused on aqueous solubility prediction. 




## Datasets in the public domain  

* **BigSolDB 2.0**: Contains 103,944 compounds, extracted from 1595 peer-reviewed papers. [Link to 2025 paper presenting it](https://doi.org/10.1038/s41597-025-05559-8).  

* **Wiki-pS<sub>0</sub> database**: contains 6355 log S<sub>0</sub> (log molar) entries, based on measured aqueous solubility values of 3014 different compounds collected from 1325 cited references ([as of April 2019](https://doi.org/10.5599/admet.766)).  

* **OpenADMET**: [OpenADMET Consortium](https://openadmet.org/about/mission/) is a recent initiative that aims to support the development of the next generation ADMET modeling for therapeutic development of small molecules. 

