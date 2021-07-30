## scRNA-seq processing workflow

For each patient tumor sample, we run essentially the same script that performs the following tasks:

#### [/Individual_Samples/Patient*[1-11]_scRNA-seq.R](https://github.com/RegnerM2015/scENDO_scOVAR_2020/tree/main/scRNA-seq%20Processing%20Scripts/Individual_Samples)
1. Preprocessing & QC
1. Feature selection, dimension reduction and clustering 
1. inferCNV
1. SingleR reference-based annotation of cell types 
1. Save Seurat object as rds object

After processing each patient tumor sample, we run the following script that combines all individual Seurat objects into one multi-sample Seurat object representing the full cohort of 11 patient samples. The following tasks are performed on this multi-sample (full cohort) Seurat object: 

#### [/Full_Cohort/Patients1-11_scRNA-seq.R](https://github.com/RegnerM2015/scENDO_scOVAR_2020/tree/main/scRNA-seq%20Processing%20Scripts/Full_Cohort)
1. Re-normalize and re-scale
1. Feature selection, dimension reduction and clustering 
1. Retain inferred CNVs from individual sample processing 
1. Assign cell type labels to clusters based on the majority label within each cluster
1. Verify SingleR cell type labels with cell type gene signatures from PanglaoDB using Seurat's *AddModuleScore()*
1. Differential expression analysis (Seurat's `FindAllMarkers`)
1. Save Seurat object as rds object


# scATAC-seq processing workflow

#### [/Full_Cohort/Patients1-11_scATAC-seq.R](https://github.com/RegnerM2015/scENDO_scOVAR_2020/tree/main/scATAC-seq%20Processing%20Scripts/Full_Cohort)
1. Preprocessing & QC
1. Feature selection, dimension reduction and label transferring using scRNA-seq cell type subcluster labels
1. Plot intermediate UMAP plots 
1. Peak calling within each inferred cell type subcluster
1. Plot intermediate heatmaps 



## Helpful graphic of scRNA-seq/scATAC-seq processing workflow:

<img src="https://github.com/RegnerM2015/scENDO_scOVAR_2020/blob/main/Pipeline_Updated.PNG" width="800" height="1000">



## Figure 1 plotting 

### [/Figure_1/Figure_1.R](https://github.com/RegnerM2015/scENDO_scOVAR_2020/tree/main/Figure_1)

