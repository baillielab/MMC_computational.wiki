# Common issues

## Pre-processing step

Common errors encountered in step 00.1: making the run sheet, or step 00.2: making the DAG.   

**ColumnNotFoundError**

Make sure all the columns in the sample.tsv and run_sheet.tsv are named correctly. 

**AttributeError**

`AttributeError in Snakefile_unpaired: 'NoneType' object has no attribute 'to_list'.` 
Make sure there's no missing/empty fields in the sample.tsv or run_sheet.tsv. 