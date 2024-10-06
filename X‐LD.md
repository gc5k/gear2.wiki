**A novel strategy that partitioned genomic-scale LD into intra- (intra-*c*) and inter-categorical (inter-*c*)components**. 

**X-LD** is a deterministic algorithm and is suitable for small sample sizes (n < 10<sup>4</sup>).

****Citation**:** Xin Huang, et al, Genomic-scale linkage disequilibrium component analysis across species, [eLife, 2023, 12:90636](https://elifesciences.org/articles/90636).
 
***


**Master command** 

* `--xld` master option for X-LD. 

**Common options**

* `--bfile` specify the root of genotype files in plink binary format.

* `--out` specify the root for output files.

* `--threads` thread number (default, 1).

* `--inbred` specify population type as inbreeding.

* `--adj-var` 0 for observed variance, 1 for expected variance 2pq (or 4pq if the population type is specified as inbreeding) (default, 0).
* `--maf` minor allele frequency cutoff (default, 0).

**Examples for X-LD (for small or median sample size, say n < 10<sup>4</sup>)**
```
gear --bfile example --xld --out example
gear --bfile example --xld --adj-var 1 --out example
gear --bfile Arab295Line --xld --maf 0.1 --inbred --out Arab295Line_maf01
gear --bfile Arab295Line --xld --inbred --threads 10 --out Arab295Line
```

**An example for snp-tag (see Arab_snp_tag.txt in example)**
```
gear --xld --bfile ArabLine295 --snp-tag Arab_snp_tag.txt --out ArabLine295

```

**An example for block-wise X-LD (specify a chromosome first)**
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
| psq | Intra-*c* or inter-*c* LD approximate to calculated by PLINK|


It may occur that the rsq (psq) is negative due to sampling variance.

***