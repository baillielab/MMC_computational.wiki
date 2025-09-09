# **Parse SPLiT-Seq data processing and QC pipeline description**

The workflow presented here is designed to pre-process human single-cell data from the Parse Biosciences Evercode megaplate. ARCAS is the data processing pipeline used to produce count matrices, and we have also integrated downstream analysis to produce Seurat/Anndata objects. 

## Combinatorial barcoding/SPLiT-seq

The Parse SPLiT-seq technology is based on combinatorial barcoding. 