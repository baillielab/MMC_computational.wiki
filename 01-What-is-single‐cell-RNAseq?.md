Single-cell RNAseq allow the investigation of gene expression at the resolution of individual cells. The standard RNAseq workflow involves the following steps:  
1) Cell isolation - microfluidic or combinatorial  
2) RNA extraction - reverse transcribe into cDNA  
3) Library prep - add adapters to the end of cDNA fragments  
4) Sequencing - consider sequencing method and depth  
5) Data analysis - identify cell types, expressed genes, cell states  
  
## Splitpool combinatorial barcoding

<img align="left" width="500" src="https://github.com/baillielab/MMC_computational/blob/main/specification_docs/parse_ligation.png">

In splitcode combinatorial barcoding, cells are fixed and permeabilized so they can act as individual reaction compartments, eliminating the need to capture cells in droplets or microwells. There are three rounds of barcoding in the ligation step, with a fourth round of barcoding in the sublibrary generation step. 

***

1) **First round of barcoding:** Samples are distributed across wells and sample-specific barcodes (B1) are applied to fixed nuclei via in in-cell reverse transcription reaction. Single-strand mRNA transcripts in the cell are reverse transcribed into double-stranded cDNA, which incorporates the first barcode.  
2) **Pooling and second round of barcoding:** Nuclei are pooled and split across a new set of wells. An adapter with a second well-specific barcode (B2) is ligated to the first barcode.   
3) **Pooling and third round of barcoding:** Nuclei are pooled and split across a third new set of wells. A third barcode (B3) is ligated to the cDNA.  
4) **Fourth round of barcoding and sublibrary generation:** Nuclei are pooled and split across a number of sublibraries. Cells are then lysed and a fourth barcode (B4) is added. The barcoded cDNA is prepared for sequencing - fragmentation, end repair of cDNA, adapter ligation, final amplification.  
  
<img align = "right" width="600" src="https://github.com/baillielab/MMC_computational/blob/main/specification_docs/sublib_sequencing_fig.png">
In the pre-pilot, we used two flowcells for sequencing. These flow cells contain different cDNA, from the same cells and same samples. As the two flowcells were sequenced differently, we do not combine the data. The pilot uses <method>. 


## Experimental design choices

- **Number of cells**
- **Sequencing**
- **Batch effects**

## FastQ file processing
