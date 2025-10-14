# MMC analysis pipeline outline

<img align="left" width="370" src="https://github.com/baillielab/MMC_computational/blob/main/specification_docs/general_pipeline.png">

The pipeline is run in the following steps:

1) **Pre-processing step:** This step generates files needed for the downstream pipeline, as well as a DAG (directed acyclic graph). 
   a) Generate run sheet: This is a document needed by ARCAS that describes the sequencing runs with respective run ID, library ID, fastq R1 filename and fastq R2 filename.  
   b) Generate DAG: A DAG is Snakemake’s internal map of what jobs need to run, in what order, and in parallel where possible. This allows you to double check that the right jobs and files are being used at the right points.
2) **ARCAS pipeline:** generates count matrices from raw data. Gives you Kallisto outputs (will be explained later) and count matrices in .mtx format.
3) **QC and filtering:** Perform QC and filtering on the count matrix and convert to Seurat/Anndata.
4) **Downstream processing:** Further QC, cell type annotation, visualisation, DGE. 

***

## ARCAS pipeline

The ARCAS pipeline is the demultiplexing pipeline that takes in raw data (FastQ files) and outputs count matrices. I am currently in the process of expanding this pipeline to include the pre-processing and post-processing steps (Steps 1 and 3 above). If you would like to contribute to ARCAS and are looking for a place to start, have a look at the issues on this github! 

