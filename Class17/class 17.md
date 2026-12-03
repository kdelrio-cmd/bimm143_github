# class 17
Khaliany Del Rio

> Q13: Read this file into R and determine the sample size for each
> genotype and their corresponding median expression levels for each of
> these genotypes.

The sample sizes are 108 for A/A, 233 for A/G, and 121 for G/G (462
total). The median ORMDL3 expression levels are 31.25 for A/A, 25.06 for
A/G, and 20.07 for G/G.

``` r
expr <- read.table("https://bioboot.github.io/bggn213_W19/class-material/rs8067378_ENSG00000172057.6.txt")
head(expr)
```

       sample geno      exp
    1 HG00367  A/G 28.96038
    2 NA20768  A/G 20.24449
    3 HG00361  A/A 31.32628
    4 HG00135  A/A 34.11169
    5 NA18870  G/G 18.25141
    6 NA11993  A/A 32.89721

``` r
# Sample size per genotype
table(expr$geno)
```

    A/A A/G G/G 
    108 233 121 

``` r
# Median expression per genotype
tapply(expr$exp, expr$geno, median)
```

         A/A      A/G      G/G 
    31.24847 25.06486 20.07363 

``` r
# Or get full summaries
tapply(expr$exp, expr$geno, summary)
```

    $`A/A`
       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      11.40   27.02   31.25   31.82   35.92   51.52 

    $`A/G`
       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      7.075  20.626  25.065  25.397  30.552  48.034 

    $`G/G`
       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      6.675  16.903  20.074  20.594  24.457  33.956 

> Q14: Generate a boxplot with a box per genotype, what could you infer
> from the relative expression value between A/A and G/G displayed in
> this plot? Does the SNP effect the expression of ORMDL3?

A/A has the highest gene expression (about 31), A/G is in the middle
(about 25), and G/G has the lowest (about 20). The test shows that the
difference between A/A and G/G is significant (p \< 2.2e-16). This means
the SNP rs8067378 affects ORMDL3 expression, and having more G alleles
is linked to lower gene expression.

``` r
boxplot(exp ~ geno, data = expr, notch = TRUE,
        xlab = "Genotype", ylab = "ORMDL3 expression")
```

![](class-17_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
wilcox.test(exp ~ geno, data = subset(expr, geno %in% c("A/A", "G/G")))
```

        Wilcoxon rank sum test with continuity correction

    data:  exp by geno
    W = 11526, p-value < 2.2e-16
    alternative hypothesis: true location shift is not equal to 0
