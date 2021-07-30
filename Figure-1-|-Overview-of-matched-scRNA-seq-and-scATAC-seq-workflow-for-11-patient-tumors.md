/Individual_Samples/Patient[1-9]_scRNA-seq.R

Preprocessing & QC
Feature selection, dimension reduction and clustering
inferCNV
SingleR reference-based annotation of cell types

/Full_Cohort/Patients1-11_scRNA-seq.R

    Preprocessing & QC
    Feature selection, dimension reduction and clustering
    Retain inferred CNVs from individual sample processing
    Assign cell type labels to clusters based on the majority label within each cluster
    Verify SingleR cell type labels with cell type gene signatures from PanglaoDB using Seurat's AddModuleScore()

