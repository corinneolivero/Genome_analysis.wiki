# **__PROJECT PLAN__**

## **Corinne Olivero**

The aim of the project is to re-do certain bioinformatic parts of the study “Multi-omics Reveals the Lifestyle of the Acidophilic, MineralOxidizing Model Species Leptospirillum ferriphilum” and analyse the results. The goal of the study was to analyse how the bacteria  Leptospirillum ferriphilum adapts to different environment, which is interesting since the bacteria has a unique ability to oxidize iron and sulfur minerals, making it useful in extracting metals from ores. The questions that I want to answer is to find which features are important for L. ferriphilum when adapting to its environment. I also want to study if my results and the study’s result differ and if that is the case, why that might be. 


To get a result that can be properly analysed, the most important step is to use DESeq2 which is a R package used to analyse gene features under certain conditions. However, to use DESeq2 we need to use certain bioinformatic tools beforehand. When we have our raw data, I would firstly use the software program Canu since it takes around 11 hours to run, meaning that it is important to do this early on to be able to do other steps as well. Meanwhile, I would also run FastQC and Trimmomatic which are tools that check the quality of the short reads and trim the data respectively. As an assembly evaluation, QUAST could be used and thereafter the annotation tool Prokka. The aligner tool that I would use is BWA which takes around 5 hours to run. Then I would use HTSeq which is a Python package that count reads that are aligned to each gene. This package takes around 8 hours to perform. 
Lastly, I would use DESeq2 to analyse my data. 

The time frame for the project can be seen in the table below. 

|Date|Step|Run time (min)|Deadline|
|:---|:---|:---|:---|
|31/3|FastQC, Trimmomatic, Canu|750 min||
|13/4|QUAST, Prokka|20 min|Genome assembly and genome annotation|
|18/4|BWA|300 min||
|19/4|BWA||Comparative genomics|
|25/4|HTSeq|480 min||
|26/4|DESeq2||RNA mapping|
|10/5|Analyse data|||

All of the softwares should have been run by the 26th of April and then I plan on analysing the results from then on. Since the project is due to be handed in on the 17th of May, I will have a deadline to finish the analysis before the 14th of May. 

The data that I will handle is raw data of a genome sequence from the bacteria Leptospirillum ferriphilum. For my folder I have a limited use of data of 32 Gb. Some files will be quite big and therefore a personal folder called /proj/genomeanalysis2023/nobackup/work/ will be created. 

___How will you organize your data?___

It is important to have a good structure of the data since it will be easier to understand the steps and the results. I will keep the metadata from the dataset since it tells us how the data was generated which will better our understanding of the results. When organizing the working directory, it is important to separate data and code, have unique and matching names and compress big data files. To easier understand the project and backtrack if something goes wrong, I will keep a log book and update what I have done. For my project folders, I will name the scripts i numerical order and I will also push my code to Github so that it is updated. 
