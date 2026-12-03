# Class 06
Khaliany Del Rio

- [Background](#background)
- [A first function](#a-first-function)
- [A Generate DNA function](#a-generate-dna-function)
- [A Generate Protein function](#a-generate-protein-function)
- [Generate Random Protein
  Sequences](#generate-random-protein-sequences)
- [BLASTp search against nr — are your peptides “unique in
  nature”?](#blastp-search-against-nr--are-your-peptides-unique-in-nature)

## Background

All functions in R have at least 3 things:

-a *name* (we pick that and use it to call the function) -input
*arguments* (one or more comma seperated inputs that go inside the
brackets when we call the function) -the *body* (the lines of R code
that do the work for the function)

## A first function

Here we will create a function `add()` to add numbers together.

> **Q1a.** Your first version of the function should add two input
> numbers together. For example, add(4, 7) should return 11. \[1 pt\]

``` r
add <- function(x,y=0) {
  x+y
}
```

Lets test our new function

``` r
add (1, 100)
```

    [1] 101

how about:

``` r
add(10)
```

    [1] 10

``` r
add <- function(x,y=0,z=0) {
  x+y+z
}
```

``` r
add(10,10,100)
```

    [1] 120

> **Q1b** For you second version, adapt your first function so it can
> take a single input vector or two inputs as before. For example,
> add(4, 7) and add( c(4,7,10) ). \[1 pt\]

``` r
add <- function(x,y=0) {
  sum(x+y)
}
```

``` r
add(c(4,7,10))
```

    [1] 21

``` r
add(4,7)
```

    [1] 11

> **Q1c.** Finally, on your own (outside of class) create a third
> version of your function that can add any number of inputs that the
> user provides. For example, add(1, 2, 3, -4) should return 2. Hint:
> explore the … (dots) argument or the base R function sum(). \[2 pts\]

HOmework!!

## A Generate DNA function

> **Q2a.** our first version should return a multi-element vector of
> single character nucleotides. For example generate_dna(6) might return
> “A”, “T”, “T”, “G”, “A”, “C”. \[1 pt\]

Useful base R functions that you may (or may not) find useful for this
lab include: `sample()`,`paste()`, `paste0()`, `if()`, `for()`,
`sapply()`, `nchar()`, and `cat()`.

the `sample()` function looks useful. there are to **required
arguments** (i.e inputs I must give that dont have a default value)

``` r
sample(x=1:10, size=4)
```

    [1]  9 10  7  6

We can use this with “A” “C” “G” and “T” as input x to make random
nucleotides sequence:

``` r
sample(x= c("A", "C","G","T"), size= 15, replace=TRUE )
```

     [1] "T" "T" "C" "G" "C" "G" "C" "T" "T" "T" "G" "C" "A" "A" "G"

Cool! we have a working snipet of code that does something useful! This
can serve as the “body” of our first `generate_dna()` function.

``` r
generate_dna <- function(len) {
  sample(x= c("A", "C","G","T"), size= len, replace=TRUE )
}
```

``` r
generate_dna(6)
```

    [1] "C" "C" "T" "G" "A" "T"

> **Q2b.** Your second version should optionally be able to return
> either a multi-element vector of single character nucleotides (as
> before) or a single character string (not a vector of single letters
> but a singe vector of multiple letters). For example “AAGGCTG”. \[1
> pt\]

The function `paste()`, `paste0()` and `if()` might be useful here…

``` r
paste(c("A","C","A"), collapse="")
```

    [1] "ACA"

``` r
flag <- TRUE
if(flag) {
  cat("Look at me! We are here")
}
```

    Look at me! We are here

``` r
flag <- FALSE
if(flag) {
  cat("Look at me! We are here")
} else {
  cat("NOOOOOOO!")
}
```

    NOOOOOOO!

Lets combine these two things into our new improved function:

``` r
generate_dna <- function(len, collapse=FALSE) {
  #Multi-element nulcetide vector
  s <- sample(x= c("A", "C","G","T"), size= len, replace=TRUE )
  
  if(collapse) {
    #make a single element vector
 s<- paste(s,collapse="")
  #cat("You picked TRUE!!")
  }
  return(s)
}
```

``` r
generate_dna(6,collapse= F)
```

    [1] "C" "A" "C" "C" "A" "G"

``` r
generate_dna(6,collapse= T)
```

    [1] "CTGTAG"

``` r
generate_dna(6)
```

    [1] "T" "G" "A" "C" "A" "A"

> **Q2c.** Finally, create a final version of your function that prints
> out a FASTA format sequence with an id line indicating the sequence
> length. For example:

``` r
len <- 90
paste(">length",len, sep="")
```

    [1] ">length90"

``` r
generate_dna <- function(len, fasta=FALSE) {
  
  #Multi-element nulcetide vector
  s <- sample(x= c("A", "C","G","T"), size= len, replace=TRUE )
  
  if(fasta) {
    #make a single element vector
    s<- paste(s,collapse="")
    ##ADD a Fasta .id line
    id<-paste(">lenght", len, sep="")
    s<- paste(id,s, sep="\n")
    cat(s)
  }
  return(s)
}
```

``` r
x<-generate_dna(10, fasta=T)
```

    >lenght10
    TTATTCTCCA

## A Generate Protein function

> **Q3.** Write a function `generate_protein()` that returns a random
> peptide/protein sequence of a lengthspecified by the user. For example
> `generate_protein(6)` might return “WQRTAG”

``` r
generate_protein <- function(len, fasta=FALSE) {
  
   aa <- c("A", "R", "N", "D", "C", "E", "Q", "G", "H", "I",
        "L", "K", "M", "F", "P", "S","T", "W", "Y", "V")
  #Multi-element amino-acid vector
  s <- sample(x= aa, size= len, replace=TRUE )
  
  if(fasta) {
    #make a single element vector
    s<- paste(s,collapse="")
    
    ## ADD a Fasta .id line
    id<-paste(">lenght", len, sep="")
    s<- paste(id,s,"\n",sep= "\n")
    cat(s)
  }
  return(s)
}
```

``` r
x<- generate_protein(10, fasta=T)
```

    >lenght10
    GGRHSACPAV

## Generate Random Protein Sequences

> **Q4** Adapt and use your `generate_protein()` function to generate a
> series of random protein sequences ranging from 6 to 13 amino acids in
> length (one sequence per length). Take advantage of the base R
> function `for()` or `sapply()` so that you do not have to call
> `generate_protein()` eight times by hand.

``` r
x<- generate_protein(6, fasta=T)
```

    >lenght6
    LMISHD

``` r
x<- generate_protein(7, fasta=T)
```

    >lenght7
    HGCDHSG

``` r
x<- generate_protein(8, fasta=T)
```

    >lenght8
    DALKRPTY

``` r
x<- generate_protein(9, fasta=T)
```

    >lenght9
    YMRSAPEGT

``` r
x<- generate_protein(10, fasta=T)
```

    >lenght10
    WKFLLNQAQA

``` r
x<- generate_protein(11, fasta=T)
```

    >lenght11
    DNYQRVDRTCH

``` r
x<- generate_protein(12, fasta=T)
```

    >lenght12
    SQMFVYWKPPTM

``` r
x<- generate_protein(13, fasta=T)
```

    >lenght13
    RLGMKSNHKGQFV

We can do this with a `for()` loop. A `for()` loop:

``` r
for(i in 1:10) {
  cat(i,"\n")
}
```

    1 
    2 
    3 
    4 
    5 
    6 
    7 
    8 
    9 
    10 

``` r
for(len in 6:13) {
  ##cat("length=",len,"\n")
  x<- generate_protein (len, fasta=T)
}
```

    >lenght6
    NLEHLW

    >lenght7
    YFNMEER

    >lenght8
    IQIADYDP

    >lenght9
    MYAEFLEHW

    >lenght10
    TNFILSHLGC

    >lenght11
    WGCCRHSDDNC

    >lenght12
    LFNLHGMPMTAW

    >lenght13
    CIHLIGCYVYVGV

``` r
sapply(3:13, generate_protein, fasta=T)
```

    >lenght3
    RND

    >lenght4
    SSKN

    >lenght5
    YNSNQ

    >lenght6
    SAGIYY

    >lenght7
    RQHVSGF

    >lenght8
    FNGISNNY

    >lenght9
    SWNPDCEHL

    >lenght10
    HALAAFGNHQ

    >lenght11
    NHTYKMWLSEM

    >lenght12
    NKASSCSAANIV

    >lenght13
    CMKVMIAVHHFGE

     [1] ">lenght3\nRND\n\n"            ">lenght4\nSSKN\n\n"          
     [3] ">lenght5\nYNSNQ\n\n"          ">lenght6\nSAGIYY\n\n"        
     [5] ">lenght7\nRQHVSGF\n\n"        ">lenght8\nFNGISNNY\n\n"      
     [7] ">lenght9\nSWNPDCEHL\n\n"      ">lenght10\nHALAAFGNHQ\n\n"   
     [9] ">lenght11\nNHTYKMWLSEM\n\n"   ">lenght12\nNKASSCSAANIV\n\n" 
    [11] ">lenght13\nCMKVMIAVHHFGE\n\n"

## BLASTp search against nr — are your peptides “unique in nature”?

> **Q5** Take your FASTA-formatted peptides from Q4 and run them as a
> single BLASTp search against the Non-redundant protein sequences (nr)
> database at https://blast.ncbi.nlm.nih.gov/. For this question do not
> restrict the organism (leave the Organism field blank so that the full
> nr database is searched).

| Length | %cov | %ide  | Unique (Y/N) |
|--------|------|-------|--------------|
| 6      | 100  | 100   | N            |
| 7      | 100  | 100   | N            |
| 8      | 100  | 87.5  | Y            |
| 9      | 89   | 100   | N            |
| 10     | 90   | 100   | N            |
| 11     | 91   | 80    | Y            |
| 12     | 83   | 90    | Y            |
| 13     | 85   | 81.82 | Y            |
|        |      |       |              |
|        |      |       |              |

> **Q5a** At which sequence length do your randomly generated peptides
> start to look “unique in nature” (i.e. no 100% coverage + 100%
> identity hit)? \[1 pt\]

- Its starts at lenght 8 but then is consistent from 11-13

> **Q5b.**Speculate why very short random peptides are almost always
> found in nr, while longer ones typically are not. Your answer should
> refer both to the size of the sequence space (20𝐿 for a peptide of
> length 𝐿) and to the size of the known protein universe. \[1 pt\]

- Short peptides are found more often because there’s less possible
  sequences. The formula means that the number of possible sequences
  increases as the peptide gets longer

> **Q6.** In 3–6 sentences total and using your Q5 data and the
> reasoning from Q5b, what do you think this minimum length is and why
> might it be a bad design choice for the immune system to present very
> short peptides? \[3 pt\]

- I think the minimum length is around 11 amino acids. Short peptides
  are more likely to match other proteins because they have fewer
  possible combinations. Longer peptides are less likely to match
  because there are more possible sequences
