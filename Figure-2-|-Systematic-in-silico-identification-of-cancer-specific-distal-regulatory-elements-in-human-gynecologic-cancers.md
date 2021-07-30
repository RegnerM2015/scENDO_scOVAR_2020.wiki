## Part I: Peak-to-gene correlation analysis with empirical false discovery rate (eFDR)

In order to link variation in chromatin accessibility to differences in gene expression, we carried out a large-scale peak-to-gene linkage analysis, available in the ArchR suite of programs, and introduced a sophisticated empirical false discovery rate (eFDR) procedure for determining statistically significant peak-to-gene associations in single-cell data (Granja et al., 2021; Storey and Tibshirani, 2003). While this approach offers similar results to the standard Benjamini-Hochberg procedure, we are able to more clearly demonstrate that peak accessibility is a significant factor in determining inferred gene expression as shown in the correlation and p-value histograms below:

<p align="center">
Adapted from Figure 2A
</p>

<p align="center">
<img src="https://github.com/RegnerM2015/scENDO_scOVAR_2020/blob/main/Pipeline_Updated.PNG" width="800" height="1000">
</p>



The starting input for this workflow is the multi-sample ArchR Project (including cells from all 11 patients) saved as an rds object that contains 1) a 500 bp genomic tile matrix, 2) an estimated gene activity matrix, 3) an inferred gene expression matrix, and 4) a peak matrix. We generated this multi-sample ArchR Project using [/scATAC-seq Processing Scripts/Full_Cohort/Patients1-11_scATAC-seq.R](https://github.com/RegnerM2015/scENDO_scOVAR_2020/tree/main/scATAC-seq%20Processing%20Scripts/Full_Cohort) presented on the Figure 1 page. The output of this script is a new ArchR project that contains **all** peak-to-gene associations including those that may be statistically insignificant along with a heatmap showing that distal peak accessibility is tightly linked to inferred gene expression. 

#### [/PeaktoGeneLink_Analysis/Full_Cohort/FullCohort_P2G.R](https://github.com/RegnerM2015/scENDO_scOVAR_2020/tree/main/PeaktoGeneLink_Analysis/Full_Cohort)
1. Run peak-to-gene correlation analysis under the permuted null condition 100 times record how many associations have a p-value <= alpha threshold
1. Run peak-to-gene correlation analysis with the observed data and record how many associations have a p-value <= alpha threshold
1. Screen for statistically significant distal peak-to-gene links <= alpha threshold with the estimated eFDR
1. Plot distal peak-to-gene heatmap




## Part II: Peak-to-gene correlation analysis with empirical false discovery rate (eFDR)

The heatmap of distal peak-to-gene links allowed us to visualize which peak-to-gene links were enriched in the cancer cell populations. To determine which of the cancer-enriched distal peak-to-gene links are "cancer-specific," we carried an elaborate genomic coordinate overlap analysis against a series of normal reference epigenomic profiles. H3K27ac (putative enhancer mark) peaks were downloaded from 

<p align="center">
Adapted from Figure 2A
</p>

<p align="center">
We insert peak-to-gene cartoon and histograms after publication
</p>


The starting input for this workflow is the multi-sample ArchR Project (including cells from all 11 patients) saved as an rds object that contains 1) a 500 bp genomic tile matrix, 2) an estimated gene activity matrix, 3) an inferred gene expression matrix, and 4) a peak matrix. We generated this multi-sample ArchR Project using [/scATAC-seq Processing Scripts/Full_Cohort/Patients1-11_scATAC-seq.R](https://github.com/RegnerM2015/scENDO_scOVAR_2020/tree/main/scATAC-seq%20Processing%20Scripts/Full_Cohort) presented on the Figure 1 page. The output of this script is a new ArchR project that contains **all** peak-to-gene associations including those that may be statistically insignificant along with heatmaps showing that distal peak accessibility is tightly linked to inferred gene expression. 

#### [/PeaktoGeneLink_Analysis/Full_Cohort/FullCohort_P2G.R](https://github.com/RegnerM2015/scENDO_scOVAR_2020/tree/main/PeaktoGeneLink_Analysis/Full_Cohort)
1. Run peak-to-gene correlation analysis under the permuted null condition 100 times record how many associations have a p-value <= alpha threshold
1. Run peak-to-gene correlation analysis with the observed data and record how many associations have a p-value <= alpha threshold



