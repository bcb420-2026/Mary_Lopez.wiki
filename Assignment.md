# notes on the paper 



* 37°C + 5% CO₂ → standard human cell culture conditions
	•	Appropriate medium 

Day 0–11: ventral midbrain identity

Shh (300 ng/mL) → ventral identity
Noggin (100 ng/mL) → blocks alternate fates
CHIR (0.8 µM) → activates Wnt signaling
A83-01 (2 µM) → inhibits TGF-β
FGF-8b (100 ng/mL) → midbrain specification

Day 11–16: neural progenitor cell proliferation
Switch to B27 medium
BDNF (20 ng/mL) → neuron survival/growth
FGF-8b (100 ng/mL) → maintain identity
Ascorbic acid (200 µM) → supports development

Day 16 → 8 weeks: Maturation to functional dopamine neurons
Switch to maturation medium
BDNF (20 ng/mL) → survival
GDNF (10 ng/mL) → DA neuron function
db-cAMP (500 µM) → boosts neuronal signaling
Ascorbic acid (200 µM) → maturation support
DAPT (1 µM) → pushes neuronal differentiation



Final Experiment (24h treatment)
Vehicle (control)
IL-6 (5 ng/mL) → induces inflammation
IL-6 + Baricitinib (200 nM) → blocks inflammatory signaling




The ELISA assay uses dopamine-specific binding interactions to generate a colorimetric signal, which is quantified by spectrophotometric measurement.


measured extracellular DA concentrations by ELISA
The treatment effect of IL-6 was insignificant when all iPSC lines were pooled together; however, we noted differential responses in females and males, with DA release being significantly reduced only in female DA neurons

# documenting my progess

Raw gene-level count data were downloaded using GEOquery rather than being manually imported. 
Entrez gene identifiers were mapped to HGNC gene symbols using org.Hs.eg.db, and duplicated symbols were collapsed by summing counts across rows mapping to the same gene symbol. 
Technical replicates were collapsed into biological samples. 
Lowly expressed genes were filtered by retaining genes with counts per million (CPM) greater than 1 in at least 3 samples


I first tried with cluster profiler but I ran into many errors trying to install it , it managed to install on the docker image however it took very very long and returned a lot of code, I feared it wouldn’t run properly or there would be some type of error compiling it for the assignment 

Here are the errors I faced 
library(clusterProfiler) Error: package or namespace load failed for ‘clusterProfiler’ in loadNamespace(j <- i[[1L]], c(lib.loc, .libPaths()), versionCheck = vI[[j]]): there is no package called ‘ggrepel’

install.packages("ggrepel") Installing package into ‘/Users/marylopez/Library/R/x86_64/4.4/library’ (as ‘lib’ is unspecified) Warning in install.packages : package ‘ggrepel’ is not available for this version of R A version of this package for your version of R might be available elsewhere, see the ideas at https://cran.r-project.org/doc/manuals/r-patched/R-admin.html#Installing-packages

> BiocManager::install("ggrepel") The downloaded binary packages are in /var/folders/tb/j1d7qp_90yd36p_m33159r8h0000gn/T//RtmpcnGMwi/downloaded_packages > BiocManager::install("clusterProfiler") The downloaded binary packages are in /var/folders/tb/j1d7qp_90yd36p_m33159r8h0000gn/T//RtmpcnGMwi/downloaded_packages > library(clusterProfiler) Error: package or namespace load failed for ‘clusterProfiler’ in loadNamespace(j <- i[[1L]], c(lib.loc, .libPaths()), versionCheck = vI[[j]]): there is no package called ‘ggrepel’ >

Warning in install.packages :
  package ‘ggrepel’ is not available for this version of R

A version of this package for your version of R might be available elsewhere,
see the ideas at
https://cran.r-project.org/doc/manuals/r-patched/R-admin.html#Installing-packages


BiocManager::install("ggrepel")
BiocManager::install("clusterProfiler")
library(clusterProfiler)
library(org.Hs.eg.db)



I had a problem saving ora plot to figures from docker r studio I checked my working directory and ultimately decided to just use the print function instead of knitting it in the notebook however I consulted with ai
I did a test plot 
ggplot(mtcars, aes(x = wt, y = mpg)) + geom_point()

ggsave("figures/test_plot.png", width = 5, height = 4)
This saved to figures however I still got the warning 
“agg could not write to the given file”
  

The suggested fix is 

ggsave(
"figures/ora_up_go_bp.png",
plot = p_up,
width = 9,
height = 6,
device = "png"
)


ggsave(
filename = "figures/ora_up_go_bp.png",
plot = p_up,
width = 9,
height = 6,
units = "in",
dpi = 300,
device = grDevices::png
)

This seems to work fine for my fgsea plot 

ggsave(
  "figures/gsea_c5bp_top_terms.png",
  plot = p_gsea,
  width = 9,
  height = 7
)

knitr::include_graphics("figures/gsea_c5bp_top_terms.png")

I tried many different annotation sources , including all the go bp, mf, cp
I also tried kegg and reac in the end I just went with gobp because there were only a few extra terms added with the other sources, go bp yielded the most result,
I kept in line with the fuses pathway so the report was streamlined 


I had a problem writing the ranked list as a .rnk file the write table should re write the file but it is giving an error if the file already exists,  since ive rewritten and tried many things in my pipeline I put an if statement to remove the file if it already exists 



After knitting the project I realized there were some formatting errors with the ora graph and fgsea plot 
I fixed it with ```{r, fig.width=12, fig.height=8} and then for the fgsea plot I almost forgot I also have to edit ggsave(
"figures/gsea_c5bp_top_terms.png",
plot = p_gsea,
width = 12,
height = 8
)
(Previously : width = 9, height = 7)



