# Class 15 Lab: Launching AWS instances (pt1 & 2)
Juliana Aksalic

change the permission on our AWS keyfiles:

chmod 400”~/Downloads/bimm143_love.pem”

Save the keyfile to a shell variable \$KEY

KEY=“/Users/khalianydelrio/Downloads/bimm143_love.pem”
SERVER=“ubuntu@ec2-34-221-210-136.us-west-2.compute.amazonaws.com”

# Connect to remote machine

ssh -i \$KEY \$SERVER

scp -i \$KEY \$SERVER:/home/ubuntu/work/mm-second.x.zebrafish.tsv .

> Q1. What does the star character accomplish in gunzip \*.faa.gz
> command here? Ask Barry, or your class neighbor, if you are not sure!

wild card, matches anything

> Q2. How many sequences are in this mouse.1.protein.faa file? Hint: Try
> using grep to figure this out…

57055

> Q3. What happens if you run the above head command without the \>
> mm-first.fa part?

The command displays the output on the screen but does not save it to a
file.

> Q4. What happens if you were to use two ‘\>’ symbols (i.e. \>\>
> mm-first.fa)?

It adds the new output to the end of the existing file instead of
replacing its contents.

> Q5. How would you determine how many sequences are in the mm-second.fa
> file?

use the command: grep -c “\>” mm-second.fa

> Q6. From reading your results into R how many alignments did we
> generate statistics for in total?

``` r
res <- read.delim("mm-second.x.zebrafish.tsv" , header=FALSE)

# Set the colnames
colnames(res) <- c("qseqid", "sseqid", "pident",
                   "length", "mismatch", "gapopen",
                   "qstart", "qend", "sstart",
                   "send", "evalue", "bitscore")
```

> Q7. Using the ggplot2 package make a histogram of the bitscore values.
> What do you notice here? Recall that larger bitscores are better. What
> are the 6 number summary statistics of these bitscore values?

The histogram shows that most bitscore values are between 184 and 266,
with a few much higher values. The six-number summary is: minimum =
26.2, Q1 = 184.0, median = 225.0, mean = 223.3, Q3 = 266.0, and maximum
= 897.0. Higher bitscores indicate better alignments.

``` r
library(ggplot2)

ggplot(res, aes(x = bitscore)) +
  geom_histogram()
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](class-15-lab_files/figure-commonmark/unnamed-chunk-2-1.png)

``` r
summary(res$bitscore)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
       26.2   184.0   225.0   223.3   266.0   897.0 

> Q8. From a new plot determine if there is a straightforward
> relationship between percent identity (pident) and bitscore (bitscore)
> for the alignments we generated (i.e. a plot of pident vs bitscore)?

I dont think there is a stright forward relationship between percent
identity and bitscore. The plot shows a scatter of points without a
clear linear trend, indicating that while there may be some correlation,
it is not strong or straightforward.

``` r
ggplot(res, aes(x = pident, y = bitscore)) +
  geom_point()
```

![](class-15-lab_files/figure-commonmark/unnamed-chunk-4-1.png)

Q9. Finally, generate the following plot with associated trend line?

``` r
ggplot(res, aes(x = pident, y = bitscore)) +
  geom_point() +
  geom_smooth(method = "lm")
```

    `geom_smooth()` using formula = 'y ~ x'

![](class-15-lab_files/figure-commonmark/unnamed-chunk-5-1.png)

> Q10. Can you generate a similar plot with -log(evalue) on the y-axis?
> Why do we typically work with -log values in this case? Note that an
> E-value of exactly 0 gives Inf here, so those points will be dropped
> from your plot.

We use negative log values because E-values can be extremely small.
Taking the negative log makes them easier to visualize and compare.
Higher values indicate more significant alignments. E-values of 0 become
Inf, so those points are dropped from the plot.

``` r
ggplot(res, aes(x = pident, y = -log(evalue))) +
  geom_point() +
  geom_smooth(method = "lm")
```

    `geom_smooth()` using formula = 'y ~ x'

    Warning: Removed 284 rows containing non-finite outside the scale range
    (`stat_smooth()`).

![](class-15-lab_files/figure-commonmark/unnamed-chunk-6-1.png)
