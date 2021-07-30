## Peak-to-gene correlation analysis with empirical false discovery rate (eFDR)

The starting input for this workflow is the multi-sample ArchR Project (including cells from all 11 patients) saved as an rds object that contains 1) a 500 bp genomic tile matrix, 2) an estimated gene activity matrix, 3) an inferred gene expression matrix, and 4) a peak matrix. We generated this multi-sample ArchR Project using [/scATAC-seq Processing Scripts/Full_Cohort/Patients1-11_scATAC-seq.R](https://github.com/RegnerM2015/scENDO_scOVAR_2020/tree/main/scATAC-seq%20Processing%20Scripts/Full_Cohort) presented on the Figure 1 page. 

#### [/PeaktoGeneLink_Analysis/Full_Cohort/FullCohort_P2G.R](https://github.com/RegnerM2015/scENDO_scOVAR_2020/tree/main/PeaktoGeneLink_Analysis/Full_Cohort)
