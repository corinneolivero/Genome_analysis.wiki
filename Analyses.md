# 1. DNA analyses
From the PacBio raw DNA reads a genome assembly was performed. The genome assembly includes three main steps: DNA assembly, assembly evaluation and lastly annotation which was done using the programs Canu, QUAST and Prokka respectively. 

## DNA assembly - Canu
Canu is a software tool used to assemble a whole genome sequence. To run the software in the linux environment we use the command sbatch to schedule the job in SLURM. The following code was used to run the Canu software. 
~~~
canu -p my_DNA_assembly -d /home/cool6280/project_genome_analysis/Genome_analysis/analyses genomeSize=3m useGrid=false maxThreads=4 -pacbio-raw /home/cool6280/project_genome_analysis/raw_data/DNA_raw_data/*
~~~
'canu'

## Assembly evaluation - QUAST


## Annotation - Prokka



# 2. RNA analyses

## Reads quality control -FastQC

## Reads preprocessing - Trimmomatic

## Aligner - BWA

## Differential expression - HTSeq and DESeq2


# 3. Synteny comparison

## Blastn



