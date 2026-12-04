# Class 15: Using AWS Instances
Pei Chen

nano: a very basic text editor pwd: print working directory ls: list
files and dirs cd: change dir rm: remove (i.e. delete) cp: copy files or
dirs `cp SOURCE DEST` mv: move files or dirs `mv SOURCE DEST`(rename)
less: view files (scrollable) q (quit/exit)

    KEY=~/Downloads/bggn213_penny.pem
    SERVER=ubuntu@ec2-35-81-165-144.us-west-2.compute.amazonaws.com

    ssh -i $KEY $SERVER                                     ##log in 
    scp -i $KEY $SERVER:/home/ubuntu/work/results.txt       ##copy file from server to local machine

> Q1.What does the star character accomplish in `gunzip *.faa.gz`
> command here?

The \* is a wildcard. It matches any characters, so this one command
unzips every file ending in .faa.gz (all three files) at once.

> Q2. How many sequences are in this mouse.1.protein.faa file?

There are 57,055 sequences in the mouse.1.protein.faa file. I determined
this by running `grep -c ">" mouse.1.protein.faa` in the terminal. Each
FASTA sequence has a header line beginning with `>`, so counting these
lines gives the number of sequences.

> Q3. What happens if you run the above head command without the \>
> mm-first.fa part?

The first 11 lines are printed to the terminal instead of being written
to mm-first.fa.

> Q4. What happens if you were to use two ‘\>’ symbols (i.e. \>\>
> mm-first.fa)?

Using \>\> appends the output to the end of mm-first.fa without
overwriting its existing contents. If the file does not exist, it is
created.

> Q5. How would you determine how many sequences are in the mm-second.fa
> file?

The file mm-second.fa contains 95 sequences. I determined this by
running `grep -c "^>" mm-second.fa` in the terminal to count the header
lines beginning with `>`. Each header line represents one sequence.

> Q6. From reading your results into R how many alignments did we
> generate statistics for in total?

``` r
res <- read.delim("results.txt", header = FALSE)

colnames(res) <- c(
  "qseqid", "sseqid", "pident",
  "length", "mismatch", "gapopen",
  "qstart", "qend", "sstart",
  "send", "evalue", "bitscore"
)

nrow(res)
```

    [1] 52447

A total of 52447 alignment records were generated. Each row represents
one alignment record.

> Q7. Using the ggplot2 package make a histogram of the bitscore values.
> What do you notice here? Recall that larger bitscores are better. What
> are the 6 number summary statistics of these bitscore values?

``` r
library(ggplot2)

ggplot(res, aes(x = bitscore)) +
  geom_histogram(bins = 30) +
  labs(x = "Bit score", y = "Count")
```

![](class15_files/figure-commonmark/unnamed-chunk-2-1.png)

``` r
summary(res$bitscore)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
       26.2   184.0   225.0   223.3   266.0   897.0 

The bit score distribution is right-skewed, with most values
concentrated between approximately 150 and 300 and a long tail toward
higher scores. The six summary statistics are shown in the output above.

> Q8. From a new plot determine if there is a straightforward
> relationship between percent identity (pident) and bitscore (bitscore)
> for the alignments we generated (i.e. a plot of pident vs bitscore)?

``` r
ggplot(res, aes(x = pident, y = bitscore)) +
  geom_point(alpha = 0.1) +
  labs(x = "Percent identity", y = "Bit score")
```

![](class15_files/figure-commonmark/unnamed-chunk-3-1.png)

There is no simple one-to-one relationship between percent identity and
bit score. Alignments with similar percent identity can have different
bit scores because bit scores also depend on alignment length, amino
acid substitutions, and gap penalties.

> Q9. Finally, generate the following plot with associated trend line?

``` r
ggplot(res, aes(x = pident * length, y = bitscore)) +
  geom_point(alpha = 0.1) +
  geom_smooth(method = "lm", se = FALSE, color = "red") +
  labs(
    x = "Percent Identity * Alignment Length",
    y = "Bit Score"
  )
```

    `geom_smooth()` using formula = 'y ~ x'

![](class15_files/figure-commonmark/unnamed-chunk-4-1.png)

Bit score shows a stronger positive relationship with percent identity
multiplied by alignment length than with percent identity alone.

`qend - qstart` omits one endpoint and does not count gaps in the query.
The `length` column records the total number of alignment columns,
including gaps.

> Q10. Can you generate a similar plot with -log(evalue) on the y-axis?
> Why do we typically work with -log values in this case? Note that an
> E-value of exactly 0 gives Inf here, so those points will be dropped
> from your plot.

``` r
res.nonzero <- res[res$evalue > 0, ]

ggplot(res.nonzero, aes(x = pident * length, y = -log(evalue))) +
  geom_point(alpha = 0.1) +
  geom_smooth(method = "lm", se = FALSE, color = "red") +
  labs(
    x = "Percent Identity * Alignment Length",
    y = "-log(E-value)"
  )
```

    `geom_smooth()` using formula = 'y ~ x'

![](class15_files/figure-commonmark/unnamed-chunk-5-1.png)

E-values span many orders of magnitude. Taking the negative logarithm
makes these values easier to visualize and makes smaller E-values
correspond to larger plotted values. Zero E-values were excluded because
`-log(0)` is infinite.
