# MMC analysis pipeline outline

<img align="left" width="400" src="https://github.com/baillielab/MMC_computational/blob/main/specification_docs/general_pipeline.png">

The pipeline is run in the following steps:

1) **Pre-processing step:** This step generates files needed for the downstream pipeline, as well as a DAG (directed acyclic graph). 
   a) Generate run sheet: This is a document needed by ARCAS that describes the sequencing runs with respective run ID, library ID, fastq R1 filename and fastq R2 filename.  
   b) Generate DAG: A DAG is Snakemake’s internal map of what jobs need to run, in what order, and in parallel where possible. This allows you to double check that the right jobs and files are being used at the right points.
2) **ARCAS pipeline:** generates count matrices from raw data. Gives you Kallisto outputs (will be explained later) and count matrices in .mtx format.
3) **QC and filtering:** Perform QC and filtering on the count matrix and convert to Seurat/Anndata.
   a) Generate t2g: transcript to gene mapping file from Ensembl
   b) 
4. **Seurat processing:**


## Pipeline Scripts

- **00.1_make_run_sheet.sh**
	Generates 'run_sheet.tsv' based on FASTQ files in 'data/reads/'. Must be run first. The 'run sheet' is the file that contains information about the sample run, so the run ID, library ID, fastq1 and fastq2. Each row corresponds to one sample/run (your “run_id”), pointing to its paired FASTQs (R1/R2).

- **00.2_dag.sh** (optional)
	Generates a DAG of the arcas pipeline (files saved in 'DAG/' which is created).
	Use after preparing all inputs (FASTQs, samples.tsv, run_sheet.tsv, config.yaml) to verify pipeline correctness.

- **01.1_run_pipeline.slurm**
	Runs the main arcas pipeline (long runtime: 2+ days).
	Requires 'samples.tsv', 'run_sheet.tsv', reads and config ready.

- **02.1_QC_and_filtering_pipeline.slurm**
	Performs quality control and filtering (runtime: several hours)
	Requires full outputs from 01.1
	
- **03.1_seurat_processing_pipeline.slurm**
	Performs Seurat downstream analysis (runtime: several hours)
	Requires initial Seurat list produced in 02.1

---

## SLURM Settings

- Users should update '--error' and '--output' file paths in all '.slurm' scripts to reflect their own directory (replace 'template' with the actual folder name).
- Adjust runtime and memory allocations as needed depending on dataset size.

---

## Usage Summary

1. Copy the 'template/' and rename it for your analysis

2. Add FASTQ files to 'data/reads/' and place your 'samples.tsv' in 'data/'

3. Edit 'config/config.yaml' to set the 'datadir' to your new analysis directory.

**For all next steps, edit the SLURM SETTINGS (--error --output and maybe --mem --time) and USER SETTINGS sections in the scripts before running**
**Assumed commands are being run from the analysis directory (that contains 'scripts/', 'data/' etc)

4. Run preprocessing script:
	'''
	sh scripts/00_preprocessing/00.1_make_run_sheet.sh
	'''
5. Optional: run the DAG script:
	'''
	sh scripts/00_preprocessing/00.2_dag.sh
	'''
6. Submit the main pipeline SLURM job:
	'''
	sbatch scripts/01_acras_pipeline/01.1_run_pipeline.slurm
	'''
	*** If this stops before the end of the run, to rerun you'll need to add --unlock to the very end of the command inside 01.1_run_pipeline.slurm, rerun, then remove this and rerun again
7. Once complete, submit QC and filtering:
	'''
	sbatch scripts/02_QC_and_filtering/02.1_QC_and_filtering_pipeline.slurm
	'''
8. Finally, submit Seurat processing:
	'''
	sbatch scripts/03_seurat_processing/03.1_seurat_processing_pipeline.slurm
	'''

---

## Multiple Runs Processing

If your analysis includes samples from **multiple sequencing runa (e.g. multiple flowcells)** and you want to process each individually (e.g. to compare flowcell efficiency), process each run individually through 0.1, then combine for downstream steps

Here's how:

1. Place only reads from the first run in 'data/reads/'
2. Add the corresponding 'samples.tsv' in 'data/'
3. Run '00.1', '00.2' and '01.1' as detailed above
4. Rename the files
	'''
	mv data/reads/ data/reads_runname1/
	mv data/samples.tsv data/samples_runname1.tsv
	mv data/run_sheet.tsv data/run_sheet_runname1.tsv
	'''
5. Add reads from the second run to a new 'data/reads/'
6. Add the second sample sheet as 'data/samples.tsv'
7. Update '01.1' USER SETTINGS with a new runname
8. Rerun '00.1' and '01.1'

This will result in:
	
outputs/arcas_pipeline/
|
|--runname1
|--runname2

Downstream steps will process these together, and the final metadata will include a 'flowcell' column indicating origin.

---

## Dependencies

- Pipelines use Singularity containers and conda environments pre-installed on the system
- If you encounter issues with dependencies, please contact the ODAP team for support.

---

*End of README*