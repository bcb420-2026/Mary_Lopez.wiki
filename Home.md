Welcome to the Mary_Lopez wiki!  
 here I will document my journey of bioinformatics week by week   

# week 1
I downloaded docker off the website: https://www.docker.com/products/docker-desktop/  
I set my desired working directory  
I ran the commands in the terminal:   
`docker run -e PASSWORD=changeit  
-v "$(pwd)":/home/rstudio/projects  
-p 8787:8787   
risserlin/bcb420-base-image:winter2024-arm64`   
I ran into an error as I needed to add a \ to the end of each line    
then I was able to download it smoothly, I ran the image by pressing the play button and accessed r studio by localhost :8787 

notes on the articles:  
Five Pillars of Computational Reproducibility
This paper defines reproducibility and I now I understand reproducibility requires full control of environment, data, and workflow structure. 
The clinical case study made it clear how bioinformatics errors are not just technical and they can affect patient outcomes  
I realize now that my pipeline needs to be executable completely  without manual intervention. 

Workflow Managers in Bioinformatics. 
 I realize bioinformatics requires designing full pipelines not just isolated scripts and chunks of code. Workflow managers solve issues I’ve already experienced like conflicts with dependencies and code failing when rerunning. the idea of data Provence is interesting because in the past I have had files that I wanted to analyze deeper: like I misplaced a file and needed to know where it might have previously been stored or I needed to know meta data on a file that I couldn't find after I moved it from one hard drive to another. I will look more into how I can track this information.


# week 3
I am finding it hard to document my progress as I am learning so much so fast   
here is a link to my GeometaDB tutorial exercises: https://github.com/bcb420-2026/Mary_Lopez/blob/main/in_class_exercises/using_geometadb/06-exercises.Rmd.   
here I was able to render it 
http://localhost:8787/files/projects/in_class_exercises/using_geometadb/docs/exercises-inspect-specific-geo-series.html

Don’t forget
 bookdown::render_book(".")

notes on the papers:  
From Bench to Bytes
this paper takes you through the entire rna seq workflow and explains what can go wrong at each step. I now understand why raw counts cannot be compared directly.
I learned why preprocessing and normalization requires careful decision making and why tools like DESeq2 or edgeR are necessary instead of simpler methods like TPM.



RNA sequencing: the teenage years
the most important part of an RNA seq pipeline is differential gene expression.  
short reads dominate because they’re cheap and high-throughput, but they struggle with resolving transcript isoforms, while long reads can capture full transcripts but are still limited by cost and error rates.   
replication is more important than sequencing depth for statistical power.



# week 4

here is identifier mapping exercise: https://github.com/bcb420-2026/Mary_Lopez/blob/main/in_class_exercises/id_mapping/06-exercises.Rmd

here are notes on the papers:   

Selecting between-sample RNA-Seq normalization methods from the perspective of their assumptions.  
normalization methods aren’t universally correct, they all rely on assumptions and if those assumptions are violated your results can be completely wrong.
many methods assume that most genes are not differentially expressed or that total RNA output is the same across samples, but the paper shows situations where these assumptions break and lead to false conclusions:
- global shifts in expression 
- few highly expressed genes dominating reads
-one highly expressed gene can distort all other genes read counts


TMM normalization:  
This paper dives deeper into why simple normalization methods like scaling by total read count don’t actually work well for RNA-seq data. The key problem is that RNA-seq measures relative abundance, so if a few genes are highly expressed in one condition, they take up more of the sequencing reads and make other genes look artificially low.   
TMM (trimmed mean of M-values) basically tries to estimate scaling factors by assuming that most genes are not differentially expressed and then ignoring extreme genes that would skew the results


Count-based differential expression analysis of RNA sequencing data using R and Bioconductor:  
The key idea is that RNA-seq data are counts, and they follow a negative binomial distribution, simple models like Poisson don’t work because they ignore biological variation.
These methods rely on borrowing information across genes (empirical Bayes) to stabilize estimates when sample sizes are small, which is almost always the case in RNA-seq

edgeR 4.0.  
mean–variance: variance increases with expression level and edgeR explicitly models this using dispersion parameters that capture biological variability
edgeR uses empirical Bayes methods to “borrow strength” across genes, which is why it can still work well even with very few replicates - good because my paper has few replicates- 3 replicates per condition  
quasi-likelihood methods improve accuracy and false discovery rate control, especially for small counts.

# week 5

here are the exercises: https://github.com/bcb420-2026/Mary_Lopez/blob/main/in_class_exercises/normalization/06-exercises.Rmd

here are notes on the papers:
Impact of outdated gene annotations on pathway enrichment analysis:  
This paper completely changed how I think about pathway enrichment results.  basically a huge amount of published work is using outdated gene annotations which can severely distort biological interpretation. The authors found that 67% of papers used tools with outdated annotations, capturing only about 26% of known biological pathways at the time.That’s honestly alarming because it means many analyses are missing the majority of relevant biology.      pathway knowledge is constantly expanding -GO and Reactome have grown massively in both size and detail so enrichment analysis is inherently time sensitive.

Toward a gold standard for benchmarking gene set enrichment analysis:   
ORA focuses on a thresholded list of differentially expressed genes, while GSEA considers the full ranked gene list.    
“competitive” vs “self-contained” null hypotheses:  actually determines whether you get very few or tons of significant pathways.     competitive methods tend to produce more biologically meaningful rankings, while self-contained methods can inflate significance, especially for large gene sets.    I really appreciated how the paper doesn’t just compare methods, it gives practical guidance, like when ORA is sufficient vs when GSEA is better.     there’s no clear “best” method for gene set enrichment, and most comparisons between methods are inconsistent or biased. it is clear that enrichment results are highly method dependent, and interpreting them requires understanding the underlying statistical assumptions.


# week 6 

since submitting assignment one I know understand how one can host an html file with git hub pages if they put the file in the docs repository. however I am having trouble knitting the in class exercises because they depend on one another. I only changed one file the last rmd file for each exercise so that is what I have linked so you can see my answers in the code.



Home work assignment 
Running profiler


Copying genelist.txt into the query box at https://biit.cs.ut.ee/gprofiler/gost
Selecting Benjamini-Hochberg FDR as the significance threshold, did not touch the user threshold
For data sources I cleared all and selected only Go biological process and no electronic go annotation for Gene Ontology and for biological pathways I did reactome and wiki pathways 


1. What is the top term returned in each data source?
I looked at detailed results and  for GO:BP the top term was immune system process, for REAC the top term was immune system,  and for wikipathways the top term was TYROBP causal network in microglia

2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)
&
3. How many genes from our query are found in the above genesets?


The GO:BP pathway returned 409 genes in the query list, immune system process had 2190 genes in the gene set of which 265 were in our query 

The reactome pathway had 335 genes of the query 
The top enriched Reactome pathway was Immune System containing 2085 genes which 217 genes were in our query 

There were 301 genes from our query on wikipathways,
The top gene set contained 60 genes of which 27 were in our query 

4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

Yes capping the size of terms for the genes sets made the top geneset for GO:BP to T cell activation and for reac Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell. The top term for wikipathways stayed the same


5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

Given the gene enrichment results the top terms in the GO:BP and REAC sources were immune related processes, the TYROBP causal network gene set reported by wikipathays signals for neuroinflamation, and other top terms in GO:BP included leukocyte activation, lymphocyte activation, T cell activation. I believe these biological processes to be consistent with the Immunoreactive ovarian cancer subtype.

6.
TFEC is only related to positive regulation of biological process


# week 8

Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles.   
I really appreciate looking at the original pair that gsea was published in, it feels like I get to look at history and understand the technology right from the source. This paper made GSEA click for me conceptually it’s basically a way to stop focusing on individual genes and instead look at whether whole pathways are consistently shifting in expression. Instead of picking a cutoff and only analyzing “significant” genes, GSEA uses the entire ranked gene list and checks whether genes from a pathway tend to cluster at the top or bottom. The method works by walking down the ranked list and calculating an enrichment score which peaks when many genes from a pathway appear together near one end. it normalizes scores (NES) and controls false discovery rate.

# week 9
Pathway enrichment analysis and visualization of omics data using g:Profiler, GSEA, Cytoscape and EnrichmentMap.    

This paper showed me practically what significant results can be drawn from RNAseq analysis. this is basically a guide for what we are supposed to do for out upcoming assignment and it gave me a new appreciation for transcriptomic data to be honest when I was first interested in the concept of bioinformatics I was not really interested in using r to analyze genetic data. I appreciate how much ive learned through out this course and I know understand how genetic data applies to a myriad of problems and it can make clear conclusions on pathways of biological processes and mechanisms of disease.
After running something like RNA-seq, you end up with a huge gene list that’s hard to interpret, and pathway enrichment analysis compresses that into meaningful biological processes. This paper clearly explains the difference between analyzing a filtered gene list with tools like g:Profiler versus a ranked list with GSEA. I was really confused about cytoscape, what it does and how to use it. the article shows how enriched pathways are turned into a network where nodes are pathways and edges represent shared genes, which helps group redundant pathways into bigger biological themes.

