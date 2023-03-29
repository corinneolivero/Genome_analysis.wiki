# **__PROJECT PLAN__**

## **Corinne Olivero**

___What is the aim of your project? What question(s) do you want to answer with your research?___

The aim of the project is to re-do certain bioinformatic parts of the study “Multi-omics Reveals the Lifestyle of the Acidophilic, MineralOxidizing Model Species Leptospirillum ferriphilum” and analyse the results. The goal of the study was to analyse how the bacteria  Leptospirillum ferriphilum adapts to different environment, which is interesting since the bacteria has a unique ability to oxidize iron and sulfur minerals, making it useful in extracting metals from ores. The questions that I want to answer is to find which features are important for L. ferriphilum when adapting to its environment. I also want to study if my results and the study’s result differ and if that is the case, why that might be. 

___What type of analyses will you perform in order to answer these questions? And in which order? Which softwares will you use? Are there any time bottlenecks? If so, can you identify any analyses that will require longer times?___

To get a result that can be properly analysed, the most important step is to use DESeq2 which is a software program used to analyse gene features under certain conditions. However, to use DESeq2 we need to use certain bioinformatic tools beforehand. When we have our raw data, the first step is to use FastQC which is a tool used to check the quality of the short reads. Next, I would use Trimmomatic, if necessary, since it trims the data and remove the adaptors. Thereafter, Canu could be used which is a tool that assembles the DNA sequence. This software takes a very long time, around 11 hours which means that it is important to run the software early in the method. As an assembly evaluation, QUAST could be used and thereafter the annotation tool Prokka. The aligner tool that I would use is BWA which takes around 5 hours to run. Lastly, I would use DESeq2 to analyse my data. 

___What is the time frame for your project? Can you define some time checkpoints for when you should have finished certain analyses? When do you need to have finished running all the softwares so you can start to analyze the data?___

|Date|Step|Run time (min)|Deadline|
|:---|:---|:---|:---|
|31/3|FastQC, Trimmomatic, Canu|750 min||
|13/4|QUAST, Prokka|20 min|Genome assembly and genome annotation|
|18/4|BWA|300 min||
|19/4|BWA||Comparative genomics|
|25/4|DESeq2|||
|26/4|DESeq2||RNA mapping|
|10/5|Analyse data|||

All of the softwares should have been run by the 26th of April and then I plan on analysing the results from then on. Since the project is due to be handed in on the 17th of May, I will have a deadline to finish the analysis before the 14th of May. 


___What types of data will you be handling? How much space do you need in order to store the data?___

The data that I will handle is raw data of a genome sequence from the bacteria Leptospirillum ferriphilum. For my folder I have a limited use of data of 32 Gb. However, the space limit should not be a problem for my dataset. 

___How will you organize your data?___

It is important to have a good structure of the data since it will be easier to understand the steps and the results. I will keep the metadata from the dataset since it tells us how the data was generated which will better our understanding of the results. When organizing the working directory, it is important to separate data and code, have unique and matching names and compress big data files. 
