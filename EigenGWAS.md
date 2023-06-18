**EigenGWAS conducts unsupervised F<sub>st</sub> scan for re-sequencing populations.**
  
**Citation:** Chen, G.B., S.H. Lee, ZX Zhu, B Benyamin, MM Robinson, EigenGWAS: finding loci under selection through genome-wide association studies of eigenvectors in structured populations, [**_Heredity_**, 2016, 117:51-61](https://www.nature.com/articles/hdy201625)

A new scalable implementation for biobank-scale data EigenGWAS is available at [**HERE**](https://github.com/gc5k/proEigenGWAS/archive/refs/heads/master.zip). 

**Citation:** Zhu, TN, et al, proEigenGWAS: A scalable and fast software to detect genomic signatures of natural selection in biobank-scale data

***


**Master option:** `--eigengwas`

**Options for data input & filtering**

* `--bfile` specify the root of genotype files in plink binary format.

* `--extract` extract snp file.

* `--chr` chromosome index.

* `--keep` keep individual file.

* `--inbred` specify population type as inbreeding.

* `--adj-var` 0 for observed variance, 1 for expected variance 2pq (or 4pq if the population type is specified as inbreeding).

* `--maf` maf cutoff.

* `--hwe` hardy-weinberg cutoff.

**Options for EigenGWAS**

* `--evec` eigenvector to estimate (default, 2).

* `--max-it` iteration for EM algorithm (default, evec+2).

* `--threads` thread number (default, 1).

* `--seed` seed for generating random numbers (defalut, 2021).

* `--out` specify the root for output files.

**Examples for EigenGWAS**
```
gear --bfile example --eigengwas --out example
gear --bfile example --eigengwas --evec 5 --out example
gear --bfile Arab295Line --eigengwas  --inbred --out Arab295Line
gear --bfile Arab295Line --eigengwas  --inbred --evec 5 --max-it 10 --out Arab295Line
gear --bfile Arab295Line --eigengwas  --inbred --evec 5 --max-it 10 --threads 5 --out Arab295Line 
```
**Examples for two-step method for EigenGWAS**
```
gear --bfile example --propca --out example
gear --bfile example --eigengwas --read-v example --out example

#if only a subset of snps are used for pca
gear --bfile example --propca --extract snplist.txt --out example
gear --bfile example --eigengwas --read-v example --out example
 
```

**Output under default settings**

In the output **example.evals.txt**, **example.evecs.txt** and **example.projections.txt**, they contain the eigenvalue, eigenvector and the projection of  genotype matrix under eigenvector respectively.

In the output **example.1.egs** for the first eigenvector (the same as **example.2.egs** for the second eigenvector), it contains fields
| Field | Description |
| --- | --- |
| CHR | Chromosome ID |
| SNP | SNP ID |
| POS | Position in morgans or centimorgans |
| BP | Base-pair coordinate |
| A1 | Allele 1 (usually minor) |
| A2 | Allele 1 (usually major) |
| beta | Regression coefficient |
| SE | Standard error of beta estimate |
| T-stat | t-statistic for beta estimate |
| P | original p-value for t-statistic |
| P\|gc | Genomic control correction for original p-value |
| P\|eval | Eigenvalue control correction for original p-value |
| Fst | F<sub>st</sub> between groups |
