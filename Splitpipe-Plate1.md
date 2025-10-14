# Splitpipe on Plate 1

Options for splitpipe are given here: https://support.parsebiosciences.com/hc/en-us/articles/17173670279828-Pipeline-Options-Current-Version. Make sure you have a Parse account to access. 

Enter the singularity environment   
`singularity run --bind /mnt/odap-beegfs/a008 /mnt/odap-beegfs/software/singularity-images/parse-pipeline-container.sif`

## 1) Generate an indexed reference genome  
### a) First, place the ref genomes in the splitpipe directory using cp. 

`cp /mnt/odap-beegfs/a008/pilot_pilot_new/data/reference/homo_sapiens/GRCH38/*  /mnt/odap-beegfs/a008/splitpipe_benchmark`

### b) Make reference genome - takes 23 mins

`cd /mnt/odap-beegfs/a008/splitpipe_benchmark`

`split-pipe \`  
`--mode mkref \`  
`--genome_name hg38 \`  
`--fasta  reference.dna.fa.gz \`  
`--genes  reference.cdna.gtf.gz \`  
`--output_dir ${GENOME_DIRECTORY}`  

## 2) Process reads

There are three steps: 1) BCL 2 fastq, 2) processing data from each sub-library individually, 3) combining the processed data into a single dataset. First, make sample sheet from the samples.tsv that exists. 

`awk 'BEGIN{FS="\t"} NR > 1 {print $1" "$3}' /mnt/odap-beegfs/a008/pilot1/data/samples.tsv >> sample-list.txt`

Then to run splitpipe for one sublib (test that it works), do:

`sbatch 01.2_runsplitpipe.sh`

Make sure you use the following options:
- `-m all`: set mode to 'all' to tell split-pipe to run all steps required for a single sub-library (as opposed to only parts of the pipeline). 
- `-c v3`: set chemistry to 'v3', or whichever chemistry you used. 
- `-k WT_mega`: set kit to 'WT_mega', or whichever Parse kit you used. 
- `-g ${GENOME_DIRECTORY}`: specify which output directory you used when making your reference genome in Step 1 above. 
- `--fq1 ${FQ1}`: specify FastQ R1 file
- `--fq2 ${FQ2}`: specify FastQ R2 file
- `-o ${OUTDIR}`: specify output directory
- `--samp_list sample_list.txt`: specify the sample list. This should be a space-delimited file with two columns: the sample name and well. 
- `nthreads`: optional, specify number of threads

### Parallelisation in Splitpipe

Splitpipe parallelizes via multi-threading. It will automatically detect the number of CPUs requested and default to the number of threads = number of CPUs. However, when you run an array job, you may want to specify the number explicitly to avoid using too many CPUs (or just request less). 