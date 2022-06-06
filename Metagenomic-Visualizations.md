**Metagenomic Visualizations with R**
======================================

Table of contents
===================
- [**Set up**](#set-up)
- [**PCoAs and Biplots**](#pcoas-and-biplots)
- [**Scatterplots and alpha diversity**](#scatterplots-and-alpha-diversity)

-------
## **Set up**

In R, we'll first create a directory to work in, then load some libraries we'll use:

```r
dir.create("~/meta_viz")
setwd("~/meta_viz") 

library(tidyverse)
library(vegan)
library(grid)
```

------------
# **PCoAs and Biplots**

**Download and save the data**

We'll be using species abundance data (from MetaPhlAn) from subjects in the HMP cohort. The metadata lists has samples as rows, while the species abundance data has bugs and samples as rows and columns respectively. This code block reads them from a github repository into R as data frames:

```r
bug_df   = read_tsv("https://raw.githubusercontent.com/andrewGhazi/physalia/main/data/bugs.tsv")
metadata = read_tsv("https://raw.githubusercontent.com/andrewGhazi/physalia/main/data/metadata.tsv")
```

Take some time to examine these objects. 

* How many subjects are included in this dataset?
* How many of them are CD, UC and non-IBD?
* How old are the subjects on average?
* Which cohorts do they come from?

**Format species abundance data**

`vegan` needs the abundance data in the form of a matrix, so here we take the bug_df, move the "bug" column to rownames, change it to a matrix, then transpose:

```r
bug_mat = bug_df |> 
  column_to_rownames("bug") |> 
  as.matrix() |>
  t()
``` 

**Ordination: PCoA with Bray-Curtis distance**

```r
dist_mat = vegdist(bug_mat)

cmd_res = cmdscale(dist_mat, 
                   k = (nrow(bug_mat) - 1),
                   eig = TRUE)

str(cmd_res)
```

**Extracting information of the first two PCs**

Here we extract the coordinates of each 

```r
pcoa_df = tibble(PC1 = cmd_res$points[,1], 
                 PC2 = cmd_res$points[,2])
```

**Plotting the samples**

Now we run the first minimal plotting command. Note the structure of the command:

1. `ggplot()` takes two inputs: a data frame and an "aesthetic mapping" created by `aes()`
2. A graphical element (a "geom") is added to the ggplot with a plus sign

```r
p = ggplot(pcoa_df, aes(x = PC1, y = PC2)) + 
        geom_point()
p
```

<img src="https://raw.githubusercontent.com/andrewGhazi/physalia/main/outputs/pcoa1.png" width="50%" height="50%">

**Adding metadata to the plot**

`pcoa_df` has the points listed in the same order as the original metadata, so we can just bind the columns of the two data frames together without worrying about a fancier join.

```r
pcoa_meta = bind_cols(pcoa_df, metadata)

pcoa_meta
```
 
**Color by diagnosis**

Which metadata would be the most interesting to plot? Let's try mapping the color of each point to the diagnosis value.
```r
p_diag = ggplot(pcoa_meta,
                aes(x = PC1, y = PC2, color = diagnosis)) + 
           geom_point() 

p_diag
```
<img src="https://raw.githubusercontent.com/andrewGhazi/physalia/main/outputs/pcoa2.png" width="50%" height="50%">

**Color by age**

Here we try mapping age (a _continuous_ variable) onto the color of each point. 
```r
p_age = ggplot(pcoa_meta, 
               aes(x = PC1, y = PC2, color = age)) +
          geom_point()
p_age
```

<img src="https://raw.githubusercontent.com/andrewGhazi/physalia/main/outputs/pcoa3.png" width="50%" height="50%">

**Plot customization**

There are many ways to customize ggplots. Themes change the overall style of the non-data elements of the plot. Different color scales change the color values that are used. 

Here we add a few tweaks to our diagnosis plot. Make sure to print the plot `p` after each step to see what each new component changed.

```r
p = p_diag + theme_light()

p = p + scale_color_brewer(palette = "Set1")

p_final = p + labs(color = "Diagnosis", 
                   title = "Principal coordinates by diagnosis")

p_final
```
<img src="https://raw.githubusercontent.com/andrewGhazi/physalia/main/outputs/pcoa4.png" width="50%" height="50%">

Once you're happy with a plot, you can save it with `ggsave()`:

```r
dir.create("~/meta_viz/outputs")
ggsave(filename = "~/meta_viz/outputs/pcoa_plot.png", 
       plot = p_final,
       width = 6,
       height = 4)
```

----
**_Question_**
- We've already mapped the _color_ of each point to the subject's diagnosis. What other aesthetic mappings does `geom_point` accept?
----

**Highlight inter-individual variation: Color by subject**

This dataset contains multiple observations for some individuals over a period of time. How many subjects are there and how many time points does each subject have?
```
n_distinct(pcoa_meta$participant_id)
occurrence = table(pcoa_meta$participant_id)
print(occurrence)
```
There are too many subjects to assign each one its own color. Therefore, we will only highlight samples from subjects with more than 10 time points, and bin everything else into a separate category. We'll do this by creating a new color variable and adding it to the tibble. First we determine who has enough observations gets a color. Then we flag each observation with either the subjects identifier or "short" to indicate which observations come from subjects with short longitudinal periods.

```
enough_timepoints = occurrence >= 10

pcoa_meta = pcoa_meta |>
    mutate(gets_a_color = enough_timepoints[participant_id],
           color_id     = case_when(gets_a_color ~ participant_id,
                                    TRUE         ~ "short"))
```

Use the new color_id column to color points. 
```
p = ggplot(pcoa_meta, aes(x = PC1, y = PC2, color = color_id)) + 
        geom_point(aes(shape = diagnosis), size = 3) 

my_col_individual= c("H4008" = "firebrick",
                     "H4009" = "cadetblue",
                     "C3013" = "darkslategray",
                     "C3017" = "sandybrown",
                     "C3011" = "coral3",
                     "P6009" = "cornflowerblue",
                     "short" = "grey80")

p = p + scale_color_manual(values = my_col_individual) 
# ^ Look at p after this step

p = p + labs(color = "Subject", 
             shape = "Diagnosis",
             title = "PCoA with Bray-Curtis at species level") + 
        theme_bw() + 
        theme(plot.title = element_text(size = 15, hjust = 0.5, face = "bold"))

ggsave(plot = p,
       filename = "biplot_part1.pdf",
       width = 10,
       height = 7)
```

**Adding time course information for some subjects**

Next we will connect all samples from a particular subject and add time point numbers to the plot. We choose a subject, create a smaller data frame dedicated to their time-course, then add a path connecting their points on the principal coordinates plot.

```
subject1="H4009"

subj_df = pcoa_meta |>
    filter(participant_id == "H4009") |>
    arrange(time_point) |>
    mutate(time_label = factor(time_point, levels = time_point))


p = p + 
    geom_path(data = subj_df) + 
    geom_text(data = subj_df, 
              mapping = aes(x = PC1, y = PC2, 
                            label = time_point),
              size = 3, 
              color = 'black')

ggsave(plot = p,
       filename = "biplot_part2.pdf",
       width = 10,
       height = 7)
```

**Biplots: Add species information to the PCoA**

Now we want to turn this into a biplot and indicate which species are driving the variation in the taxonomic composition by using the Weighted Averages Scores for Species: `wascores()`
```
?wascores
wa_data = wascores(cmd_res$points[,1:2], bug_mat)) |>
    as_tibble(rownames = 'species')

wa_data
```

There are too many species to add all of them to the plot. Only add the species furthest away from the origin to the plot. 
```
wa_subset = wa_data |> 
    filter(abs(X1) > 0.2 | abs(X2) > 0.2)
```

#### Plotting

We will use the plot we created previously but without the time-course information. Then we layer on the information from the subset of species we have selected.

```
p = ggplot(pcoa_meta, aes(x = PC1, y = PC2, color = color_id)) +
    geom_point(aes(shape = diagnosis), size = 3) + 
    scale_color_manual(values = my_col_individual) + 
    labs(color = "Subject", 
         shape = "Diagnosis",
         title = "PCoA with Bray-Curtis at species level") + 
    theme_bw() + 
    theme(plot.title = element_text(size = 15, hjust = 0.5, face = "bold"))

p_biplot = p
p_biplot = p_biplot + 
           coord_fixed() + 
           geom_text(data = wa_subset,
                     aes(x = X1, y = X2, 
                         label = species), 
                     color = "black", 
                     size = 3)
p_biplot
```

Let's try directly picking out a handful of species of particular interest by name.

```
species_list = c("s__Collinsella_intestinalis",                     
                 "s__Eggerthella_lenta",                
                 "s__Bacteroides_thetaiotaomicron",      
                 "s__Paraprevotella_xylaniphila",       
                 "s__Prevotella_copri",                  
                 "s__Alistipes_senegalensis",                  
                 "s__Enterococcus_faecalis",               
                 "s__Clostridium_clostridioforme",       
                 "s__Clostridium_hylemonae",             
                 "s__Clostridium_scindens",             
                 "s__Clostridiales_bacterium_1_7_47FAA", 
                 "s__Butyrivibrio_crossotus",            
                 "s__Coprococcus_catus",                              
                 "s__Ruminococcus_callidus",             
                 "s__Catenibacterium_mitsuokai",         
                 "s__Eubacterium_dolichum",                       
                 "s__Acidaminococcus_fermentans",        
                 "s__Megamonas_rupellensis",                            
                 "s__Fusobacterium_ulcerans")
  
wa_species_subset = wa_data |> 
    filter(species %in% species_list) |>
    mutate(species = gsub("_", " ", str_remove(species, "s__")))

rownames(data.wa.sub) = gsub("_", " ", gsub("s__", "", species_list))

p_biplot = p
p_biplot = p_biplot + 
           coord_fixed() +
           geom_text(data = wa_species_subset,
                     aes(x = X1, y = X2, 
                         label = species),
                     color = "black",
                     size = 3)

ggsave(plot = p_biplot,
       filename = "biplot_part3.pdf",
       width = 10,
       height = 7)
```

------
# Scatterplots and alpha diversity

We will use a subset of the MetaCyc metabolic pathways (based on HUMAnN2) from the 78 samples that were part of the HMP2 pilot study and compare DNA versus RNA alpha diversity (Gini-Simpson index) of MetaCyc metabolic pathways. We will only consider pathways that were detected in both data types.

## Set up

Download and load the data
```
download.file("https://github.com/MelanieSch/physalia-workshop/raw/master/data/labs/lab_7_MGX_pwys.Rdata", 
              "Data/MGX_pwys.Rdata")
download.file("https://github.com/MelanieSch/physalia-workshop/raw/master/data/labs/lab_7_MTX_pwys.Rdata", 
              "Data/MTX_pwys.Rdata")
download.file("https://github.com/MelanieSch/physalia-workshop/raw/master/data/labs/lab_7_ratio_pwys.Rdata", 
              "Data/ratio_pwys.Rdata")

load(file = "Data/MTX_pwys.Rdata", verbose = TRUE)
load(file = "Data/MGX_pwys.Rdata", verbose = TRUE)
load(file = "Data/ratio_pwys.Rdata", verbose = TRUE)
```

## Create a list of all pathways that were detected in the metagenomic and metatranscriptomic data
```
MGX_pwy_lst_all = unique(gsub("\\|.*", "", MGX_pwys$Pathway)) #just the pathway names
MGX_pwy_lst = MGX_pwy_lst_all[intersect(grep("UNMAPPED", MGX_pwy_lst_all, invert = TRUE), 
                                        grep("UNINTEGRATED", MGX_pwy_lst_all, invert = TRUE))] 
length(MGX_pwy_lst)

MTX_pwy_lst_all = unique(gsub("\\|.*", "", MTX_pwys$Pathway))
MTX_pwy_lst = MTX_pwy_lst_all[intersect(grep("UNMAPPED", MTX_pwy_lst_all, invert = TRUE), 
                                        grep("UNINTEGRATED", MTX_pwy_lst_all, invert = TRUE))]
length(MTX_pwy_lst)
```

### Compute alpha diversity for each pathway in each sample

We will define a function that we can apply to the metagenomic and metatranscriptomic data
```
filtered_alpha_div = function(p = 1, data_pwys = MGX_pwys, data_pwy_lst = MGX_pwy_lst) {

  ### extract the stratified output for this pathway
  ### take care of special characters in the pathway names
  data_stratified = data_pwys[grep(gsub("\\-","\\.",gsub("\\+", "\\.", gsub("\\[","\\.",gsub("\\]","\\.",gsub("\\(","\\.", gsub("\\)","\\.",data_pwy_lst[p])))))), data_pwys$Pathway),]

  # save the pathway name
  pwy_name = as.character(data_stratified[1,1])

  ### extract the stratified output for this pathway
  rownames(data_stratified) = data_stratified[,1]
  data_stratified = data_stratified[-1,-1]

  ### The contribution by unclassified organisms is not considered for the alpha-diversity measurements. Exclude "unclassified".
  data_stratified = data_stratified[grep("unclassified", rownames(data_stratified), invert=T),] 

  ### Compute alpha diversity

  # Are there other species contributing to this pathway (besides "unclassified")?
  if(nrow(data_stratified) > 0) {
    ### convert to relative abundances within this pathway
    data_stratified_rel = apply(data_stratified, 2, function(x) x/sum(x))
    data_stratified_rel[is.na(data_stratified_rel)] = 0

    # if the pwy is contributed by one species: was the pwy present (>0) or not?
    if(nrow(data_stratified) == 1) {
      my_output = sapply(data_stratified_rel, function(x) if(sum(x)>0){ 0}else{-1})
    }else{
      # if pwy is contributed by multiple species
      my_output = apply(data_stratified_rel, 2, function(x) if(sum(x)>0){ diversity(x, index="simpson")}else{-1})
    }

  }else{
    my_output = as.vector(rep(-1, ncol(MGX_pwys)-1))   ## pathway entirely contributed by "unclassified"
  }

  return(my_output)
}  
```

- **Apply the function to metagenomic data**
```
#create empty matrix to store alpha diversity values
MGX_a_div = matrix(NA, 
                   nrow = length(MGX_pwy_lst), 
                   ncol = ncol(MGX_pwys) - 1)

rownames(MGX_a_div) = seq(1,length(MGX_pwy_lst))
colnames(MGX_a_div) = colnames(MGX_pwys)[-1]

#populate the matrix
MGX_a_div = t(sapply(seq(1,length(MGX_pwy_lst)), 
                     function(p) filtered_alpha_div(p, data_pwys = MGX_pwys, data_pwy_lst = MGX_pwy_lst)))

rownames(MGX_a_div) = sapply(seq(1,length(MGX_pwy_lst)), 
                             function(p) as.character(MGX_pwy_lst[p]))
nrow(MGX_a_div)

#remove all rows that are all "-1" as that means that the pathway is entirely contributed by "unclassified"
MGX_a_div = MGX_a_div[apply(MGX_a_div, 1, 
                            function(x) sum(x==-1) != ncol(MGX_a_div)),]
nrow(MGX_a_div)
```

- **Now apply the function to metatranscriptomic data**
```
#create matrix
MTX_a_div = matrix(NA, 
                   nrow = length(MTX_pwy_lst),
                   ncol = ncol(MTX_pwys) - 1)
rownames(MTX_a_div) = seq(1, length(MTX_pwy_lst))
colnames(MTX_a_div) = colnames(MTX_pwys)[-1]

#populate matrix
MTX_a_div = t(sapply(seq(1,length(MTX_pwy_lst)), 
                     function(p) filtered_alpha_div(p, data_pwys = MTX_pwys, data_pwy_lst = MTX_pwy_lst)))

rownames(MTX_a_div) = sapply(seq(1,length(MTX_pwy_lst)), 
                             function(p) as.character(MTX_pwy_lst[p]))
nrow(MTX_a_div)

#remove all rows that are all "-1"
MTX_a_div = MTX_a_div[apply(MTX_a_div, 1, 
                            function(x) sum(x==-1) != ncol(MTX_a_div)),]
nrow(MTX_a_div)
```

- **Now we will compute the mean alpha-diversity taking all samples into account where the pathway was detected in at least 20% of the samples**
```
my_presence_threshold = round(0.2 * ncol(MGX_a_div)) #set threshold

#subset the dataframe and compute alpha diversity for the metagenomic data
MGX_a_div_sub = MGX_a_div[rowSums(!MGX_a_div < 0) > my_presence_threshold,]

#average alpha diversity computed over all dataset
summary_MGX_a_div = 0
summary_MGX_a_div = apply(MGX_a_div_sub, 1,
                          function(x) mean(x[x >= 0]))


#subset the dataframe and compute alpha diversity for the metatranscriptomic data
MTX_a_div_sub = MTX_a_div[rowSums(!MTX_a_div < 0) > my_presence_threshold,]

#### average alpha diversity computed over all dataset
summary_MTX_a_div = 0
summary_MTX_a_div = apply(MTX_a_div_sub, 1,
                          function(x) mean(x[x >= 0]))
```

- **Alpha diversity plots**

We will compare the mean alpha-diversity for each pathway on the RNA level (y-axis) and DNA level (x-axis). Each point will represents one pathway.

But first, which pathways are detected on DNA AND RNA level?
```
pwy_detected = intersect(names(summary_MTX_a_div), 
                         names(summary_MGX_a_div))

data_all = data.frame(RNA = summary_MTX_a_div[names(summary_MTX_a_div) %in% pwy_detected], 
                      DNA = summary_MGX_a_div[names(summary_MGX_a_div) %in% pwy_detected])
```

Now, plot..
```
#basic
g = ggplot(data_all, aes(x = DNA, y = RNA)) + 
        geom_point(color="dodgerblue", size = 3) + 
        theme_bw()

#formatting
g = g +  geom_abline(intercept = 0, slope = 1, color = "grey")
g = g + labs(x = "DNA", 
             y = "RNA", 
             title = "Alpha-diversity of pathway stratification",
             size = "Log mean\nRNA/DNA ratio")
g = g + theme(plot.title = element_text(size = 16, face = "bold", hjust = 0.5),
              axis.title.x = element_text(size = 15), 
              axis.title.y = element_text(size = 15))

g

ggsave(plot = g,
       filename = "AlphaDiv_DNA_vs_RNA_simple.pdf",
       width = 5, height = 5)
```

- **Now we want to color the points by the (mean) log RNA/DNA ratio of each pathway**

```
#subset ratio data frame
ratio_pwys_sub = ratio_pwys[rownames(ratio_pwys) %in% pwy_detected, ]
nrow(ratio_pwys_sub)

#Create a new column with the mean DNA/RNA ratio of each pathway.
data_all$mean_ratio = sapply(rownames(data_all),
                             function(x) mean(t(ratio_pwys_sub[which(rownames(ratio_pwys_sub) == x),])))

#log transform ratio
data_all$log_mean_ratio = sapply(data_all$mean_ratio, 
                                 function(x) log(mean(x)))

#add colors to the previous plot
g = ggplot(data_all, aes(x = DNA, y = RNA, color = log_mean_ratio)) + 
        geom_point(size = 3) + 
        theme_bw() + 
        scale_color_gradient(low = "blue", high = "red")

g = g + geom_abline(intercept = 0, slope = 1, color = "grey")
g = g + labs(x = "DNA", y = "RNA", 
             title = "Alpha-diversity of pathway stratification",
             color = "Log mean\nRNA/DNA ratio") 
g = g + theme(plot.title = element_text(size = 16, face = "bold", hjust = 0.5),
              axis.title.x = element_text(size = 15), 
              axis.title.y = element_text(size = 15), 
              legend.position = c(0.2,0.75), 
              legend.background = element_rect(color = "grey"), 
              legend.title = element_text(size = 12), 
              legend.text = element_text(size = 12), 
              legend.text.align = 1)

g

ggsave(plot = g,
       filename = "AlphaDiv_DNA_vs_RNA.pdf", 
       width = 5, height = 5)
```

----

### External links

* [RStudio ggplot2 cheat sheet](https://github.com/rstudio/cheatsheets/blob/main/data-visualization.pdf)