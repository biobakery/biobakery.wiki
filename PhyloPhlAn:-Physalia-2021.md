# Metagenomic analysis of the Ethiopian cohort

This tutorial will show you how to phylogenetically characterize newly assemble genomes from metagenomes in the context of the SGBs. 


**Note:** The commands in this tutorial assume that you are inside the tutorial folder `examples/03_metagenomic`. All the steps below are reported in `setup.sh` script.


#### To do this we use 50 metagenomes of the Ethiopian cohort:
From the 50 Ethiopian metagenomes 369 MAGs were reconstructed 
(with at >50% completeness and <5% contamination, based on checkM)

## Download the Ethiopian MAGs setup file
```
wget https://github.com/biobakery/biobakery/releases/download/1.8/setup.sh
```

## Running the `setup.sh`
```
sh setup.sh
```

## PhyloPhlAn metagenomic assigns SGB to MAG
```
phylophlan_metagenomic  \
-i tutorial_ethiopia/ethiopian_mags/                \
-d tutorial_ethiopia              \
--how_many 1 --nproc 4            \
--verbose 2>&1 | tee phylophlan_metagenomic.log
```

## Have a look at the output file
```
less -S tutorial_ethiopia/ethiopian_mags/ethiopian_mags.tsv
```

## Draw the SGBs presence/absence heatmaps
```
phylophlan_draw_metagenomic  \
-i tutorial_ethiopia/ethiopian_mags/ethiopian_mags.tsv                       \
--map tutorial_ethiopia/tutorial_ethiopia__mag2meta.tsv       \
-f png                                      \
--verbose 2>&1 | tee phylophlan_draw_metagenomic.log

```
## Next Steps:
### Study the 8 Ethiopian MAGs assigned to the common gut commensal Escherichia coli (kSGB 10068) with 42 E. coli reference genomes
### kSGB 10068: Escherichia coli

```
phylophlan   \
-i tutorial_ethiopia/ecoli/               \
-d tutorial_ethiopia/phylophlan_databases/s__Escherichia_coli  \
--diversity low         \
--fast                  \
--force_nucleotides     \
-f tutorial_ethiopia/phylophlan_configs/d_aa__i_nt.cfg       \
-t a                    \
--subsample twentyfive  \
--trim greedy           \
--nproc 4               \
--verbose 2>&1 | tee phylophlan2_ecoli.log

```

### Study the 10 Ethiopian MAGs assigned to the most prevalent uSGB 19436 to phylogenetically characterize them in the context of all species in the Chlamydiae phylum
### uSGB 19436: Chlamydiae phylum

```
phylophlan     \
-i tutorial_ethiopia/chlamydiae/            \
-d tutorial_ethiopia/phylophlan_databases/phylophlan_chlamydiae  \
--diversity high          \
--fast                    \
--force_nucleotides       \
-f tutorial_ethiopia/phylophlan_configs/d_aa__i_nt.cfg         \
-t a                      \
--subsample twentyfive    \
--trim greedy             \
--nproc 4                 \
--verbose 2>&1 | tee phylophlan2_chlamydiae.log

```

