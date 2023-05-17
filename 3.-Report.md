# 1. DNA analyses
From the PacBio raw DNA reads a genome assembly was performed. The genome assembly includes three main steps: DNA assembly, assembly evaluation and lastly annotation which was done using the programs Canu, QUAST and Prokka respectively. 

## DNA assembly - Canu
Canu is a software tool used to assemble a whole genome sequence. To run the software in the linux environment we use the command sbatch to schedule the job in SLURM. The following code was used to run the Canu software. 
~~~
canu -p my_DNA_assembly -d /home/cool6280/project_genome_analysis/Genome_analysis/analyses genomeSize=3m useGrid=false maxThreads=4 -pacbio-raw /home/cool6280/project_genome_analysis/raw_data/DNA_raw_data/*
~~~
`canu` is the command to run the software Canu. The `p` sets the prefix for the DNA assembly and the `d` specifies the output of the software. `genomeSize` was set to 3 million base pairs and `useGrid` was set to false since we do not want to use grid computing. `maxThreads` was 4 meaning that we want 4 maximum number of threads. Lastly, ´-pacbio-raw´ was used to specify that the input reads are raw reads from PacBio. The rest of the parameters were set as default. 
 
Table 1. _The results from Canu where the first three contigs are displayed. The columns consists of ID, Length and Coverage for each of the three contigt._
|ID|Length|Coverage|
|:---|:---|:---|
|1|2562084|26.58|
|2|41871|8.28|
|3|4559|1.00|

The first contig is very long and has a high coverage suggesting that it represents a significant portion of the genome. The second contig is relatively large but much smaller than the first contig. It also has a lower coverage. The third contig is very short and has a low coverage meaning that it is a relatively small or less well-covered genomic region.
From the file: `my_DNA_assembly.seqStore.sh` this figure was obtained

![readlengths-cor](https://github.com/corinneolivero/Genome_analysis/assets/92521444/ae1c382f-920b-48ec-9f98-38b433259fb8)

Figure 1. _The different read lengths for the different contigt._

## Assembly evaluation - QUAST
To evaluate the assembly we use the python based software tool QUAST which compares and evaluates the genome assembly from Canu. The following code was used to run QUAST in SLURM.
~~~
quast.py $INPUT -R $REF -o $OUTPUT
~~~
The `$INPUT` is the fasta file from Canu and the `$REF` is a reference fasta file from the raw data. 
(from the report.pfd in quast)
Table 2. _The results from QUAST. This includes the Genome fraction, the duplication ratio, the largest alignment, the total aligned length, N50 and L50._
|Report|my_DNA_assembly.contigs|
|:---|:---|
|Genome fraction (%)|97.567|
|Duplication ratio|1.006|
|Largest alignment|1566931|
|Total aligned length|2562084|
|N50|2562084|
|L50|1|

Table 3. _The results from QUAST. This shows the statistics over the misassemblies which includes how many misassemblies, the length of the misassembled contig, how many mismatches, indels and the length of the indels._
|Misassemblies|my_DNA_assembly.contigs|
|:---|:---|
|Misassemblies|1|
|Misassembled contigs length|2562084|
|Mismatches|2|
|Indels|220|
|Indels length|261|

Table 4. _Results from QUAST. The table shows the statistics over the unaligned contigt. This includes how many fully unaligned contigs there were and the length of these._
|Unaligned|my_DNA_assembly.contigs|
|:---|:---|
|Fully unaligned contigt|1|
|Fully unaligned length|41871|

<img width="485" alt="image" src="https://github.com/corinneolivero/Genome_analysis/assets/92521444/a7f7db43-a921-4cf3-a5bc-e6779a789731">

Figure 2. _A plot over the cumulative length of the contigs. The red line represents the assembled DNA and the blue line represents the reference genome._

<img width="493" alt="image" src="https://github.com/corinneolivero/Genome_analysis/assets/92521444/e488a071-444b-4eef-8834-508b602c3dd8">

Figure 3. _A plot over the GC content of the assembled DNA and the reference DNA. _

## Annotation - Prokka
To annotate the assembled genome from Canu we use the software tool Prokka. Prokka can predicting genes, identifying protein-coding sequences, and annotating functional elements. To run Prokka, the following command was used.
~~~
prokka --outdir $OUTPUT --force --addgenes --genus Leptospirillum --species ferriphilum --gram neg --usegenus --prefix Leptospirillum $INPUT
~~~
Where `force` overwrites existing files if there are any of the same in the output and `addgenes` adds gene features to the output file. `genus` `species` and `gram` all specify which type of bacterial genome it will annotate and the bacteria's egenskaper. Lastly, the parameter `usegenus` uses the specified species name as the output file and `prefix` sets the prefix for the output files. 

The results from Prokka in compiled in the table below. 

Table 5. _The results from Prokka of the statistics over the annotation._ 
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

## Synteny comparison - BLASTN
From the program Canu we got a raw DNA alignment. However, to compare the gene conservation in different genomes. 

~~~
blastn -subject $FILE -query $IN -outfmt 6 > $OUT/blast_out.txt
~~~
`-subject $FILE` is used to specify which query sequences that will be compared and `-query $IN` specifies the query sequence. `-outfmt 6` means that the output format should be a tabular format. 
The output from BLAST, the ysk file and the reference genome is used to run through Artemis comparison tool (ACT). Using the commans `ACT` we can then use the three files to get the following image. 

<img width="679" alt="image" src="https://github.com/corinneolivero/Genome_analysis/assets/92521444/4b3fed70-12a2-44bd-8942-b3369217f08b">

Figure 4. _The results from using ACT on the three files that were used in BlastN._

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

Figure 5. _The GC distribution over all sequences where the red line represents the GC count per read and the blue line represents the theoretical distribution._


![duplication_levels](https://github.com/corinneolivero/Genome_analysis/assets/92521444/77ca8150-f8ba-421e-9b5e-bddf31b00b98)

Figure 6. _The duplication level where the graph represents the percentage of sequences that remain if duplicated. The red line represents the duplication sequence and the blue line represents the total sequence. _


![per_sequence_quality](https://github.com/corinneolivero/Genome_analysis/assets/92521444/2e8073ef-1669-43d7-b230-e492360edb89)

Figure 7. _Graph representing the sequence quality with the quality score distributed over all sequences. The line represent the average quality per read._ 


![adapter_content](https://github.com/corinneolivero/Genome_analysis/assets/92521444/a4d8f2ab-2dcf-4673-9bde-4e1b4cc0d4c5)

Figure 8. _The adapter content._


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
Since the files were very large and my user has limited amount of space, I used `$SNIC_TMP/` so that I would not go over 32 GB om memory that I have on på desktop. `bwa index $REF -p lferrdb` was used to index the reference genome which was the fasta file from Canu as well as specifying that the output name should be `lferrdb`. The function `running_bwa` firstly creates an output file named `$OUTDIR` where the directory is placed in the folder `nobackup` since the tool creates very large files which cannot be stored in my personal directory. To then run the program `bwa mem lferrdb $INPUT/${i}_P1.trim.fastq.gz $INPUT/${i}_P2.trim.fastq.gz | samtools view -S -b | samtools sort -o ${i}_bwa_sorted.bam` is used. After `samtools view` we have the command `-S` which indicates that the input file is SAM format and then `-b` which indicates that the output file should be BAM. The `for -loop` is used to parallellize the function.

The results from BWA are five generated files with the names `lferrdb.amb`, `lferrdb.ann`, `lferrdb.bwt`, `lferrdb.pac`, `lferrdb.sa`. `lferrdb.amb` contains the prefix array and is used to locate potential alignment positions. `lferrdb.ann` has annotation information and `lferrdb.bwt`contains the BWT of the reference sequence. `lferrdb.pac` has the packed sequence and `lferrdb.sa` contains the suffix array. 


## Read counting - HTSeq
To count reads from the genome the python packade HTSeq was used. HTSeq can show the functionalities for counting reads mapped to genomic features. To run HTSeq the following code was used:
~~~
htseq-count -f bam -r pos -s reverse -t CDS -i ID $INPUT/${i}_bwa_sorted.bam $REF > ${i}_count.txt
~~~
`-f bam` specifies that the input file is a BAM file and `r pos` means that the strands are in the same orientation as the reference genome. `-s reverse` means that the feature strand is reverse. `-t CDS` is used so that HTSeq knows that the feature type should be counted as CDS and `-i ID` means that attribute is used to identify the features. 

The results from HTSeq were 10 text files that looked like the following:

Table 6. _A small part from one of the text files from HTSeq. The table has the columns 'Genomic ID' and 'Number of reads'. _
|Genomic ID|Number of reads|
|:---|:---|
|KHDNGCID_02618|460|
|KHDNGCID_02619|431|
|KHDNGCID_02620|748|
|KHDNGCID_02621|250|

The number of reads represent the number of reads that were mapped to that specific feature. This means that for the genomic feature KHDNGCID_02618, there were 460 reads that could be mapped to that feature. 

## Differential expression - DESeq2

To study the genes and how they are expressed in different conditions we can use differential expression. One program to do this with is DESeq2 which is a R program that show significant changes in expression levels. For our bacteria Leptospirillum ferriphilum we look at the two different conditions: mineral and continous. 

The three figures below (Figure 9, 10 and 11) show the relationship between the mean and standard deviation of gene expression across samples.
  

![Rplot](https://github.com/corinneolivero/Genome_analysis/assets/92521444/4964d556-9be9-4ddb-b79d-996b1968c094)

Figure 9. _Plot showing the mean count on the x-axis and the standard deviation of the count on the y-axis. Each point on the plot represents a gene. In this plot the data used is rlog-transformed count data._

![Rplot01](https://github.com/corinneolivero/Genome_analysis/assets/92521444/e51628ab-f3ed-4239-8f96-f71966e69cb9)

Figure 10. _Plot showing the mean count on the x-axis and the standard deviation of the count on the y-axis. Each point on the plot represents a gene. Plot over the normalized count data._ 

![Rplot02](https://github.com/corinneolivero/Genome_analysis/assets/92521444/0238f0d1-9030-48cf-84bb-6e077748504d)

Figure 11. _Plot showing the mean count on the x-axis and the standard deviation of the count on the y-axis. Each point on the plot represents a gene. Plot over the variance-stabilized count data._


As we can see from these figures, the line either goes a bit up or a bit down but stabilizes with a higher mean expression. 


![Rplot03](https://github.com/corinneolivero/Genome_analysis/assets/92521444/885b9fa0-4b3a-46cf-b4bd-0d357f707a6c)

Figure 12. _A scattered plot to see the variation based on PCA coordinates. _

![Rplot04](https://github.com/corinneolivero/Genome_analysis/assets/92521444/31c150d7-85f9-4ad5-bd4b-b5e311f28181)

Figure 13. _A MA plot based on the differential expression analysis._

![Rplot05](https://github.com/corinneolivero/Genome_analysis/assets/92521444/85c05f55-add1-478d-ba08-2728e518afee)

Figure 14. _A heatmap visualizing the pairwise distances between samples based on their gene expression. The color intensity represents the similarity or dissimilarity between samples, with darker colors indicating greater dissimilarity._

![Rplot06](https://github.com/corinneolivero/Genome_analysis/assets/92521444/57a38f3b-4ff2-470e-9a49-ce923128bdc5)

Figure 15. _A heatmap over the 20 significantly differentially expressed genes with the rows represent the genes, and the columns represent the samples. The color intensity represents the expression levels, with higher expression values indicated by darker colors._

