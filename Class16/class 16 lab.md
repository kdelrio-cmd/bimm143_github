# class 16: Obtaining and processing SRA datasets on AWS
Juliana Aksalic

In this class we will learn how to analyze sequencing data in the cloud
using AWS (Amazon Web Services).

To start a new instance we visit https://awsed.edu/ and followed the
intructions from class15 (our last lab).

> Q1. Can I build and connect to a AWS instance?

The connection intructions from the AWS webpage:

    chmod 400 "love.pem"
    ssh -i "love.pem" ubuntu@ec2-35-161-20-42.us-west-2.compute.amazonaws.com

KEY= ~/Downloads/love.pem

SERVER= ubuntu@ec2-35-161-20-42.us-west-2.compute.amazonaws.com

echo \$KEY SERVER

ssh -i \$KEY SERVER

How to connect:

First move or `cd` to where my keyfile is `cd ~/Downloads`

check if cd worked `pwd`

Then run the `ssh` connection command:
`ssh -i "love.pem" ubuntu@ec2-35-161-20-42.us-west-2.compute.amazonaws.com`

> Q2. Can we transfer a file from our new AWS computer back to my
> laptop?

In a new terminal on my laptop, I will: First move or `cd` to where my
keyfile is `cd ~/Downloads`

check if cd worked `pwd`

Then run the `scp` connection command:
`scp -i $KEY $SERVER:remote_file local_file`

`scp -i "love.pem" ubuntu@ec2-35-161-20-42.us-west-2.compute.amazonaws.com:test.md .`

> Q3. Can I copy and transfer a local file to my remote AWS instance?

Go to where the file is `cd ~/Downloads` Then check the file is there
with `ls` Now I can `scp` to the remote machine:

scp -i \$KEY local.md \$SERVER:.
`scp -i "love.pem" ubuntu@ec2-35-161-20-42.us-west-2.compute.amazonaws.com:.`

> Q4. Can I transfer a local file to my remote AWS instance and name it
> `toture.md`?
> `scp -i "love.pem" ubuntu@ec2-35-161-20-42.us-west-2.compute.amazonaws.com:toture.md`

## Remember to STOP AWS instance !!

- On \< https://aws.ucsd.edu/ \>
- Find you running instance
- Click *Instance State* \> *Stop*

This will “suspend” so we stop being charged

# GitHub CoPilot Play

``` r
# Make a vector x with 1:5
x <- 1:5

#Add 10 to x
x + 10 
```

    [1] 11 12 13 14 15

Plot x

``` r
plot(x) 
```

![](class-16-lab_files/figure-commonmark/unnamed-chunk-2-1.png)

q: what is definition of variance? variance is a statistical measure
that represents the degree of spread or dispersion of a set of values.
It quantifies how much the values in a dataset differ from the mean
(average) of that dataset. A higher variance indicates that the data
points are more spread out from the mean, while a lower variance
indicates that they are closer to the mean. Variance is calculated as
the average of the squared differences between each data point and the
mean.

## Practice” Calculate GC content with Copilot.

> Q. Write an R function called `gc_content()` with the help of GitHub
> Copilot.

First make a test nucleotide sequence where i know what the answer
should be?

``` r
s1 <- "ATGC"
```

Now we can calculate the GC content of this sequence. The GC content is
the percentage of nucleotides in a DNA sequence that are either guanine
(G) or cytosine (C).

``` r
gc_content <- function(sequence) {
  # Convert the sequence to uppercase to ensure consistency
  sequence <- toupper(sequence)
  
  # Count the number of G and C nucleotides
  g_count <- sum(strsplit(sequence, "")[[1]] == "G")
  c_count <- sum(strsplit(sequence, "")[[1]] == "C")
  
  # Calculate the total length of the sequence
  total_length <- nchar(sequence)
  
  # Calculate GC content as a percentage
  gc_percentage <- ((g_count + c_count) / total_length) * 100
  
  return(gc_percentage)
}
```

``` r
gc_content(s1)  # This should return 50, since there are 2 G/C out of 4 total nucleotides
```

    [1] 50

Test on a larger sequence `s2` that is 30 characters long and has a
known GC content of 50%:

``` r
s2 <- "ATGCATGCATGCATGCATGCATGCATGC"
nchar(s2)  # This should return 30
```

    [1] 28

``` r
gc_content(s2)  # This should return 50, since there are 15 G/C out of 30 total nucleotides
```

    [1] 50
