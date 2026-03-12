# Planned Contrasts Tutorial

## Introduction
This tutorial covers the concept of planned contrasts in statistical analysis, specifically in the context of ANOVA and regression. Planned contrasts are used to compare specific groups in a study, allowing for hypothesis testing beyond the overall means.

## What are Planned Contrasts?
Planned contrasts refer to the predefined comparisons we want to make before analyzing our data. They are different from post-hoc tests, which are conducted after seeing the data.

## When to Use Planned Contrasts
1. **Theoretical Justification**: When there’s a strong theoretical basis for specific comparisons.
2. **Control Error Rates**: They help in controlling Type I error rates in contrast to conducting multiple comparisons.
3. **Focused Hypotheses**: When researchers are interested in specific hypotheses rather than all possible comparisons.

## Types of Contrasts
1. **Simple Contrasts**: Comparing two means.
2. **Helmert Contrasts**: Comparing the mean of groups to the mean of the subsequent groups.
3. **Repeated Contrasts**: Comparing means sequentially.

## Conducting Planned Contrasts in R
You can conduct planned contrasts in R using the `contrasts` function in conjunction with linear models:

```R
# Example in R
model <- aov(response ~ factor, data = dataset)
contrasts(factor) <- contr.treatment(levels(dataset$factor))
summary(model)
```

## Conclusion
Planned contrasts are a powerful tool in data analysis enabling focused comparisons while minimizing the risk of Type I errors. They are particularly useful in experimental designs where specific hypotheses dictate the analysis.

## References
- Nakagawa, S., & Cuthill, I. C. (2007). Effect size, confidence interval, and statistical significance: a practical guide for biologists. *Biological Reviews*, 82(4), 591-605.

- Hsu, J. (1996). Multiple Comparisons: Theory and Methods. *John Wiley & Sons*.