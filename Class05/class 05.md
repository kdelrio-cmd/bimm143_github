# Class 05
Khaliany Del Rio (TSS: 200321932)

- [Background](#background)
- [Lets add some features (more
  layers)](#lets-add-some-features-more-layers)
- [Gene Expression Plot](#gene-expression-plot)
- [Going Further](#going-further)
  - [Limit to 1977 and 2007](#limit-to-1977-and-2007)

## Background

There are many *graphics systems* in R for making plots and figures.
These include **“base R graphics”** like the `plot()` and add-on
packages like **ggplot2**.

Lets compare how we make a simple graph with these two systems

We can use the in-built `car` dataset:

``` r
head(cars)
```

      speed dist
    1     4    2
    2     4   10
    3     7    4
    4     7   22
    5     8   16
    6     9   10

A base R plot:

``` r
plot(cars)
```

![](class-05_files/figure-commonmark/unnamed-chunk-2-1.png)

Now for **ggplot2** Before I can use ggplot2 I need to install it on my
computer. To do this we can use the function
`install.packages("ggplot2")`

> **N.K** We never run an `install.packages()` in our quarto doc (we run
> it in our R console) as it would re-install the package everytime I
> render my document.

Once installed we still need to load up the package into our R session.
We do this with `library()` call

``` r
library(ggplot2)
ggplot(cars)
```

![](class-05_files/figure-commonmark/unnamed-chunk-3-1.png)

Every ggplot needs at least 3 inputs:

- the \*\*data\* (a data.frame of the stuff we want to plot)
- the **aesthetic** (how the data maps to the plot)
- the **geom** layer (how you want the plot drawn, points, lines, etc.)

``` r
ggplot(cars) +
  aes(x=speed, y=dist) +
  geom_point()
```

![](class-05_files/figure-commonmark/unnamed-chunk-4-1.png)

## Lets add some features (more layers)

Lets add a trend line that shows the relationship between `speed` and
`distance`:

``` r
ggplot(cars) + 
  aes(x=speed, y=dist) +
  geom_point() +
  geom_line()
```

![](class-05_files/figure-commonmark/unnamed-chunk-5-1.png)

``` r
ggplot(cars) + 
  aes(x=speed, y=dist) +
  geom_point() +
  geom_smooth()
```

    `geom_smooth()` using method = 'loess' and formula = 'y ~ x'

![](class-05_files/figure-commonmark/unnamed-chunk-6-1.png)

Lets add some themes

``` r
ggplot(cars) + 
  aes(x=speed, y=dist) +
  geom_point() +
  geom_smooth(method="lm", se=FALSE) +
  theme_bw()+ 
  labs( x= "Speed (MPH", y= "Stopping Distance (ft)", title= "Stopping distance of some old cars")
```

    `geom_smooth()` using formula = 'y ~ x'

![](class-05_files/figure-commonmark/unnamed-chunk-7-1.png)

## Gene Expression Plot

First we will read some expression data for the effect of a GLP-1 drug

``` r
url <- "https://bioboot.github.io/bimm143_S20/class-material/up_down_expression.txt"
genes <- read.delim(url)
head(genes)
```

            Gene Condition1 Condition2      State
    1      A4GNT -3.6808610 -3.4401355 unchanging
    2       AAAS  4.5479580  4.3864126 unchanging
    3      AASDH  3.7190695  3.4787276 unchanging
    4       AATF  5.0784720  5.0151916 unchanging
    5       AATK  0.4711421  0.5598642 unchanging
    6 AB015752.4 -3.6808610 -3.5921390 unchanging

``` r
ggplot(genes) +
  aes(x=Condition1, y=Condition2, col=State)+
  geom_point() +
  scale_colour_manual( values=c("pink","lightgreen","beige") ) +
  theme_bw() +
  labs(x="No drugs",
       y="drug",
       title= "GLP-1 Inhibitor Effects on Gene Expression")
```

![](class-05_files/figure-commonmark/unnamed-chunk-9-1.png)

> Q. Use the nrow() function to find out how many genes are in this
> dataset. What is your answer?

``` r
nrow(genes)
```

    [1] 5196

> Q. Use the table() function on the State column of this data.frame to
> find out how many ‘up’ regulated genes there are. What is your answer?

``` r
table(genes$State)
```

          down unchanging         up 
            72       4997        127 

> Q. Use the colnames() function and the ncol() function on the genes
> data frame to find out what the column names are (we will need these
> later) and how many columns there are. How many columns did you find?

``` r
colnames(genes)
```

    [1] "Gene"       "Condition1" "Condition2" "State"     

``` r
ncol(genes)
```

    [1] 4

> Q. Using your values above and 2 significant figures. What fraction of
> total genes is up-regulated in this dataset?

``` r
n.total <-nrow(genes)
n.up <- sum( genes$State == "up")

round (n.up/n.total, 2)
```

    [1] 0.02

``` r
sum( genes$State == "up")/ nrow(genes)
```

    [1] 0.02444188

## Going Further

Here we read the famous *gapmider* dataset:

``` r
# File location online
url <- "https://raw.githubusercontent.com/jennybc/gapminder/master/inst/extdata/gapminder.tsv"

gapminder <- read.delim(url)
head(gapminder)
```

          country continent year lifeExp      pop gdpPercap
    1 Afghanistan      Asia 1952  28.801  8425333  779.4453
    2 Afghanistan      Asia 1957  30.332  9240934  820.8530
    3 Afghanistan      Asia 1962  31.997 10267083  853.1007
    4 Afghanistan      Asia 1967  34.020 11537966  836.1971
    5 Afghanistan      Asia 1972  36.088 13079460  739.9811
    6 Afghanistan      Asia 1977  38.438 14880372  786.1134

> Q. How many entries are in this dataset?

``` r
nrow(gapminder)
```

    [1] 1704

> Q. how many different “country” values are in this dataset?

``` r
length(table(gapminder$country))
```

    [1] 142

``` r
unique(gapminder$country)
```

      [1] "Afghanistan"              "Albania"                 
      [3] "Algeria"                  "Angola"                  
      [5] "Argentina"                "Australia"               
      [7] "Austria"                  "Bahrain"                 
      [9] "Bangladesh"               "Belgium"                 
     [11] "Benin"                    "Bolivia"                 
     [13] "Bosnia and Herzegovina"   "Botswana"                
     [15] "Brazil"                   "Bulgaria"                
     [17] "Burkina Faso"             "Burundi"                 
     [19] "Cambodia"                 "Cameroon"                
     [21] "Canada"                   "Central African Republic"
     [23] "Chad"                     "Chile"                   
     [25] "China"                    "Colombia"                
     [27] "Comoros"                  "Congo, Dem. Rep."        
     [29] "Congo, Rep."              "Costa Rica"              
     [31] "Cote d'Ivoire"            "Croatia"                 
     [33] "Cuba"                     "Czech Republic"          
     [35] "Denmark"                  "Djibouti"                
     [37] "Dominican Republic"       "Ecuador"                 
     [39] "Egypt"                    "El Salvador"             
     [41] "Equatorial Guinea"        "Eritrea"                 
     [43] "Ethiopia"                 "Finland"                 
     [45] "France"                   "Gabon"                   
     [47] "Gambia"                   "Germany"                 
     [49] "Ghana"                    "Greece"                  
     [51] "Guatemala"                "Guinea"                  
     [53] "Guinea-Bissau"            "Haiti"                   
     [55] "Honduras"                 "Hong Kong, China"        
     [57] "Hungary"                  "Iceland"                 
     [59] "India"                    "Indonesia"               
     [61] "Iran"                     "Iraq"                    
     [63] "Ireland"                  "Israel"                  
     [65] "Italy"                    "Jamaica"                 
     [67] "Japan"                    "Jordan"                  
     [69] "Kenya"                    "Korea, Dem. Rep."        
     [71] "Korea, Rep."              "Kuwait"                  
     [73] "Lebanon"                  "Lesotho"                 
     [75] "Liberia"                  "Libya"                   
     [77] "Madagascar"               "Malawi"                  
     [79] "Malaysia"                 "Mali"                    
     [81] "Mauritania"               "Mauritius"               
     [83] "Mexico"                   "Mongolia"                
     [85] "Montenegro"               "Morocco"                 
     [87] "Mozambique"               "Myanmar"                 
     [89] "Namibia"                  "Nepal"                   
     [91] "Netherlands"              "New Zealand"             
     [93] "Nicaragua"                "Niger"                   
     [95] "Nigeria"                  "Norway"                  
     [97] "Oman"                     "Pakistan"                
     [99] "Panama"                   "Paraguay"                
    [101] "Peru"                     "Philippines"             
    [103] "Poland"                   "Portugal"                
    [105] "Puerto Rico"              "Reunion"                 
    [107] "Romania"                  "Rwanda"                  
    [109] "Sao Tome and Principe"    "Saudi Arabia"            
    [111] "Senegal"                  "Serbia"                  
    [113] "Sierra Leone"             "Singapore"               
    [115] "Slovak Republic"          "Slovenia"                
    [117] "Somalia"                  "South Africa"            
    [119] "Spain"                    "Sri Lanka"               
    [121] "Sudan"                    "Swaziland"               
    [123] "Sweden"                   "Switzerland"             
    [125] "Syria"                    "Taiwan"                  
    [127] "Tanzania"                 "Thailand"                
    [129] "Togo"                     "Trinidad and Tobago"     
    [131] "Tunisia"                  "Turkey"                  
    [133] "Uganda"                   "United Kingdom"          
    [135] "United States"            "Uruguay"                 
    [137] "Venezuela"                "Vietnam"                 
    [139] "West Bank and Gaza"       "Yemen, Rep."             
    [141] "Zambia"                   "Zimbabwe"                

Lets make our first plot of `gdpPercap` vs `lifeExp`:

``` r
ggplot(gapminder) +
  aes(x=gdpPercap, y=lifeExp, col=continent) +
  geom_point(alpha= 0.2)
```

![](class-05_files/figure-commonmark/unnamed-chunk-19-1.png)

one useful layer we can add to explore big datasets like this is called
“facetting”

``` r
ggplot(gapminder) +
  aes(x=gdpPercap, y=lifeExp, col=continent) +
  geom_point() +
  facet_wrap(~continent)
```

![](class-05_files/figure-commonmark/unnamed-chunk-20-1.png)

### Limit to 1977 and 2007

we can install and use the **dplyr** package to help us “filter” the
full dataset down to a smaller subset that only includes the year we
want.

First we need to run `install.packages("dplyr")` and then load it with
`library(dplyr)`.

``` r
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
filter(gapminder, year==2007, country=="United States")
```

            country continent year lifeExp       pop gdpPercap
    1 United States  Americas 2007  78.242 301139947  42951.65

``` r
#gapminder$year
```

> Q. Make a Histogram of lifeExp fill color by continent

``` r
ggplot(gapminder)+
  aes(lifeExp, fill=continent)+
  geom_histogram()
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](class-05_files/figure-commonmark/unnamed-chunk-22-1.png)

``` r
ggplot(gapminder)+
  aes(lifeExp, fill=continent)+
  geom_boxplot()
```

![](class-05_files/figure-commonmark/unnamed-chunk-23-1.png)
