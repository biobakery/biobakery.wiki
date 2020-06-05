**Metagenomic Visualizations with R**
======================================

Table of contents
===================
- [**Set up**](#set-up)
- [**PCoAs and Biplots**](#pcoas-and-biplots)
- [**Scatterplots and alpha diversity**](#scatterplots-and-alpha-diversity)

-------
## **Set up**
- Start from a clean environment, set your working directory and load the data.

```
rm(list=ls()) #clean-up
getwd() #Check where you are
setwd("~/Desktop")
dir.create("R_Metagenomic_Viz") # Create a new directory
dir.create("R_Metagenomic_Viz/Data") # Create a new directory
setwd("R_Metagenomic_Viz") # Change the current working directory 

```
------------
## **PCoAs and Biplots**

- **Download and save the data**

This is the species abundance data (from MetaPhlAn) for the subjects in the HMP cohort. Metadata and species are listed in rows and subjects in columns.

```
download.file("https://github.com/MelanieSch/physalia-workshop/raw/master/data/labs/lab_7_1_metaphlan_merged_MGX_species_relAb.Rdata","Data/MGX_species_relab.Rdata")
load(file="Data/MGX_species_relab.Rdata")
library(vegan)
library(ggplot2)
library(grid)
```

- Inspect the data
  * How many subjects are included in this dataset?
  * How many of them are CD, UC and non-IBD?
  * How old are the subjects on average?
  * Which cohorts do they come from?

- **Prepare the data**
1. Extract the metadata
```
metadata=data.frame(t(data[1:7,]))
metadata$GID = factor(rownames(metadata),levels=unique(rownames(metadata)))
metadata[1:4,] #check the output
```
2. Extract species abundance data
```
species=t(data[8:nrow(data),])
species=apply(species,c(1,2),function(x) as.numeric(as.character(x)))
species[1:4,1:4] # check the output
``` 
- **Ordination: PCoA with Bray-Curtis distance**
```
data.bray=vegdist(species) #Bray-Curtis distance
data.b.pcoa=cmdscale(data.bray,k=(nrow(species)-1),eig=TRUE) #ordination

str(data.b.pcoa)
```
- **Extracting information of the first two PCs**
```
pcoa = data.frame(PC1 = data.b.pcoa$points[,1], PC2 = data.b.pcoa$points[,2])
```
- **Plotting the samples**
```
p = ggplot(pcoa, aes(x=PC1, y=PC2)) + geom_point(size=3) + theme_bw()
p
```
Not very informative, so ..


- **Adding information to the plot**

```
pcoa$individual = metadata$Participant_ID
pcoa$diagnosis = metadata$Diagnosis
pcoa$diagnosis = factor(pcoa$diagnosis, levels= c("CD", "UC", "non-IBD"))
pcoa$cohort = metadata$Cohort
pcoa$time_point = gsub("C","",metadata$Time_point)
head(pcoa) # check the data.frame
```
 
**-> Color by diagnosis**

Which metadata would be the most interesting to plot?
```
p = ggplot(pcoa, aes(x=PC1, y=PC2, color=diagnosis)) + geom_point(size=3) + theme_bw()
p
```
**-> Use your own color scheme**
```
#specify custom colors
my_col_diagnosis = c('non-IBD'='darkseagreen3','CD'='orangered2','UC'='orange2')

#plot
p = ggplot(pcoa, aes(x=PC1, y=PC2, color=diagnosis)) + geom_point(size=3) + theme_bw()

#add custom colors
p = p + scale_colour_manual(values=my_col_diagnosis) 
p = p + guides(col=guide_legend(title="Diagnosis"))
p
```

----
**_Exercise_**
- How will you display diagnosis as shapes
- How can you choose what shapes to use?
----

**-> Highlight inter-individual variation: Color by subject**

How many subjects are there and how many time points per subject?
```
length(pcoa$individual)
occurrence = table(pcoa$individual)
print(occurrence)
```
There are too many subjects to assign each one its own color. Therefore, we will only highlight samples from subjects with more than 10 time points. For this we will create a new color variable and add it to the data.frame. We can do this with a `for loop` or `sapply`.
```
longitudinal_colour=NA # set up the variable

# loop through each entry in the pcoa data.frame
for(i in 1:length(pcoa$individual)){
  # if the individual has less than 10 time points, assign the variable the value "Short"
  if(occurrence[pcoa$individual[i]]<10){
    longitudinal_colour[i]="Short"
  }
  else{
    # Otherwise use the participant ID
    longitudinal_colour[i]=as.character(pcoa$individual[i])
  }
}
```
Check the output
```
table(longitudinal_colour)
length(table(longitudinal_colour))
```


----
**_Exercise_**
- Use `sapply` to create the same color variable.  Check that the resulting variable is identical to the one we just created with the `for loop`.
----

Add the color variable as a new column to the data.frame and use this to color points. 
```
#Adding subject annotation to data.frame
pcoa$longitudinal_colour = longitudinal_colour

pcoa$longitudinal_colour = factor(pcoa$longitudinal_colour)

#plotting
p = ggplot(pcoa, aes(x=PC1, y=PC2, color=longitudinal_colour)) + geom_point(aes(shape=diagnosis),size=3) + theme_bw()

#custom colors
my_col_individual= c("H4008"="firebrick","H4009"="cadetblue","C3013"="darkslategray","C3017"="sandybrown","C3011"="coral3","P6009"="cornflowerblue","Short"="grey80")
p = p + scale_color_manual(values=my_col_individual)

#legend
p = p + guides(col=guide_legend(ncol=3,title="Subject"),shape=guide_legend(title="Diagnosis"))

#title/misc
p = p + ggtitle("PCoA with Bray-Curtis at species level") + theme(axis.title.x=element_blank(),axis.title.y=element_blank(),plot.title = element_text(size = 15, hjust=0.5, face = "bold"))

#saving the plot
p = p + geom_hline(yintercept=0,linetype="dashed", colour="grey") + geom_vline(xintercept=0,linetype="dashed", colour="grey")
pdf(file="Biplot_part1.pdf", colormodel="rgb", width=10, height=7)
p
dev.off()
```

**-> Adding time course information for some subjects**

Next we will connect all samples from a particular subject and add time point numbers to the plot.
```
#choose a subject
subject1="H4009"

#pull out info for that subject and order
PointsP1=pcoa[pcoa$individual==subject1,]
PointsP1 = PointsP1[order(as.numeric(as.character(PointsP1$time_point))),]
PointsP1$time_point = factor(PointsP1$time_point,levels=unique(PointsP1$time_point))

#add path to plot
p = p + geom_path(data=PointsP1)
p = p + geom_text(data=PointsP1, mapping=aes(x=PC1, y=PC2, label=time_point), size=3, color='black')

#Saving plot
pdf(file="Biplot_part2.pdf", colormodel="rgb", width=10,height=7)
p
dev.off()
```

**->Biplots: Add species information to the PCoA**

Now we want to turn this into a biplot and indicate which species are driving the variation in the taxonomic composition by using the Weighted Averages Scores for Species: `wascores()`
```
?wascores
data.wa=data.frame(wascores(data.b.pcoa$points[,1:2],species))
head(data.wa)
```

There are too many species to add all of them to the plot. Only add the species furthest away from the origin to the plot. 
```
data.wa.sub = data.wa[which(abs(data.wa$X1)>0.2 | abs(data.wa$X2)>0.2),]
```

Plotting
```
#We will use the plot we created previously but without the time course info
p = ggplot(pcoa, aes(x=PC1, y=PC2, color=longitudinal_colour)) + geom_point(aes(shape=diagnosis),size=3) + theme_bw()
my_col_individual= c("H4008"="firebrick","H4009"="cadetblue","C3013"="darkslategray","C3017"="sandybrown","C3011"="coral3","P6009"="cornflowerblue","Short"="grey80")
p = p + scale_color_manual(values=my_col_individual)
p = p + guides(col=guide_legend(ncol=3,title="Subject"),shape=guide_legend(title="Diagnosis"))
p = p + ggtitle("PCoA with Bray-Curtis at species level") + theme(axis.title.x=element_blank(),axis.title.y=element_blank(),plot.title = element_text(size = 15, hjust=0.5, face = "bold"))
p = p + geom_hline(yintercept=0,linetype="dashed", colour="grey") + geom_vline(xintercept=0,linetype="dashed", colour="grey")

p_biplot = p
p_biplot = p_biplot + coord_fixed() + geom_text(data=data.wa.sub, aes(x = X1, y = X2, label = rownames(data.wa.sub)), colour="black", size = 3)
p_biplot


#Adding specific species
list=c("s__Collinsella_intestinalis",                     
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


#Subsetting
data.wa.sub = data.wa[list,]

#Formatting the species names
rownames(data.wa.sub)=gsub("_"," ",gsub("s__","",list))

#Plotting again
p_biplot = p
p_biplot = p_biplot + coord_fixed() + geom_text(data=data.wa.sub, aes(x = X1, y = X2, label = rownames(data.wa.sub)), colour="black", size = 3)

#Saving plot
pdf(file="Biplot_part3.pdf", colormodel="rgb", width=10,height=7)
p_biplot
dev.off()
```

------
## **Scatterplots and alpha diversity**

We will use a subset of the MetaCyc metabolic pathways (based on HUMAnN2) from the 78 samples that were part of the HMP2 pilot study and compare DNA versus RNA alpha diversity (Gini-Simpson index) of MetaCyc metabolic pathways. We will only consider pathways that were detected in both data types.

- **Set up**

Start from a clean environment, download and load the data
```
rm(list=ls()) #clean-up (again)
download.file("https://github.com/MelanieSch/physalia-workshop/raw/master/data/labs/lab_7_MGX_pwys.Rdata", "Data/MGX_pwys.Rdata")
download.file("https://github.com/MelanieSch/physalia-workshop/raw/master/data/labs/lab_7_MTX_pwys.Rdata", "Data/MTX_pwys.Rdata")
download.file("https://github.com/MelanieSch/physalia-workshop/raw/master/data/labs/lab_7_ratio_pwys.Rdata", "Data/ratio_pwys.Rdata")

# MTX_pwys
load(file="Data/MTX_pwys.Rdata")
# MGX_pwys
load(file="Data/MGX_pwys.Rdata")
# DNA/RNA ratio of pathways
load(file="Data/ratio_pwys.Rdata")
```

- **Create a list of all pathways that were detected in the metagenomic and metatranscriptomic data**
```
#Metagenomic
MGX_pwy_lst_all = unique(gsub("\\|.*", "", MGX_pwys$Pathway)) #just the pathway names
MGX_pwy_lst = MGX_pwy_lst_all[intersect(grep("UNMAPPED", MGX_pwy_lst_all, invert=T), grep("UNINTEGRATED", MGX_pwy_lst_all, invert=T))] #pathways that are not tagged unmapped or unintegrated
length(MGX_pwy_lst)

#Metatranscriptomic
MTX_pwy_lst_all = unique(gsub("\\|.*", "", MTX_pwys$Pathway))
MTX_pwy_lst = MTX_pwy_lst_all[intersect(grep("UNMAPPED", MTX_pwy_lst_all, invert=T), grep("UNINTEGRATED", MTX_pwy_lst_all, invert=T))]
length(MTX_pwy_lst)
```

- **Compute alpha diversity for each pathway in each sample**

We will define a function that we can apply to the metagenomic and metatranscriptomic data
```
filtered_alpha_div <- function(p=1, data_pwys = MGX_pwys, data_pwy_lst = MGX_pwy_lst){
  #p=1
  #print(MGX_pwy_lst[p])

  ### extract the stratified output for this pathway
  ### take care of special characters in the pathway names
  data_stratified = data_pwys[grep(gsub("\\-","\\.",gsub("\\+", "\\.", gsub("\\[","\\.",gsub("\\]","\\.",gsub("\\(","\\.", gsub("\\)","\\.",data_pwy_lst[p])))))), data_pwys$Pathway),]
  #data_stratified[,1:3]

  # save the pathway name
  pwy_name = as.character(data_stratified[1,1])

  ### extract the stratified output for this pathway
  rownames(data_stratified) = data_stratified[,1]
  data_stratified = data_stratified[-1,-1]

  ### The contribution by unclassified organisms is not considered for the alpha-diversity measurements. Exclude "unclassified".
  data_stratified = data_stratified[grep("unclassified", rownames(data_stratified), invert=T),] 

  ### Compute alpha diversity

  # Are there other species contributing to this pathway (besides "unclassified")?
  if(nrow(data_stratified)>0){
    ### convert to relative abundances within this pathway
    data_stratified_rel= apply(data_stratified, 2, function(x) x/sum(x))
    data_stratified_rel[is.na(data_stratified_rel)]=0

    # if the pwy is contributed by one species: was the pwy present (>0) or not?
    if(nrow(data_stratified)==1){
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
MGX_a_div=matrix(NA, nrow=length(MGX_pwy_lst) ,ncol=ncol(MGX_pwys)-1)    #Why -1? The first column contains the pwy names.    
rownames(MGX_a_div)=seq(1,length(MGX_pwy_lst))
colnames(MGX_a_div)=colnames(MGX_pwys)[-1]

#populate the matrix
MGX_a_div = t(sapply(seq(1,length(MGX_pwy_lst)), function(p) filtered_alpha_div(p, data_pwys = MGX_pwys, data_pwy_lst = MGX_pwy_lst)))
rownames(MGX_a_div)= sapply(seq(1,length(MGX_pwy_lst)), function(p) as.character(MGX_pwy_lst[p]))
nrow(MGX_a_div)

#remove all rows that are all "-1" as that means that the pathway is entirely contributed by "unclassified"
MGX_a_div = MGX_a_div[apply(MGX_a_div, 1, function(x) sum(x==-1)!=ncol(MGX_a_div)),]
nrow(MGX_a_div)
```

- **Now apply the function to metatranscriptomic data**
```
#create matrix
MTX_a_div=matrix(NA, nrow=length(MTX_pwy_lst) ,ncol=ncol(MTX_pwys)-1)
rownames(MTX_a_div)=seq(1,length(MTX_pwy_lst))
colnames(MTX_a_div)=colnames(MTX_pwys)[-1]

#populate matrix
MTX_a_div = t(sapply(seq(1,length(MTX_pwy_lst)), function(p) filtered_alpha_div(p, data_pwys = MTX_pwys, data_pwy_lst = MTX_pwy_lst)))
rownames(MTX_a_div)= sapply(seq(1,length(MTX_pwy_lst)), function(p) as.character(MTX_pwy_lst[p]))
nrow(MTX_a_div)

#remove all rows that are all "-1"
MTX_a_div = MTX_a_div[apply(MTX_a_div, 1, function(x) sum(x==-1)!=ncol(MTX_a_div)),]
nrow(MTX_a_div)
```

- **Now we will compute the mean alpha-diversity taking all samples into account where the pathway was detected in at least 20% of the samples**
```
my_presence_threshold = round(0.2 * ncol(MGX_a_div)) #set threshold

#subset the dataframe and compute alpha diversity for the metagenomic data
MGX_a_div_sub = MGX_a_div[rowSums(!MGX_a_div < 0) > my_presence_threshold,]

#average alpha diversity computed over all dataset
summary_MGX_a_div = 0
summary_MGX_a_div = apply(MGX_a_div_sub, 1, function(x) mean(x[x>=0]))


#subset the dataframe and compute alpha diversity for the metatranscriptomic data
MTX_a_div_sub = MTX_a_div[rowSums(!MTX_a_div < 0) > my_presence_threshold,]

#### average alpha diversity computed over all dataset
summary_MTX_a_div = 0
summary_MTX_a_div = apply(MTX_a_div_sub, 1, function(x) mean(x[x>=0]))
```

- **Alpha diversity plots**

We will compare the mean alpha-diversity for each pathway on the RNA level (y-axis) and DNA level (x-axis). Each point will represents one pathway.

But first, which pathways are detected on DNA AND RNA level?
```
pwy_detected = intersect(names(summary_MTX_a_div), names(summary_MGX_a_div))

data_all = data.frame(RNA = summary_MTX_a_div[names(summary_MTX_a_div) %in% pwy_detected], DNA = summary_MGX_a_div[names(summary_MGX_a_div) %in% pwy_detected])
```

Now, plot..
```
#basic
g = ggplot(data_all, aes(y=RNA, x=DNA)) + geom_point(colour="dodgerblue", size=3) + theme_bw()

#formatting
g = g +  geom_abline(intercept=0, slope=1, colour="grey")
g = g + xlab("DNA\n") + ylab("\nRNA") + ggtitle("Alpha-diversity of pathway stratification") 
g = g + theme(plot.title = element_text(size = 16, face = "bold", hjust=0.5),axis.title.x = element_text(size = 15), axis.title.y = element_text(size = 15))
g = g + guides(size=guide_legend(title="Log mean\nRNA/DNA ratio"), colour=F) 
g

#save plot
pdf(file="AlphaDiv_DNA_vs_RNA_simple.pdf", width=5, height=5)
g
dev.off()
```

- **Now we want to colour the points by the (mean) log RNA/DNA ratio of each pathway**

```
#subset ratio data frame
ratio_pwys_sub = ratio_pwys[rownames(ratio_pwys) %in% pwy_detected, ]
nrow(ratio_pwys_sub)

#Create a new column with the mean DNA/RNA ratio of each pathway.
data_all$mean_ratio = sapply(rownames(data_all), function(x) mean(t(ratio_pwys_sub[which(rownames(ratio_pwys_sub) == x),])))

#log transform ratio
data_all$log_mean_ratio = sapply(data_all$mean_ratio, function(x) log(mean(x)))

#add colors to the previous plot
g = ggplot(data_all, aes(y=RNA, x=DNA, colour=log_mean_ratio)) + geom_point(size=3) + theme_bw()
g = g + scale_colour_gradient(low="blue",high="red")

g = g +  geom_abline(intercept=0, slope=1, colour="grey")
g = g + xlab("DNA\n") + ylab("\nRNA") + ggtitle("Alpha-diversity of pathway stratification") 
g = g + theme(plot.title = element_text(size = 16, face = "bold", hjust=0.5),axis.title.x = element_text(size = 15), axis.title.y = element_text(size = 15), legend.position=c(0.2,0.75), legend.background=element_rect(colour="grey"), legend.title=element_text(size=12), legend.text=element_text(size=12), legend.text.align=1)
g = g + guides(colour=guide_legend(title="Log mean\nRNA/DNA ratio")) 
g

#save plot
pdf(file="AlphaDiv_DNA_vs_RNA.pdf", width=5, height=5)
g
dev.off()
```





