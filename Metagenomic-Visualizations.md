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
dir.create("R_Metagenomic_Visualization") # Create a new directory
dir.create("R_Metagenomic_Visualization/Data") # Create a new directory
setwd("R_Metagenomic_Visualization") # Change the current working directory 

OR

setwd("/path_to_your_directory/R_Metagenomic_Visualization")
```

- Download and save the [data](https://github.com/MelanieSch/physalia-workshop/raw/master/data/labs/lab_7_1_metaphlan_merged_MGX_species_relAb.Rdata) which will be used for this tutorial in the `Data` directory. Import this data into R and load packages (install if necessary with `install.packages("pkg name")`). This is the species abundance data (from MetaPhlAn) for the subjects in the HMP cohort. Metadata and species are listed in rows and subjects in columns.

```
load(file="Data/lab_7_1_metaphlan_merged_MGX_species_relAb.Rdata")
library(vegan)
library(ggplot2)
library(grid)
```

- Inspect the data
  * How many subjects are included in this dataset?
  * How many of them are CD, UC and non-IBD?
  * How old are the subjects on average?
  * Which cohorts do they come from?

------
## **PCoAs and Biplots**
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
my_col_diagnosis = c('non-IBD'='darkseagreen3','CD'='orangered2','UC'='orange2')
p = ggplot(pcoa, aes(x=PC1, y=PC2, color=diagnosis)) + geom_point(size=3) + theme_bw()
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
There are too many subjects to assign each one its own color. Therefore, we will only highlight samples from subjects with more than 6 time points. For this we will create a new color variable and add it to the data.frame. We can do this with a `for loop` or `sapply`.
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
p = p + guides(col=guide_legend(ncol=3,title="Subject"),shape=guide_legend(title="Diagnosis"))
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
subject1="H4009"
PointsP1=pcoa[pcoa$individual==subject1,]
PointsP1 = PointsP1[order(as.numeric(as.character(PointsP1$time_point))),]
PointsP1$time_point = factor(PointsP1$time_point,levels=unique(PointsP1$time_point))
p = p + geom_path(data=PointsP1)
p = p + geom_text(data=PointsP1, mapping=aes(x=PC1, y=PC2, label=time_point), size=3,color='black')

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
