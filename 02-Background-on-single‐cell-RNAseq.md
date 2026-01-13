## Contents
1. [Single-cell basics](https://github.com/baillielab/MMC_computational/wiki/02-Background-on-single%E2%80%90cell-RNAseq#single-cell-basics)
2. [Splitpool combinatorial barcoding](https://github.com/baillielab/MMC_computational/wiki/01-Background-on-single%E2%80%90cell-RNAseq#splitpool-combinatorial-barcoding)
3. [Experimental design choices](https://github.com/baillielab/MMC_computational/wiki/01-Background-on-single%E2%80%90cell-RNAseq#experimental-design-choices)
4. [FASTQ file processing](https://github.com/baillielab/MMC_computational/wiki/01-Background-on-single%E2%80%90cell-RNAseq#fastq-file-processing)
5. [Resources](https://github.com/baillielab/MMC_computational/wiki/02-Background-on-single%E2%80%90cell-RNAseq#resources)

## Single-cell basics

Single-cell RNAseq allow the investigation of gene expression at the resolution of individual cells. The standard RNAseq workflow involves the following steps:  
1) Cell isolation - microfluidic or combinatorial  
2) RNA extraction - reverse transcribe into cDNA  
3) Library prep - add adapters to the end of cDNA fragments  
4) Sequencing - consider sequencing method and depth  
5) Data analysis - identify cell types, expressed genes, cell states  
  
## Splitpool combinatorial barcoding

<img align="left" width="500" src="https://github.com/baillielab/MMC_computational/blob/main/specification_docs/parse_ligation.png">

In Splitcode combinatorial barcoding, cells are fixed and permeabilized so they can act as individual reaction compartments, eliminating the need to capture cells in droplets or microwells. There are three rounds of barcoding in the ligation step, with a fourth round of barcoding in the sublibrary generation step. 

***

1) **First round of barcoding:** Samples are distributed across wells and sample-specific barcodes (B1) are applied to fixed nuclei via in in-cell reverse transcription reaction. Single-strand mRNA transcripts in the cell are reverse transcribed into double-stranded cDNA, which incorporates the first barcode.  
2) **Pooling and second round of barcoding:** Nuclei are pooled and split across a new set of wells. An adapter with a second well-specific barcode (B2) is ligated to the first barcode.   
3) **Pooling and third round of barcoding:** Nuclei are pooled and split across a third new set of wells. A third barcode (B3) is ligated to the cDNA.  
4) **Fourth round of barcoding and sublibrary generation:** Nuclei are pooled and split across a number of sublibraries. Cells are then lysed and a fourth barcode (B4) is added. The barcoded cDNA is prepared for sequencing - fragmentation, end repair of cDNA, adapter ligation, final amplification.  
  
In the pre-pilot, we used two flowcells for sequencing. These flow cells contain different cDNA, from the same cells and same samples. As the two flowcells were sequenced differently, we do not combine the data. The pilot uses <method>.   
  
<img width="600" src="https://github.com/baillielab/MMC_computational/blob/main/specification_docs/sublib_sequencing_fig.png">

## Experimental design choices

We only outline choices that are important in Splitpool combinatorial barcoding. Other scRNAseq methods will have more considerations, in particular concerning batch effects. However, this is less of an issue with combinatorial sequencing, as all samples are sequenced on one plate and mixed throughout the process. 

- **Number of cells:** How many cells are needed? This depends on the goal of the experiment, as well as sample heterogeneity and sub-population frequency. 
  - _Less cells_: No prior knowledge about the heterogeneity of cell population in tissue, for pilot study. Less complex tissue types. 
  - _More cells_: More subpopulations within a tissue, known tissues with high complexity. Detecting rare cell types.
  - _Calculators to help calculate number of cells needed_: [Satija Lab's 'How many cells?'](https://satijalab.org/howmanycells/), [Parse's single cell experiment planner](https://www.parsebiosciences.com/resources/experimental-design/?study-type=pilot&study-target=mouse-kidney-(cells)&sequencer=novaseq-x-25b&cells=10000&samples=3&readscell=25000&lanes=25000000000&previous=true) 
- **Sequencing**: Here we need to decide on the sequencing method, as well as the sequencing depth (how many reads are we aiming for per cell). 

**Quick note on cell counting**

Cell counting is a involved procedure that was carried out at multiple points during the experimental workflow. Cells were counted at the following stage using a hemacytometer. For more information on the cell counting procedure and the morphology of acceptable nuclei, please refer to the [wet lab SOPs](https://github.com/baillielab/mmc/tree/master/Data_Labs_Tissue_Samples_Sequencing/SOPs). 

| Stage | Reason |
|-------|--------|


  - _Sequencing method_: There is a choice between full-length versus 3' or 5' end sequencing. 
    - _Full length_: Can detect splice variants, alternative transcripts, genetic alterations and genotypes of receptors. Unique transcript identifiers cannot be used with full-length protocols, so cannot be used with Parse library prep.
    - _3' or 5' end_: Cheaper but may hamper the ability to detect variants mentioned above. Can be used with Parse library prep. Can be done in a way that is more conducive to paired-end or unpaired transcript alignment. 
      - Unpaired alignment: The standard way to conduct alignment is to use unpaired data. The cDNA molecule is sequenced from both ends, but one end is the technical portion of the read, which consists of the barcode. The transcript alignment (to identify which gene the cDNA molecule came from) is then conducted from one end, while the sequencing data from the other end is used to identify which cell/sample the cDNA molecule came from. 
      - Paired alignment: With more cycles in the flow cells, we can sequence longer reads. In the pre-pilot analysis, we decided to sequence for longer on the technical read end (essentially sequencing into and beyond the poly-A tail of the cDNA molecule). This potentially allows for paired-end transcript alignments. The benefit of this is that we can potentially identify isophorms.

  
The final library structure is outlined in the figure below. It is important to note that all sequencing for Parse libraries should be done using paired-end sequencing, such that the gene transcript portion of the read as well as the barcode (technical read) can be read. However, when conducting transcript alignment to the reference genome, usually only one end is aligned. 

<img width="700" src="https://github.com/baillielab/MMC_computational/blob/main/specification_docs/final_lib_structure.png">

The recommended read structure for sequencing is as follows: 

| READ | FUNCTION | INSERT |
|-----|-----------|--------|
| Read 1 | cDNA insert | 64|
|i7 Index (Index 1) | Barcode 4/UDI | 8 |
|i5 Index (Index 2) | Barcode 4/UDI | 8 |
|Read 2 | Barcodes 1-3| 58|

For the read structure used in the MMC pre-pilot and pilot, please see the relevant sections: [03 Pre-pilot phase](https://github.com/baillielab/MMC_computational/wiki/03-Pre%E2%80%90pilot-phase) and [04 Pilot phase](https://github.com/baillielab/MMC_computational/wiki/04-Pilot-phase). 

In FastQC outputs, this is what the R2 structure should look like:

<img width="700" src="https://github.com/baillielab/MMC_computational/blob/main/specification_docs/BCs_FASTQ.png">

## FASTQ file processing

The Parse Split-pipe pipeline is used to process raw data into count matrices (where the raw data has been converted from BCL files to FASTQ files prior). It is outlined in the image below. There are two FASTQ files - R1 and R2.  
- **FASTQ R1:** Contains the sequences of cDNA reads, which represent the actual RNA transcripts that have been captured during sequencing. These reads are the primary data used for gene expression analysis.
- **FASTQ R2:** This file includes barcode sequences and poly-N sequences. These are used to map the cDNA back to the original cell and sample. 

<img width="600" src="https://github.com/baillielab/MMC_computational/blob/main/specification_docs/splitpipe_workflow2.png">

1) **Make reference genome:** The first step is to make a reference genome to which the reads can be mapped to in the later STAR aligner. It is made using a FASTA file (text file containing nucleotide sequences of the entire genome), and a GFT (Gene Transfer Format) file (containing information about the structure of genes, the location of exons, introns and coding sequences on the genome).  
2) **FASTQ input QC:** Check raw sequencing data is of high quality and free from major issues. Check for ambiguous base pairs, potential QC steps include adapter trimming (remove adapters and primers from the reads) and quality trimming (remove/trim low quality reads/bases).  
3) **Barcode correction for R2:** Some barcodes may have small sequencing errors. The barcode correction step corrects these errors and maps the barcodes to the most likely 'true' barcode. This is done using an algorithm that compares each barcode in the R2 file against a list of expected barcodes. If the barcode sequence matches an expected barcode, the algorithm will correct it based on the most likely true sequence - the error tolerance is two errors per barcode (edit distance of 2). A second approach is then used to validate the correction - this approach is a frequency-based approach. If a corrected barcode sequence appears more frequently in a dataset, it is more likely to be correct. Only validated barcodes are retained and the data from R1 and filtered R2 is combined into a singe FASTQ file. The diagram below outlines the barcode correction procedure.  

<img width="600" src="https://github.com/baillielab/MMC_computational/blob/main/specification_docs/barcode_correction.png">
  
4) **Align reads to genome:** Determine exact location of each read within the genome, to allow for accurate transcript quantification in next step. Mapping is done using [STAR (Spliced Transcript Alignment to Reference)](https://academic.oup.com/bioinformatics/article/29/1/15/272537) aligner to match each read to its most likely location on the genome. Output is a sorted BAM file, which contains reads that are grouped by their cellular identities.  
5) **Transcript quantification:** Reads are de-duplicated and each aligned read is examined to determine whether it corresponds to a specific gene or transcript. Output is a sorted BAM file and a transcript assignment file.   
6) **Create Digital Gene Expression matrix (DGE):** Transcripts are grouped by their cell and gene barcodes and counted. Filtering is applied to produce a filtered and unfiltered DGE/count matrix.   

The ARCAS workflow is slightly different, as we leverage the Kallisto package for much of the workflow. The ARCAS workflow is described in the [Data processing and QC workflow](https://github.com/baillielab/MMC_computational/wiki/Data-processing-and-QC-workflow-(ARCAS)). 

## Resources

- [Harvard Chan Bioinformatics core tutorials](https://hbctraining.github.io/main/#current-topics-in-bioinformatics-series)
   - [Intro to bulk RNAseq - from reads to count matrix](https://hbctraining.github.io/Intro-to-bulk-RNAseq/schedule/links-to-lessons.html)
   - [Intro to DGE](https://hbctraining.github.io/Intro-to-DGE/)
   - [Generation of a count matrix for single-cell RNAseq](https://hbctraining.github.io/Intro-to-scRNAseq/lessons/02_SC_generation_of_count_matrix.html)
- The Theis lab's [book](https://www.sc-best-practices.org/preamble.html) on single-cell best practices and the accompanying [paper](https://www.nature.com/articles/s41576-023-00586-w) and [tutorial](https://www.embopress.org/doi/full/10.15252/msb.20188746) and [github](https://github.com/theislab/single-cell-tutorial).
- Aarun Lun's thoughts on single cell analysis on [github](https://ltla.github.io/SingleCellThoughts/)
- Sanger's Hemberg group resources: [book](https://www.singlecellcourse.org/)
- [scanpy tutorials](https://scanpy.readthedocs.io/en/latest/index.html)
- Cuomo's [review paper: Single-cell genomics meets human genetics](https://www.nature.com/articles/s41576-023-00599-5). Great initial overview of main methods and challenges.
- Maria's [review paper: The Power of Single-Cell RNA Sequencing in eQTL Discovery](https://www.mdpi.com/2073-4425/13/3/502). Great starting point, v high level. 
- Zhang and Zhao's [review paper: eQTL studies: from bulk tissues to single cells](https://www.sciencedirect.com/science/article/pii/S1673852723001133). Has more equations and is more detailed on the QTL mapping bit.