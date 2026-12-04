# Class 06: R Functions
Pei Chen

## Background

All functions in R have at least 3 things:

- a*name* (we pick this and use it to call the function)
- input *arguments* (one or more comma seperated inputs)
- the *body* (the lines of R code that do the work of the function)

## A first function

Let’s write a function to add some numbers

``` r
add <- function(x,y=0,z=0){
  x + y + z
}
```

We can test it out

``` r
add(1,100)
```

    [1] 101

``` r
add(c(1,2,10),100)
```

    [1] 101 102 110

``` r
add(100)
```

    [1] 100

Function argument can be *required* or *optional*. This just means they
hava a default fall back value that is used if the user dose not supply
one(like our `y` input above)

What if I wanted to run our `add()` functions on three inputs?

R has the ability to take any number of inputs that you don’t have to
spell out like out `x`,`y` and `z` via `...` called “dots” or “elipses”
input argument.

We can explicitly output or **return** a value from a function with the
special function \`return()\`\`. It is often a good idea to use this
even though we might not need it.

## A DNA sequence generator

Write a wee function to generate random nucleotide sequences of a user
specified length.

A useful function to get us started here is the base R `sample()`
function.

``` r
sample(x=1:10,size = 1)
```

    [1] 9

Let’s make a random di-nucleotide sequence

``` r
sample(c("A","C","G","T"), size = 5, replace = TRUE)
```

    [1] "G" "A" "A" "T" "G"

This is our working “snipet” of code that does what we want to lets make
it a function.

``` r
generate_dna <- function(seqlength=25){
  sample(c("A","C","G","T"), size = seqlength, replace = TRUE)
}
```

``` r
generate_dna(6)
```

    [1] "T" "G" "C" "T" "A" "A"

``` r
x <- generate_dna(6)
```

### Optional format switch

At the minute our lovely function returns sequences like this “G” “G”
“A” “A” “C” “T” i.e. a multi element character vector with one
nucleotide per element of the vector.

We may want it to look like this “GGAACT”, which will likely be more
useful.

A base R function that might help us here is `paste()`

``` r
paste(x, collapse = "----")
```

    [1] "C----G----T----C----A----A"

``` r
generate_dna <- function(seqlength=25){
  n <- sample(c("A","C","G","T"), size = seqlength, replace = TRUE)
  paste(n, collapse = "-")
  }
```

``` r
generate_dna()
```

    [1] "G-C-A-T-C-T-C-T-T-T-T-T-A-C-C-A-A-A-G-C-C-T-C-A-A"

``` r
generate_dna <- function(seqlength=25, fasta=TRUE){
  
  n <- sample(c("A","C","G","T"), size = seqlength, replace = TRUE)
  cat("Hello...")
  
  if(fasta)
    {cat("...is it me your looking for...")
    n <- paste(n, collapse = "-")
  }
  
  n <- "I can see it your eyes"
  
  return(n)
  }
```

``` r
x <- generate_dna(6,fasta=TRUE)
```

    Hello......is it me your looking for...

``` r
x <- generate_dna(6,fasta=FALSE)
```

    Hello...

We want FASTA format like the rest of the world uses

> lend AGTCAT

``` r
generate_dna <- function(seqlength=25, fasta=TRUE){
  
  n <- sample(c("A","C","G","T"), size = seqlength, replace = TRUE)
  
  if(fasta){
    id <- paste(">len", seqlength, sep = "")
    n <- paste(n, collapse = "")
    
    cat(id, n, sep = "\n")
  }
  return(n)
}
```

``` r
generate_dna(6)
```

    >len6
    ATCCGC

    [1] "ATCCGC"

> Q. Write a function callede `generate_protein()` that makes random
> peptide sequences of a user specified lenghth in FASTA format?

``` r
aa <- c("S", "R", "L", "P", "T", "A", "V", "G", "I", "F",
        "Y", "C", "H", "Q", "N", "K", "D", "E", "M", "W")
```

``` r
generate_protein <- function(seqlength=25, fasta=TRUE){
  
  p <- sample(aa, size = seqlength, replace = TRUE)
  
  if(fasta){
    id <- paste(">len", seqlength)
    p <- paste(p, collapse = "")
    
    cat(id, p, sep = "\n")
    
  }
  return(p)
}
```

> Q. Write a function callede `generate_protein()` that makes random
> peptide sequences of a user specified lenghth in FASTA format?

``` r
x <- generate_protein(6)
```

    >len 6
    QNMWVK

``` r
x <- generate_protein(7)
```

    >len 7
    HYAEGGI

``` r
x <- generate_protein(8)
```

    >len 8
    ISPMPHMH

``` r
x <- generate_protein(9)
```

    >len 9
    ALNFPRGVV

``` r
x <- generate_protein(10)
```

    >len 10
    DPEVDQDHTD

``` r
x <- generate_protein(11)
```

    >len 11
    VANNDLSFLLK

``` r
x <- generate_protein(12)
```

    >len 12
    ILFGANKSGEAY

``` r
x <- generate_protein(13)
```

    >len 13
    PHMQPMASKAWFR

``` r
x <- generate_protein(14)
```

    >len 14
    HEVKYDLPVTFNKA

``` r
for(i in 6:13){
  x <- generate_protein(i)
}
```

    >len 6
    IMSTCC
    >len 7
    PKCHNLE
    >len 8
    IKIRLKSF
    >len 9
    VPVLMTDTF
    >len 10
    DYYAADVQIP
    >len 11
    FLTRPKLYGRN
    >len 12
    SHMIYQWYDDEE
    >len 13
    EPFINIVAWAQIQ

Another cery R specific way to do this is with the `sapply()` functions:

``` r
x <- sapply(6:13, generate_protein)
```

    >len 6
    LCESPY
    >len 7
    TQWHDTT
    >len 8
    CRMPVYGW
    >len 9
    FIHMPYLLD
    >len 10
    SMQSFWCIGD
    >len 11
    SFWVMWLAFFD
    >len 12
    IDGFADQKKFWK
    >len 13
    MLFINHWYYPSHY

> Q. Are these sequences unique in Nature. To test this we will BLASTp
> all of them against the NR dataset.

| Length | Sequence      | %Cov | %Ide  | Unique |
|--------|---------------|------|-------|--------|
| 6      | MPCTPH        | 100  | 100   | NO     |
| 7      | EIHIADK       | 100  | 100   | NO     |
| 8      | AISVYVNW      | 100  | 87.5  | YES    |
| 9      | GTCWNIKWF     | 78   | 100   | YES    |
| 10     | TPNAGLFLNW    | 100  | 76.92 | YES    |
| 11     | EKVTWNNDNRV   | 82   | 100   | YES    |
| 12     | QKCCNEWPQSEA  | 67   | 100   | YES    |
| 13     | PCTGQWWFFTKVD | 92   | 75    | YES    |

The lengths for unique sequences are 8, 9, 10, 11, 12, 13…

> Q.Connecting my findings to immunology.

Our BLASTp results suggest that the shorter peptides (6–7 amino acids)
were not unique in the NR database, while the peptides of 8–11 amino
acids were reported as unique. In immunology, peptides derived from
proteins can be presented by MHC molecules and recognized as epitopes by
T cells. Some short peptide sequences may therefore be shared with
naturally occurring proteins. However, a BLASTp match—or no match—alone
cannot tell us whether a peptide is immunogenic or will be recognized by
the immune system. We would need to examine antigen processing and MHC
binding, and ideally validate the result experimentally.
