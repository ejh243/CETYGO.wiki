
## Calculate the cellular composition of bulk brain tissue

Once you have successfully installed the CETYGO package you can recalculate your cell composition variables and associated CETYGO score from a matrix of (normalised) beta values.

Within the CETYGO package we have provided functions and a number of pre-trained models for adult brain DNA methylation datasets. The pre-trained models are provided in the R object `modelBrainCoef`. This is a list, where the first level of the list separates the two methods for selecting cell-specific sites, either `ANOVA` or `IDOL`. The second level of the list then separates the different reference panels (defined in the table below) reference by the number of the panel. For example to get the sites needed to estimate cellular composition for reference panel 1 and selected with the IDOL methodology you need to run `modelBrainCoef[["IDOL"]][[1]]`

We have also provided 10 exemplar adult prefrontal cortex profiles generated with the 450K array in the R object `pfcdata` for the purpose of demonstrating how to calculate the cellular proportions for brain cell types and the CETYGO score for each sample. This can be done as follows for one pre-trained model.

```
library(CETYGO)

predProp<-projectCellTypeWithError(pfcdata, modelBrainCoef[["IDOL"]][[1]])

head(predProp)

```

Substituting `modelBrainCoef[["IDOL"]][[1]]` with the coefficients of a different pretrained model will calculate a different set of cell type variables. 

To automatically calculate the cellular composition for all variable brain reference panels you can run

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

## Included reference panels

We have included 6 different "trained" models for you to apply to your brain data. This includes 3 different reference panels, which consist different combinations of cell types, and up to 2 ways to select the cell-specific sites, either by ANOVA (the classical approach implemented originally in minfi) or IDOL. All these are stored in the R object `modelBrainCoef` which is distributed with the CETYGO package. 

| Panel Number  | Included fractions | Corresponding cell types |
| ------------- | ------------- | ------------- |
| 1  | Content Cell  | Content Cell  |
| 2  | Content Cell  | Content Cell  |
| 3  | Content Cell  | Content Cell  |


## Citation

If you use our pre-trained brain models please cite as well as the CETYGO package. 