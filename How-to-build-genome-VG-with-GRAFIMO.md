GRAFIMO provides the possibility to build a genome variation graph from the user data. To construct the VG are required a genome reference (in FASTA format) and a VCF file containing the variants, which will be used to enrich the reference sequence.

**GRAFIMO builds the genome variation graph by constructing a VG for each chromosome**. As discussed [here](https://github.com/InfOmics/GRAFIMO/wiki/Single-whole-genome-variation-graph-or-a-VG-for-each-chromosome%3F), this allows a faster and more efficient motif search on the genome variation graph. This building choice is also suggested by VG developers.

For each chromosome GRAFIMO will construct the XG and the GBWT index, which enable a faster and haplotype-aware motif search on VG.

Note that **building the genome VG using 1000 Genomes Project data will take several hours**. Please refer to [VG's wiki](https://github.com/vgteam/vg/wiki/Index-Construction) for the faster construction and indexing methods. 

Before attempting to build the VG **it is very important that the user makes sure that the chromosome names match on the VCF file and on their sequence header in the reference genome FASTA file**. For example, if in the VCF the chromosome 1 is identified as `1`, the header of chromosome 1 sequence on the reference should be `>1` and not `>chr1`.

To build the VG, type
```
grafimo buildvg -l /path/to/reference/genome -v /path/to/my/vcf
```

By default GRAFIMO stores the VGs in the current location, but the user can specify another place, where the VGs will be written, by using `-o` option. Note that the specified directory must already exist
```
grafimo buildvg -l /path/to/reference/genome -v /path/to/my/vcf -o /path/to/another/directory
```

Before building the graph itself, GRAFIMO computes the index of the VCF using Tabix (the output is the indexed VCF or TBI file). If an index is already present, by default GRAFIMO skips the indexing step. It is possible to reindex the VCF in order to have a fresher index, by using `--reindex` option. Let us assume we want to build the VG and reindex the VCF
```
grafimo buildvg -l /path/to/reference/genome -v /path/to/my/vcf --reindex
```


