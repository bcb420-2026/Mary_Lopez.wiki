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

here is identifier mapping exercise: 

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

