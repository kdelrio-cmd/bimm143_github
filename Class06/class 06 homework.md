# Class 6: Function Homework
Khaliany Del Rio

## SECTION 1A: Improving analysis code by writing functions

# A. Can you improve this analysis code?

``` r
df <- data.frame(
  a = 1:10,
  b = seq(200, 400, length = 10),
  c = 11:20,
  d = NA
)
```

# Create a function to normalize values between 0 and 1

``` r
normalize <- function(x) {
  (x - min(x, na.rm = TRUE)) /
    (max(x, na.rm = TRUE) - min(x, na.rm = TRUE))
}

df$a <- normalize(df$a)
df$b <- normalize(df$b)
df$c <- normalize(df$c)
```

## SECTION 1B: Protein drug interactions

``` r
library(bio3d)
```

# Read the protein structures

``` r
s1 <- read.pdb("4AKE")
```

      Note: Accessing on-line PDB file

``` r
s2 <- read.pdb("1AKE")
```

      Note: Accessing on-line PDB file
       PDB has ALT records, taking A only, rm.alt=TRUE

``` r
s3 <- read.pdb("1E4Y")
```

      Note: Accessing on-line PDB file

# Select chain A and alpha-carbon atoms

``` r
s1.chainA <- trim.pdb(s1, chain = "A", elety = "CA")
s2.chainA <- trim.pdb(s2, chain = "A", elety = "CA")
s3.chainA <- trim.pdb(s3, chain = "A", elety = "CA")
```

# Extract B-factors

``` r
s1.b <- s1.chainA$atom$b
s2.b <- s2.chainA$atom$b
s3.b <- s3.chainA$atom$b
```

# Plot the B-factors for each protein

``` r
plotb3(s1.b, sse = s1.chainA, typ = "l",
       ylab = "B-factor", main = "4AKE")
```

![](class-06-homework_files/figure-commonmark/unnamed-chunk-7-1.png)

``` r
plotb3(s2.b, sse = s2.chainA, typ = "l",
       ylab = "B-factor", main = "1AKE")
```

![](class-06-homework_files/figure-commonmark/unnamed-chunk-8-1.png)

``` r
plotb3(s3.b, sse = s3.chainA, typ = "l",
       ylab = "B-factor", main = "1E4Y")
```

![](class-06-homework_files/figure-commonmark/unnamed-chunk-9-1.png)

# QUESTIONS 1-6

## **Q1.** What type of object is returned from the read.pdb() function?

A list containing information about the protein structure

## **Q2.** What does the trim.pdb() function do?

It selects specific atoms from a protein structure, like alpha-carbon
atoms from chain A.

## **Q3.** What input parameter would turn off the marginal black and grey rectangles in the plots and what do they represent in this case?

``` r
#Use sse = NULL to turn off the annotations. They represent the protein's secondary structures, such as helices and sheets
plotb3(s1.b, sse = NULL, typ = "l",
       ylab = "B-factor", main = "4AKE")
```

![](class-06-homework_files/figure-commonmark/unnamed-chunk-10-1.png)

## **Q4.** What would be a better plot to compare across the different proteins?

Plot all three proteins on the same graph so their

``` r
## The vectors must have equal lengths for this simple plot.
if (length(s1.b) == length(s2.b) &&
    length(s2.b) == length(s3.b)) {

  matplot(
    rbind(s1.b, s2.b, s3.b),
    type = "l",
    lty = 1,
    xlab = "Residue",
    ylab = "B-factor"
  )
  legend(
    "topright",
    legend = c("4AKE", "1AKE", "1E4Y"),
    col = 1:3,
    lty = 1
  )

} else {
  message("The B-factor vectors have different lengths.")
}
```

![](class-06-homework_files/figure-commonmark/unnamed-chunk-11-1.png)

## **Q5.** Which proteins are more similar to each other in their B-factor trends. How could you quantify this?

Use dist() and hclust() to compare the B-factor trends. Proteins grouped
closely together in the dendrogram have more similar trends. The exact
pair must be determined from the resulting dendrogram.

``` r
  hc <- hclust(dist(rbind(s1.b, s2.b, s3.b)))
  plot(hc, main = "Protein B-factor Similarity")
```

![](class-06-homework_files/figure-commonmark/unnamed-chunk-12-1.png)

## **Q6.** How would you generalize the original code above to work with any set of input protein structures?

Create a function that accepts PDB IDs, reads each protein structure,
selects chain A alpha-carbon atoms, extracts B-factors, and creates a
plot for each protein.

``` r
#Inputs: A vector of PDB IDs.
#Purpose: Reads protein structures and extracts B-factors for alpha-carbon atoms in chain A.
#Output: A B-factor plot for each protein.
analyze_proteins <- function(pdb_ids) {

  for (id in pdb_ids) {

    protein <- read.pdb(id)

    chain_a <- trim.pdb(
      protein,
      chain = "A",
      elety = "CA"
    )

    b_factors <- chain_a$atom$b

    plotb3(
      b_factors,
      sse = chain_a,
      typ = "l",
      ylab = "B-factor",
      main = id
    )
  }
}
```

``` r
analyze_proteins(c("4AKE", "1AKE", "1E4Y"))
```

      Note: Accessing on-line PDB file

    Warning in get.pdb(file, path = tempdir(), verbose = FALSE):
    /var/folders/bv/r9lt0qqs4bx3f69dfrbxnz5r0000gn/T//Rtmpxm3sIb/4AKE.pdb exists.
    Skipping download

![](class-06-homework_files/figure-commonmark/unnamed-chunk-14-1.png)

      Note: Accessing on-line PDB file

    Warning in get.pdb(file, path = tempdir(), verbose = FALSE):
    /var/folders/bv/r9lt0qqs4bx3f69dfrbxnz5r0000gn/T//Rtmpxm3sIb/1AKE.pdb exists.
    Skipping download

       PDB has ALT records, taking A only, rm.alt=TRUE

![](class-06-homework_files/figure-commonmark/unnamed-chunk-14-2.png)

      Note: Accessing on-line PDB file

    Warning in get.pdb(file, path = tempdir(), verbose = FALSE):
    /var/folders/bv/r9lt0qqs4bx3f69dfrbxnz5r0000gn/T//Rtmpxm3sIb/1E4Y.pdb exists.
    Skipping download

![](class-06-homework_files/figure-commonmark/unnamed-chunk-14-3.png)
