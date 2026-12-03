# Class 07: Machine Learning 1
Khaliany Del Rio

## Background

Today we will explore some core machine leanring methods that are very
popular in bioinformatics. These include **clustering** and
**dimesionallity reduction**

## K-means

The main function in “base R” for K-means clustering is called `kmean()`

Before we go too deep lets make up some “simple” data that we can
cluster and know if we are getting good results or not.

`rnorm()` function:

``` r
rnorm(10)
```

     [1]  0.71488219  1.75643759  0.62066777  0.90415840 -0.09670954  0.16843528
     [7] -0.60554193  1.94101978  0.70798750  0.88375429

``` r
hist(rnorm(100000))
```

![](class-07-Lab_files/figure-commonmark/unnamed-chunk-2-1.png)

Give me 30 points centered at -3 and a second set with a mean of +3

``` r
tmp <- c( rnorm(30,mean=-3), rnorm(30,mean=+3))

x <-cbind(x=tmp, y=rev(tmp))
x
```

                  x         y
     [1,] -2.222573  3.310785
     [2,] -1.818214  2.196606
     [3,] -2.994857  3.730527
     [4,] -2.026339  2.442559
     [5,] -4.254200  2.001217
     [6,] -2.247193  2.123326
     [7,] -1.419002  3.141332
     [8,] -5.747240  3.741499
     [9,] -2.524922  2.849742
    [10,] -1.815255  3.267999
    [11,] -2.452212  3.196655
    [12,] -1.612121  3.813136
    [13,] -3.342487  2.700829
    [14,] -3.537238  3.016254
    [15,] -2.060009  4.201038
    [16,] -2.858015  4.781555
    [17,] -3.430386  2.972257
    [18,] -1.634192  2.219726
    [19,] -3.556796  3.269951
    [20,] -2.282414  4.177433
    [21,] -3.023715  2.238949
    [22,] -2.954853  3.420360
    [23,] -2.808356  3.388896
    [24,] -2.739766  2.009923
    [25,] -3.770137  3.757350
    [26,] -2.770968  3.351047
    [27,] -2.151333  2.512263
    [28,] -3.374868  1.249471
    [29,] -3.191925  2.646877
    [30,] -1.862837  2.157698
    [31,]  2.157698 -1.862837
    [32,]  2.646877 -3.191925
    [33,]  1.249471 -3.374868
    [34,]  2.512263 -2.151333
    [35,]  3.351047 -2.770968
    [36,]  3.757350 -3.770137
    [37,]  2.009923 -2.739766
    [38,]  3.388896 -2.808356
    [39,]  3.420360 -2.954853
    [40,]  2.238949 -3.023715
    [41,]  4.177433 -2.282414
    [42,]  3.269951 -3.556796
    [43,]  2.219726 -1.634192
    [44,]  2.972257 -3.430386
    [45,]  4.781555 -2.858015
    [46,]  4.201038 -2.060009
    [47,]  3.016254 -3.537238
    [48,]  2.700829 -3.342487
    [49,]  3.813136 -1.612121
    [50,]  3.196655 -2.452212
    [51,]  3.267999 -1.815255
    [52,]  2.849742 -2.524922
    [53,]  3.741499 -5.747240
    [54,]  3.141332 -1.419002
    [55,]  2.123326 -2.247193
    [56,]  2.001217 -4.254200
    [57,]  2.442559 -2.026339
    [58,]  3.730527 -2.994857
    [59,]  2.196606 -1.818214
    [60,]  3.310785 -2.222573

``` r
plot(x)
```

![](class-07-Lab_files/figure-commonmark/unnamed-chunk-4-1.png)

Now try `kmeans()` on this input data `x`

``` r
k <- kmeans(x, centers =2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1  2.996242 -2.749481
    2 -2.749481  2.996242

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 42.44894 42.44894
     (between_SS / total_SS =  92.1 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

To get to the results we can use `k$size` etc. to acess each componet
result:

> Q. how many points are in each cluster?

``` r
k$size
```

    [1] 30 30

> Q. What “componet” of your results object details cluster membership?

``` r
k$cluster
```

     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

> Q. What “componet” of your results object details cluster ceneters?

``` r
k$centers
```

              x         y
    1  2.996242 -2.749481
    2 -2.749481  2.996242

> Q. Make a results figure of our data with points colored by cluster
> along with cluster centers?

``` r
plot(x, col= c("lightblue", "grey"))
```

![](class-07-Lab_files/figure-commonmark/unnamed-chunk-9-1.png)

``` r
plot(x,col=k$cluster)
points(k$centers, col= "brown", pch=15)
```

![](class-07-Lab_files/figure-commonmark/unnamed-chunk-10-1.png)

> Q. Run kmeans again and cluster into 4 clusters producing a results
> figure with points colored by cluster and showing the cluster centers?

``` r
k2<- kmeans(x, centers =4)
plot(x, col=k2$cluster)
points(k2$centers, col= "purple", pch= 15)
```

![](class-07-Lab_files/figure-commonmark/unnamed-chunk-11-1.png)

> **N.B.** You need to tell K-means the number of clusters (i.e. set
> `centers=2`)!!

One approach is to try different values for `centers` and then pick the
best one:

``` r
ans <- NULL

for(i in 1:10) {
  #cat(i, "\n")
  km <- kmeans (x, centers = i)
  ans <-c(ans, k$tot.withinss)
}
```

``` r
plot(ans, type="o",
     xlab="Number of clusters", 
     ylab="Total sum of Squares Distance")
```

![](class-07-Lab_files/figure-commonmark/unnamed-chunk-13-1.png)

## Hierarchical Clustering

The main function in “base” R for Hierarchical Clustering is called
`hclust()`

This function does not take your “raw” data for clustering. You must
first build a “distance matrix” from your data and pass this as input
for `hclust()`

``` r
d <- dist(x)
hc <- hclust(d)
hc
```

    Call:
    hclust(d = d)

    Cluster method   : complete 
    Distance         : euclidean 
    Number of objects: 60 

``` r
plot(hc)
abline(h=8, col="hotpink")
```

![](class-07-Lab_files/figure-commonmark/unnamed-chunk-15-1.png)

once we have our `hclust` object (our “tree” or “cluster dendrogram”) we
can “cut” the tree to reveal the clustering pattern:

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

You can use either `h=` or `k=` arguments to `cutree()`

``` r
cutree(hc, k=4)
```

     [1] 1 1 1 1 2 1 1 2 1 1 1 1 1 1 1 1 1 1 1 1 2 1 1 2 1 1 1 2 1 1 3 3 4 3 3 3 4 3
    [39] 3 4 3 3 3 3 3 3 3 3 3 3 3 3 4 3 3 4 3 3 3 3

> Q. Make a plot of input data `x` with your clusters from `hclust()`
> (i.e colored by cluster membership from cutting the tree)?

``` r
grps <- cutree(hc, h=8)
plot(x,col=grps)
```

![](class-07-Lab_files/figure-commonmark/unnamed-chunk-18-1.png)

## Principal Component Analysis (PCA)

PCA is a dimensionlity reduction method that is popular for revealing
patterns in complex datasets.

## Analysis of UK food data

Lets loo at some data on eating habits of folks from the UK to see if
there are patterns and trends that have some regions being distinct from
others.

## Data import

The data is made available in CSV format so we can use `read.csv()`

``` r
x <- read.csv("https://tinyurl.com/UK-foods", row.names=1)
x
```

                        England Wales Scotland N.Ireland
    Cheese                  105   103      103        66
    Carcass_meat            245   227      242       267
    Other_meat              685   803      750       586
    Fish                    147   160      122        93
    Fats_and_oils           193   235      184       209
    Sugars                  156   175      147       139
    Fresh_potatoes          720   874      566      1033
    Fresh_Veg               253   265      171       143
    Other_Veg               488   570      418       355
    Processed_potatoes      198   203      220       187
    Processed_Veg           360   365      337       334
    Fresh_fruit            1102  1137      957       674
    Cereals                1472  1582     1462      1494
    Beverages                57    73       53        47
    Soft_drinks            1374  1256     1572      1506
    Alcoholic_drinks        375   475      458       135
    Confectionery            54    64       62        41

> Q1. How many rows and columns are in your new data frame named x? What
> R functions could you use to answer this questions?

``` r
nrow(x)
```

    [1] 17

``` r
ncol(x)
```

    [1] 4

Some plots:

``` r
barplot(as.matrix(x), beside=T, col=rainbow(nrow(x)))
```

![](class-07-Lab_files/figure-commonmark/unnamed-chunk-21-1.png)

> Q3. Changing what optional argument in the above barplot() function
> results in the following plot?

``` r
barplot(as.matrix(x), beside=F, col=rainbow(nrow(x)))
```

![](class-07-Lab_files/figure-commonmark/unnamed-chunk-22-1.png)

## Pairs plots and heatmaps

One plot that can be useful for relatively small dataset is a `paris()`
plot:

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](class-07-Lab_files/figure-commonmark/unnamed-chunk-23-1.png)

> **Key-point**: Even relatively small datasets can prove challenging to
> interpret

Given that it is quite difficult to make sense of even this relatively
small data set. Hopefully, we can clearly see that a powerful analytical
method is absolutely necessary if we wish to observe trends and patterns
in larger datasets.

## PCA to the rescue!

The main function in “base” R for PCA is called `prcomp()`:

This function will require the transpose of our dataset

``` r
pca <- prcomp( t(x) )
```

We can see how well or PCA results are doing in terms of the **varance
captured** form the original data in each PC

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

I can see what is in my `pca` result object by:

``` r
attributes(pca)
```

    $names
    [1] "sdev"     "rotation" "center"   "scale"    "x"       

    $class
    [1] "prcomp"

Of these `pca$x` is our main result. We can use it to make a results
figure often called a PCA plot (or score-plot)

``` r
pca$x
```

                     PC1         PC2        PC3           PC4
    England   -144.99315   -2.532999 105.768945 -9.152022e-15
    Wales     -240.52915 -224.646925 -56.475555  5.560040e-13
    Scotland   -91.86934  286.081786 -44.415495 -6.638419e-13
    N.Ireland  477.39164  -58.901862  -4.877895  1.329771e-13

``` r
library(ggplot2)

ggplot(pca$x) +
  aes(PC1, PC2) +
  geom_point(col=c("orange","red","blue","darkgreen"))
```

![](class-07-Lab_files/figure-commonmark/unnamed-chunk-28-1.png)

A “loading plot” can show us how the original dimensions/varibles
contribute to our new PC axis. This is detailed in the `pca$rotation`
component of our resukt object:

``` r
ggplot(pca$rotatio) +
  aes(PC1, row.names(pca$rotatio)) +
  geom_col()
```

![](class-07-Lab_files/figure-commonmark/unnamed-chunk-29-1.png)

Using the ggplot2 package for these relatively simple figures is
somewhat more convoluted than using “base” R. This is due to the ggplot
requirement for so-called “long” data rather than the conventional
“wide” data format that we currently have. We will talk more about
“long” format data a little later in the course when we introduce the
dplyr package.

``` r
dim(x)
```

    [1] 17  4

``` r
head(x)
```

                   England Wales Scotland N.Ireland
    Cheese             105   103      103        66
    Carcass_meat       245   227      242       267
    Other_meat         685   803      750       586
    Fish               147   160      122        93
    Fats_and_oils      193   235      184       209
    Sugars             156   175      147       139

To convert this to “long” format we want one row per measurement -
maximizes rows (17x4=68), minimizes columns (with a singe Consumption
measurement value per Country). We will do tidying with the
pivot_longer() function from the tidyr package:

``` r
library(tidyr)

# Convert data to long format for ggplot with `pivot_longer()`
x_long <- x |> 
          tibble::rownames_to_column("Food") |> 
          pivot_longer(cols = -Food, 
                       names_to = "Country", 
                       values_to = "Consumption")

dim(x_long)
```

    [1] 68  3

``` r
head(x_long)
```

    # A tibble: 6 × 3
      Food            Country   Consumption
      <chr>           <chr>           <int>
    1 "Cheese"        England           105
    2 "Cheese"        Wales             103
    3 "Cheese"        Scotland          103
    4 "Cheese"        N.Ireland          66
    5 "Carcass_meat " England           245
    6 "Carcass_meat " Wales             227

``` r
library(ggplot2)

ggplot(x_long) +
  aes(x = Country, y = Consumption, fill = Food) +
  geom_col(position = "dodge") +
  theme_bw()
```

![](class-07-Lab_files/figure-commonmark/unnamed-chunk-34-1.png)

> Q4. Changing what optional argument in the above ggplot() code results
> in a stacked barplot figure?

You change the position to equal to stack

``` r
ggplot(x_long) +
  aes(x = Country, y = Consumption, fill = Food) +
  geom_col(position ="stack") +
  theme_bw()
```

![](class-07-Lab_files/figure-commonmark/unnamed-chunk-35-1.png)

> Q5: We can use the `pairs()` function to generate all pairwise plots
> for our countries. Can you make sense of the following code and
> resulting figure? What does it mean if a given point lies on the
> diagonal for a given plot?

A point lying on the diagonal means the values for the two countries are
equal for that food item

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](class-07-Lab_files/figure-commonmark/unnamed-chunk-36-1.png)

``` r
library(pheatmap)

pheatmap( as.matrix(x) )
```

![](class-07-Lab_files/figure-commonmark/unnamed-chunk-37-1.png)

> Q6. Based on the pairs and heatmap figures, which countries cluster
> together and what does this suggest about their food consumption
> patterns? Can you easily tell what the main differences between N.
> Ireland and the other countries of the UK in terms of this data-set?

The countries that cluster together have similar food consumption
patterns. Ireland is more different from the other UK countries, showing
that its food consumption is different. It may be hard to identify the
exact differences just from the pairs and heatmap figures.

``` r
pca <- prcomp( t(x) )
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

> Q7. Complete the code below to generate a plot of PC1 vs PC2. The
> second line adds text labels over the data points.

``` r
# Create a data frame for plotting
df <- as.data.frame(pca$x)
df$Country <- rownames(df)

# Plot PC1 vs PC2 with ggplot
ggplot(pca$x) +
  aes(x = PC1, y = PC2, label = rownames(pca$x)) +
  geom_point(size = 3) +
  geom_text(vjust = -0.5) +
  xlim(-270, 500) +
  xlab("PC1") +
  ylab("PC2") +
  theme_bw()
```

![](class-07-Lab_files/figure-commonmark/unnamed-chunk-39-1.png)

> Q8. Customize your plot so that the colors of the country names match
> the colors in our UK and Ireland map and table at start of this
> document.

``` r
ggplot(df) +
  aes(x = PC1, y = PC2, label = Country, color = Country) +
  geom_point(size = 3) +
  geom_text(vjust = -0.5) +
  xlim(-270, 500) +
  xlab("PC1") +
  ylab("PC2") +
  theme_bw()
```

![](class-07-Lab_files/figure-commonmark/unnamed-chunk-40-1.png)

As part of the PCA method, we automatically obtain information about the
contributions of each principal component to the total variance of the
coordinates. This is typically contained in the Eigenvectors returned
from such calculations. In the prcomp() function we can use the
summary() command above or examine the returned pca\$sdev

``` r
v <- round( pca$sdev^2/sum(pca$sdev^2) * 100 )
v
```

    [1] 67 29  4  0

``` r
z <- summary(pca)
z$importance
```

                                 PC1       PC2      PC3          PC4
    Standard deviation     324.15019 212.74780 73.87622 2.921348e-14
    Proportion of Variance   0.67444   0.29052  0.03503 0.000000e+00
    Cumulative Proportion    0.67444   0.96497  1.00000 1.000000e+00

``` r
variance_df <- data.frame(
  PC = factor(paste0("PC", 1:length(v)), levels = paste0("PC", 1:length(v))),
  Variance = v
)

ggplot(variance_df) +
  aes(x = PC, y = Variance) +
  geom_col(fill = "steelblue") +
  xlab("Principal Component") +
  ylab("Percent Variation") +
  theme_bw() +
  theme(axis.text.x = element_text(angle = 0))
```

![](class-07-Lab_files/figure-commonmark/unnamed-chunk-43-1.png)

``` r
## Lets focus on PC1 as it accounts for > 90% of variance 
ggplot(pca$rotation) +
  aes(x = PC1, 
      y = reorder(rownames(pca$rotation), PC1)) +
  geom_col(fill = "steelblue") +
  xlab("PC1 Loading Score") +
  ylab("") +
  theme_bw() +
  theme(axis.text.y = element_text(size = 9))
```

![](class-07-Lab_files/figure-commonmark/unnamed-chunk-44-1.png)

> Q9: Generate a similar ‘loadings plot’ for PC2. What two food groups
> feature prominantely and what does PC2 maninly tell us about?

``` r
ggplot(pca$rotation) +
  aes(x = PC2,
      y = reorder(rownames(pca$rotation), PC2)) +
  geom_col(fill = "purple") +
  xlab("PC2 Loading Score") +
  ylab("") +
  theme_bw() +
  theme(axis.text.y = element_text(size = 9))
```

![](class-07-Lab_files/figure-commonmark/unnamed-chunk-45-1.png)

## PCA of RNA-seq data

RNA-seq results often contain a PCA (or related MDS plot). Usually we
use these graphs to verify that the control samples cluster together.
However, there’s a lot more going on, and if you are willing to dive in,
you can extract a lot more information from these plots. The good news
is that PCA only sounds complicated. Conceptually, as we have hopefully
demonstrated here and in the lecture, it is readily accessible and
understandable.

In this example, a small RNA-seq count data set (available from the
class website (expression.csv and the tinyurl short link:
“https://tinyurl.com/expression-CSV” ) is read into a data frame called
rna.data where the columns are individual samples (i.e. cells) and rows
are measurements taken for all the samples (i.e. genes).

``` r
url2 <- "https://tinyurl.com/expression-CSV"
rna.data <- read.csv(url2, row.names=1)
head(rna.data)
```

           wt1 wt2  wt3  wt4 wt5 ko1 ko2 ko3 ko4 ko5
    gene1  439 458  408  429 420  90  88  86  90  93
    gene2  219 200  204  210 187 427 423 434 433 426
    gene3 1006 989 1030 1017 973 252 237 238 226 210
    gene4  783 792  829  856 760 849 856 835 885 894
    gene5  181 249  204  244 225 277 305 272 270 279
    gene6  460 502  491  491 493 612 594 577 618 638

> Q10: How many genes and samples are in this data set? How many PCs do
> you think it will take to have a useful overview of this data set (see
> below)?

I think 2 PCs will be enough to get a good overview of the data because
they explain 96.5% of the variation in the data.

``` r
# Count genes and samples
dim(rna.data)
```

    [1] 100  10

``` r
# Show the number of genes
nrow(rna.data)
```

    [1] 100

``` r
# Show the number of samples
ncol(rna.data)
```

    [1] 10

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00
