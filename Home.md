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
# week 2

In week 2 I worked through the unit 2 r basics for general course prep. Through out these notes I have written that I will attach the journal as an r notebook so you can follow along and see my progress however I currently cannot find the rmd file. I guess I did not use best practice in backing up my files. This will be a learning moment for me. I think it would have happened at some point I had the file open on my desktop and we had a few power outages in the month of January that would have caused my desktop to restart.   here I have written general notes I found important from each chapter and perhaps notes from my rnotebook.


**Interesting**  
https://cran.r-project.org/web/views/MedicalImaging.html

### Chapter 2

“Metasyntactic variables” 
When I use notation like <Year> in instructions, you type the year, the whole year and nothing but the year (e.g the four digits 2017). You never type the angle brackets!

^haha I have wondered that before


**Task 1**
**Task 2** 
I have already installed r and r studio I just updated r studio
**Task 3**
Just installed docker learning about the tool 

**Task 4**
Trying a docker notebook 
docker run -e PASSWORD=changeit --rm \
  -v /Users/marylopez/desktop/BCB420:/home/rstudio/projects \
  -p 8787:8787 \
  risserlin/bcb420-base-image:winter2024


I used  -v /Users/marylopez/desktop/BCB420:/home/rstudio/projects \ to map anything saved in home/rstudio/projects to my course folder on my desktop

*note to save to home/rstudio/projects instead of just home/rstudio/ which is the default

**Task 5**
~~Rnotebook linked here~~


Note * The function requireNamespace() is useful because it does not produce an error when a package has not been installed. It simply returns TRUE if successful or FALSE if not. Therefore one can use the following code idiom in R scripts to avoid downloading the package every time the script is called.  
Why not just use: install.packages(“seqinr”)
Answer: This code idiom is useful in scripts, to ensure a package is installed before we try to use its functions. If we would simply use install.packages(“seqinr”), the package would be downloaded from CRAN every time the script is run. That would make our script slow, and require available internet access for the script to run.



### Chapter 3


**Task 6**  
Basic setup project 

use the left and right arrow keys to edit the expression and enter the correct parentheses ??


Open Tools > Modify Keyboard Shortcuts...
     Type  tab  into the Filter box.
     Find "Open Next Tab" and "Open Previous Tab".
     Click on the current key combination to edit it.
     Press the same keycode that works for Chrome on your computer.
     Click apply to save your choices.

     Now open a few files from the  Files  pane and confirm that the
     new key combo works for you, forward and back.


**Task 7**
setwd("~/Desktop/BCB420")
original_dir <- getwd()


setwd(original_dir) 

Notes
 notation for relative paths can be used: 
~ for the home directory, 
. for the current directory, 
.. for the parent of the current directory.

and don't forget to use quotation marks

To start off in your working directory right away when you start up R, instead of typing the setwd() command
.Rprofile is a script that is executed automatically on startup and R expects to find it in the user’s home directory.

Can set working directory 	
•	libraries that you often use
* constants that are not automatically defined
* functions that you would like to preload.

when you save and reload your Workspace habitually, you have overlapping and potentially conflicting behaviour of startup script and Workspace restore. 	•	Never save the Workspace.
* Always work from scripts.
* If some objects are expensive to compute, you can always save() and later load() them explicitly


**Task 8**
Okay I looked at the r profile?

~~Journal3 and project linked~~


### Chapter 4

No notes I think I have a good instinct as to when to try things in the console vs write them in a script and I think the previous chapters explained well when and how to use an Rnotebook or new project 


### Chapter 5 

 Notes:
just type the first three characters of the function name and use RStudio’s autocomplete mechanism to find what you need.
If you are wondering about the parameters of a function, just hover the cursor over the function name in the script pane or the command line in the console and wait a moment: a little window with the function signature will pop up.

**task 9** ~~linked journal 5~~

Remember 
^ starting 
$ ending

Is the apropos() command case-sensitive?

* apropos(“^med”)
* apropos(“^MED”)

Yes

**Task 10**  
Resources on reproducibility:
https://stackoverflow.com/questions/5963269/how-to-make-a-great-r-reproducible-example
http://adv-r.had.co.nz/Reproducibility.html
Notes:



### Chapter 6

~~**Task 11 & 12** linked in journal 6~~

Notes:   
assignment operator <- does not return   
Arithmetic functions return result  
Keep variable names distinct  


### Chapter 7 
~~**Task 13** in r notebook~~
**Task 14**
It is assigning myvec to the previous vector of myvec concatenated with the last two scalars in my vec added together
Task15  explored extraction from matrix in rnotebook

Self evaluation: Matrixes are always indexed row first then columns then the subsequent n dimensions 

### Chapter 8

**Task 16**
Operations in data frames have been explored ~~link~~   
**Task 17** 
rownames(plasmidData) <- plasmidData[ , 1]  


### Chapter 9
Task 18 and 19 completed in basic setup

### Chapter 10
Task 20 in basic setup task 21 subsetting practice .r

### Chapter 11
Journal

### Chapter 12

Notes A parameter is an item that appears in the function definition, an argument is the actual value that is passed into the function

at this point the unit focuses on control structures of r, r functions, and r plots. this is crucial for the test and I wish I spent less time on the earlier chapters and more time on these chapters. at this point the tasks are more just reading and running the code in the notebooks , the answers are published in the book down. at this point I am focused more on learning the content than documenting my experience so the notes at these parts are sparse. I will definitely have much practice with writing functions and r plots on this assignment and throughout the course.

# week 3
I am finding it hard to document my progress as I am learning so much so fast   
here is a link to my GeometaDB tutorial exercises: https://github.com/bcb420-2026/Mary_Lopez/blob/main/in_class_exercises/using_geometadb/06-exercises.Rmd.   
here I was able to render it 
http://localhost:8787/files/projects/in_class_exercises/using_geometadb/docs/exercises-inspect-specific-geo-series.html

Don’t forget
 bookdown::render_book(".")

Here was my first attempt to query the geoseries all together   


gse_ids <- c("GSE201427","GSE166530","GSE162183","GSE186458")

gse_ids_sql <- paste(sprintf("'%s'", gse_ids), collapse = ",")

sql_platform <- paste(
  "SELECT DISTINCT gse.gse, gse.title, gse.type, gpl.gpl, gpl.title, gpl.technology, gpl.organism",
  "FROM gse",
  "JOIN gse_gpl ON gse_gpl.gse = gse.gse",
  "JOIN gpl ON gse_gpl.gpl = gpl.gpl",
  "WHERE gse.gse IN (", gse_ids_sql, ")"
)

platform_meta <- dbGetQuery(con, sql_platform)
platform_meta



notes on the papers:  
From Bench to Bytes
this paper takes you through the entire rna seq workflow and explains what can go wrong at each step. I now understand why raw counts cannot be compared directly.
I learned why preprocessing and normalization requires careful decision making and why tools like DESeq2 or edgeR are necessary instead of simpler methods like TPM.


RNA sequencing: the teenage years
the most important part of an RNA seq pipeline is differential gene expression.  
short reads dominate because they’re cheap and high-throughput, but they struggle with resolving transcript isoforms, while long reads can capture full transcripts but are still limited by cost and error rates.   
replication is more important than sequencing depth for statistical power.


here are some important things I heard in class regarding the assignment:   
You need a table of contents    
Headers and subheads, figures need captions    
Code must run     
Hide unnecessary stuff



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

