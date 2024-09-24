**Application in 295 *Arabidopsis thaliana* inbred lines**

**Visualization (I)：Decompose genomic LD into 5 intra-chromosomal and 10 inter-chromosomal LD components**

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

***

**Atlas (II): High-resolution LD illustration and Norm I&Norm II patterns**

For X-LD or X-LDR findings, we provide a demo <a href="https://github.com/gc5k/gear2/blob/master/examples/Atlas.R" target="_blank"> here </a> for users to acquire the high-resolution LD illustration and Norm I&Norm II patterns of their interested population.

**An example for *Arabidopsis thaliana***

```
# For X-LD
bash XLD.sh Arab295Line 10 0
# For X-LDR
bash XLD.sh Arab295Line 10 1
```

Here Arab295Line for the prefix, 10 for the threads and 0 (1) for the X-LD (X-LDR) alogrithm.

** The output **
<center class="half">
    <img src="https://github.com/huangxin0221/X-LD/blob/main/example.X-LD.png" width="49%" /><img src="https://github.com/huangxin0221/X-LD/blob/main/example.X-LD-Scaled.png" width="49%"/>
</center>