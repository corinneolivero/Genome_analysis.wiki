# 1. DNA analyses
From the PacBio raw DNA reads a genome assembly was performed. The genome assembly includes three main steps: DNA assembly, assembly evaluation and lastly annotation which was done using the programs Canu, QUAST and Prokka respectively. 

## DNA assembly - Canu
Canu is a software tool used to assemble a whole genome sequence. To run the software in the linux environment we use the command sbatch to schedule the job in SLURM. The following code was used to run the Canu software. 
~~~
canu -p my_DNA_assembly -d /home/cool6280/project_genome_analysis/Genome_analysis/analyses genomeSize=3m useGrid=false maxThreads=4 -pacbio-raw /home/cool6280/project_genome_analysis/raw_data/DNA_raw_data/*
~~~
`canu` is the command to run the software Canu. The `p` sets the prefix for the DNA assembly and the `d` specifies the output of the software. `genomeSize` was set to 3 million base pairs and `useGrid` was set to false since we do not want to use grid computing. `maxThreads` was 4 meaning that we want 4 maximum number of threads. Lastly, ´-pacbio-raw´ was used to specify that the input reads are raw reads from PacBio. The rest of the parameters were set as default. 

The results from canu was sammanställt in the table below. 
|ID|Length|Coverage|
|:---|:---|:---|
|1|2562084|26.58|
|2|41871|8.28|
|3|4559|1.00|

The first contig is very long and has a high coverage suggesting that it represents a significant portion of the genome. The second contig is relatively large but much smaller than the first contig. It also has a lower coverage. The third contig is very short and has a low coverage meaning that it is a relatively small or less well-covered genomic region.

## Assembly evaluation - QUAST
To evaluate the assembly we use the python based software tool QUAST which compares and evaluates the genome assembly from Canu. The following code was used to run QUAST in SLURM.
~~~
quast.py $INPUT -R $REF -o $OUTPUT
~~~
The `$INPUT` is the fasta file from Canu and the `$REF` is a reference fasta file from the raw data. 
(from the report.pfd in quast)
|Report|my_DNA_assembly.contigs|
|:---|:---|
|Genome fraction (%)|97.567|
|Duplication ratio|1.006|
|Largest alignment|1566931|
|Total aligned length|2562084|
|N50|2562084|
|L50|1|

|Misassemblies|my_DNA_assembly.contigs|
|:---|:---|
|Misassemblies|1|
|Misassembled contigs length|2562084|
|Mismatches|2|
|Indels|220|
|Indels length|261|

|Unaligned|my_DNA_assembly.contigs|
|:---|:---|
|Fully unaligned contigt|1|
|Fully unaligned length|41871|



## Annotation - Prokka
To annotate the assembled genome from Canu we use the software tool Prokka. Prokka can predicting genes, identifying protein-coding sequences, and annotating functional elements. To run Prokka, the following command was used.
~~~
prokka --outdir $OUTPUT --force --addgenes --genus Leptospirillum --species ferriphilum --gram neg --usegenus --prefix Leptospirillum $INPUT
~~~
Where `force` overwrites existing files if there are any of the same in the output and `addgenes` adds gene features to the output file. `genus` `species` and `gram` all specify which type of bacterial genome it will annotate and the bacteria's egenskaper. Lastly, the parameter `usegenus` uses the specified species name as the output file and `prefix` sets the prefix for the output files. 

The results from Prokka in compiled in the table below. 
||Result|
|:---|:---|
|Contigs|2|
|Bases|2603955|
|CDS|2588|
|CRISPR|1|
|Gene|2643|
|rRNA|6|
|tRNA|48|
|tmRNA|1|

From the annotation different Leptospirillum files were created where the Leptospirillum.gff was the file to be used in later steps when aligning the genome. 

## Synteny comparison - Blasn


# 2. RNA analyses
From the Illumina RNA raw reads we want to do a differential expression analysis. However, we firstly need to to a quality control of the reads, preprocess the reads, align the sequence and finally do a differential expression. To do this we use the programs FastQC, Trimmomatic, BWA, HTSeq and DESeq2 respectively. 

## Reads quality control -FastQC
FastQC is a tool used to analyse sequence data and assesse the quality of the reads. The code used to run FastQC is the following:
~~~
fastqc -t 4 -o $OUTPUT -d $OUTPUT $INPUT
~~~
`-t` specifies the number of threads which in this case is 4. `-o` sets the output directory whilst `-d` decides the data directory. 

This resulted in six different ERR files with the different attributes in the same such as "P1", "P2", "S1" and "S2". "P1" indicates that the FastQC analyses was performed on the first file in the paired-end sequence and "P2" means that it was performed on the second file. "S1" means that the analyses was performed on the first file in the single-end sequence and "S2" means that it was performed on the second file of single-end. 

The results from FastQC can be seen in the following images.    
 
![per_sequence_gc_content](https://github.com/corinneolivero/Genome_analysis/assets/92521444/a82ef884-d24f-4a5e-a281-2e95bad40bd7)

Figure XXX.


Duplication level:

![duplication_levels](https://github.com/corinneolivero/Genome_analysis/assets/92521444/77ca8150-f8ba-421e-9b5e-bddf31b00b98)

Figure XX. 

Sequence quality:

![per_sequence_quality](https://github.com/corinneolivero/Genome_analysis/assets/92521444/2e8073ef-1669-43d7-b230-e492360edb89)

Figure XX.

Adaptor content:

![adapter_content](https://github.com/corinneolivero/Genome_analysis/assets/92521444/a4d8f2ab-2dcf-4673-9bde-4e1b4cc0d4c5)

Figure XX.


## Reads preprocessing - Trimmomatic
Trimmomatic is tool used to trim and filter sequence reads to improve the quality of the sequence. The trimming was done on the ERR2036629 file with both the forward and the reverse strands. The code to run trimmomatic is the following:
~~~
java -jar $TRIMMOMATIC_HOME/trimmomatic.jar \
PE -threads 4 -phred33 \
 /home/cool6280/project_genome_analysis/raw_data/RNA_raw_data/ERR2036629_1.fastq.gz \
 /home/cool6280/project_genome_analysis/raw_data/RNA_raw_data/ERR2036629_2.fastq.gz \
 /home/cool6280/project_genome_analysis/Genome_analysis/analyses/RNA_analyses/02_trimmomatic/forward_paired \
 /home/cool6280/project_genome_analysis/Genome_analysis/analyses/RNA_analyses/02_trimmomatic/forward_unpaired \
 /home/cool6280/project_genome_analysis/Genome_analysis/analyses/RNA_analyses/02_trimmomatic/reverse_paired \
 /home/cool6280/project_genome_analysis/Genome_analysis/analyses/RNA_analyses/02_trimmomatic/reverse_unpaired \
 ILLUMINACLIP:$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa:2:30:10 \
 LEADING:20 \
 TRAILING:20 \
 SLIDINGWINDOW:1:3 \
 MINLEN:40 \
 MAXINFO:40:0.5;
~~~
`PE` means that the input data is in paired end format and `-threads` specify the number of threads used which in this case is 4 and `-phred33` is the base quality. Next, we have `/home/cool6280/project_genome_analysis/raw_data/RNA_raw_data/ERR2036629_1.fastq.gz \` and `/home/cool6280/project_genome_analysis/raw_data/RNA_raw_data/ERR2036629_2.fastq.gz \` which is the input file for the forward read and the reverse read respectively. 

The results from Trimmomatic were four files named `forward_unpaired`, `forward_paired`, `reverse_paired` and `reverse_unpaired`. 


## Aligner - BWA
To align the genome BWA was used which is a tool for mapping DNA sequences against a reference genome. To run BWA I used the code:
~~~
cd $SNIC_TMP/
bwa index $REF -p lferrdb

running_bwa() {
  # Create a unique output directory for this run
  OUTDIR="/proj/genomeanalysis2023/nobackup/work/cool6280/bwa_output/"
  mkdir -p "$OUTDIR"

  bwa mem lferrdb $INPUT/${i}_P1.trim.fastq.gz $INPUT/${i}_P2.trim.fastq.gz | samtools view -S -b | samtools sort -o ${i}_bwa_sorted.bam
  samtools index ${i}_bwa_sorted.bam
  cp ${i}_bwa_sorted.bam "$OUTDIR"
}


for i in ERR2036629 ERR2036630 ERR2036631 ERR2036632 ERR2036633 ERR2117288 ERR2117289 ERR2117290 ERR2117291 ERR2117292
do
  running_bwa "$i" &
done
wait
~~~
Since the files were very large and my user has limited amount of space, I used `$SNIC_TMP/` so that I would not go over 32 GB om memory that I have on på desktop. `bwa index $REF -p lferrdb` was used to index the reference genome which was the fasta file from Canu as well as specifying that the output name should be `lferrdb`.

The `for` loop is used to  


## Differential expression - HTSeq and DESeq2







