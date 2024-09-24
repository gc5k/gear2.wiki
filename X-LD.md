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
gear --bfile example --xld --xld-alg 0 --out example
gear --bfile example --xld --xld-alg 0 --adj-var 1 --out example
gear --bfile Arab295Line --xld --xld-alg 0 --maf 0.1 --inbred --out Arab295Line_maf01
gear --bfile Arab295Line --xld --xld-alg 0 --inbred --threads 10 --out Arab295Line
```

An example for snp-tag (see Arab_snp_tag.txt in example)
```
gear --xld --bfile ArabLine295 --snp-tag Arab_snp_tag.txt --out ArabLine295

```

An example for block-wise X-LD (specify a chromosome first)
```
gear --xld --bfile Arab295Line --xld-alg 0 --block-num 10 --chr 1 --out Arab_chr1_block_num10
gear --xld --bfile Arab295Line --xld-alg 0 --block-snps 1000 --chr 1 --out Arab_chr1_block_snps1k
gear --xld --bfile Arab295Line --xld-alg 0 --block-kb 250 --chr 1 --out Arab_chr1_block_kb250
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
**Application in 295 *Arabidopsis thaliana* inbred lines**

**Scenario 1：Decompose genomic LD into 5 intra-chromosomal and 10 inter-chromosomal LD components**

```
# X-LD
gear --bfile Arab295Line --xld --xld-alg 0 --out Arab295Line
# X-LDR
gear --bfile Arab295Line --xld --xld-alg 1 --iter 200 --out Arab295Line
```
For X-LD or X-LDR findings, we provide a R function <a href="https://github.com/gc5k/gear2/blob/master/Visualization.R" target="_blank"> here </a> for users to visualization results. 

```
## Usage
# This is an R or R studio
# 1. First, make sure the following R package is installed.
install.packages("ggplot2")
# 2. Then, download the source codes of R function X_LD_Visualization.
# 3. Source the R function file.
soucrce("/**PATH**/Visualization.R")
# 4. Options
# input: X-LD or X-LDR results (example.xld/example.xldr).
# output: the output prefix along with the path where the results will be stored.
# significant: defalut FALSE (if TRUE, significance will be added to the graph. * and ** refer to statistically significant and extremely significant LD compared to 0).
# 5. Examples
X_LD_Visualization(input = "/**PATH**/example.xld",output = "/**PATH**/example",significant=FALSE)
X_LD_Visualization(input = "/**PATH**/example.xldr",output = "/**PATH**/example",significant=TRUE)
# 6. Output (two pdf files example.pdf and example.Scaled.pdf will generated)
```
<center class="half">
    <img src="https://github.com/huangxin0221/X-LD/blob/main/example.X-LD.png" width="49%" /><img src="https://github.com/huangxin0221/X-LD/blob/main/example.X-LD-Scaled.png" width="49%"/>
</center>

