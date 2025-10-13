# Common issues

## Pre-processing step

Common errors encountered in step 00.1: making the run sheet, or step 00.2: making the DAG. The checklist below provides some guidance for what to watch out for in the steps for pre-processing/setting up the pipeline.  

- Make sure run_sheet.tsv and samples.tsv exists in the data directory.
- Make sure the headers for run sheet and sample sheet are correct/match the headers specified in the ARCAS docs.  
- Make sure there are no missing fields in run/sample sheet. 
- Make sure all the file paths are specified correctly in the config file.

**ColumnNotFoundError**

Make sure all the columns in the sample.tsv and run_sheet.tsv are named correctly. 

**AttributeError**

`AttributeError in Snakefile_unpaired: 'NoneType' object has no attribute 'to_list'.` 
Make sure there's no missing/empty fields in the sample.tsv or run_sheet.tsv. 

**TypeError**
  
`TypeError in Snakefile_unpaired: decoding to str: need a bytes-like object, NoneType found`
One of the ds attributes is unset or contains 'None' internally.  