**A novel strategy that partitioned genomic-scale LD into intra- (intra-*c*) and inter-categorical (inter-*c*)components**. 

**X-LD** is a deterministic algorithm and is suitable for small sample sizes (n < 10<sup>4</sup>).

****Citation**:** Xin Huang, et al, Genomic-scale linkage disequilibrium component analysis across species.  
 
***


**Master command** 

* `--xld` master option for X-LD. 

**Common options for X-LD**

* `--bfile` specify the root of genotype files in plink binary format.

* `--out` specify the root for output files.

* `--threads` thread number (default, 1).

* `--inbred` specify population type as inbreeding.

* `--adj-var` 0 for observed variance, 1 for expected variance 2pq (or 4pq if the population type is specified as inbreeding) (default, 0).
* `--maf` minor allele frequency cutoff (default, 0.01).

**Examples for X-LD (for small or median sample size, say n < 10<sup>4</sup>)**
```
gear --bfile example --xld --out example
gear --bfile example --xld --adj-var 1 --out example
gear --bfile Arab295Line --xld --maf 0.1 --inbred --out Arab295Line_maf01
gear --bfile Arab295Line --xld --inbred --threads 10 --out Arab295Line
```

An example for snp-tag (see Arab_snp_tag.txt in example)
```
gear --xld --bfile ArabLine295 --snp-tag Arab_snp_tag.txt --out ArabLine295

```

An example for block-wise X-LD (specify a chromosome first)
```
gear --xld --bfile Arab295Line --block-num 10 --chr 1 --out Arab_chr1_block_num10
gear --xld --bfile Arab295Line --block-snps 1000 --chr 1 --out Arab_chr1_block_snps1k
gear --xld --bfile Arab295Line --block-kb 250 --chr 1 --out Arab_chr1_block_kb250
```

***

**Output**

In the output example.xld or example.xldr, it contains fields
| Field | Description |
| --- | --- |
| Tagi | Tag i ID |
| SNPi | Number of SNPs on tag i |
| Tagj | Tag j ID |
| SNPj | Number of SNPs on tag j |
| rsq | Intra-*c* or inter-*c* LD |
| sd | Standard deviation for intra-*c* or inter-*c* LD |
| pval | Whether intra- or inter-*c* LD is significantly greater than 0 (to prevent false positives from multiple tests, all p-values are recommended to perform Bonferroni correction)|
| rsq_s | Scaled intra-*c* or inter-*c* LD |
| sd_s | Standard deviation for scaled intra-*c* or inter-*c* LD |
| pval_s | Whether scaled intra- or inter-*c* LD is significantly greater than 0 (to prevent false positives from multiple tests, all p-values are recommended to perform Bonferroni correction)|

It may occur that the scaled rsq (rsq_s) is negative due to sampling variance, then rsq_s = -1, sd_s = -1 pval_s = NA.

***