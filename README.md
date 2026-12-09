README
================

# Exploratory Data Analysis of Wine Quality

## 1. Business Understanding

This project looks at how the chemical properties of wine relate to its quality rating. Factors like acidity, alcohol, and sugar may help explain why some wines receive higher scores than others.

I use the UCI Wine Quality Dataset, which includes Portuguese red and white Vinho Verde wines, to look for patterns in these relationships. Understanding these patterns could help wine producers identify which characteristics are worth paying attention to when checking quality.

Previous research gives me a starting point for what to expect. Cortez et al. (2009) studied these same wines and found that alcohol was one of the important characteristics in predicting quality ratings. They also noted that higher alcohol levels generally tended to be linked with higher quality. Because of this, my first hypothesis is that wines with more alcohol will tend to have higher quality ratings. This does not mean that simply increasing the alcohol would make a wine better.

I also wanted to look at volatile acidity. According to the Australian Wine Research Institute, volatile acidity is mainly related to acetic acid, which can give wine a vinegar-like smell when its level becomes too high. That is why I expect higher volatile acidity to be associated with lower quality scores. The Wine & Spirit Education Trust explains that acidity in general also helps give wine freshness and balance, so it is important to distinguish normal acidity from **volatile acidity**, which is the specific variable I am testing here.

Finally, Cortez et al. (2009) found that the importance of chemical characteristics was not identical for red and white wines. This made me interested in comparing them rather than assuming that every variable relates to quality in the same way for both types.

I focused on three main research questions:

1.  Is higher alcohol content associated with higher wine quality?
2.  Do wines with higher volatile acidity tend to receive lower quality ratings?
3.  Are the characteristics associated with wine quality different for red and white wines?

These questions guide the graphs and statistical tests below.

### Sources

- [UCI Machine Learning Repository: Wine Quality](https://archive.ics.uci.edu/dataset/186/wine+quality)
- [Cortez et al. (2009), *Modeling wine preferences by data mining from physicochemical properties*](https://doi.org/10.1016/j.dss.2009.05.016)
- [Australian Wine Research Institute: Wine flavours, faults and taints](https://www.awri.com.au/industry_support/winemaking_resources/sensory_assessment/recognition-of-wine-faults-and-taints/wine_faults/)
- [Wine & Spirit Education Trust: Understanding Acidity in Wine](https://www.wsetglobal.com/news-insights/insight-opinion/understanding-acidity-in-wine)

## 2. Data Understanding

The UCI Wine Quality Dataset contains information on 6,497 Portuguese wines, including 1,599 red wines and 4,898 white wines. Each dataset contains 12 variables: 11 physicochemical characteristics and one wine quality rating.

I first checked the variables, their types, and summary statistics before doing the analysis.

``` r
red_wine <- read.csv("winequality-red.csv", sep = ";")
white_wine <- read.csv("winequality-white.csv", sep = ";")

dim(red_wine)
```

    ## [1] 1599   12

``` r
dim(white_wine)
```

    ## [1] 4898   12

``` r
names(red_wine)
```

    ##  [1] "fixed.acidity"        "volatile.acidity"     "citric.acid"         
    ##  [4] "residual.sugar"       "chlorides"            "free.sulfur.dioxide" 
    ##  [7] "total.sulfur.dioxide" "density"              "pH"                  
    ## [10] "sulphates"            "alcohol"              "quality"

``` r
str(red_wine)
```

    ## 'data.frame':    1599 obs. of  12 variables:
    ##  $ fixed.acidity       : num  7.4 7.8 7.8 11.2 7.4 7.4 7.9 7.3 7.8 7.5 ...
    ##  $ volatile.acidity    : num  0.7 0.88 0.76 0.28 0.7 0.66 0.6 0.65 0.58 0.5 ...
    ##  $ citric.acid         : num  0 0 0.04 0.56 0 0 0.06 0 0.02 0.36 ...
    ##  $ residual.sugar      : num  1.9 2.6 2.3 1.9 1.9 1.8 1.6 1.2 2 6.1 ...
    ##  $ chlorides           : num  0.076 0.098 0.092 0.075 0.076 0.075 0.069 0.065 0.073 0.071 ...
    ##  $ free.sulfur.dioxide : num  11 25 15 17 11 13 15 15 9 17 ...
    ##  $ total.sulfur.dioxide: num  34 67 54 60 34 40 59 21 18 102 ...
    ##  $ density             : num  0.998 0.997 0.997 0.998 0.998 ...
    ##  $ pH                  : num  3.51 3.2 3.26 3.16 3.51 3.51 3.3 3.39 3.36 3.35 ...
    ##  $ sulphates           : num  0.56 0.68 0.65 0.58 0.56 0.56 0.46 0.47 0.57 0.8 ...
    ##  $ alcohol             : num  9.4 9.8 9.8 9.8 9.4 9.4 9.4 10 9.5 10.5 ...
    ##  $ quality             : int  5 5 5 6 5 5 5 7 7 5 ...

``` r
str(white_wine)
```

    ## 'data.frame':    4898 obs. of  12 variables:
    ##  $ fixed.acidity       : num  7 6.3 8.1 7.2 7.2 8.1 6.2 7 6.3 8.1 ...
    ##  $ volatile.acidity    : num  0.27 0.3 0.28 0.23 0.23 0.28 0.32 0.27 0.3 0.22 ...
    ##  $ citric.acid         : num  0.36 0.34 0.4 0.32 0.32 0.4 0.16 0.36 0.34 0.43 ...
    ##  $ residual.sugar      : num  20.7 1.6 6.9 8.5 8.5 6.9 7 20.7 1.6 1.5 ...
    ##  $ chlorides           : num  0.045 0.049 0.05 0.058 0.058 0.05 0.045 0.045 0.049 0.044 ...
    ##  $ free.sulfur.dioxide : num  45 14 30 47 47 30 30 45 14 28 ...
    ##  $ total.sulfur.dioxide: num  170 132 97 186 186 97 136 170 132 129 ...
    ##  $ density             : num  1.001 0.994 0.995 0.996 0.996 ...
    ##  $ pH                  : num  3 3.3 3.26 3.19 3.19 3.26 3.18 3 3.3 3.22 ...
    ##  $ sulphates           : num  0.45 0.49 0.44 0.4 0.4 0.44 0.47 0.45 0.49 0.45 ...
    ##  $ alcohol             : num  8.8 9.5 10.1 9.9 9.9 10.1 9.6 8.8 9.5 11 ...
    ##  $ quality             : int  6 6 6 6 6 6 6 6 6 6 ...

### Variable Descriptions

Both datasets contain the same 12 variables. Eleven variables describe the physicochemical properties of wine, while the quality variable represents a sensory quality rating.

| Variable | Description | Measurement Type |
|----|----|----|
| Fixed Acidity | Concentration of nonvolatile acids in wine | Ratio |
| Volatile Acidity | Concentration of volatile acids, mainly acetic acid | Ratio |
| Citric Acid | Amount of citric acid present | Ratio |
| Residual Sugar | Sugar remaining after fermentation | Ratio |
| Chlorides | Salt concentration in wine | Ratio |
| Free Sulfur Dioxide | Amount of sulfur dioxide available to protect wine | Ratio |
| Total Sulfur Dioxide | Total amount of sulfur dioxide present | Ratio |
| Density | Mass per unit volume of wine | Ratio |
| pH | Measure of acidity or alkalinity | Interval |
| Sulphates | Concentration of potassium sulphate | Ratio |
| Alcohol | Percentage of alcohol by volume | Ratio |
| Quality | Sensory quality rating on a scale of 0 to 10 | Ordinal |

R stores most variables as numeric values. Quality is stored as an integer, but it is ordinal because the scores have an order.

``` r
colSums(is.na(red_wine))
```

    ##        fixed.acidity     volatile.acidity          citric.acid 
    ##                    0                    0                    0 
    ##       residual.sugar            chlorides  free.sulfur.dioxide 
    ##                    0                    0                    0 
    ## total.sulfur.dioxide              density                   pH 
    ##                    0                    0                    0 
    ##            sulphates              alcohol              quality 
    ##                    0                    0                    0

``` r
colSums(is.na(white_wine))
```

    ##        fixed.acidity     volatile.acidity          citric.acid 
    ##                    0                    0                    0 
    ##       residual.sugar            chlorides  free.sulfur.dioxide 
    ##                    0                    0                    0 
    ## total.sulfur.dioxide              density                   pH 
    ##                    0                    0                    0 
    ##            sulphates              alcohol              quality 
    ##                    0                    0                    0

``` r
summary(red_wine)
```

    ##  fixed.acidity   volatile.acidity  citric.acid    residual.sugar  
    ##  Min.   : 4.60   Min.   :0.1200   Min.   :0.000   Min.   : 0.900  
    ##  1st Qu.: 7.10   1st Qu.:0.3900   1st Qu.:0.090   1st Qu.: 1.900  
    ##  Median : 7.90   Median :0.5200   Median :0.260   Median : 2.200  
    ##  Mean   : 8.32   Mean   :0.5278   Mean   :0.271   Mean   : 2.539  
    ##  3rd Qu.: 9.20   3rd Qu.:0.6400   3rd Qu.:0.420   3rd Qu.: 2.600  
    ##  Max.   :15.90   Max.   :1.5800   Max.   :1.000   Max.   :15.500  
    ##    chlorides       free.sulfur.dioxide total.sulfur.dioxide    density      
    ##  Min.   :0.01200   Min.   : 1.00       Min.   :  6.00       Min.   :0.9901  
    ##  1st Qu.:0.07000   1st Qu.: 7.00       1st Qu.: 22.00       1st Qu.:0.9956  
    ##  Median :0.07900   Median :14.00       Median : 38.00       Median :0.9968  
    ##  Mean   :0.08747   Mean   :15.87       Mean   : 46.47       Mean   :0.9967  
    ##  3rd Qu.:0.09000   3rd Qu.:21.00       3rd Qu.: 62.00       3rd Qu.:0.9978  
    ##  Max.   :0.61100   Max.   :72.00       Max.   :289.00       Max.   :1.0037  
    ##        pH          sulphates         alcohol         quality     
    ##  Min.   :2.740   Min.   :0.3300   Min.   : 8.40   Min.   :3.000  
    ##  1st Qu.:3.210   1st Qu.:0.5500   1st Qu.: 9.50   1st Qu.:5.000  
    ##  Median :3.310   Median :0.6200   Median :10.20   Median :6.000  
    ##  Mean   :3.311   Mean   :0.6581   Mean   :10.42   Mean   :5.636  
    ##  3rd Qu.:3.400   3rd Qu.:0.7300   3rd Qu.:11.10   3rd Qu.:6.000  
    ##  Max.   :4.010   Max.   :2.0000   Max.   :14.90   Max.   :8.000

``` r
summary(white_wine)
```

    ##  fixed.acidity    volatile.acidity  citric.acid     residual.sugar  
    ##  Min.   : 3.800   Min.   :0.0800   Min.   :0.0000   Min.   : 0.600  
    ##  1st Qu.: 6.300   1st Qu.:0.2100   1st Qu.:0.2700   1st Qu.: 1.700  
    ##  Median : 6.800   Median :0.2600   Median :0.3200   Median : 5.200  
    ##  Mean   : 6.855   Mean   :0.2782   Mean   :0.3342   Mean   : 6.391  
    ##  3rd Qu.: 7.300   3rd Qu.:0.3200   3rd Qu.:0.3900   3rd Qu.: 9.900  
    ##  Max.   :14.200   Max.   :1.1000   Max.   :1.6600   Max.   :65.800  
    ##    chlorides       free.sulfur.dioxide total.sulfur.dioxide    density      
    ##  Min.   :0.00900   Min.   :  2.00      Min.   :  9.0        Min.   :0.9871  
    ##  1st Qu.:0.03600   1st Qu.: 23.00      1st Qu.:108.0        1st Qu.:0.9917  
    ##  Median :0.04300   Median : 34.00      Median :134.0        Median :0.9937  
    ##  Mean   :0.04577   Mean   : 35.31      Mean   :138.4        Mean   :0.9940  
    ##  3rd Qu.:0.05000   3rd Qu.: 46.00      3rd Qu.:167.0        3rd Qu.:0.9961  
    ##  Max.   :0.34600   Max.   :289.00      Max.   :440.0        Max.   :1.0390  
    ##        pH          sulphates         alcohol         quality     
    ##  Min.   :2.720   Min.   :0.2200   Min.   : 8.00   Min.   :3.000  
    ##  1st Qu.:3.090   1st Qu.:0.4100   1st Qu.: 9.50   1st Qu.:5.000  
    ##  Median :3.180   Median :0.4700   Median :10.40   Median :6.000  
    ##  Mean   :3.188   Mean   :0.4898   Mean   :10.51   Mean   :5.878  
    ##  3rd Qu.:3.280   3rd Qu.:0.5500   3rd Qu.:11.40   3rd Qu.:6.000  
    ##  Max.   :3.820   Max.   :1.0800   Max.   :14.20   Max.   :9.000

### Initial Findings

Neither dataset has missing values, so I did not need to remove observations for missing data.

White wine has a slightly higher average quality score (5.878) than red wine (5.636). White wines also have more residual sugar on average, while red wines have higher volatile acidity. Their average alcohol levels are similar.

These differences are a starting point, but they do not tell us which variables are related to quality.

## 3. Data Preparation

I loaded both files with `read.csv()`, using `sep = ";"` because the CSV files are separated by semicolons.

No missing-value cleaning was needed.

I added a wine type column to each dataset and combined them so I could compare red and white wine.

``` r
red_wine$wine_type <- "Red"
white_wine$wine_type <- "White"

wine_data <- rbind(red_wine, white_wine)

wine_data$wine_type <- factor(wine_data$wine_type)

dim(wine_data)
```

    ## [1] 6497   13

``` r
table(wine_data$wine_type)
```

    ## 
    ##   Red White 
    ##  1599  4898

``` r
sum(is.na(wine_data))
```

    ## [1] 0

## 4. Modeling and Evaluation

I used boxplots and Spearman correlations to explore the relationships between wine quality and chemical characteristics. I also compared correlations across red and white wines.

### 4.1 Alcohol Content and Wine Quality

First, I looked at whether alcohol content increases with quality ratings.

**Hypothesis:** Wines with higher alcohol content are associated with higher quality ratings.

The boxplots show alcohol content at each quality rating for red and white wine.

``` r
par(mfrow = c(1, 2))

boxplot(alcohol ~ factor(quality),
        data = red_wine,
        main = "Red Wine: Alcohol vs. Quality",
        xlab = "Wine Quality Rating",
        ylab = "Alcohol Content (%)",
        col = "lightcoral")

boxplot(alcohol ~ factor(quality),
        data = white_wine,
        main = "White Wine: Alcohol vs. Quality",
        xlab = "Wine Quality Rating",
        ylab = "Alcohol Content (%)",
        col = "lightblue")
```

![](alcohol-quality-plot-1.png)<!-- -->

``` r
par(mfrow = c(1, 1))
```

### Interpretation of Alcohol Content and Wine Quality

In both plots, higher-rated wines generally have higher median alcohol content. For example, wines rated 7 or 8 tend to have more alcohol than wines rated 5.

There is still overlap between the ratings, so I used a correlation test to check the overall pattern.

``` r
cor.test(red_wine$alcohol, red_wine$quality,
         method = "spearman", exact = FALSE)
```

    ## 
    ##  Spearman's rank correlation rho
    ## 
    ## data:  red_wine$alcohol and red_wine$quality
    ## S = 355321833, p-value < 2.2e-16
    ## alternative hypothesis: true rho is not equal to 0
    ## sample estimates:
    ##       rho 
    ## 0.4785317

``` r
cor.test(white_wine$alcohol, white_wine$quality,
         method = "spearman", exact = FALSE)
```

    ## 
    ##  Spearman's rank correlation rho
    ## 
    ## data:  white_wine$alcohol and white_wine$quality
    ## S = 1.096e+10, p-value < 2.2e-16
    ## alternative hypothesis: true rho is not equal to 0
    ## sample estimates:
    ##       rho 
    ## 0.4403692

``` r
table(red_wine$quality)
```

    ## 
    ##   3   4   5   6   7   8 
    ##  10  53 681 638 199  18

``` r
table(white_wine$quality)
```

    ## 
    ##    3    4    5    6    7    8    9 
    ##   20  163 1457 2198  880  175    5

### Statistical Test Results

I used Spearman correlation because quality is ordinal and the test does not require normally distributed values or a straight-line relationship.

Alcohol was positively correlated with quality for red wine (rho = 0.479, p \< 0.001) and white wine (rho = 0.440, p \< 0.001). Both relationships are statistically significant, with a slightly higher correlation for red wine.

This supports the first hypothesis, but it does not mean alcohol causes higher quality ratings.

The variables can be ranked, and the plots suggest a generally increasing pattern. However, the plots cannot confirm monotonicity or whether observations are independent. I used `exact = FALSE` because many wines share the same quality rating, creating ties.

Some ratings have very few wines, especially red wines rated 8 and white wines rated 9, so those boxplots should be interpreted carefully.

### 4.2 Volatile Acidity and Wine Quality

Next, I looked at volatile acidity. High levels can produce vinegar-like smells and flavors, which might relate to lower quality ratings.

**Hypothesis:** Wines with higher volatile acidity tend to receive lower quality ratings.

I compared volatile acidity across quality ratings for both wine types.

``` r
par(mfrow = c(1, 2))

boxplot(volatile.acidity ~ factor(quality),
        data = red_wine,
        main = "Red Wine: Volatile Acidity vs. Quality",
        xlab = "Wine Quality Rating",
        ylab = "Volatile Acidity (g/L)",
        col = "lightcoral")

boxplot(volatile.acidity ~ factor(quality),
        data = white_wine,
        main = "White Wine: Volatile Acidity vs. Quality",
        xlab = "Wine Quality Rating",
        ylab = "Volatile Acidity (g/L)",
        col = "lightblue")
```

![](volatile-acidity-plot-1.png)<!-- -->

``` r
par(mfrow = c(1, 1))
```

### Interpretation of Volatile Acidity and Wine Quality

Red wines show a fairly clear pattern: lower-rated wines generally have higher volatile acidity, and higher-rated wines tend to have less.

The white wine plot shows a smaller, less consistent difference between ratings.

I tested both relationships with Spearman correlation.

``` r
cor.test(red_wine$volatile.acidity, red_wine$quality,
         method = "spearman", exact = FALSE)
```

    ## 
    ##  Spearman's rank correlation rho
    ## 
    ## data:  red_wine$volatile.acidity and red_wine$quality
    ## S = 940754860, p-value < 2.2e-16
    ## alternative hypothesis: true rho is not equal to 0
    ## sample estimates:
    ##        rho 
    ## -0.3806465

``` r
cor.test(white_wine$volatile.acidity, white_wine$quality,
         method = "spearman", exact = FALSE)
```

    ## 
    ##  Spearman's rank correlation rho
    ## 
    ## data:  white_wine$volatile.acidity and white_wine$quality
    ## S = 2.3434e+10, p-value < 2.2e-16
    ## alternative hypothesis: true rho is not equal to 0
    ## sample estimates:
    ##        rho 
    ## -0.1965617

### Statistical Test Results

Again, I used Spearman correlation because quality is an ordinal rating.

The correlation was negative for both red wines (rho = -0.381, p \< 0.001) and white wines (rho = -0.197, p \< 0.001). Both were statistically significant.

The negative association is stronger for red wines. I compare the two correlation strengths later in the report.

This supports the second hypothesis, but the results are associations, not proof of cause and effect.

The red wine plot suggests a decreasing pattern, but the white wine pattern is weaker. As with alcohol, independence cannot be verified from these data, and I used approximate p-values because of ties in quality ratings.

### 4.3 Comparing Chemical Characteristics Across Wine Types

Finally, I compared how several chemical characteristics relate to quality in red versus white wines.

**Hypothesis:** The strength and direction of the relationships between chemical characteristics and wine quality differ between red and white wines.

I calculated Spearman correlations for alcohol, volatile acidity, residual sugar, citric acid, sulphates, and chlorides.

The bar chart makes it easier to compare their direction and strength.

``` r
features <- c("alcohol", "volatile.acidity", "residual.sugar",
              "citric.acid", "sulphates", "chlorides")

red_cor <- sapply(features, function(x) {
  cor(red_wine[[x]], red_wine$quality, method = "spearman")
})

white_cor <- sapply(features, function(x) {
  cor(white_wine[[x]], white_wine$quality, method = "spearman")
})

comparison <- data.frame(
  Characteristic = features,
  Red_Wine = round(red_cor, 3),
  White_Wine = round(white_cor, 3)
)

print(comparison, row.names = FALSE)
```

    ##    Characteristic Red_Wine White_Wine
    ##           alcohol    0.479      0.440
    ##  volatile.acidity   -0.381     -0.197
    ##    residual.sugar    0.032     -0.082
    ##       citric.acid    0.213      0.018
    ##         sulphates    0.377      0.033
    ##         chlorides   -0.190     -0.314

``` r
correlations <- rbind(red_cor, white_cor)

barplot(correlations,
        beside = TRUE,
        names.arg = c("Alcohol", "Volatile Acidity",
                      "Residual Sugar", "Citric Acid",
                      "Sulphates", "Chlorides"),
        col = c("lightcoral", "lightblue"),
        main = "Chemical Characteristics and Wine Quality",
        ylab = "Spearman Correlation",
        ylim = c(-0.6, 0.6),
        las = 2,
        cex.names = 0.8)

abline(h = 0, lty = 2)

legend("topright",
       legend = c("Red Wine", "White Wine"),
       fill = c("lightcoral", "lightblue"))
```

![](wine-type-comparison-1.png)<!-- -->

### Interpretation of Chemical Characteristics Across Wine Types

Alcohol is moderately positively correlated with quality in both types of wine.

Other variables differ more. Volatile acidity is more negatively associated with quality in red wine, while chlorides are more negatively associated with quality in white wine.

Sulphates stand out: they have a moderately positive correlation with quality in red wine, but almost no correlation in white wine. Citric acid also has a weak positive correlation in red wine but very little in white wine.

Residual sugar had little association with quality in either group.

The graph suggests that some associations differ by wine type, but the graph alone does not test those differences.

### Comparing Correlation Strengths

To compare volatile acidity and sulphates more closely, I used bootstrap confidence intervals for the difference between the red and white wine correlations.

``` r
set.seed(123)

bootstrap_difference <- function(variable, B = 1000) {

  differences <- numeric(B)

  for (i in 1:B) {

    red_sample <- red_wine[
      sample(nrow(red_wine), replace = TRUE), ]

    white_sample <- white_wine[
      sample(nrow(white_wine), replace = TRUE), ]

    red_rho <- cor(red_sample[[variable]],
                   red_sample$quality,
                   method = "spearman")

    white_rho <- cor(white_sample[[variable]],
                     white_sample$quality,
                     method = "spearman")

    differences[i] <- red_rho - white_rho
  }

  original_difference <-
    cor(red_wine[[variable]], red_wine$quality,
        method = "spearman") -
    cor(white_wine[[variable]], white_wine$quality,
        method = "spearman")

  c(Difference = original_difference,
    Lower_CI = quantile(differences, 0.025),
    Upper_CI = quantile(differences, 0.975))
}

bootstrap_difference("volatile.acidity")
```

    ##     Difference  Lower_CI.2.5% Upper_CI.97.5% 
    ##     -0.1840848     -0.2309565     -0.1361547

``` r
bootstrap_difference("sulphates")
```

    ##     Difference  Lower_CI.2.5% Upper_CI.97.5% 
    ##      0.3437412      0.2953435      0.3951293

### Bootstrap Results and Interpretation

I used 1,000 bootstrap resamples for each variable.

For volatile acidity, the difference (red minus white) was -0.184, with a 95% confidence interval of \[-0.231, -0.136\]. Since the interval does not include zero, there is evidence that the correlations differ, with a stronger negative relationship in red wines.

For sulphates, the difference was 0.344, with a 95% confidence interval of \[0.295, 0.395\]. This also excludes zero, suggesting that the positive correlation is stronger for red wines.

The bootstrap estimates uncertainty without assuming normal distributions, but it assumes independent observations within each group. I cannot confirm that assumption from this dataset.

These results support the third hypothesis, although they do not show causation.

## 5. Deployment and Conclusions

This project compared chemical characteristics and quality ratings for 6,497 red and white wines.

Three findings stood out:

First, alcohol content had a moderate positive association with quality for both red and white wines.

Second, volatile acidity had a negative association with quality, particularly for red wines.

Third, sulphates were more positively related to quality in red wine, while chlorides had a stronger negative relationship in white wine. The bootstrap intervals also supported differences between wine types for volatile acidity and sulphates.

### Practical Implications

These patterns may be useful for wine producers when checking quality, especially if they look at red and white wines separately.

Alcohol and volatile acidity are worth monitoring in both types of wine, and sulphates may be especially informative for red wine.

However, changing one of these characteristics would not necessarily cause the wine quality rating to improve.

### Limitations

Quality ratings are based on sensory evaluations, so they are subjective.

The data are observational, so the correlations cannot prove cause and effect. The dataset also does not include factors like grape variety, production methods, or storage conditions.

There are more white wines than red wines in the dataset, and some quality ratings have very few examples.

Finally, the tests assume independent observations, which I cannot check fully from these data.

### Final Conclusion

Overall, alcohol and volatile acidity were associated with wine quality. The strength of the relationships for volatile acidity and sulphates differed between red and white wines.

This is why it makes sense to examine red and white wine separately instead of assuming that every characteristic matters in the same way.
