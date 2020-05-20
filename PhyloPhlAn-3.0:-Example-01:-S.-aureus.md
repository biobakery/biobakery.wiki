# High-resolution phylogeny of 135 *Staphylococcus aureus* isolate genomes

Go back to the main **[PhyloPhlAn 3.0 Tutorial - Main Page](https://github.com/biobakery/biobakery/wiki/PhyloPhlAn3)**


---


Before starting, make sure to have PhyloPhlAn 3.0 [installed](https://github.com/biobakery/PhyloPhlAn/wiki#installation).

* Make sure PhyloPhlAn 3.0 scripts are executable and available in your command line
* The commands in this tutorial assume that you are inside the tutorial folder `examples/01_saureus`
* All the steps below are reported in the `run_01.sh` script

By following these steps, the user will be able to build a high-resolution phylogeny of 135 *S. aureus* isolate genomes as published in *[Manara, S et al. Genome Medicine (2018)](https://doi.org/10.1186/s13073-018-0593-7)*.


# Step 1. Download the 135 *S. aureus* isolate genomes

Create a directory called `input_isolates` in the PhyloPhlAn 3.0 `examples/01_saureus` directory:

~~~Bash
mkdir -p input_isolates
~~~

The 135 *S. aureus* isolate genomes used in this tutorial can be downloaded by following one of the steps below:

1. Automatic download using the `download_saureus_genomes.sh` script, which is done as shown below:

~~~Bash
for i in $(cut -f4 135_saureus_isolates.tsv | sed 1d); do
    o=`basename $i | cut -f1 -d'.'`
    wget $i -O input_isolates/${o}.fna.gz
done
~~~

3. Manually download the genomes deposited in NCBI, Bioproject: [PRJNA400143](https://www.ncbi.nlm.nih.gov/bioproject/400143), and move the downloaded genomes into the `input_genomes` directory.


# Step 2. Generate the database of UniRef90 core proteins for *S. aureus*

Automatically retrieve the set of core UniRef90 proteins for the *S. aureus* species:

~~~Bash
phylophlan_setup_database -g s__Staphylococcus_aureus \
    -o examples/01_saureus/ \
    --verbose 2>&1 | tee logs/phylophlan_setup_database.log
~~~

During the download, some UniRef90 might fail. PhyloPhlAn 3.0 will automatically try to resolve invalid IDs and re-download them.

**Note**: if there are UniRef90 proteins that were not downloaded, they are reported in `<db_name>/<db_name>_core_proteins_not_mapped.txt`


# Step 3. Build the phylogeny of the 135 *S. aureus* isolate genomes

The phylogenetic tree of the 135 *S. aureus* isolate genomes can be reconstructed with the following command:

~~~Bash
phylophlan \
    -i input_isolates \
    -o output_isolates \
    -d s__Staphylococcus_aureus \
    --trim greedy \
    --not_variant_threshold 0.99 \
    --remove_fragmentary_entries \
    --fragmentary_threshold 0.67 \
    --min_num_entries 135 \
    -t a \
    -f isolates_config.cfg \
    --diversity low \
    --force_nucleotides \
    --nproc 4 \
    --verbose 2>&1 | tee logs/phylophlan__output_isolates.log
~~~

The output phylogeny is `RAxML_bestTree.output_isolates_refined.tre` and can be found inside the `output_isolates` output folder.

**Note 1**: in this example, we use the `--diversity low` option since we are building a phylogenetic tree with genomes belonging to a single bacterial species.

**Note 2**: you can change the `--nproc` param to modify the number of CPUs used by PhyloPhlAn 3.0, as explained in the [User Manual](https://github.com/biobakery/phylophlan/wiki#parallel-computations).
Using 4 CPUs, the process should take approximately 24 hours.

The configuration file is provided in the example folder and can be generated with:

~~~Bash
phylophlan_write_config_file -o isolates_config.cfg \
    -d a \
    --force_nucleotides \
    --db_aa diamond \
    --map_aa diamond \
    --map_dna diamond \
    --msa mafft \
    --trim trimal \
    --tree1 fasttree \
    --tree2 raxml
~~~


# Step 4. Add *S. aureus* reference genomes

If we want to add public available *S. aureus* reference genomes, we can use PhyloPhlAn 3.0 to download them:

~~~Bash
phylophlan_get_reference -g s__Staphylococcus_aureus \
    -o input_references/ \
    -n 1000 \
    --verbose 2>&1 | tee logs/phylophlan_get_reference.log
~~~

We copy the 135 isolate genomes currently inside `input_isolates` into the `input_references` folder that contains the 1,000 reference genomes just downloaded:

~~~Bash
cp -a input_isolates/* input_references/
~~~

and we can now build a phylogenetic tree of 1,135 *S. aureus* genomes:

~~~Bash
phylophlan \
    -i input_references \
    -o output_references \
    -d s__Staphylococcus_aureus \
    -t a -f references_config.cfg \
    --nproc 4 \
    --subsample twentyfivepercent \
    --diversity low \
    --fast \
    2>&1 |tee logs/phylophlan__reference_genomes__s__Staphylococcus_aureus.log
~~~

The output phylogeny is `RAxML_bestTree.output_references_refined.tre` and can be found inside the `output_references` folder.

The configuration file provided as `references_config.cfg` can be generated with:

~~~Bash
phylophlan_write_config_file -o references_config.cfg \
    -d a \
    --db_aa diamond \
    --map_aa diamond \
    --map_dna diamond \
    --msa mafft \
    --trim trimal \
    --tree1 fasttree \
    --tree2 raxml
~~~


# Step 5. Visualize the phylogenetic tree with GraPhlAn

The phylogeny obtined at the [**Step 3**](#step-3-build-the-phylogeny-of-the-135-s-aureus-isolate-genomes) above, can be visualized using any of the common tree editors ([see here for a list](https://en.wikipedia.org/wiki/List_of_phylogenetic_tree_visualization_software)).

For this example, we provide the annotations file (`isolates_annotation.txt` inside the `graphlan` directory) to visualize the phylogenetic tree using [GraPhlAn](https://github.com/biobakery/graphlan).

**Note**: Make sure to have GraphlAn installed in your system, [see here for the installation instructions]().

We first annotate the phylogenetic tree:

~~~Bash
graphlan_annotate.py --annot graphlan/isolates_annotation.txt \
    output_isolates/RAxML_bestTree.input_isolates.tre \
    graphlan/isolates_annotated.xml
~~~

And then generate the output image in png format with a resolution of 300 dpi (other formats available: svg, pdf, ps, eps):

~~~Bash
graphlan.py --dpi 300 \
    graphlan/isolates_annotated.xml \
    graphlan/saureus_isolates.png
~~~


![ppa3_ex1.png](https://github.com/biobakery/biobakery/blob/master/images/ppa3_ex1.png)
