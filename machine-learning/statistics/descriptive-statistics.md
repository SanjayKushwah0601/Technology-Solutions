# Descriptive Statistics

Summarize the data you already have — center, spread, shape, and simple plots — **without** claiming anything about a larger population.

Back to [Theory](./theory.md) · overview in [Branches](./theory.md#branches-of-statistics) · measures also listed in [Theory → Descriptive statistics](./theory.md#descriptive-statistics-measures).

## What it is for

| Goal | Example question |
| --- | --- |
| Frequency | How often does each value (or bin) appear? |
| Center | What is a typical value? |
| Spread | How much do values vary? |
| Shape | Is the distribution skewed or heavy-tailed? |
| Display | What does a histogram or box plot show? |

Use several measures together. The mean alone can hide skew and outliers.

## Measures of central tendency

Three common ways to describe a “typical” value: **mean**, **median**, and **mode**. Pick by data type and shape — not habit.

| Measure | Idea | Best with |
| --- | --- | --- |
| Mean | Arithmetic average | Symmetric numeric data, few outliers |
| Median | Middle value when sorted | Skewed numeric data or outliers |
| Mode | Most frequent value | Categories; also multimodal numeric data |

### Mean

Sum of values divided by count.

**Formula:**

- Population: **μ = (x₁ + x₂ + … + x_N) / N** (true mean of the full population)
- Sample: **x̄ = (x₁ + x₂ + … + xₙ) / n** (mean of the data you collected)

| | |
| --- | --- |
| **Use when** | Data are roughly symmetric; you care about the total/average (costs, scores, sensor readings); every point should influence the summary |
| **Avoid when** | Strong skew or extreme outliers; open-ended scales (“10+”); or the variable is categorical (no sensible average of “red” and “blue”) |

**Example — good fit:** exam scores `{72, 75, 78, 80, 85}` → mean ≈ **78**. Values cluster; mean matches a typical student.

**Example — poor fit:** incomes `{30k, 32k, 35k, 40k, 500k}` → mean = **127.4k**. One CEO pulls the average far above what most people earn. Prefer the median here.

### Median

Sort the data. For odd *n*, take the middle value; for even *n*, average the two middle values.

| | |
| --- | --- |
| **Use when** | Distribution is skewed; outliers exist; you want a “typical person” that half the sample sits below and half above (income, house prices, latency with rare spikes) |
| **Avoid when** | You need a summary that uses every value equally (e.g. total cost / n); data are unordered categories; or *n* is tiny and you still need to report an average for planning totals |

**Example — good fit:** same incomes `{30k, 32k, 35k, 40k, 500k}` → median = **35k**. Matches a typical earner; the 500k barely moves it.

**Example — poor fit:** you must budget total payroll for 5 people earning those incomes. Median 35k × 5 understates the real sum; the **mean** (or the total itself) is what finance needs.

### Mode

The value that appears most often. A set can be unimodal, bimodal, multimodal, or have no unique mode.

| | |
| --- | --- |
| **Use when** | Data are **categorical** (most common city, plan tier, error code); or numeric data have clear peaks you care about (most common shoe size, most common transaction amount) |
| **Avoid when** | Every value is unique (continuous measurements with high precision — often no useful mode); or you need a balance point / total-based average |

**Example — good fit:** support tickets tagged `{login, login, billing, login, shipping}` → mode = **login**. That is the issue to staff first.

**Example — poor fit:** heights in cm `{170.1, 171.4, 168.9, 172.0, 169.5}` — each value appears once, so mode adds nothing. Use mean or median instead.

### Quick chooser

| Situation | Prefer |
| --- | --- |
| Symmetric numeric, few outliers | Mean |
| Skewed numeric or heavy outliers | Median |
| Categories / “most common” | Mode |
| Mean and median far apart | Investigate skew/outliers; report median (and maybe both) |
| Need total ÷ n (budget, average cost) | Mean |

**Same data, three answers:** `{2, 2, 3, 5, 100}` → mode = **2**, median = **3**, mean = **22.4**. All are valid; they answer different questions.

## Measures of dispersion (spread)

Central tendency says where the data sit. **Dispersion** says how spread out they are. Same mean with tiny vs huge spread tells very different stories.

| Measure | Idea | Best with |
| --- | --- | --- |
| Range | Max − min | Quick glance; tiny clean sets |
| Variance | Average squared distance from the mean | Math / modeling; when squared units are OK |
| Standard deviation (SD) | √variance — spread in original units | Symmetric numeric data; reporting with the mean |
| Percentile | Value below which P% of data fall | Ranking, thresholds, “top/bottom X%” |
| Quartiles | 25th / 50th / 75th percentiles | Five-number summary; feed into IQR |
| IQR | Q3 − Q1 (middle 50%) | Skew or outliers; pair with the median |

Running example below: scores **A = {2, 4, 4, 4, 5, 5, 7, 9}** (*n* = 8).

### Range

**Formula:** Range = max − min.

**Easy steps:** find the largest value → find the smallest → subtract.

| | |
| --- | --- |
| **Use when** | You need a one-second sense of full span (daily high−low temperature, exam score band) |
| **Avoid when** | Outliers exist (one bad value inflates the whole range); comparing groups of different size; you need a stable summary for skewed data |

**Example — good fit:** A → max 9, min 2 → range = **7**. Clean, no wild extremes.

**Example — poor fit:** `{2, 4, 4, 4, 5, 5, 7, 90}` → range = **88**. Almost everyone is still 2–7; the range lies about one typo.

### Variance

Average of squared distances from the mean. Squaring removes negative signs and weights big gaps more.

**Formulas (sample — usual for data you collected):**

- Population: **σ² = Σ (xᵢ − μ)² / N** (true mean μ is known; divide by full size *N*)
- Sample: **s² = Σ (xᵢ − x̄)² / (n − 1)** ← divide by *n − 1* (**Bessel’s correction**)

**Easy steps (sample):**

1. Find the mean x̄.
2. For each value, compute (x − x̄), then square it.
3. Add the squared differences.
4. Divide by (**n − 1**).

#### Why divide by *n − 1* (not *n*)?

You usually **do not know** the population mean μ. You plug in the **sample mean** x̄ instead. That creates a problem:

1. **x̄ is built from the same sample.** By definition, the deviations (xᵢ − x̄) always sum to **0**. The points are pulled toward their own average, so they look a bit **closer together** than they would around the true μ.
2. That makes **Σ (xᵢ − x̄)²** a bit **too small** on average as an estimate of Σ (xᵢ − μ)². Dividing that too-small sum by *n* would **underestimate** the true variance (biased low).
3. Dividing by **n − 1** inflates the result just enough so that, on average across many samples, **s²** aims at the true σ² (**unbiased** estimator under usual i.i.d. assumptions).

**Degrees of freedom (intuition):** once you know *n − 1* of the deviations from x̄, the last deviation is fixed (they must sum to 0). Only **n − 1** pieces of free information remain for spread — so you divide by *n − 1*.

| Divide by | Result |
| --- | --- |
| *n* | Smaller number; **underestimates** population variance on average |
| *n − 1* | Slightly larger; **unbiased** estimate of σ² (sample variance) |

**Tiny check:** one point has no spread — with *n* = 1 you cannot estimate variance (*n − 1* = 0). That matches: you need at least two values.

**When *n* is large:** *n* and *n − 1* are almost the same (e.g. 1000 vs 999). The correction matters most for **small samples**.

**ML note:** many libraries’ `var` default to *n − 1* (sample) or *n* (population / “biased”); check the docs. Training losses that average squared error usually divide by *n* (or batch size) — that is a loss, not an unbiased variance estimator.

| | |
| --- | --- |
| **Use when** | You need a building block for SD, ANOVA, or many ML losses; comparing relative spread in squared units is fine |
| **Avoid when** | You want a number people can read in the original units (prefer SD); data are categorical; outliers dominate the squares |

**Example — walkthrough on A:** mean x̄ = (2+4+4+4+5+5+7+9)/8 = **5**.

| x | x − 5 | (x − 5)² |
| --- | --- | --- |
| 2 | −3 | 9 |
| 4 | −1 | 1 |
| 4 | −1 | 1 |
| 4 | −1 | 1 |
| 5 | 0 | 0 |
| 5 | 0 | 0 |
| 7 | 2 | 4 |
| 9 | 4 | 16 |
| | | **Sum = 32** |

- Divide by *n*: 32 / 8 = **4.00** (population-style / biased sample formula)
- Divide by *n − 1*: 32 / 7 ≈ **4.57** (sample variance **s²**)

s² ≈ **4.57**. Units are “score²” — hard to interpret alone. The *n − 1* version is slightly larger on purpose.

### Standard deviation (SD)

**Formula:** SD = √variance.

- Population: **σ = √σ² = √[ Σ (xᵢ − μ)² / N ]**
- Sample: **s = √s² = √[ Σ (xᵢ − x̄)² / (n − 1) ]**

**Easy steps:** compute variance → take the square root. Same units as the data.

| | |
| --- | --- |
| **Use when** | Reporting spread next to the mean; roughly symmetric numeric data; rule-of-thumb bands (mean ± 1 SD, ± 2 SD) |
| **Avoid when** | Strong skew or heavy outliers (SD is pulled by extremes); you care about the middle bulk only (prefer IQR); categories |

**Rough reading (approx. normal data):** about **68%** of values within 1 SD of the mean; about **95%** within 2 SD.

**Example — good fit:** A → s = √4.57 ≈ **2.14**. “Typical score is about 5 ± 2.”

**Example — poor fit:** incomes with one billionaire — SD explodes; a “mean ± SD” band is misleading. Prefer **IQR** (and median).

### Percentile

The **P-th percentile** is a value such that about **P%** of the ordered data are at or below it (and about (100 − P)% are at or above it).

Examples of language:

- 50th percentile = median
- 90th percentile = only ~10% of values are higher
- “Scored in the 80th percentile” = did as well as or better than ~80% of the group

**Formula (nearest-rank — easy hand method):**

1. Sort the data ascending: x₁ ≤ x₂ ≤ … ≤ xₙ.
2. Compute rank **i = ceil(P / 100 × n)** (round up to the next whole number if needed).
3. The P-th percentile ≈ **xᵢ** (the value at position *i*).

If you land between two ranks, many tools average the two neighbors. For learning by hand, nearest-rank is enough.

| | |
| --- | --- |
| **Use when** | Ranking people or items; setting SLOs (“p95 latency”); cut scores (“top 10% get a discount”); describing position without assuming a normal shape |
| **Avoid when** | *n* is very small (percentiles jump between a few points); comparing percentiles from samples of very different size without care; treating a percentile as a probability from a fitted model unless you built one |

**Example — 25th, 50th, 90th on A:** sorted `{2, 4, 4, 4, 5, 5, 7, 9}`, *n* = 8.

| P | i = ceil(P/100 × 8) | Percentile value |
| --- | --- | --- |
| 25 | ceil(2) = 2 | x₂ = **4** |
| 50 | ceil(4) = 4 | x₄ = **4** |
| 90 | ceil(7.2) = 8 | x₈ = **9** |

**Example — good fit:** API latency — report **p50** (typical) and **p95** / **p99** (tail). Means hide slow spikes; high percentiles show them.

**Example — poor fit:** only 4 exam scores. The “90th percentile” is basically the max; it does not mean much until *n* is larger.

### Quartiles

**Quartiles** are named percentiles that split ordered data into four roughly equal parts:

| Name | Percentile | Meaning |
| --- | --- | --- |
| Q1 | 25th | Bottom of the middle half |
| Q2 | 50th | Median |
| Q3 | 75th | Top of the middle half |

**Easy steps (split method for small *n*):**

1. Sort ascending.
2. Q2 = median (middle; or average of two middles if *n* even).
3. Q1 = median of the **lower half** (values below Q2).
4. Q3 = median of the **upper half** (values above Q2).

*(Software percentile rules can differ slightly from nearest-rank or this split; for hand work either method is fine — stay consistent.)*

| | |
| --- | --- |
| **Use when** | Building a five-number summary (min, Q1, median, Q3, max); feeding **IQR**; box plots |
| **Avoid when** | Same limits as percentiles — tiny *n*, or when you only need one custom cut (use that percentile directly, e.g. 90th) |

**Example on A:** sorted `{2, 4, 4, 4, 5, 5, 7, 9}`.

- Q2 (median) = average of 4th and 5th = (4+5)/2 = **4.5**
- Lower half `{2, 4, 4, 4}` → Q1 = (4+4)/2 = **4**
- Upper half `{5, 5, 7, 9}` → Q3 = (5+7)/2 = **6**

### Interquartile range (IQR)

**Formula:** IQR = Q3 − Q1.

**Easy steps:** find Q1 and Q3 → subtract. Ignores the outer 25% on each side.

| | |
| --- | --- |
| **Use when** | Skewed data or outliers; pair with the **median**; box plots; robust “typical spread” of the middle half |
| **Avoid when** | You must reflect every point including extremes (risk, worst-case range); you need SD for a parametric method that assumes it |

**Example — good fit:** A → IQR = 6 − 4 = **2**. Middle half of scores spans only 2 points.

**Example — contrast with range:** add outlier → `{2, 4, 4, 4, 5, 5, 7, 90}`. Range jumps to 88; IQR often stays near **2**. IQR tells the truth about the bulk; range does not.

### Quick chooser

| Situation | Prefer |
| --- | --- |
| Fast full span, clean data | Range |
| Report spread with the mean | SD |
| Building block / squared error world | Variance |
| Skew, outliers, box plots | IQR (+ median) |
| “Top 10%” / cut scores / p95 latency | Percentiles |
| Box plot / middle-half spread | Quartiles → IQR |
| Range and IQR disagree a lot | Outliers or heavy tails — investigate |

**Same idea as center:** mean ↔ SD; median ↔ IQR. Match the pair to the shape of the data.

## Z-scores (standardization)

A **z-score** says how many standard deviations a value sits above or below the mean. It puts values from different scales on the same footing.

**Formula:**

- Sample: z = (x − x̄) / s
- Population: z = (x − μ) / σ

**Easy steps:**

1. Subtract the mean from the value.
2. Divide by the standard deviation.
3. Read the sign and size: 0 is at the mean, positive is above it, negative is below it.

**Worked example:** scores A = {2, 4, 4, 4, 5, 5, 7, 9}, with x̄ = 5 and s ≈ 2.14.

| x | x − 5 | z |
| --- | --- | --- |
| 2 | −3 | −1.40 |
| 4 | −1 | −0.47 (three rows) |
| 5 | 0 | 0.00 (two rows) |
| 7 | 2 | 0.94 |
| 9 | 4 | 1.87 |

**Two checks:** the z-scores always sum to 0, and their squares sum to *n* − 1. Here, the squares sum to about 7.0, which matches *n* − 1 = 7.

**Reading the size** (for roughly bell-shaped data):

| \|z\| | Meaning | Share of normal data beyond this (both sides) |
| --- | --- | --- |
| Up to 1 | Typical | About 32% |
| 2 or more | Unusual | About 5% |
| 3 or more | Very unusual | About 0.3% |

These cutoffs match the 68–95–99.7 rule from the standard deviation section.

**Example: comparing across scales.** Math score 85 (mean 70, SD 10) gives z = **+1.5**. English score 78 (mean 65, SD 20) gives z = **+0.65**. The math score is further above its class average, so it is the relatively stronger result.

**Properties:**

- After standardizing, the mean is 0 and the SD is 1.
- z-scores are unitless. Converting centimeters to meters does not change them.
- A z-score is not a percentile unless the data are roughly normal. Then you can look up the percentile from a standard normal table.

| | |
| --- | --- |
| **Use when** | Comparing values measured on different scales; flagging unusual values in roughly symmetric data; standardizing features for models |
| **Avoid when** | Data are strongly skewed or have heavy tails (the mean and SD are pulled by extremes, so use a robust version based on the median and MAD); the sample is small (the mean and SD are unstable) |

**Link to correlation:** Pearson's r is the average product of z-scores, r = (1/(n − 1)) Σ zₓ z_y. That is why r is unitless and bounded between −1 and +1.

**ML link (standardization):** scaling features to mean 0 and SD 1 is the same formula. Compute the mean and SD on the **training data only**, then apply those same values to the validation and test sets. Computing them on all the data leaks information from the test set. See the scaling tip in [`theory.md`](./theory.md).

**Inference link:** the z-test uses z-scores to compare means or proportions with large samples. See [Theory](./theory.md) for the test table.

## Frequency, relative frequency, cumulative frequency

Before means and SDs, count how often each value (or class/bin) appears. That count table is the base for bar charts, histograms, and many EDA checks.

Running example — ticket priorities:  
`{P1, P2, P1, P3, P2, P2, P1, P2, P3, P2}` → *n* = 10.

### Frequency

**Frequency (f)** = how many times a value or class appears.

**Easy steps:** list distinct values (or bins) → count occurrences of each → check that the counts sum to *n*.

| Priority | Frequency (f) |
| --- | --- |
| P1 | 3 |
| P2 | 5 |
| P3 | 2 |
| **Total** | **10** |

| | |
| --- | --- |
| **Use when** | Building a frequency table; finding the **mode**; plotting bar charts or histograms; spotting rare vs common categories |
| **Avoid when** | Comparing groups of **different sizes** with raw counts alone (a count of 50 in 1000 is not the same story as 50 in 60) — use relative frequency |

**Numeric data:** for continuous values, group into **bins** (class intervals), then count how many fall in each bin. Bin width changes the picture — too wide hides shape; too narrow looks noisy.

### Relative frequency

**Relative frequency** = frequency as a share of the sample.

**Formula:** Relative frequency = **f / n** (as a proportion), or **(f / n) × 100** (as a %).

Proportions should sum to **1** (or 100%).

| Priority | f | Relative frequency | % |
| --- | --- | --- | --- |
| P1 | 3 | 3/10 = 0.30 | 30% |
| P2 | 5 | 5/10 = 0.50 | 50% |
| P3 | 2 | 2/10 = 0.20 | 20% |
| **Total** | **10** | **1.00** | **100%** |

| | |
| --- | --- |
| **Use when** | Comparing samples of different size; reporting “share of tickets”; estimating probabilities from data (“about 50% are P2”) |
| **Avoid when** | *n* is tiny (30% of 3 observations is fragile); you need absolute volume for capacity planning (then keep **f** too — “50% of 2 tickets” is still 1 ticket) |

### Cumulative frequency

**Cumulative frequency (CF)** = running total of frequencies up through the current value/class (data must be in a meaningful order — sorted numeric bins or ordered categories).

**Formula:** CFₖ = f₁ + f₂ + … + fₖ (sum of frequencies from the first class through class *k*).

**Cumulative relative frequency** = CF / *n* (or running sum of relative frequencies). Useful for “what % are at or below this?” — same idea as percentiles.

**Easy steps:**

1. Order the values or bins (low → high, or the natural order).
2. Write frequencies.
3. Each row’s CF = previous CF + this row’s *f*.
4. Last CF must equal *n*.

Ordered by priority P1 → P3:

| Priority | f | Cumulative frequency (CF) | Cumulative relative freq. |
| --- | --- | --- | --- |
| P1 | 3 | 3 | 0.30 |
| P2 | 5 | 3 + 5 = **8** | 0.80 |
| P3 | 2 | 8 + 2 = **10** | 1.00 |

Reading: **8** tickets are P1 or P2; **80%** are at P2 or higher priority (if P1 is most urgent, interpret order carefully — always state the sort direction).

**Numeric example:** scores `{2, 4, 4, 4, 5, 5, 7, 9}` with bins:

| Score bin | f | CF | Cum. rel. |
| --- | --- | --- | --- |
| 1–3 | 1 | 1 | 0.125 |
| 4–6 | 5 | 6 | 0.750 |
| 7–9 | 2 | 8 | 1.000 |

So **75%** of scores are ≤ 6 (end of the 4–6 bin).

| | |
| --- | --- |
| **Use when** | “How many / what % are at or below X?”; ogives (cumulative plots); hand-finding medians/percentiles from grouped data |
| **Avoid when** | Categories have **no order** (city names) — cumulative totals are then meaningless; forget to sort before cumulating |

### Quick chooser

| Question | Use |
| --- | --- |
| How many times did X occur? | Frequency (*f*) |
| What share is X? / compare unequal sample sizes | Relative frequency |
| How many (or what %) are ≤ this value/class? | Cumulative frequency (or cum. relative) |

**ML link:** class counts and class % are frequency and relative frequency. Imbalance shows up here before you train. Cumulative relative frequency on a sorted score is how you reason about recall/coverage thresholds.

## Shape

| Measure | What it describes |
| --- | --- |
| Skewness | Asymmetry — right-skewed means a long right tail (mean often > median) |
| Kurtosis | How heavy the tails are relative to a normal distribution |

**Rule of thumb:** if mean and median differ a lot, check skew and outliers before trusting the mean.

## Outliers

An **outlier** is a value far enough from the rest of the data to look suspicious. Outliers are not automatically wrong. They may be data-entry errors, rare but real events, or members of a different group. Flag them first, then decide what to do.

Running example: `{2, 4, 4, 4, 5, 5, 7, 90}` (*n* = 8).

### Detect with the IQR rule

Compute the fences:

- Lower fence = Q1 − 1.5 × IQR
- Upper fence = Q3 + 1.5 × IQR

Values outside the fences are **candidate outliers**. This is the same rule that sets the whiskers on a box plot (see [`statistical-plots.md`](./statistical-plots.md#box-plots)).

**Example:** Q1 = 4, Q3 = 6, IQR = 2.
- Lower fence = 4 − 3 = **1**
- Upper fence = 6 + 3 = **9**
- 2 is inside the fences. **90 is flagged.**

**Why it works well:** the quartiles and IQR are resistant to extreme values, so the outlier does not hide itself.

### Detect with z-scores (use with care)

**Formula:** z = (x − x̄) / s (see [Z-scores](#z-scores-standardization)). A common rule flags |z| > 3.

**Caveat:** the mean and SD are themselves pulled by the outlier, so z-scores can miss it. For example, on the running data x̄ ≈ 15.1 and s ≈ 30.3, so 90 has z ≈ **2.47**, below 3, and is not flagged.

This is not a fluke. With the sample SD, the largest possible |z| is (*n* − 1) / √*n*. For *n* ≤ 10, that is always below 3, so the |z| > 3 rule can never fire on a small sample. Prefer the IQR rule for small *n*.

| | |
| --- | --- |
| **Use when** | Roughly symmetric data with a large sample (*n* greater than about 30) |
| **Avoid when** | Small samples, skewed data, or several outliers at once (they inflate the SD and mask each other) |

### Investigate before you act

Ask why the value is extreme:

1. **Is it an error?** A typo (90 instead of 9.0), a unit mix-up (grams vs kilograms), a sensor glitch, or a bad join.
2. **Is it a different population?** For example, a bulk-buyer order mixed into retail data, or a test account.
3. **Is it real and meaningful?** A fraud spike, a viral product, or a true outage.

Check the source system, the row's other fields, and whether the value repeats. Never delete a point just because it makes the result look better.

### Handle outliers

| Situation | What to do |
| --- | --- |
| Confirmed error | Correct it if you can find the true value; otherwise remove it and note the removal |
| Real but not part of the question (for example, a test account) | Exclude it, and say so in the report |
| Real and important | Keep it. Summarize with the median and IQR, and investigate it separately |
| Skewed but valid data | Transform it (for example, log scale) so the spread is more even |
| You want to keep every row but limit its pull | **Winsorize**: cap values at a chosen percentile (for example, 1st and 99th) |
| You want an average that ignores the tails | **Trimmed mean**: drop the top and bottom *x*% (for example, 5%), then average the rest |

**Reporting rule:** when an outlier changes the conclusion, report results **with and without** it, and state how you handled it.

**Running example, handled two ways:**
- Keep 90 and report the median: **4.5** (mean 15.1 is misleading).
- Remove 90 as a confirmed error: `{2, 4, 4, 4, 5, 5, 7}` gives mean = 31 / 7 ≈ **4.4** and median = **4**.

## Covariance and correlation

These measure how two numeric variables **move together**. Covariance is the raw measure. Correlation rescales it to a fixed range so you can compare strength across pairs.

Running example: hours studied (*x*) and exam score (*y*) for five students.

| Student | x (hours) | y (score) |
| --- | --- | --- |
| 1 | 1 | 52 |
| 2 | 2 | 58 |
| 3 | 3 | 65 |
| 4 | 4 | 70 |
| 5 | 5 | 80 |

Means: x̄ = 3, ȳ = 65.

### Covariance

**Formula:**

- Population: cov(x, y) = Σ (xᵢ − μₓ)(yᵢ − μᵧ) / N, where μ is the true mean
- Sample: s_xy = Σ (xᵢ − x̄)(yᵢ − ȳ) / (n − 1)

Use *n − 1* for data you collected, for the same reason as variance (see [Why divide by n − 1](#why-divide-by-n--1-not-n)).

**Easy steps:**

1. Find each x deviation (x − x̄) and each y deviation (y − ȳ).
2. Multiply the two deviations in each row.
3. Add the products.
4. Divide by (*n* − 1).

**Worked example:**

| x | y | x − 3 | y − 65 | Product |
| --- | --- | --- | --- | --- |
| 1 | 52 | −2 | −13 | 26 |
| 2 | 58 | −1 | −7 | 7 |
| 3 | 65 | 0 | 0 | 0 |
| 4 | 70 | 1 | 5 | 5 |
| 5 | 80 | 2 | 15 | 30 |
| | | | **Sum** | **68** |

s_xy = 68 / (5 − 1) = **17.0**

**Reading the sign:**

- **Positive:** when x is above its mean, y tends to be above its mean.
- **Negative:** when x is above its mean, y tends to be below its mean.
- **Near zero:** no linear co-movement.

**Limitation:** covariance depends on units. Measuring hours in minutes multiplies covariance by 60 without changing the relationship. That is why correlation is used to compare strength.

| | |
| --- | --- |
| **Use when** | You need a building block for correlation, regression slopes, PCA, or risk models |
| **Avoid when** | You want to compare strength across pairs with different units |

### Pearson correlation coefficient

Pearson's *r* divides covariance by both standard deviations, so the units cancel out.

**Formula:**

- **Population** (true means μ, divide by *N*):
  ρ(x, y) = cov(x, y) / (σₓ · σᵧ) = cov(x, y) / (√var(x) · √var(y)), where cov(x, y) = Σ (xᵢ − μₓ)(yᵢ − μᵧ) / N
- **Sample** (means x̄ and ȳ, divide by *n* − 1):
  r = s_xy / (s_x · s_y) = Σ (xᵢ − x̄)(yᵢ − ȳ) / √[ Σ(xᵢ − x̄)² · Σ(yᵢ − ȳ)² ]

ρ (rho) is the population symbol and *r* is the sample estimate. The divisor cancels between the covariance and the two standard deviations, so when you use the same convention throughout, both forms give the same result. For the sums in the second form, the *N* or (*n* − 1) cancels entirely.

**Easy steps (reusing the sums above):**

1. Sum of products = 68.
2. Σ(x − x̄)² = 4 + 1 + 0 + 1 + 4 = 10.
3. Σ(y − ȳ)² = 169 + 49 + 0 + 25 + 225 = 468.
4. r = 68 / √(10 × 468) = 68 / √4680 ≈ 68 / 68.41 ≈ **0.99**.

**Check with standard deviations:** s_x = √2.5 ≈ 1.58 and s_y = √117 ≈ 10.82, so r = 17.0 / (1.58 × 10.82) ≈ **0.99**.

**Properties:**

- **Range:** −1 ≤ r ≤ 1.
- **Unitless:** unchanged if you rescale either variable (hours or minutes, points or percent).
- **Symmetric:** r(x, y) = r(y, x).
- **Linear only:** it measures straight-line association, not curves.
- **±1:** every point lies exactly on a line.

**Rough strength guide** (conventions vary by field):

| \|r\| | Strength |
| --- | --- |
| 0 to 0.1 | Negligible |
| 0.1 to 0.3 | Weak |
| 0.3 to 0.5 | Moderate |
| Above 0.5 | Strong |

Our example, r ≈ 0.99, is a **very strong positive linear** relationship. The coefficient of determination r² ≈ 0.99 means about 99% of the variation in score is linearly associated with hours studied.

**Pearson's assumptions:** both variables are numeric and continuous (or close to it), the relationship is roughly linear, and there are no strong outliers.

### When Pearson's r misleads

| Trap | Example | What to do |
| --- | --- | --- |
| **Zero r, strong relationship** | *x* = {−2, −1, 0, 1, 2} and *y* = *x*² = {4, 1, 0, 1, 4}. r = 0, yet *y* is fully determined by *x* | Plot the data. The pattern is a curve |
| **One outlier drives r** | Add one student at (10, 30). r drops from about 0.99 to about **−0.50** | Check for outliers first (see [Outliers](#outliers)). Report r with and without the point |
| **Clusters mixed together** | Two groups with different trends combined | Split by group, then compute r for each |

Always plot the pairs before trusting a coefficient. See [Scatter plots](./statistical-plots.md#scatter-plots-and-their-types) for pattern types.

### Spearman rank correlation

Spearman's ρ (rho) is Pearson's r computed on **ranks** instead of raw values.

**Easy steps:**

1. Rank the x values (1 = smallest). Give tied values the average of their ranks.
2. Rank the y values the same way.
3. Compute Pearson's r on the two rank lists.

**Use when:** the relationship is monotonic but not straight (always rising or always falling), the data are ordinal (for example, 1–5 ratings), or outliers are present.

In the running example, the ranks match exactly, so ρ = **1**: the relationship is perfectly monotonic.

### Covariance and correlation in ML

- **Correlation matrix (EDA):** a quick view of how every pair of features moves together. Two inputs with |r| near 1 are redundant, which causes multicollinearity in linear models.
- **Correlation with the target:** a fast screen for useful features. A near-perfect correlation can signal **target leakage**, where the feature contains information from the future.
- **Covariance matrix:** the core object in PCA and in Gaussian models.

**Correlation is not causation.** A large *r* only says the two variables move together in this sample. It does not say that *X* produces *Y*. A third variable (a confounder) can drive both, the arrow can point the other way, or the sample itself can create the link. Showing that *X* causes *Y* needs a design such as a randomized experiment, not just a coefficient. See [Theory → Correlation vs causation](./theory.md#correlation-vs-causation) for the traps and methods.

## Common displays

| Plot | Use |
| --- | --- |
| Histogram | Shape from binned **frequencies** (or relative frequencies) |
| Box plot | Median, IQR, possible outliers |
| Frequency table | Counts (*f*), often with relative and cumulative columns |
| Bar chart | Compare category frequencies or relative frequencies |
| Ogive | Plot of cumulative frequency (or cum. relative) vs ordered classes |
| Scatter plot | Relationship between two numeric variables |

Detail on histograms (skew / modality), box plots, and scatter types: [`statistical-plots.md`](./statistical-plots.md).

## Descriptive vs inferential (quick)

| | Descriptive | Inferential |
| --- | --- | --- |
| Scope | This dataset only | Beyond this dataset |
| Output | Summaries and plots | Estimates, intervals, tests |
| Claim | “In this sample, mean = …” | “The population mean is likely …” |

In ML, descriptive work is most of **EDA**: catch skew, bad labels, and leaks before you train.