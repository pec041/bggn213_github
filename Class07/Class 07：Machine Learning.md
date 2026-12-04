# Class 7: Machine Learning 1
Pei Chen

## Background

Today we will explore some unsupervised machine learning methods that
are very popular in bioinformatics, including clustering and
dimensionality reduction methods.

## K-means clustering

The main function in “base R” for K-means is called `kmeans()`.

Before going to deep let’s make up some data to cluster where we know
what the answer should be. For this we can use the `rnorm()` function:

``` r
rnorm(10)
```

     [1]  1.1613898 -1.2491989  0.3115714 -3.1177321 -0.4338471  0.5079266
     [7]  0.1959257 -1.9673723  0.5846282 -0.2183499

``` r
hist( rnorm(10000))
```

![](Class-07：Machine-Learning_files/figure-commonmark/unnamed-chunk-2-1.png)

> Q. Return 30 numbers cenrered at +3 and another 30 centered at -3:

``` r
x <- c( rnorm(30, mean=3),
        rnorm(30, mean=-3))

z <- cbind(x=x, y=rev(x))
plot(z)
```

![](Class-07：Machine-Learning_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
k <- kmeans(z, centers = 2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1 -2.904838  2.884265
    2  2.884265 -2.904838

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 72.92012 72.92012
     (between_SS / total_SS =  87.3 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

> Q. How do you get at the main clustering result (i.e. the “clustering
> vector” a.k.a. “membership vector” or “cluster”)

``` r
k$cluster
```

     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

> Q. Make a results figure showing our data colored by cluster
> membership and bouns points add the cluster centers in a different
> color.

``` r
plot(z, col=k$cluster)
points(k$centers, col="blue", pch=15, cex=2)
```

![](Class-07：Machine-Learning_files/figure-commonmark/unnamed-chunk-6-1.png)

> Q. Run K-means again and cluster into 4 grps and show the results
> figure as above.

``` r
k4 <- kmeans(z, centers = 4)
k4$cluster
```

     [1] 4 4 4 4 4 3 3 4 3 3 4 4 3 4 4 4 3 4 4 3 4 4 4 3 3 4 4 4 4 3 1 2 2 2 2 1 1 2
    [39] 2 2 2 2 2 1 2 2 2 1 2 2 1 1 2 2 1 1 2 2 2 2

``` r
plot(z, col=k4$cluster)
points(k4$centers, col="magenta",pch=15)
```

![](Class-07：Machine-Learning_files/figure-commonmark/unnamed-chunk-7-1.png)

> Q. Run kmeans with different values of `centers` between 1 and 10.

``` r
ans <- NULL

for(i in 1:10){
  #cat(i, "\n") 
  k <- kmeans(z, centers = i)
  ans <- c(ans, k$tot.withinss)
}
```

``` r
plot(ans, typ="o")
```

![](Class-07：Machine-Learning_files/figure-commonmark/unnamed-chunk-9-1.png)

## Hierarchical Clustering

The main function for Hierarchical Clustering in base R is called
`hclust()`

This function does not take our “row” data for clustering rather you
must provide it with a “distance matrix” computed from your data.

``` r
d <- dist(z)
hc <- hclust(d)
plot(hc)
```

![](Class-07：Machine-Learning_files/figure-commonmark/unnamed-chunk-10-1.png)

``` r
plot(hc)
abline(h=8, col="red")
```

![](Class-07：Machine-Learning_files/figure-commonmark/unnamed-chunk-11-1.png)

We can “cut” our tree at a give height to yield goupings(i.e. clusters).
In R we do this with the `cutree()`

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

We can also run `cutree()` with `k=2` instead of a give `h=` height
value.

``` r
grps <- cutree(hc,k=2)
grps
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

> Q. Make a results figure of our data `z` colored by our Hierarchical
> Clustering results:

``` r
url <- "https://tinyurl.com/UK-foods"
x <- read.csv(url, row.names = 1)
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

## Principal component Analysis (PCA)

Here we play with some silly data on the unhealthy eating havits of
folks from the UK.

### Data import

``` r
barplot(as.matrix(x), beside=F, col=rainbow(nrow(x)))
```

![](Class-07：Machine-Learning_files/figure-commonmark/unnamed-chunk-15-1.png)

A plot that is somewhat useful is a pairs plot:

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](Class-07：Machine-Learning_files/figure-commonmark/unnamed-chunk-16-1.png)

For a heatmap we can use the **pheatmap** package and install it with
`install.packages("pheatmap")`

``` r
library(pheatmap)

pheatmap(x)
```

![](Class-07：Machine-Learning_files/figure-commonmark/unnamed-chunk-17-1.png)

## PCA to the rescue

The main function in “base R” for PCA is called `prcomp()`

For this function we will want to take the transpose of our data so we
analyze the foods.

``` r
pca <- prcomp(t(x))
```

We can see how well our PCs are doing:

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

``` r
library(ggplot2)
```

Let’s make our main PC plot results figure:

``` r
ggplot(pca$x) + 
  aes(PC1, PC2, label = rownames(pca$x)) +
  geom_point(col=c("orange","red","blue","darkgreen")) +
  geom_text()
```

![](Class-07：Machine-Learning_files/figure-commonmark/unnamed-chunk-21-1.png)

Finally, let’s plot the variable “loadings” i.e. how the original
variable contribute to the PC1.

``` r
ggplot(pca$rotation) +
  aes(PC1, row.names(pca$rotation)) +
  geom_col()
```

![](Class-07：Machine-Learning_files/figure-commonmark/unnamed-chunk-22-1.png)
