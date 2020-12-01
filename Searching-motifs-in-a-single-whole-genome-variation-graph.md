Here will be presented hoe to use GRAFIMO to scan a whole genome variation graph for the occurrences of a given motif. Will also be presented some common use cases.

### Basic usage
For a basic usage the user will need a whole genome variation graph (XG and GBWT indexes),  motif in [MEME or JASPAR format](https://github.com/InfOmics/GRAFIMO/wiki/Which-file-format-for-motifs%3F) and a [BED](https://genome.ucsc.edu/FAQ/FAQformat.html#format1) file containing the regions where the motif will be searched. 

Note that the XG index and GBWT index for the whole genome VG to scan has to be in same location.
```
grafimo findmotif -g /path/to/my/whole/genome/variation/graph -m /path/to/my/motif -b /path/to/my/bed/file
```
By default GRAFIMO will create a directory in the current location called `grafimo_out_MOTIFID_PID`, containing the results. For a further explanation of results see here.

Note that **this approach can be used also if the user is interested in scanning a single graph (e.g. chr1 VG)**.

### Using background distributions

For each potential motif occurrence GRAFIMO computes a log-likelihood score, a *P*-value and a *q*-value, which are weighted by a background. By default, GRAFIMO assumes a uniform background distribution for nucleotides. The user can specify a different background distribution in a text file and give it to GRAFIMO using `-k` option. An example of background file is
```
A	0.2951
C	0.2047
T	0.2955
G	0.2048
```

Assume that our background distribution has been written in a file named `bg_nt`, then we call GRAFIMO with
```
grafimo findmotif -g /path/to/my/whole/genome/variation/graph -m /path/to/my/motif -b /path/to/my/bed/file -k path/to/bg_nt
```

### Setting thresholds on statistical significance 

By default GRAFIMO applies a threshold of 1e-4 on the *P*-value of each retrieved potential motif occurrence. The threshold can be changed by using the `-t` option, for example let us set a threshold of 1e-3 on the *P*-values
```
grafimo findmotif -g /path/to/my/whole/genome/variation/graph -m /path/to/my/motif -b /path/to/my/bed/file -t 1e-3
```

Since GRAFIMO computes also *q*-values, the user can apply a threshold on them by using `--qvalueT` option. This can be used in combination with `-t` to define a threshold different from 1e-4. Let us apply a threshold of 1e-5 on the *q*-values
```
grafimo findmotif -g /path/to/my/whole/genome/variation/graph -m /path/to/my/motif -b /path/to/my/bed/file --qvalueT -t 1e-5
```

### Exploring all possible recombinants

GRAFIMO by default reports only those potential motif occurrences which are found in at least one of the haplotypes used to build the VG. It is also possible to explore all the possible recombinants and include in the final report also those potential motif occurrences which are never observed in the sequence of the considered haplotypes. This can be done using the `--recomb` option
```
grafimo findmotif -g /path/to/my/whole/genome/variation/graph -m /path/to/my/motif -b /path/to/my/bed/file --recomb
```

### Limit the motif search to certain chromosomes

It is possible to limit GRAFIMO search for potential motif occurrences to only certain chromosomes using the `-c` option. Let us assume we are interested only in what is happening on chr2, chr10 and chrX
```
grafimo findmotif -g /path/to/my/whole/genome/variation/graph -m /path/to/my/motif -b /path/to/my/bed/file -c 2 10 X
```

Note that **this assumes that in the VG to scan are available the specified chromosomes**.

### GRAFIMO output options

To define a custom ouput directory (can be both a new or an already existing directory), the user should use `-o` option
```
grafimo findmotif -g /path/to/my/whole/genome/variation/graph -m /path/to/my/motif -b /path/to/my/bed/file -o /path/to/my/output/directory
```

The user can also choose to visualize GRAFIMO results on the terminal by using `-f` option (no report will be stored on disk)
```
grafimo findmotif -g /path/to/my/whole/genome/variation/graph -m /path/to/my/motif -b /path/to/my/bed/file -f
```

GRAFIMO offers also the possibility to explore the graph structure for a user defined number of regions (the top n regions starting from the one containing the potential binding site with most significant *P*-value). The images of the region graphs will be stored in the results directory. Let us assume we are interested in visualizing the structure of the best 10 regions 
```
grafimo findmotif -g /path/to/my/whole/genome/variation/graph -m /path/to/my/motif -b /path/to/my/bed/file --top-graphs 10
```

### Using a user defined number of cores

When scanning a whole genome variation graph by default GRAFIMO will use only one single core. As discussed [here](https://github.com/InfOmics/GRAFIMO/wiki/Single-whole-genome-variation-graph-or-a-VG-for-each-chromosome%3F), the user can use a larger number of cores to use, but he/she has to take into account that each thread will load a copy of the graph in memory. Let us assume we want to scan a whole genome graph with GRAFIMO using 4 cores
```
grafimo findmotif -g /path/to/my/whole/genome/variation/graph -m /path/to/my/motif -b /path/to/my/bed/file --cores 4
```
 