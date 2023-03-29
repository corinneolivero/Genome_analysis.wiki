**__PROJECT PLAN__**

**Corinne Olivero**

___What is the aim of your project? What question(s) do you want to answer with your research?___

The aim of the project is to re-do certain bioinformatic parts of the study “Multi-omics Reveals the Lifestyle of the Acidophilic, MineralOxidizing Model Species Leptospirillum ferriphilum” and analyse the results. The goal of the study was to analyse how the bacteria  Leptospirillum ferriphilum adapts to different environment, especially since the bacteria has a unique ability to oxidize iron and sulfur minerals, making it useful in extracting metals from ores. The questions that I want to answer is which features are important for L. ferriphilum when adapting to its environment. I also want to study, if my results and the study’s result differ and why that might be. 

___What type of analyses will you perform in order to answer these questions? And in which order? Which softwares will you use? Are there any time bottlenecks? If so, can you identify any analyses that will require longer times?___

To answer the question, the most important step is to use DESeq2 which is a software program used to analyse gene features under certain conditions. However, to use DESeq2 we need to use certain bioinformatic tools beforehand. When we have our raw data, the first step is to use FastQC which is a tool used to check the quality of the short reads. Next, I would use Trimmomatic, if necessary, since it trims the data and remove the adaptors. Thereafter, Canu could be used which is a tool that assembles the DNA sequence. This software takes a very long time, around 11 hours which means that it is important to run the software early in the method. As an assembly evaluation, QUAST could be used and thereafter the annotation tool Prokka. The aligner tool that I would use is BWA which takes around 5 hours to run. Lastly, I would use DESeq2 to analyse my data. 




