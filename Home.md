Welcome to the computational analysis arm of the Molecular Mechanisms Cluster (MMC) at the University of Edinburgh. If you have any questions, ideas or would like to collaborate, please reach out to silvia.shen[at]ed.ac.uk.

**Aims**

Our aims are as follows (taken from the [FGI website](https://www.ukfunctionalgenomics.com/research/molecular-mechanisms-cluster/)). 

"This research cluster will tackle the “missing link” between the genome and disease. Our aim is to identify molecules in our bodies that cause disease by looking at how tiny variations in the genome change these molecules in single cells. We will create a unique dataset by reading molecular signals in human cells donated by hundreds of patients, potentially leading to ideas for new, effective drugs. ... In the Molecular Mechanisms Cluster we hold ourselves to a simple measure of success: the number of disease genes explained (number of disease-associated common genetic variants significantly colocalising with molecular quantitative trait loci)."

In simple terms, our goals are:  
⭐️ Identify QTLs  
⭐️ Create open source database of QTLs  
⭐️ Colocalise QTLs  
⭐️ Further analysis of QTLs  

**Project structure:**

The project is divided into phases:
- Pre-pilot phase: ethical approval, optimise workflows for tissue collection and sequencing, test and optimize custom data processing pipeline. 
- Pilot phase: 

**Cell type analysis**

- What known cell types are there in our samples?
- What cells are communicating with each other? (receptor-ligand pairs)
- How does the abundance of cell-types change with environmental perturbations?

**eQTL mapping**

**Future analysis ideas**
  
Please feel free to add any and all ideas you would like to implement (or see implemented by the team/me)!  
  
- Variance QTL mapping  
- Dynamic cell state/continuous cell state or phenotype mapping (perhaps go straight into this?)  
- Allelic imbalance analysis 
- Something with reads or tails of reads?   
- Producing a sc-eQTL atlas (similar to cattle gtex)  
- Which genes have the most variation across a single cell type? (and which SNPs/regions is this associated with) --> varQTLs
- Single-cell integration with polygenic risk scores?
  
![Image](specification_docs/potential_research_avenues.png)

**Resources**

General single-cell stuff
- The Theis lab's [book](https://www.sc-best-practices.org/preamble.html) on single-cell best practices and the accompanying [paper](https://www.nature.com/articles/s41576-023-00586-w) and [tutorial](https://www.embopress.org/doi/full/10.15252/msb.20188746) and [github](https://github.com/theislab/single-cell-tutorial).
- Aarun Lun's thoughts on single cell analysis on [github](https://ltla.github.io/SingleCellThoughts/)
- Sanger's Hemberg group resources: [book](https://www.singlecellcourse.org/)
- [scanpy tutorials](https://scanpy.readthedocs.io/en/latest/index.html)

Single-cell QTL mapping resources

- Cuomo's [review paper: Single-cell genomics meets human genetics](https://www.nature.com/articles/s41576-023-00599-5). Great initial overview of main methods and challenges.
- Maria's [review paper: The Power of Single-Cell RNA Sequencing in eQTL Discovery](https://www.mdpi.com/2073-4425/13/3/502). Great starting point, v high level. 
- Zhang and Zhao's [review paper: eQTL studies: from bulk tissues to single cells](https://www.sciencedirect.com/science/article/pii/S1673852723001133). Has more equations and is more detailed on the QTL mapping bit.

The team
**Konrad Rawlik**: MMC computational principle investigator  
**Silvia Shen**: Post-doc  
**Kathryn Campbell, Dominique McCormick**: ODAP team (raw data processing and QC)  
**Wilna Oosthuyzen**: MMC programme manager  
**Kenneth Baillie**: MMC principle investigator
