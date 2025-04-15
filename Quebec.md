# Meta-models in Quebec

The meta-models in Quebec are strongly tied to the provincial hierarchical ecological classification, which recognizes the following levels:

1. Vegetation zones (e.g., temperate, boreal).
2. Bioclimatic domains, whose names refer to the late successional association on mesic sites at an average elevation (e.g. Sugar Maple - Basswood).
3. Bioclimatic subdomains, which are subdivisions of the domain. Except for one domain, there are two subdomains in each bioclimatic domain, a western and an eastern subdomain.

In addition to the hierarchical classification, the meta-models were fitted to ecotypes with or without species dominance. 

## Bioclimatic subdomains

The geodomain variable in the repository corresponds to bioclimatic subdomain. The different bioclimatic subdomain of Quebec are shown in Figure 1. Their names (see Table 1) are based on the typical late successional vegetation on mesic sites. 

<img src="https://github.com/user-attachments/assets/a406145e-5223-474f-99f3-6198571333d0" width="600"><p>
<em> Figure 1. Bioclimatic subdomains in the province of Quebec </em>

<em> Table 1. Codes and names of Quebec's bioclimatic subdomains </em>
| Code | Bioclimatic Subdomain |
| -----|-----------------------|
| 1 | Sugar maple - Hickory |
| 2EST | Eastern Sugar Maple - Basswood |
| 2OUEST | Western Sugar Maple - Basswood |
| 3EST | Eastern Sugar Maple - Yellow Birch |
| 3OUEST | Western Sugar Maple - Yellow Birch |
| 4EST | Eastern Balsam Fir - Yellow Birch |
| 4OUEST | Western Balsam Fir - Yellow Birch |
| 5EST | Eastern Balsam Fir - White Birch |
| 5OUEST | Western Balsam Fir - White Birch |
| 6EST | Eastern Black Spruce - Moss |
| 6OUEST | Western Black Spruce - Moss |
| 7EST | Eastern Black Spruce - Lichens |
| 7OUEST | Western Black Spruce - Lichens |

The bioclimatic subdomains are contained in a GeoDataBase freely available on the [donneesquebec](https://www.donneesquebec.ca/recherche/dataset/systeme-hierarchique-de-classification-ecologique-du-territoire/resource/b336d842-9f1d-4d0e-88c1-d771d8ade785) portal. The GeoDataBase comes as a compressed file
. Once downloaded and extracted, the layer of bioclimatic subdomains is contained in the N4_SDOM_BIO table.

## Stratification

In Quebec, the meta-models are fitted to ecotypes. Ecotypes refer to stand-level forest dynamics and bear their names following the association typical of the late successional stage (e.g., sugar maple - basswood or black spruce - moss), which are called potential vegetations, plus a combination of soil characteristics and drainage. The potential vegetations are denoted by a three-character code (Table 2), while the soil characteristics and drainage are represented by a single-character code (Table 3).

<em> Table 2. Potential vegetations in the province of Quebec </em>
| Code | Potential Vegetation |
| -----|-----------------------|
| FC1 | Red Oak |
| FE1 | Sugar maple - Hickory |
| FE2 | Sugar maple - Basswood |
| FE3 | Sugar maple - Yellow Birch |
| FE4 | Sugar maple - Yellow Birch - American Beech |
| FE5 | Sugar Maple - American Hophornbeam |
| FE6 | Sugar Maple - Red Oak |
| FO1 | American Elm - Black Ash |
| ME1 | Black Spruce - Trembling Aspen |
| MF1 | Black Ash - Balsam Fir |
| MJ1 | Yellow Birch - Balsam Fir - Sugar Maple |
| MJ2 | Yellow Birch - Balsam Fir |
| MS1 | Balsam Fir - Yellow Birch |
| MS2 | Balsam Fir - White Birch |
| MS4 | Balsam Fir - White Birch (at high elevation) |
| MS6 | Balsam Fir - Red Maple |
| RB1 | White Spruce (from fallows) |
| RB2 | White Spruce (in maritime areas) |
| RB5 | White Spruce (induced by browsing) |
| RC3 | Eastern White Cedar - Balsam Fir - Sphagnum |
| RE1 | Black Spruce - Lichens |
| RE2 | Black Spruce - Moss |
| RE3 | Black Spruce - Sphagnum |
| RE4 | Black Spruce - Moss (at high elevation) |
| RP1 | White or Red Pine |
| RS1 | Balsam Fir - Eastern White Cedar |
| RS2 | Balsam Fir - Black Spruce |
| RS3 | Balsam Fir - Black Spruce - Sphagnum |
| RS4 | Balsam Fir - Black Spruce (at high elevation) |
| RS5 | Balsam Fir - Red Spruce |
| RS7 | Balsam Fir - Red Spruce (in maritime areas) |
| RT1 | Eastern Hemlock |

<em> Table 3. Combinations of soil characteristics and drainage </em>
| Code | Soil Characteristics and Drainage |
| -----|-----------------------|
| 0 | Very shallow soil (regardless of drainage) | 
| 1 | Coarse texture with mesic to xeric drainage |
| 2 | Medium texture with mesic to xeric drainage |
| 3 | Fine texture with mesic to xeric drainage |
| 4 | Coarse texture with subhydric drainage |
| 5 | Medium texture with subhydric drainage |
| 6 | Fine texture with subhydric drainage |
| 7 | Mineral soil with hydric drainage (Bogs) 
| 8 | Mineral or organic soil with hydric drainage (Fens)
| 9 | Organic soil with hydric drainage (Bogs) 

Combining the two yields a four-character code such as MS22, which means balsam fir - white birch on a site with medium soil texture and mesic to xeric drainage.

Quebec's commercial forest is wall-to-wall photo-interpreted and the ecotype is one of the attributes evaluated by photo-interpreter. The ecotype is available in Quebec's ecomap which can be downloaded from the [donneesquebec]( https://www.donneesquebec.ca/recherche/dataset/carte-ecoforestiere-avec-perturbations/resource/f7971e71-def1-4269-9536-d73517829d14) portal. For forested polygons, the ecotype can be found in the TYPE_ECO field of the attribute table.

## Leading species

In Quebec, the leading species follows the photointerpretation [protocol](https://mffp.gouv.qc.ca/documents/forets/inventaire/norme-stratification.pdf) and are represented by two-character codes (Table 4). **A meta-model with leading species set to "None" means that the meta-model was fitted without any consideration for the leading species.** Such a meta-model can be considered as the average trend for a particular context. It is also possible to use generic codes as shown in Table 4. Those are more explicit and the findBest function will accept either the ecomap code or the generic code.
 
<em> Table 4. Ecomap and generic codes for leading species in the fourth campaign of the provincial forest inventory </em>
| Ecomap Code | Generic Code | Leading species |
| -----|-----------------------|-------|
| BJ | BirchYellow | Yellow birch 
| BP | BirchWhite | White birch 
| EB | SpruceWhite | White spruce
| EN | SpruceBlack | Black spruce
| EO | MapleRed | Red maple
| EP | Spruces | Red spruce and black spruce
| ER | Maples | Red maple and sugar maple 
| ES | MapleSugar | Sugar maple
| FI | HardwoodIntolerant | Shade-intolerant hardwood
| FT | HardwoodTolerant | Shade-tolerant hardwood
| ML | Larch | Larch
| PB | PineWhite | White pine
| PE | Poplar | Poplar
| PG | PineJack | Jack pine
| PR | PineRed | Red pine
| PT | AspenTrembling | Trembling aspen
| RZ | ConiferousPlantation | Coniferous plantation
| SB | FirBalsam | Balsam fir  
| TO | CedarWhite | Eastern white cedar



# Best Fit Strategy

The SGFindBest method implements the following algorithm:



* If the algorithm does not find any meta-models matching the context within a particular bioclimatic subdomain, then it searches for a meta-model in the bioclimatic domain. For instance, if the query targets bioclimatic subdomain 3EST, the algorithm search for a meta-model in bioclimatic domain 3.
   * If the search is unsuccessful, then the algorithm searches for meta-models in the nearest subdomains of adjacent bioclimatic domains. For instance, if the query targets bioclimatic subdomain 3EST, the algorithm search for meta-models in bioclimatic subdomains 2EST and 4EST.
      * If the search is unsuccessful, then the algorithm searches for meta-models in the adjacent bioclimatic domains. For instance, the query targets bioclimatic subdomain 3EST, the algorithm searches for meta-models in bioclimatic domains 2 and 4.
          * If the search is unsuccessful, then the algorithm searches for meta-models in the vegetation zone.

If the search is unsuccessful and the leading species was set to something else than "None" (i.e., no specified leading species), the function reruns the algorithm with the leading species set to "None". For instance, a call to the SGFindBest function with the arguments ecoType = "FE22" (Sugar maple - basswood on a mesic site ecotype, see Tables 2 and 3) and leadingSpecies = "EN" (black spruce, see Table 4) is unlikely to find any meta-models after going through the four steps of the algorithm. This is simply because this combination of ecotype and leading species does not occur in nature. The algorithm is then rerun with leadingSpecies = "None". 

If the search does not return any meta-models after that, the algorithm is re-run with the ecoType argument truncated to the first three characters. In the aforementioned example, the function would use the arguments ecoType = "FE2", so that any ecoType starting with "FE2" could be selected. If the search is unsuccessful after that, then it returns an empty list of meta-models.
