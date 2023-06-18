# Data management options

### choose chromosomes
~~~
gear --bfile Arab295Line --chr 1 --freq --out a 
gear --bfile Arab295Line --chr 1 2 --freq --out a 
~~~~~~~

### select snps for analysis
~~~~
gear --bfile Arab295Line --extract snp.list --freq --out a
gear --bfile Arab295Line --extract snp.list --make-bed --out a
~~~~~

### assign tags for snps in Arab_snp_tag.txt
~~~~
gear --bfile Arab295Line --snp-tag Arab_snp_tag.txt --freq --out a 
~~~~

### force reference alleles
~~~~
gear --bfile Arab295Line --force-ref-allele Arab_ref_allele.txt --freq --out a 
~~~~

### only keep individuals in Arab_keep.txt for analysis
~~~~~~
gear --bfile Arab295Line --keep Arab_keep.txt --freq --out a
~~~~~~
