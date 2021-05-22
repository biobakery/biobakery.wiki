# Metagenomic analysis of the Ethiopian cohort

This tutorial will show you how to phylogenetically characterize newly assemble genomes from metagenomes in the context of the Species Genome Bins (SGBs).

_Note:_ Before starting, make sure to have PhyloPhlAn 3.0 [installed](https://github.com/biobakery/PhyloPhlAn/wiki#installation).


#### To do this we use 50 metagenomes of the Ethiopian cohort:
From the 50 Ethiopian metagenomes 369 MAGs were reconstructed 
(with at >50% completeness and <5% contamination, based on checkM)

**Disclaimer: The Ethiopian MAGs were reduced to 181 because of the limited time for the tutorial**

## 1. Download the Ethiopian MAGs setup files 

```
wget https://github.com/biobakery/biobakery/releases/download/1.8/setup.sh
```

## Running the `setup.sh`
```
sh setup.sh
```

## 2. Assign a taxonomic label to each bin

With the following command, we will use the SGB release of January 2019 (MetaRefSGB, *[Pasolli E, et al. Cell 176.3 (2019)](https://www.cell.com/cell/fulltext/S0092-8674(19)30001-7?_returnURL=https%3A%2F%2Flinkinghub.elsevier.com%2Fretrieve%2Fpii%2FS0092867419300017%3Fshowall%3Dtrue)*) to assign to each genome bin its closest SGB.

```
phylophlan_metagenomic \
-i tutorial_ethiopia/ethiopian_mags/ \
-d tutorial_ethiopia \
--how_many 1 --nproc 4 \
--verbose 2>&1 | tee phylophlan_metagenomic.log
```

In this case, for each genome bin, we are interested in only the closest SGB (`-n 1`), which is reported in the output. If the genome bin has a [Mash](http://mash.readthedocs.org/) distance <5% from the reported SGB, we can consider that bin as part of it and assign the SGB's taxonomic label.

### Have a look at the output file
```
less -S tutorial_ethiopia/ethiopian_mags/ethiopian_mags.tsv
```

# 2.2 Heatmaps of the top 21 SGBs found in the Ethiopian metagenomes

This step allows you to visualize the top 21 SGBs found in the Ethiopian metagenomes.

To be able to do this, you need to provide a mapping file that maps each genome bin to the metagenome it was assembled from.
The mapping file should be a tab-separated text file where the genome bins are listed in the first column and the corresponding metagenome in the second column.

For this example, we are providing the mapping file `bin2meta.tsv` present inside the example folder.

```
phylophlan_draw_metagenomic \
-i tutorial_ethiopia/ethiopian_mags/ethiopian_mags.tsv \
--map tutorial_ethiopia/tutorial_ethiopia__mag2meta.tsv \
-f png \
--verbose 2>&1 | tee phylophlan_draw_metagenomic.log

```
This will produce two heatmaps:
1. The first heatmap shows, for each metagenome, the presence/absence profile of the top 21 SGBs found in the Ethiopian cohort
2. The second heatmap shows how many uSGBs, kSGBs, and unassigned bins are present in each metagenome


![PhyloPhlAn 3.0: Example 03: Metagenomic application: presence / absence heatmap](https://github.com/biobakery/biobakery/blob/master/images/ppa3_ex3_1.png)


![PhyloPhlAn 3.0: Example 03: Metagenomic application: counter uSGBs, kSGBs, unassinged heatmap](https://github.com/biobakery/biobakery/blob/master/images/ppa3_ex3_2.png)


# What to do after the SGBs profiling?

The SGBs profiles of the Ethiopian cohort can be further analyzed focusing on some specific known and/or unknown SGBs.

For instance, if we focus on the common gut commensal *Escherichia coli*, we can put into phylogenetic context the 8 Ethiopian bins falling into kSGB 10068, as shown in [4. High-resolution phylogeny of genomes and MAGs of a known species (*E. coli*)](https://github.com/biobakery/biobakery/wiki/PhyloPhlAn-3.0:-Example-04:-E.-coli).

Moreover, if we focus on the most prevalent unknown SGB in the Ethiopian cohort (uSGB 19436), we can further phylogenetically characterize the 13 Ethiopian bins in the context of the reference genomes of the Proteobacteria phylum and the MAGs from *[Pasolli, E et al. Cell (2019)](https://doi.org/10.1016/j.cell.2019.01.001)* belonging to the same uSGB 19436, as shown in [5. Phylogenetically characterization of an unknown SGB from the Proteobacteria phylum](https://github.com/biobakery/biobakery/wiki/PhyloPhlAn-3.0:-Example-05:-Proteobacteria).

## Next Steps:
### Study the 8 Ethiopian MAGs assigned to the common gut commensal Escherichia coli (kSGB 10068) with 42 E. coli reference genomes
### kSGB 10068: Escherichia coli

Retrieve the genomes that phylophlan_metagenomic has assigned to the `E. coli SGB (ID 10068)` and move them into the input bins (`tutorial_ethiopia/ecoli/`) folder. To check which genome bins have been assigned to each SGB:
 
```

for b in $(grep kSGB_10068 tutorial_ethiopia/ethiopian_mags/ethiopian_mags.tsv | cut -f1); do cp tutorial_ethiopia/ethiopian_mags/${b}.fna tutorial_ethiopia/ecoli/; done

```
What does this directory contain? 

```
ls -lthr tutorial_ethiopia/ecoli/

```

Run **PhyloPhlAn** to build a phylogenetic tree and check where the new known Ethiopian _E.coli_ SGBs all within the phylogeny. 

```
phylophlan \
-i tutorial_ethiopia/ecoli/ \
-d tutorial_ethiopia/phylophlan_databases/s__Escherichia_coli \
--diversity low \
--fast \
--force_nucleotides \
-f tutorial_ethiopia/phylophlan_configs/d_aa__i_nt.cfg \
-t a \
--subsample twentyfive \
--trim greedy \
--nproc 4 \
--verbose 2>&1 | tee phylophlan2_ecoli.log

```
Visualize the tree using ggtree (the same way that we did in StrainPhlAn).

```


```

### Study the 10 Ethiopian MAGs assigned to the most prevalent uSGB 19436 to phylogenetically characterize them in the context of all species in the Chlamydiae phylum
### uSGB 19436: Chlamydiae phylum

```

for b in $(grep uSGB_19436 tutorial_ethiopia/ethiopian_mags/ethiopian_mags.tsv | cut -f1); do cp tutorial_ethiopia/ethiopian_mags/${b}.fna tutorial_ethiopia/chlamydiae/; done

```

```

phylophlan \
-i tutorial_ethiopia/chlamydiae/ \
-d tutorial_ethiopia/phylophlan_databases/phylophlan_chlamydiae \
--diversity high \
--fast \
--force_nucleotides \
-f tutorial_ethiopia/phylophlan_configs/d_aa__i_nt.cfg \
-t a \
--subsample twentyfive \
--trim greedy \
--nproc 4 \
--verbose 2>&1 | tee phylophlan2_chlamydiae.log

```

