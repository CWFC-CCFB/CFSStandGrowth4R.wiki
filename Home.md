# The CFSStandGrowth4R Package

The CFSStandGrowth4R package gives access to the CFSStandGrowth Web API, which
is a repository of meta-models. Meta-models are simpler models fitted to the
predictions of more complex tree- or stand-level models (see [Annex A](https://github.com/CWFC-CCFB/CFSStandGrowth4R/wiki#annex-a-original-models)).
These meta-models apply at the landscape level. In other words, they represent the average trend of stands
growing in the same conditions. The method for fitting these meta-models
is described in [Fortin et al. (2022)](https://doi.org/10.1139/cjfr-2022-0002).

More precisely, the CFSStandGrowth4R package makes it possible to 
- query the repository of meta-models 
- obtain predictions from a particular meta-model

# Installation

The package can be installed through the remotes package. Make sure, the remotes
package has been installed and run the following lines:

~~~R
remotes::install_github("CWFC-CCFB/CFSStandGrowth4R")
~~~

# Coverage

At the moment, the CFSStandGrowth repository contains meta-models only for the province of Québec. Meta-models for
the maritime provinces will be integrated in 2025. Most of these meta-models were fitted using the Artemis model (version 2009), 
which is a tree-level model.  

# How to Use it

## Query Fields

The SGGetMetaModelQueryFields function provides an overview of the different fields and their values. For instance, the call to the function

~~~R
SGGetMetaModelQueryFields()
~~~

yields the following output:

~~~
                 field                                                                                                   values
1                 mmid                                                                                                      ...
2            geoRegion                                                                                                       QC
3            geoDomain 1, 2, 2EST, 2OUEST, 3, 3EST, 3OUEST, 4, 4EST, 4OUEST, 5, 5EST, 5OUEST, 6, 6EST, 6OUEST, Boreal, Temp ...
4           dataSource                                                                                          PET4, PET3, PSP
5       nbRealizations                                                                                                   500, 0
6  climateChangeOption                                                                                                 NoChange
7          growthModel                                                                                  Artemis2009, Natura2014
8              ecoType MJ11, FE21, MJ12, MJ14, MJ15, MJ22, MJ24, MJ25, MJ28, RS38, FE22, FE32, FE62, MJ20, MJ21, MS21, MS22 ...
9            timeStamp 2025-01-28T13:00:19.000+00:00, 2024-06-10T20:08:47.000+00:00, 2024-08-06T20:36:30.000+00:00, 2024-08 ...
10          outputType AliveAboveGroundBiomass_AllSpecies, AliveVolume_AllSpecies, AliveVolume_Broadleaved, AliveVolume_Con ...
11            fitModel ChapmanRichardsDerivative, ChapmanRichards, ChapmanRichardsWithRandomEffect, ChapmanRichardsDerivati ...
12        stratumGroup STR_MJ11_1, STR_FE21_2, STR_MJ11-PE_2, STR_MJ12-EO_2, STR_MJ12-PE_2, STR_MJ14_2, STR_MJ15_2, STR_MJ2 ...
13      leadingSpecies                         None, PE, EO, ER, BP, ES, FT, SB, FI, TO, EN, PB, EP, PG, PT, EB, ML, BJ, RZ, PR
~~~

The field column contains the different fields that can be used to query the repository. More precisely,

* mmid: a unique identifier for the meta-models.
* geoRegion: The province or territory (e.g., QC for Quebec).
* geoDomain: A subdivision of the province or territory (e.g., a ecological region or a bioclimatic domain).
* dataSource: A code referring to the inventory data used to run the simulation with the complex model (e.g., PET4 is the fourth campaign of Quebec provincial forest inventory).
* nbRealizations: The number of realizations for the simulation with the complex model. In case of deterministic model, this value is set to 0.
* climateChangeOption: A climate scenario (e.g., RCP4.5).
* growthModel: The complex model used to run the simulation (e.g., Artemis2009).
* ecoType: an ecological or forest type (e.g., MS22) 
* timeStamp: The date at which the meta-model was fitted.
* outputType: The nature of the response variable of the meta-model (e.g., AliveVolume_AllSpecies)
* fitModel: The formulation of the meta-model (e.g., ChapmanRichards)
* stratumGroup: A subdivision of the geodomain that refers to a group of strata with similar vegetation dynamics (e.g., STR_MJ11_1 refers to all the stands with ecotype MJ11 in bioclimatic domain 1)
* leadingSpecies: The leading species of the stands if any.

Combinations of attributes can be extracted through the SGGetMetaModelFieldCombinations function:

~~~R
result <- SGGetMetaModelFieldCombinations(c("geoDomain", "growthModel"))
~~~

The result data.frame instance contains three columns, the first two containing the combinations of geoDomain 
and growthModel values. The last column provides the count of meta models for each combination. 
It is possible to include more fields in the vector argument of the function.

To get all the possible values in a particular field, you can use the SGGetMetaModelFieldCombinations function with a single field name:

~~~R
possibleValues<- SGGetMetaModelFieldCombinations("geoDomain")
~~~

### Difference between ecotype and leading species

The ecoType field refers to vegetation dynamics, whereas the leadingSpecies field is current dominating species. For instance, the vegetation dynamics could lead to a late successional stage of balsam fir and white birch, while the leading species is trembling aspen because the stand is still in the early stage after the latest stand-replacing disturbance.

### Difference between outputType and leadingSpecies

The outputType field refers to an output variable for a particular species or a species group. For instance, AliveVolume_Broadleaved means the volume of alive broadleaved trees. The leadingSpecies field indicates the current dominating species. Consequently, a meta-model with AliveVolume_Broadleaved as outputType and black spruce as leadingSpecies provides the volume of all alive broadleaved trees in black spruce-dominated stands of a particular ecotype. 

## Selecting Meta-Models

The meta-models can be selected through the SGSelectMetaModels function. The arguments of the function are the aforementioned fields. Their values can be specified as simple values or vectors. For instance, the code below provides the list of meta-models for ecological type MS22 (balsam fir-white birch on mesic sites) with the volume of living trees as response variable.

~~~R
listMetaModels <- SGSelectMetaModels(stratumGroup = "MS22", outputType = "AliveVolume")
~~~

The listMetaModels object is an instance of data.frame, with the meta-data of the meta-models that matches the query. The fields listed in the [Query Fields](https://github.com/CWFC-CCFB/CFSStandGrowth4R/wiki#query-fields) section define the column of the data.frame object.

We can further refine the query by selecting the models that are located in the bioclimatic subdomains 6OUEST and 6EST as follows:

~~~R
listMetaModels <- SGSelectMetaModels(stratumGroup = "MS22", outputType = "AliveVolume", geoDomain = c("6OUEST", "6EST"))
~~~

The SGBestFit function is another option for selecting meta-models. Depending on the context as defined through the function arguments, the Web API tries to find the meta-models that best fit. For instance, the following code sample:

~~~R
bestMetaModels <- SGFindBest("QC", "4EST", "Volume", "FE22")
~~~

returns a data.frame object with the meta-models that best fit the arguments of the function. The arguments can also be vectors of the same length. The algorithm behind the best fit selection depends on the georegion. An example can be found on the [Quebec web page](https://github.com/CWFC-CCFB/CFSStandGrowth4R/wiki/Quebec#best-fit-strategy).

### Does my Meta-Model Accounts for All the Biomass (or Volume) of the Stand?

If the outputType field does not contain "AllSpecies", the answer is NO. There are two valid approaches to make sure you consider all the biomass (or volume) in your predictions: 
1. Select a meta-model whose outputType field contains "AllSpecies" 
2. Use as many meta-models as necessary to encompass all the species. For instance, you could use two meta-models whose outputType fields would contain "Broadleaved" and "Coniferous", respectively. Then, the sum of the predictions of these two meta-models would account for the total of the stand. **IMPORTANT: the sum of these predictions will not give the same result as in Approach 1. This is normal, because the sum is not statistically constrained.**  

## Meta-Model Unique ID 

Each meta-model is attributed a unique id (mmid) which is a character string containing the following information (see the [Query Fields](https://github.com/CWFC-CCFB/CFSStandGrowth4R/wiki#query-fields) section for further details):

* The georegion
* The geodomain
* The stratum group
* The climate change scenario
* The response variable
* The species group
* The data source
* The name of the complex model

For instance, the following mmid "QC_6EST_MS22-BP_NoChange_AliveVolume_Broadleaved_PET4_Artemis2009" contains this information:
* The georegion is the province of Quebec (QC)
* The geodomain is the bioclimatic subdomain 6EST
* The stratum group is the MS22 ecotype (balsam fir-white birch) with dominant species BP (white birch)
* The climate change scenario is set to no change (NoChange)
* The response variable is the volume of living trees (AliveVolume)
* The species group was the broadleaved species, meaning that the meta-model was fitted on all broadleaved species
* The data source of the original simulation is the fourth campaign of Quebec provincial inventory (PET4)
* The complex model that was used to run the simulation is Artemis2009 

## Meta-Model Goodness of Fit

The goodness of fit of a particular meta-model can be visualized using the SGGOFGraph 
function. For instance, calling this function as follows:

~~~R
SGGOFGraph("QC_6EST_MS22_NoChange_AliveVolume_AllSpecies_PET4_Artemis2009", textsize = 16, title = "MS22 in 6EST Quebec")
~~~

produces this graph:

<img src="https://github.com/user-attachments/assets/e8e6651f-e1cd-44c6-87c9-cbe59e9ac6e0" width="600">

where the dashed lines and the light gray shaded areas represent the simulations of the complex model and their prediction intervals, respectively, and the solid line and the dark gray shaded area represent the meta-model predictions and their confidence intervals. Given the number of meta-models, we cannot ensure all of them have a good fit. **Therefore, we strongly recommended that users check the goodness of fit through the SGGOFGraph function before using any meta-model.**

## Getting Predictions from a Meta-Model

The SGPredict function makes it possible to retrieve the predictions from the meta-model. For instance, this call to the function

~~~R
predMS22 <- SGPredict("QC_6EST_MS22_NoChange_AliveVolume_AllSpecies_PET4_Artemis2009", 1, 150)
~~~

produces a data.frame object with the predictions from age 1 to age 150. The data.frame object contains three columns:

* AgeYr: The age.
* Pred: The meta-model prediction. In this case, it is the merchantable volume per hectare (m3/ha).
* Variance: The variance of the mean predicted values. This variance is used to produce the confidence interval as shown in the [Meta-Model Goodness of Fit](https://github.com/CWFC-CCFB/CFSStandGrowth4R/wiki#meta-model-goodness-of-fit) section.


## Known issues 

1. The client sends http requests to CFSStandGrowth Web API. These requests are not encrypted, so that they can be visible to a third party. If the network policy of your organization does not allow for http requests (the NRCAN network is a good example), the client will not work. We are currently working on the implementation of secured (https) requests.

# Reference

Fortin, M. and J.-F. Lavoie. 2022. Reconciling individual-based forest growth models with landscape-level studies through a meta-modelling approach. Canadian Journal of Forest Research 52: 1140-1153. DOI: [10.1139/cjfr-2022-0002](https://doi.org/10.1139/cjfr-2022-0002).

# Annex A: Original Models 

| Model | Approach | Level | Scope | Main references|
| ------|----------|-------|-------|----------------|
| Artemis2009 | Empirical, stochastic | Tree | Quebec's commercial forest | [Fortin and Langevin 2009](https://mffp.gouv.qc.ca/nos-publications/artemis-2009-modele-croissance-forets-quebec/); [Fortin and Langevin 2012](https://doi.org/10.1007/s13595-011-0112-0) |
