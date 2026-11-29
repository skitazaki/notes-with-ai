---
date: "2026-11-29T09:00:00+09:00"
title: "Confidence Interval"
description: "Understand confidence intervals as a way to express uncertainty in estimates from sample data."
weight: 3
prev: "/docs/data/analytics/data-storytelling"
next: "/docs/data/analytics"
---

A confidence interval (CI) is a statistical method that expresses the uncertainty of an estimate of a population parameter as a range. It makes sampling variability visible and helps answer **how much we can rely on an estimate when making a decision**.

For example, when evaluating whether a campaign increased a purchase rate, the observed rate alone does not distinguish a real effect from chance variation in the sample. Looking at a confidence interval helps assess whether the effect could be negligible or whether a practically meaningful improvement is plausible.

A confidence interval belongs to a different organizing dimension from the four-level model of analytics, which classifies **what an analysis aims to learn**. A confidence interval is not an analytical goal; it is an estimation method used in many settings, including descriptive summaries, diagnostic comparisons, model coefficient estimates, and A/B tests. See [Data Analytics](../) for the broader structure.

## When to Use a Confidence Interval

Use a confidence interval when you want to assess the size of an effect or difference estimated from a sample, and understand how uncertain that estimate is. It is especially useful for questions such as:

- **Assessing an effect size:** How many percentage points did a campaign change conversion or retention, and how uncertain is that change?
- **Checking against a practical threshold:** Does the estimated average processing time or defect rate appear to meet a target or tolerance?
- **Interpreting comparisons:** In an A/B test or group comparison, what range of differences is reasonably consistent with the data?
- **Evaluating precision:** If the interval is wide relative to the decision at hand, do we need more data or a different study?
- **Communicating model estimates:** How uncertain are estimated regression coefficients or mean responses?

A confidence interval does not make the decision automatically. What counts as a meaningful effect, and how much uncertainty is acceptable, should be considered alongside business thresholds and risk.

## Point and Interval Estimation

A point estimate gives a single value for an unknown population parameter. For example, if 200 of 2,000 visitors make a purchase, the observed sample conversion rate is 10%. This 10% is the point estimate.

If we repeated the study with a different set of visitors, the observed rate might be 9.6% or 10.4%. The point estimate alone does not show how much it might vary from sample to sample.

Interval estimation reports a range that reflects uncertainty under the estimation procedure. Suppose the point estimate is 10% and its 95% confidence interval is approximately 8.7% to 11.3% (illustrative values). Reporting the interval alongside 10% communicates the uncertainty due to sampling, rather than presenting the observed rate as if it were exact.

The interval becomes more useful when compared with a practical decision threshold. If the target conversion rate is at least 10%, an estimate of 10% with an interval from 8.7% to 11.3% still leaves meaningful uncertainty about whether the true rate is below the target. It would be premature to declare the target achieved based on the point estimate alone.

Similarly, suppose an A/B test estimates that a treatment improves a metric by 2 percentage points, but the 95% confidence interval runs from -1 to +5 points. The data are still compatible with no effect or a small negative effect. If the interval instead runs from +1 to +3 points, the result more consistently supports a positive effect under the chosen method.

In short, a point estimate gives a single representative estimate, while an interval estimate communicates its uncertainty and the range of values compatible with the data and method. For decisions, consider both the estimated effect size and its precision.

A point estimate gives a single value for an unknown population parameter. For example, a sample mean can be used as an estimate of the population mean.

Interval estimation reports a range that reflects uncertainty under the estimation procedure. If the sample mean is 50 and its 95% confidence interval is [48, 52], the estimate is reported as 50 with an interval from 48 to 52.

## What a 95% Confidence Interval Means

The 95% confidence level means that if the same sampling and interval-construction procedure were repeated under the same conditions, approximately 95% of the resulting intervals would contain the true population parameter.

In the frequentist interpretation, the population parameter is fixed, while the interval varies from sample to sample. Therefore, saying that the true mean has a 95% probability of being inside this particular interval after it has been observed is not the standard interpretation of a confidence interval.

A confidence interval depends on the data and the assumptions of the estimation method. A 95% confidence level does not automatically correct measurement bias, sampling bias, or model misspecification.

## The General Form

Many confidence intervals take the following form:

\[
\text{estimate} \;\pm\; \text{critical value} \times \text{standard error}
\]

- **Estimate:** the point estimate calculated from the sample
- **Critical value:** a value determined by the confidence level and a reference distribution
- **Standard error:** a measure of the sampling variability of the estimate

For a common case of estimating a population mean from independent observations with unknown population variance, a t-based interval is:

\[
\bar{x} \pm t_{n-1,\,1-\alpha/2}\frac{s}{\sqrt{n}}
\]

Here, \(\bar{x}\) is the sample mean, \(s\) is the sample standard deviation, \(n\) is the sample size, and \(t\) is the critical value from a t distribution with \(n-1\) degrees of freedom. Applying this formula requires assumptions about sampling and the distribution. For large samples, a normal approximation to the sampling distribution of the mean may be reasonable, but extreme outliers or strong dependence require care.

Proportion intervals, regression coefficient intervals, and bootstrap intervals use methods appropriate to their target and estimation procedure.

## Interval Width and Precision

The width of a confidence interval provides information about estimation precision. In general, holding other conditions constant, a smaller standard error produces a narrower interval.

For a mean under a simple independent-sample setting, the standard error is approximately the sample standard deviation divided by the square root of the sample size. Increasing sample size therefore tends to reduce the standard error and narrow the interval. However, multiplying the sample size by four usually halves the standard error; it does not reduce it to one quarter.

A higher confidence level usually produces a wider interval because it is designed to cover more of the sampling variation. Confidence level and interval width therefore involve a trade-off.

A narrow interval does not by itself guarantee a correct estimate. A narrow interval based on a biased sample or an unsuitable model can create false confidence.

## Choosing an Interval Method

The method depends on the estimand, data characteristics, and sampling design.

- **Means:** use a t interval or another method appropriate to the assumptions
- **Proportions:** consider methods designed for binomial data, such as the Wilson interval
- **Regression coefficients:** use an interval consistent with the model assumptions and estimation method
- **Complex estimators:** consider bootstrap methods when their assumptions are reasonable

A simple normal approximation for a proportion can behave poorly with small samples or proportions close to zero or one. Choose a method suited to the data and the quantity being estimated.

## Related Concepts

### Confidence Interval and p-value

A hypothesis test and a confidence interval can express the same estimation problem in different ways. For example, when methods and assumptions match, a two-sided 95% confidence interval that excludes the value specified by the null hypothesis corresponds to rejecting that null hypothesis at the 5% significance level.

A confidence interval presents an effect estimate and its precision as a range. A p-value describes the probability, under the null hypothesis, of obtaining a result at least as extreme as the observed result. Neither alone establishes practical importance or causation.

### Confidence Interval and Prediction Interval

A confidence interval typically estimates a parameter, such as a population mean or regression coefficient, or the mean response. A prediction interval estimates a range for a future individual observation. Because an individual observation includes variation beyond the uncertainty in the estimated mean or parameter, a prediction interval is usually wider than the corresponding confidence interval for the mean.

## Reporting in Practice

When reporting a confidence interval, include enough context to make it interpretable:

- the estimand and target population
- the point estimate and interval
- the confidence level (for example, 95%)
- sample size and data period
- the interval estimation method
- important assumptions and limitations

A confidence interval is a tool for communicating uncertainty in an estimate. Evaluating its width, method, sample representativeness, and analytical assumptions together makes it more useful as evidence for decisions.
