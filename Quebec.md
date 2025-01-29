# Meta models in Quebec

The meta models in Quebec are strongly tied to the provincial hierarchical ecological classification, which recognizes the following levels:

1. Vegetation zones (e.g., temperate, boreal).
2. Bioclimatic domains, whose names refer to the late successional association on mesic sites at an average elevation (e.g. Sugar Maple - Basswood).
3. Bioclimatic subdomains, which are subdivisions of the domain. Except for one domain, there are two subdomains in each bioclimatic domain, a western and an eastern subdomain.

In addition to the hierarchical classification, the meta-models were fitted to ecotypes with or without species dominance. 

## Bioclimatic subdomains

The geodomain variable in the repository corresponds to bioclimatic subdomains. From south to north, these subdomains are:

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

The bioclimatic subdomains are contained in a GeoDataBase freely available on the [donneesquebec](https://www.donneesquebec.ca/recherche/dataset/systeme-hierarchique-de-classification-ecologique-du-territoire/resource/b336d842-9f1d-4d0e-88c1-d771d8ade785) portal. The GeoDataBase comes as a compressed file. Once downloaded and extracted, the layer of bioclimatic subdomain is contained in the N4_SDOM_BIO table.

## Stratification

In Quebec, the meta-models are fitted to ecotypes. Ecotypes bear their names following the association typical of the late successional stage (e.g., sugar maple - basswood or black spruce - moss) and the combination of soil texture and drainage. The association are denoted by a three-character code:

The soil texture and drainage are represented by a single-character code:

The combination of the two yields a four-character code such as MS22, which means balsam fir - white birch on mesic drainage and average texture.

Quebec's commercial forest is wall-to-wall photo-interpreted and the ecotype is one of the attributes evaluated by photo-interpreter. The ecotype is available in Quebec's ecomap which can be downloaded from the donneesquebec portal (click [here]( https://www.donneesquebec.ca/recherche/dataset/carte-ecoforestiere-avec-perturbations/resource/f7971e71-def1-4269-9536-d73517829d14)). For forested polygons, the ecotype can be found in the TYPE_ECO field of the attribute table.
