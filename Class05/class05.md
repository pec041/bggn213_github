# Class 05: Data Viz with ggplot
Pei Chen (200484198)

- [Background](#background)
  - [Comparing base graphics with
    ggplot.](#comparing-base-graphics-with-ggplot)
- [Gene ExpressionPlot](#gene-expressionplot)
- [The GapMinder data](#the-gapminder-data)

## Background

Today we are going to learn all about the **ggplot2** package in R.

There are tones of graphics packages in R. These include “base R
graphics” (like the ‘plot()’ function we used last day) and add on
package like **ggplot2**.

### Comparing base graphics with ggplot.

We can use the in-built data frame ‘cars’ to play with plotting;

``` r
head(cars,3)
```

      speed dist
    1     4    2
    2     4   10
    3     7    4

``` r
plot(cars)
```

![](class05_files/figure-commonmark/unnamed-chunk-2-1.png)

Now with ggplot: First I need to install the package with
‘install.packages()’

> I do not want to run ‘install.packages(“ggplot2”)’ in mu quarto
> document as this will result me me -re-installing the package
> everytime I render my report.

Every time I want to use a function from a given package I need to load
it up with a `library()` call:

``` r
library(ggplot2)
ggplot(cars)
```

![](class05_files/figure-commonmark/unnamed-chunk-3-1.png)

Every ggplot needs at least 3 things:

- the **data** (data.frame we want to plot from)
- the **aesthetics** (how the colums of the data map to the plot)
- the **geom** (how you want the plot draw, points, lines, etc.)

``` r
ggplot(data=cars) +
  aes(x=speed, y=dist) +
  geom_point() +
  geom_smooth(method="lm") + 
  theme_bw() +
  labs(x="Speed (MPH)",
       y="Stopping Distance (ft)",
       title="Silly plot of Stopping Distance" )
```

    `geom_smooth()` using formula = 'y ~ x'

![](class05_files/figure-commonmark/unnamed-chunk-4-1.png)

## Gene ExpressionPlot

Read the data from online:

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
table(genes$State)
```

          down unchanging         up 
            72       4997        127 

``` r
ggplot(genes) +
  aes(x=Condition1, y=Condition2, colour = State) + 
  geom_point() + 
  scale_colour_manual( values=c("green","gray","purple") ) + 
  labs(x="Control(no drug)",
       y="Drug treated",
       title="Gene expression changes upon drug treatment",
       subtitle="GLP-1 inhibitor from Novo")
```

![](class05_files/figure-commonmark/unnamed-chunk-8-1.png)

``` r
myplot <- ggplot(genes) +
  aes(x=Condition1, y=Condition2, colour = State) + 
  geom_point() + 
  scale_colour_manual( values=c("green","gray","purple") ) + 
  labs(x="Control(no drug)",
       y="Drug treated",
       title="Gene expression changes upon drug treatment",
       subtitle="GLP-1 inhibitor from Novo")
```

We can install extra packages with `instal.packages()` like theam
packages for spongebob colors or actually useful ones like **patchwork**
for combining plots;

``` r
library(patchwork)

p1 <- ggplot(mtcars) + geom_point(aes(mpg, disp))
p2 <- ggplot(mtcars) + geom_boxplot(aes(gear, disp, group = gear))
p3 <- ggplot(mtcars) + geom_smooth(aes(disp, qsec))
p4 <- ggplot(mtcars) + geom_bar(aes(carb))

# Use patchwork to combine them here:
(p1 | p2 | p3) /
      p4
```

    `geom_smooth()` using method = 'loess' and formula = 'y ~ x'

![](class05_files/figure-commonmark/unnamed-chunk-10-1.png)

``` r
p1 / (p2 | p3 | p4)
```

    `geom_smooth()` using method = 'loess' and formula = 'y ~ x'

![](class05_files/figure-commonmark/unnamed-chunk-11-1.png)

``` r
myplot + 
  facet_wrap(~State)
```

![](class05_files/figure-commonmark/unnamed-chunk-12-1.png)

> Q. How many genes are in this dataset?

``` r
nrow(genes)
```

    [1] 5196

> Q. How many are “up” regulated?

``` r
#sum( genes$State == "up") 
sum( genes$State == "up") 
```

    [1] 127

``` r
#table(genes$State == "up") how many time it shows
table(genes$State == "up")
```

    FALSE  TRUE 
     5069   127 

``` r
#genes$State
```

> Q. What precentage of genes are “down” regulated?

``` r
#sum(genes$State == "down")
#sum(genes$State == "down")/nrow(genes) + ncol(genes)
n.total <- nrow(genes)
n.down <- sum(genes$State == "down")

ans  <- round( n.down/n.total * 100, 4)
ans
```

    [1] 1.3857

The percentage of down genes is 1.3857 % and that is that…

## The GapMinder data

The gapmider dataset is rather famous and has lots of stuff we can plot;

``` r
# File location online
url <- "https://raw.githubusercontent.com/jennybc/gapminder/master/inst/extdata/gapminder.tsv"

gapminder <- read.delim(url)
```

Have a wee peak;

``` r
head(gapminder)
```

          country continent year lifeExp      pop gdpPercap
    1 Afghanistan      Asia 1952  28.801  8425333  779.4453
    2 Afghanistan      Asia 1957  30.332  9240934  820.8530
    3 Afghanistan      Asia 1962  31.997 10267083  853.1007
    4 Afghanistan      Asia 1967  34.020 11537966  836.1971
    5 Afghanistan      Asia 1972  36.088 13079460  739.9811
    6 Afghanistan      Asia 1977  38.438 14880372  786.1134

> Q. How many data entries are there in this dataset?

``` r
nrow(gapminder)
```

    [1] 1704

> Q. How many countries are in this dataset?

``` r
length(unique(gapminder$country))
```

    [1] 142

``` r
ggplot(gapminder) + 
  aes(gdpPercap, lifeExp, colour=continent) + 
  geom_point(alpha = 0.3)
```

![](class05_files/figure-commonmark/unnamed-chunk-20-1.png)

Break out a facet per continent

``` r
ggplot(gapminder) + 
  aes(gdpPercap, lifeExp, colour=continent) + 
  geom_point(alpha = 0.3) +
  facet_wrap(~continent)
```

![](class05_files/figure-commonmark/unnamed-chunk-21-1.png)

Histograms of

``` r
ggplot(gapminder) + 
  aes(lifeExp, fill = continent) + 
  geom_histogram(alpha=0.7)
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](class05_files/figure-commonmark/unnamed-chunk-22-1.png)

``` r
ggplot(gapminder) + 
  aes(lifeExp, fill = continent) + 
  geom_boxplot(alpha=0.6)
```

![](class05_files/figure-commonmark/unnamed-chunk-23-1.png)
