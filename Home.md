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