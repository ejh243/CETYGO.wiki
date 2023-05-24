
##### DEVELOPMENT: CURRENTLY UNDERGOING TESTING

## Estimate the cellular composition of bulk brain tissue from DNA methylation data

As well as pretrained models for blood, we have included a number of pre-trained models for adult brain samples. This takes advantage of novel profiles we have generated for several glial subtypes. These are relevant for quantifying the cellular heterogeneity of the cortex and other regions of the human brain from bulk DNA methylation data. To estimate cellular composition of your samples you just require a matrix of (normalised) beta values, where rows are DNA methylation sites and columns are samples. The CETYGO package enables you to not only calculate the composition of your samples but additionally calculates a metric, the CETYGO score, which can be used to infer the accuracy of the estimation. This can be helpful to determine whether the reference panel is appropriate for use with your samples and if any individual samples have a low signal:noise ratio that negatively affects the accuracy of the estimation.

The pre-trained models are provided in the R object `modelBrainCoef`. This is a list, where the first level of the list separates the two methods for selecting cell-specific sites, either `ANOVA` or `IDOL`. The second level of the list then separates the different reference panels (defined in the table below), which can be indexed by the number of the panel. For example, to get the sites needed to estimate cellular composition for reference panel 1 and selected with the IDOL methodology you need to run `modelBrainCoef[["IDOL"]][[1]]`

We have also provided 10 exemplar adult prefrontal cortex profiles generated with the 450K array in the R object `pfcdata` for the purpose of demonstrating how to calculate the cellular proportions for brain cell types and the CETYGO score for each sample. This can be done as follows for a single pre-trained model.

```
library(CETYGO)

predProp<-projectCellTypeWithError(pfcdata, modelBrainCoef[["IDOL"]][[1]])

head(predProp)

```

Substituting `modelBrainCoef[["IDOL"]][[1]]` with the coefficients of a different pre-trained model will calculate a different set of cell type variables. 

To calculate the cellular composition of your samples using all the pre-trained models we supply you can run:

```
predPropAll<-list()

for(method in names(modelBrainCoef)){
    for(j in 1:length(modelBrainCoef[[method]])){
       if(!is.null(modelBrainCoef[[method]][[j]])){
            predPropAll[[method]][[j]]<-projectCellTypeWithError(pfcdata, modelBrainCoef[[method]][[j]])
       }
    } 
}
```

## Pre-trained models

Presently, there is a range of reference DNA methylation profiles available for brain cell types, some of which target overlapping populations of cells, through the use of different FANS gating strategies. Therefore, we have defined multiple combinations of cell types that could serve as a reference panel for the deconvolution of cellular composition of brain DNAm data. In addition there are multiple methodologies for selecting cell specific sites, which is effectively the training component of the algorithm. We have included 10 different pre-trained models for you to apply to your brain DNA methylation data. This includes 5 different reference panels, which consist different combinations of cell types, and up to 2 ways to select the cell-specific sites, either by ANOVA (the classical approach implemented originally in minfi) or IDOL. All these are stored in the R object `modelBrainCoef` which is distributed with the CETYGO package. 

| Panel Number  | Included fractions | Corresponding cell types | 
| ------------- | ------------- | ------------- |
| 1  | Content Cell  | Content Cell  |
| 2  | Content Cell  | Content Cell  |
| 3  | Content Cell  | Content Cell  |
| 4  | Content Cell  | Content Cell  |
| 5  | Content Cell  | Content Cell  |

Note that panels 4 and 5, contain both SATB2Pos and NeuNPos fractions, that both target excitatory neuronal nuclei. Essentially this means that there may be cells in your bulk tissue that rightly belong to both populations. This direct conflict has a negative effect on the accuracy of the deconvolution of the bulk tissue and we therefore do not recommend the use of these panels for the estimation of neuronal composition. 

## Citation

If you use our pre-trained brain models please cite as well as the CETYGO package. 