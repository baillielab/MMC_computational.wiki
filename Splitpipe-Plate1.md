# Splitpipe on Plate 1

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
`--output_dir .`  

## 2) Process reads

There are three steps: 1) BCL 2 fastq, 2) processing data from each sub-library individually, 3) combining the processed data into a single dataset. First, make sample sheet from the samples.tsv that exists. 

`awk 'BEGIN{FS="\t"} NR > 1 {print $1" "$3}' /mnt/odap-beegfs/a008/pilot1/data/samples.tsv >> sample-list.txt`

sbatch runsplitpipe.sh