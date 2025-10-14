# Common issues

## Pre-processing step

Common errors encountered in step 00.1: making the run sheet, or step 00.2: making the DAG. The checklist below provides some guidance for what to watch out for in the steps for pre-processing/setting up the pipeline.  

- Make sure run_sheet.tsv and samples.tsv exists in the data directory.
- Make sure the headers for run sheet and sample sheet are correct/match the headers specified in the ARCAS docs.  
- Make sure there are no missing fields in run/sample sheet. 
- Make sure all the file paths are specified correctly in the config file.
- Make sure tabs vs spaces is consistent! Check that run/sample sheet is using tabs consistently (instead of 8x spaces). The best way to check this in my opinion is using awk `FS="\t"` and printing each col.  

**ColumnNotFoundError**

Make sure all the columns in the sample.tsv and run_sheet.tsv are named correctly. 

**AttributeError**

`AttributeError in Snakefile_unpaired: 'NoneType' object has no attribute 'to_list'.`   
Make sure there's no missing/empty fields in the sample.tsv or run_sheet.tsv. 

**TypeError**
  
`TypeError in Snakefile_unpaired: decoding to str: need a bytes-like object, NoneType found`  
One of the ds attributes is unset or contains 'None' internally. Uncomment the relevant commented debugging code in the snakefile to assess which attribute is 'None'. 

## Running ARCAS or splitpipe
ARCAS and splitpipe are located in containers, which are generally run using slurm batch jobs. Please see my tips below to avoid making the mistakes that I have made. 
- Don't split singularity exec commands across lines. Make sure the singularity exec command, bound directories and sif file calling is all on one line as below, with no spaces between the bound directories:  
`singularity exec --bind ${ROOT},${CONT} {CONT_SIF_FILE} \ `  
`<command, eg snakemake or splitpipe>`