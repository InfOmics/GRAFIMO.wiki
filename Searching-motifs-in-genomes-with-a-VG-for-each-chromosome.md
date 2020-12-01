In this page we are going to show how to scan a genome variation graph, represented with a VG for each chromosome. Check out also our tutorial in `tutorials` directory.

### Basic usage

For a basic usage of GRAFIMO the user will need a directory containing the VG for all chromosomes (XG and GBWT indexes), a motif in MEME or JASPAR format and a [BED](https://genome.ucsc.edu/FAQ/FAQformat.html#format1) file containing the regions where the motif will be searched.
```
grafimo findmotif -d /path/to/my/xg/and/gbwt/directory -m /path/to/my/motif -b /path/to/my/bed/file
```

By default GRAFIMO will create a directory in the current location called `grafimo_out_MOTIFID_PID`, containing the results. For a further explanation of results see here.

### Defining a custom output directory

To define a custom ouput directory (can be both a new or an already existing directory), the user should use `-o` option
```
grafimo findmotif -d /path/to/my/xg/and/gbwt/directory -m /path/to/my/motif -b /path/to/my/bed/file -o /path/to/my/output/directory
```

### Setting thresholds on statistical significance 

By default GRAFIMO applies a threshold of 1e-4 on the *P*-value of each retrieved potential motif occurrence. The threshold can be changed by using the `-t` option, for example let us set a threshold of 1e-3 on the *P*-values
```
grafimo findmotif -d /path/to/my/xg/and/gbwt/directory -m /path/to/my/motif -b /path/to/my/bed/file -t 1e-3
```

Since GRAFIMO computes also *q*-values, the user can apply a threshold on them by using `--qvalueT` option. This can be used in combination with `-t` to define a threshold different from 1e-4. Let us apply a threshold of 1e-5 on the *q*-values
```
grafimo findmotif -d /path/to/my/xg/and/gbwt/directory -m /path/to/my/motif -b /path/to/my/bed/file --qvalueT -t 1e-5
```

   
