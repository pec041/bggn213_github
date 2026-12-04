# Class 10: Candy Mini-Project
Pei Chen

## Background

Today is nearly Halloween so let’s get in the mood and analysis some
Halloween candy data from the website 538

## Data Import

538 make their “match-up” data available as a CSV file that we can read
into R

``` r
candy_file <- "candy-data.csv"

candy = read.csv(candy_file, row.names=1)
head(candy,10)
```

                       chocolate fruity caramel peanutyalmondy nougat
    100 Grand                  1      0       1              0      0
    3 Musketeers               1      0       0              0      1
    One dime                   0      0       0              0      0
    One quarter                0      0       0              0      0
    Air Heads                  0      1       0              0      0
    Almond Joy                 1      0       0              1      0
    Baby Ruth                  1      0       1              1      1
    Boston Baked Beans         0      0       0              1      0
    Candy Corn                 0      0       0              0      0
    Caramel Apple Pops         0      1       1              0      0
                       crispedricewafer hard bar pluribus sugarpercent pricepercent
    100 Grand                         1    0   1        0        0.732        0.860
    3 Musketeers                      0    0   1        0        0.604        0.511
    One dime                          0    0   0        0        0.011        0.116
    One quarter                       0    0   0        0        0.011        0.511
    Air Heads                         0    0   0        0        0.906        0.511
    Almond Joy                        0    0   1        0        0.465        0.767
    Baby Ruth                         0    0   1        0        0.604        0.767
    Boston Baked Beans                0    0   0        1        0.313        0.511
    Candy Corn                        0    0   0        1        0.906        0.325
    Caramel Apple Pops                0    0   0        0        0.604        0.325
                       winpercent
    100 Grand            66.97173
    3 Musketeers         67.60294
    One dime             32.26109
    One quarter          46.11650
    Air Heads            52.34146
    Almond Joy           50.34755
    Baby Ruth            56.91455
    Boston Baked Beans   23.41782
    Candy Corn           38.01096
    Caramel Apple Pops   34.51768

> Q1. How many different candy types are in this dataset?

``` r
dim(candy)
```

    [1] 85 12

> Q2. How many fruity candy types are in the dataset?

``` r
sum(candy$fruity)
```

    [1] 38

> Q3. What is your favorite candy (other than Twix) in the dataset and
> what is it’s winpercent value?

``` r
#rownames(candy)
```

``` r
candy["M&M's",]
```

          chocolate fruity caramel peanutyalmondy nougat crispedricewafer hard bar
    M&M's         1      0       0              0      0                0    0   0
          pluribus sugarpercent pricepercent winpercent
    M&M's        1        0.825        0.651   66.57458

``` r
candy["M&M's", ]$winpercent
```

    [1] 66.57458

> Q4. What is the winpercent value for “Kit Kat”?

``` r
candy["Kit Kat", ]$winpercent
```

    [1] 76.7686

> Q5. What is the winpercent value for “Tootsie Roll Snack Bars”?

``` r
candy["Tootsie Roll Snack Bars", ]$winpercent
```

    [1] 49.6535

## Exploratory Analysis

``` r
skimr::skim(candy)
```

|                                                  |       |
|:-------------------------------------------------|:------|
| Name                                             | candy |
| Number of rows                                   | 85    |
| Number of columns                                | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_   |       |
| Column type frequency:                           |       |
| numeric                                          | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |       |
| Group variables                                  | None  |

Data summary

**Variable type: numeric**

| skim_variable | n_missing | complete_rate | mean | sd | p0 | p25 | p50 | p75 | p100 | hist |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---|
| chocolate | 0 | 1 | 0.44 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| fruity | 0 | 1 | 0.45 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| caramel | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| peanutyalmondy | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| nougat | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| crispedricewafer | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| hard | 0 | 1 | 0.18 | 0.38 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| bar | 0 | 1 | 0.25 | 0.43 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| pluribus | 0 | 1 | 0.52 | 0.50 | 0.00 | 0.00 | 1.00 | 1.00 | 1.00 | ▇▁▁▁▇ |
| sugarpercent | 0 | 1 | 0.48 | 0.28 | 0.01 | 0.22 | 0.47 | 0.73 | 0.99 | ▇▇▇▇▆ |
| pricepercent | 0 | 1 | 0.47 | 0.29 | 0.01 | 0.26 | 0.47 | 0.65 | 0.98 | ▇▇▇▇▆ |
| winpercent | 0 | 1 | 50.32 | 14.71 | 22.45 | 39.14 | 47.83 | 59.86 | 84.18 | ▃▇▆▅▂ |

``` r
library("skimr")
skim(candy)
```

|                                                  |       |
|:-------------------------------------------------|:------|
| Name                                             | candy |
| Number of rows                                   | 85    |
| Number of columns                                | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_   |       |
| Column type frequency:                           |       |
| numeric                                          | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |       |
| Group variables                                  | None  |

Data summary

**Variable type: numeric**

| skim_variable | n_missing | complete_rate | mean | sd | p0 | p25 | p50 | p75 | p100 | hist |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---|
| chocolate | 0 | 1 | 0.44 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| fruity | 0 | 1 | 0.45 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| caramel | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| peanutyalmondy | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| nougat | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| crispedricewafer | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| hard | 0 | 1 | 0.18 | 0.38 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| bar | 0 | 1 | 0.25 | 0.43 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| pluribus | 0 | 1 | 0.52 | 0.50 | 0.00 | 0.00 | 1.00 | 1.00 | 1.00 | ▇▁▁▁▇ |
| sugarpercent | 0 | 1 | 0.48 | 0.28 | 0.01 | 0.22 | 0.47 | 0.73 | 0.99 | ▇▇▇▇▆ |
| pricepercent | 0 | 1 | 0.47 | 0.29 | 0.01 | 0.26 | 0.47 | 0.65 | 0.98 | ▇▇▇▇▆ |
| winpercent | 0 | 1 | 50.32 | 14.71 | 22.45 | 39.14 | 47.83 | 59.86 | 84.18 | ▃▇▆▅▂ |

> Q6. Is there any variable/column that looks to be on a different scale
> to the majority of the other columns in the dataset?

The winpercent column uses a 0–100 scale, whereas most other columns use
a 0–1 scale.

> Q7. What do you think a zero and one represent for the
> candy\$chocolate column?

It’s a binary variable, 0 indicates that the candy does not contain
chocolate, and 1 indicates that it does.

## Some Interesting Plots

> Q8. Plot a histogram of winpercent values using both base R and
> ggplot2.

``` r
hist(candy$winpercent)
```

![](Class-10：Candy-mini-project-_files/figure-commonmark/unnamed-chunk-11-1.png)

``` r
library(ggplot2)

ggplot(candy) + 
  aes(winpercent) +
  geom_histogram(binwidth = 10, col= "black", fill = "pink")
```

![](Class-10：Candy-mini-project-_files/figure-commonmark/unnamed-chunk-12-1.png)

> Q9. Is the distribution of winpercent values symmetrical?

No. The distribution is slightly right-skewed, with a longer tail toward
higher winpercent values.

``` r
summary(candy$winpercent)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      22.45   39.14   47.83   50.32   59.86   84.18 

> Q10. Is the center of the distribution above or below 50%?

``` r
mean(candy$winpercent)
```

    [1] 50.31676

``` r
median(candy$winpercent)
```

    [1] 47.82975

The center is below 50%, with a median of approximately 47.83%.

> Q11. On average is chocolate candy higher or lower ranked than fruit
> candy?

``` r
choc <- candy$winpercent[candy$chocolate == 1]
fruit <- candy$winpercent[candy$fruity == 1]

mean(choc)
```

    [1] 60.92153

``` r
mean(fruit)
```

    [1] 44.11974

``` r
choc.inds <- as.logical(candy$chocolate)
choc.win <- candy[choc.inds, ]$winpercent

summary(choc.win)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      34.72   50.35   60.80   60.92   70.74   84.18 

Chocolate candy is higher ranked on average, with a mean winpercent of
60.92%, compared with 44.12% for fruity candy.

> Q12. Is this difference statistically significant?

``` r
t.test(choc, fruit)
```

        Welch Two Sample t-test

    data:  choc and fruit
    t = 6.2582, df = 68.882, p-value = 2.871e-08
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
     11.44563 22.15795
    sample estimates:
    mean of x mean of y 
     60.92153  44.11974 

Yes. Welch’s two-sample t-test gives a p-value of approximately 2.87 ×
10⁻⁸, which is below 0.05.

## Overall Candy Rankings

> Q13. What are the five least liked candy types in this set?

Nik L Nip、Boston Baked Beans、Chiclets、Super Bubble、Jawbusters。

``` r
head(candy[order(candy$winpercent), ], n = 5)
```

                       chocolate fruity caramel peanutyalmondy nougat
    Nik L Nip                  0      1       0              0      0
    Boston Baked Beans         0      0       0              1      0
    Chiclets                   0      1       0              0      0
    Super Bubble               0      1       0              0      0
    Jawbusters                 0      1       0              0      0
                       crispedricewafer hard bar pluribus sugarpercent pricepercent
    Nik L Nip                         0    0   0        1        0.197        0.976
    Boston Baked Beans                0    0   0        1        0.313        0.511
    Chiclets                          0    0   0        1        0.046        0.325
    Super Bubble                      0    0   0        0        0.162        0.116
    Jawbusters                        0    1   0        1        0.093        0.511
                       winpercent
    Nik L Nip            22.44534
    Boston Baked Beans   23.41782
    Chiclets             24.52499
    Super Bubble         27.30386
    Jawbusters           28.12744

> Q14. What are the top 5 all time favorite candy types out of this set?

Reese’s Peanut Butter cup、Reese’s Miniatures、Twix、Kit Kat、Snickers。

``` r
head(candy[order(candy$winpercent, decreasing = TRUE), ], n = 5)
```

                              chocolate fruity caramel peanutyalmondy nougat
    Reese's Peanut Butter cup         1      0       0              1      0
    Reese's Miniatures                1      0       0              1      0
    Twix                              1      0       1              0      0
    Kit Kat                           1      0       0              0      0
    Snickers                          1      0       1              1      1
                              crispedricewafer hard bar pluribus sugarpercent
    Reese's Peanut Butter cup                0    0   0        0        0.720
    Reese's Miniatures                       0    0   0        0        0.034
    Twix                                     1    0   1        0        0.546
    Kit Kat                                  1    0   1        0        0.313
    Snickers                                 0    0   1        0        0.546
                              pricepercent winpercent
    Reese's Peanut Butter cup        0.651   84.18029
    Reese's Miniatures               0.279   81.86626
    Twix                             0.906   81.64291
    Kit Kat                          0.511   76.76860
    Snickers                         0.651   76.67378

> Q15. Make a first barplot of candy ranking based on winpercent values.

``` r
ggplot(candy) +
  aes(winpercent,
      reorder(row.names(candy), winpercent)) +
  geom_col()
```

![](Class-10：Candy-mini-project-_files/figure-commonmark/unnamed-chunk-21-1.png)

``` r
ggplot(candy) +
  aes(winpercent,
      reorder(row.names(candy), winpercent),
      fill = chocolate) +
  geom_col()
```

![](Class-10：Candy-mini-project-_files/figure-commonmark/unnamed-chunk-22-1.png)

Design my own color vector

``` r
my_cols <- rep("black", nrow(candy))
my_cols[ as.logical(candy$chocolate)] <- "chocolate"
my_cols[ as.logical(candy$bar)] <- "brown"
my_cols[ as.logical(candy$fruity)] <- "pink"

my_cols
```

     [1] "brown"     "brown"     "black"     "black"     "pink"      "brown"    
     [7] "brown"     "black"     "black"     "pink"      "brown"     "pink"     
    [13] "pink"      "pink"      "pink"      "pink"      "pink"      "pink"     
    [19] "pink"      "black"     "pink"      "pink"      "chocolate" "brown"    
    [25] "brown"     "brown"     "pink"      "chocolate" "brown"     "pink"     
    [31] "pink"      "pink"      "chocolate" "chocolate" "pink"      "chocolate"
    [37] "brown"     "brown"     "brown"     "brown"     "brown"     "pink"     
    [43] "brown"     "brown"     "pink"      "pink"      "brown"     "chocolate"
    [49] "black"     "pink"      "pink"      "chocolate" "chocolate" "chocolate"
    [55] "chocolate" "pink"      "chocolate" "black"     "pink"      "chocolate"
    [61] "pink"      "pink"      "chocolate" "pink"      "brown"     "brown"    
    [67] "pink"      "pink"      "pink"      "pink"      "black"     "black"    
    [73] "pink"      "pink"      "pink"      "chocolate" "chocolate" "brown"    
    [79] "pink"      "brown"     "pink"      "pink"      "pink"      "black"    
    [85] "chocolate"

> Q16. This is quite ugly, use the reorder() function to get the bars
> sorted by winpercent?

``` r
ggplot(candy) +
  aes(winpercent,
      reorder(row.names(candy), winpercent)) +
  geom_col(fill=my_cols) +
  ylab("")
```

![](Class-10：Candy-mini-project-_files/figure-commonmark/unnamed-chunk-24-1.png)

``` r
ggsave(filename = "barplot.png", 
       height=30, width= 15, units="cm")
```

![](barplot.png)

> Q17. What is the worst ranked chocolate candy?

Sixlets is the lowest-ranked chocolate candy

> Q18. What is the best ranked fruity candy?

Starburst is the highest-ranked fruity candy

> Q19. Which candy type is the highest ranked in terms of winpercent for
> the least money - i.e. offers the most bang for your buck?

Reese’s Miniatures offers the best value, with a high winpercent of
81.87% and a relatively low pricepercent of 0.279.

> Q20. What are the top 5 most expensive candy types in the dataset and
> of these which is the least popular?

The five most expensive candies returned are Nik L Nip, Nestle Smarties,
Ring pop, Hershey’s Krackel, and Hershey’s Milk Chocolate. Among these,
Nik L Nip is the least popular, with a winpercent of 22.45%.

``` r
ord <- order(candy$pricepercent, decreasing = TRUE)
head(candy[ord, c("pricepercent", "winpercent")], 5)
```

                             pricepercent winpercent
    Nik L Nip                       0.976   22.44534
    Nestle Smarties                 0.976   37.88719
    Ring pop                        0.965   35.29076
    Hershey's Krackel               0.918   62.28448
    Hershey's Milk Chocolate        0.918   56.49050

Plot of winpercent vs pricepercent - what is best candy to buy for
trick-or-treat?

``` r
my_cols[ as.logical(candy$fruity)] <- "red"

ggplot(candy) +
  aes(winpercent, pricepercent, 
     labels=row.names(candy)) +
  geom_point(col= my_cols) +
  geom_text()
```

![](Class-10：Candy-mini-project-_files/figure-commonmark/unnamed-chunk-27-1.png)

``` r
library(ggrepel)

ggplot(candy) +
  aes(winpercent, pricepercent, 
     labels=row.names(candy)) +
  geom_point(col= my_cols) +
  geom_text_repel(col=my_cols, max.overlaps = 7)
```

![](Class-10：Candy-mini-project-_files/figure-commonmark/unnamed-chunk-28-1.png)

## Correlation Analysis

> Q22. Examining this plot what two variables are anti-correlated
> (i.e. have minus values)?

Chocolate and fruity are negatively correlated, with a correlation
coefficient of approximately −0.742.

``` r
library(corrplot)
```

    corrplot 0.95 loaded

``` r
cij <- cor(candy)
cij
```

                      chocolate      fruity     caramel peanutyalmondy      nougat
    chocolate         1.0000000 -0.74172106  0.24987535     0.37782357  0.25489183
    fruity           -0.7417211  1.00000000 -0.33548538    -0.39928014 -0.26936712
    caramel           0.2498753 -0.33548538  1.00000000     0.05935614  0.32849280
    peanutyalmondy    0.3778236 -0.39928014  0.05935614     1.00000000  0.21311310
    nougat            0.2548918 -0.26936712  0.32849280     0.21311310  1.00000000
    crispedricewafer  0.3412098 -0.26936712  0.21311310    -0.01764631 -0.08974359
    hard             -0.3441769  0.39067750 -0.12235513    -0.20555661 -0.13867505
    bar               0.5974211 -0.51506558  0.33396002     0.26041960  0.52297636
    pluribus         -0.3396752  0.29972522 -0.26958501    -0.20610932 -0.31033884
    sugarpercent      0.1041691 -0.03439296  0.22193335     0.08788927  0.12308135
    pricepercent      0.5046754 -0.43096853  0.25432709     0.30915323  0.15319643
    winpercent        0.6365167 -0.38093814  0.21341630     0.40619220  0.19937530
                     crispedricewafer        hard         bar    pluribus
    chocolate              0.34120978 -0.34417691  0.59742114 -0.33967519
    fruity                -0.26936712  0.39067750 -0.51506558  0.29972522
    caramel                0.21311310 -0.12235513  0.33396002 -0.26958501
    peanutyalmondy        -0.01764631 -0.20555661  0.26041960 -0.20610932
    nougat                -0.08974359 -0.13867505  0.52297636 -0.31033884
    crispedricewafer       1.00000000 -0.13867505  0.42375093 -0.22469338
    hard                  -0.13867505  1.00000000 -0.26516504  0.01453172
    bar                    0.42375093 -0.26516504  1.00000000 -0.59340892
    pluribus              -0.22469338  0.01453172 -0.59340892  1.00000000
    sugarpercent           0.06994969  0.09180975  0.09998516  0.04552282
    pricepercent           0.32826539 -0.24436534  0.51840654 -0.22079363
    winpercent             0.32467965 -0.31038158  0.42992933 -0.24744787
                     sugarpercent pricepercent winpercent
    chocolate          0.10416906    0.5046754  0.6365167
    fruity            -0.03439296   -0.4309685 -0.3809381
    caramel            0.22193335    0.2543271  0.2134163
    peanutyalmondy     0.08788927    0.3091532  0.4061922
    nougat             0.12308135    0.1531964  0.1993753
    crispedricewafer   0.06994969    0.3282654  0.3246797
    hard               0.09180975   -0.2443653 -0.3103816
    bar                0.09998516    0.5184065  0.4299293
    pluribus           0.04552282   -0.2207936 -0.2474479
    sugarpercent       1.00000000    0.3297064  0.2291507
    pricepercent       0.32970639    1.0000000  0.3453254
    winpercent         0.22915066    0.3453254  1.0000000

``` r
corrplot(cij)
```

![](Class-10：Candy-mini-project-_files/figure-commonmark/unnamed-chunk-29-1.png)

``` r
cor(candy$chocolate, candy$fruity)
```

    [1] -0.7417211

> Q23. Use your corrplot result to make a prediction: which variables do
> you expect will have the largest contributions (i.e. loadings) to PC1
> (i.e., drive the most separation between candies along the first
> principal component)?

I expect chocolate, fruity, and bar to have large absolute loadings on
PC1, separating chocolate bars from fruity candies.

## Principal Component Analysis

``` r
pca <- prcomp(candy, scale=TRUE)
summary(pca)
```

    Importance of components:
                              PC1    PC2    PC3     PC4    PC5     PC6     PC7
    Standard deviation     2.0788 1.1378 1.1092 1.07533 0.9518 0.81923 0.81530
    Proportion of Variance 0.3601 0.1079 0.1025 0.09636 0.0755 0.05593 0.05539
    Cumulative Proportion  0.3601 0.4680 0.5705 0.66688 0.7424 0.79830 0.85369
                               PC8     PC9    PC10    PC11    PC12
    Standard deviation     0.74530 0.67824 0.62349 0.43974 0.39760
    Proportion of Variance 0.04629 0.03833 0.03239 0.01611 0.01317
    Cumulative Proportion  0.89998 0.93832 0.97071 0.98683 1.00000

``` r
ggplot(pca$x) +
  aes(PC1, PC2, labels=row.names(pca$x)) +
  geom_point(col= my_cols) +
geom_text_repel(col = my_cols)
```

![](Class-10：Candy-mini-project-_files/figure-commonmark/unnamed-chunk-32-1.png)

``` r
my_data <- cbind(candy, pca$x)
```

``` r
p <- ggplot(my_data) + 
        aes(PC1, PC2, 
            size=winpercent/100,  
            text=rownames(my_data),
            label=rownames(my_data)) +
        geom_point(col=my_cols)

p
```

![](Class-10：Candy-mini-project-_files/figure-commonmark/unnamed-chunk-34-1.png)

> Q24. Complete the code to generate the “Halloween Candy PCA Space Map”
> above. Be sure to have legable labels along with a plot title and
> subtitle:

``` r
p + geom_text_repel(size=3.3, col=my_cols, max.overlaps = 7)  + 
  theme(legend.position = "none") +
  labs(title = "Halloween Candy PCA Space Map",
    subtitle = "Candy similarities based on their features",
    x = "PC1",
    y = "PC2")
```

![](Class-10：Candy-mini-project-_files/figure-commonmark/unnamed-chunk-35-1.png)

``` r
library(plotly)
ggplotly(p)
```

And a nicer version with a plot title, subtitle, caption and point size
scaled by `winpercent` …

``` r
ggplot(pca$rotation) +
  aes(PC1,
      reorder(rownames(pca$rotation), PC1), 
      fill=PC1) + 
  geom_col()
```

![](Class-10：Candy-mini-project-_files/figure-commonmark/unnamed-chunk-37-1.png)

> Q25. Complete the code to generate the loadings plot above. What
> original variables are picked up strongly by PC1 in the positive
> direction? Do these make sense to you? Where did you see this
> relationship highlighted previously?

Fruity, pluribus, and hard have the strongest positive loadings on PC1.
This makes sense because fruity candies often come as multiple pieces
and may be hard candies. These relationships were previously shown in
the correlation matrix.

> Q26. Based on your exploratory analysis, correlation findings, and PCA
> results, what combination of characteristics appears to make a
> “winning” candy? How do these different analyses (visualization,
> correlation, PCA) support or complement each other in reaching this
> conclusion?

A winning candy tends to contain chocolate and come in bar form, often
with nuts or a crispy component. Ranking plots show which candies are
popular, correlations connect these features with winpercent, and PCA
summarizes the same pattern by separating chocolate bars from fruity
candies.

## Mystery Data Set Analysis

``` r
m <- read.csv("mystery.csv")
head(m)
```

         x    y    z
    1 40.6 28.3 -1.1
    2 40.1 30.4 -1.1
    3 40.7 31.1 -1.1
    4 42.0 30.4 -1.1
    5 43.5 28.3 -1.1
    6 37.5 28.3 14.5

``` r
p <- prcomp(m)
```

``` r
ggplot(p$x) +
  aes(PC1, PC2) +
  geom_point(col="steelblue")
```

![](Class-10：Candy-mini-project-_files/figure-commonmark/unnamed-chunk-40-1.png)

> Q27. Hmm… can you tell what the mystery dataset represents from this
> 3D plot? Hint: It is something that goes well with chocolate in
> Barry’s opnion.

The mystery dataset represents a teapot!!!

``` r
library(scatterplot3d)
scatterplot3d(m)
```

![](Class-10：Candy-mini-project-_files/figure-commonmark/unnamed-chunk-41-1.png)

``` r
cij <- cov(m)
cij
```

                 x           y           z
    x 2036.5727580 134.9131571  -0.2923907
    y  134.9131571 761.6970573   0.0343026
    z   -0.2923907   0.0343026 553.4070615

``` r
ans <- eigen(cij)

eigenval <- ans$values  
eigenvec <- ans$vectors  

round(cumsum(eigenval) / sum(eigenval) * 100, 2)
```

    [1]  61.18  83.49 100.00

> Q28. What percentage of the total variance is captured by the first
> two principal components together? Does this seem like enough to get a
> meaningful 2D representation of a 3D object?

The first two principal components capture 83.49% of the total variance.
This is enough to produce a recognizable 2D view of the teapot, although
some depth information is lost.

``` r
scores <- as.matrix(m) %*% eigenvec[, 1:2]

colnames(scores) <- c("PC1", "PC2")
```

``` r
ggplot(as.data.frame(scores)) +
  aes(PC1, -PC2) +
  geom_point() +
  coord_fixed()
```

![](Class-10：Candy-mini-project-_files/figure-commonmark/unnamed-chunk-45-1.png)

> Q29. What is the mystery dataset? Does it make sense that PCA was able
> to recover a recognizable 2D view from 3D data? What has been “lost”
> in the reduction from 3D to 2D?

The mystery dataset represents a teapot. The first two principal
components preserve 83.49% of the total variance, allowing a
recognizable 2D view. The projection loses information along the third
principal component, including depth, accounting for the remaining
16.51% of the variance.

``` r
p <- prcomp(m)
summary(p)
```

    Importance of components:
                               PC1     PC2     PC3
    Standard deviation     45.2846 27.3418 23.5246
    Proportion of Variance  0.6118  0.2230  0.1651
    Cumulative Proportion   0.6118  0.8349  1.0000

``` r
ggplot(p$x) +
  aes(PC1, PC2) +
  geom_point(size=2, col="steelblue", alpha=0.5) +
  labs(title="Mystery dataset: PCA projection",
       subtitle="3D structure recovered in 2D") +
  theme_bw()
```

![](Class-10：Candy-mini-project-_files/figure-commonmark/unnamed-chunk-47-1.png)

> Q30. Do the results from prcomp() match your manual eigen
> decomposition? The scores may differ in sign (direction) — this is
> normal and does not affect interpretation. Why do you think this is?

Yes, the variance explained matches the manual eigen decomposition.
Eigenvectors are defined up to a sign, so an eigenvector and its
negative represent the same axis. Reversing the sign mirrors the plot
without changing distances or the variance explained.
