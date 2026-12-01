---
colorSchema: light
routerMode: hash
layout: cover
color: indigo-light
theme: neversink
mdc: true
neversink_slug: PS 211 - Lecture 19
exportFilename: ps211_fall2026_lecture19
---

# PS 211: Introduction to Experimental Design
## Fall 2026 · Section C1
### Lecture 19: Chi-Square, Non-Parametric Tests & Research Ethics

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Updates & Reminders

:: content ::
- Reminder: our second ==Data Write-Up== (ANOVA-based) is due **this coming Tuesday, December 8** at 11:59 p.m. — don't leave it to the last minute!
- ==Exam 4== is on **Thursday, Dec. 10** during class. **There will be no make-ups.**
    - Focuses on Lectures 15 - 19.
    - **NO MAKE-UPS**
- Office hours: Tuesdays, 8:45 – 10:45 a.m. (Kate); Wednesdays, 2:30 – 3:30 p.m. (Rola)
- Discussion 13 (Wed. 12/9): course wrap-up & Exam 4 practice.
- ==Course evaluations== are open.
- Regression practice questions (with answers): **Lecture 18, slides 34–40**.

---
layout: section
color: indigo-light
align: lt
---

Finishing Lecture 18
# Multiple regression: overlapping predictors and interactions

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-6-6
---

:: title ::
# Last time: regression in one slide

:: left ::

<div class="text-[15px] leading-snug">

**Simple regression** predicts an outcome (Y) from a predictor (X) with a line: $\hat{Y} = bX + a$

- **Slope (b):** how much predicted Y changes when X goes up 1 unit. For GPA: b = 0.555.
- **Intercept (a):** predicted Y when X = 0 (often outside the data).
- **Least squares:** the line with the smallest sum of squared prediction errors.
- **R²:** the proportion of variance in Y the line explains (.20 for GPA).

**Multiple regression** uses 2+ predictors. Each slope is that predictor's relationship with Y **holding the others constant**. Standardized slopes (β) put predictors in SD units so they can be compared.

</div>

:: right ::

<img src="/images/lecture18/slope_rise_run.png" alt="GPA regression line: 1 point higher in high school GPA predicts 0.555 points higher college GPA" class="w-full mx-auto"/>

<div class="text-xs text-gray-500 mt-1">First-year college GPA vs. high school GPA, 219 students (Lecture 18).</div>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-6-6
---

:: title ::
# Overlapping predictors

:: left ::

The verbal SAT slope, with and without high school GPA in the model:

<table class="compact-table text-base">
<thead><tr><th>Model</th><th>SAT slope (b)</th><th><i>p</i></th></tr></thead>
<tbody>
<tr><td>SAT alone</td><td>0.0017</td><td>&lt; .001</td></tr>
<tr><td>SAT + high school GPA</td><td>0.0012</td><td>&lt; .001</td></tr>
</tbody>
</table>

<div class="text-[15px] leading-snug">

**Why did it shrink?** SAT and high school GPA overlap (*r* = .21): students with higher SATs tend to have higher high school GPAs. On its own, SAT gets credit for some of what high school GPA explains. Holding high school GPA constant removes that shared part, so the SAT slope gets smaller.

SAT still predicts college GPA **over and above** high school GPA (*p* < .001): it adds something of its own.

</div>

:: right ::

<img src="/images/lecture19/overlap_venn.png" alt="Venn diagram: college GPA overlaps with high school GPA and verbal SAT; part of the overlap with college GPA is shared by both predictors" class="w-3/5 mx-auto"/>

<div class="text-[13px] leading-snug">

Each circle is a variable's variance. On its own, SAT gets credit for its pink slice **and** the orange shared slice. With high school GPA in the model, SAT's slope reflects only the **pink** slice.

</div>

<p v-click><StickyNote color="amber-light" title="When a slope disappears" width="100%">If a predictor's slope becomes non-significant once another is added, the two explain mostly the <b>same</b> variance. It doesn't mean the first predictor is unrelated to Y.</StickyNote></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-6-6
---

:: title ::
# Interactions in regression

:: left ::

<div class="text-[15px] leading-snug">

An **interaction** occurs when the effect of one predictor **depends on** the level of another: ==the relationship between X₁ and Y changes depending on X₂==. The same idea as in two-way ANOVA.

<p v-click>

**Example:** the relationship between stress and depression may depend on social support. Stress may predict depression strongly for people with little support and weakly for people with a lot (support "buffers" stress).

</p>

<p v-click>

To test it, add an **interaction term**, the product of the two predictors:

$$\hat{Y} = b_1X_1 + b_2X_2 + b_3(X_1 \times X_2) + a$$

If b₃ is significant, the slope for X₁ differs depending on X₂. In R: `lm(depression ~ stress * support)`, the same `*` as in `aov()`.

</p>

</div>

:: right ::

<img src="/images/lecture19/interaction_regression.png" alt="Left: depression rises with stress at the same rate for low and high support, parallel lines. Right: steep line for low support, nearly flat for high support" class="block mx-auto max-w-full max-h-92 w-auto h-auto object-contain"/>

<div class="text-xs text-gray-500 text-center">Illustration with made-up data.</div>



---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Regression practice: on your own

:: content ::

The regression practice questions are at the end of **Lecture 18 (slides 34–40)**, with answers:

- Slope and intercept
- Least squares
- Reading `lm()` output
- Which predictor matters most (standardized slopes)
- Overlapping predictors
- Interpreting b, R², and a non-significant slope

<div class="flex flex-col items-start mt-4">
<SpeechBubble color="amber-light" shape="round" position="bl" maxWidth="30rem">
Regression is on Exam 4. Work through these before the review on Tuesday.
</SpeechBubble>
<div class="ml-2 -mt-1"><IceCream :size="60" mood="excited" color="#FDA7DC" /></div>
</div>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Regression: the key concepts

:: content ::

<div class="grid grid-cols-4 gap-3 text-[13px] leading-snug">
<div class="border-2 border-gray-300 rounded-lg p-2">

**Prediction, not causation.** Predictor (X) and outcome (Y), not IV and DV: the data are usually observational.

</div>
<div class="border-2 border-gray-300 rounded-lg p-2">

**The line, $\hat{Y} = bX + a$.** b: change in predicted Y per 1-unit increase in X. a: predicted Y when X = 0 (interpret only if X = 0 is meaningful).

</div>
<div class="border-2 border-gray-300 rounded-lg p-2">

**Least squares.** The best line makes the sum of squared residuals (Y − Ŷ) as small as possible. The **standard error of the estimate** is the typical prediction error.

</div>
<div class="border-2 border-gray-300 rounded-lg p-2">

**R² (PRE).** How much the line cuts error compared with predicting the mean for everyone; the proportion of variance explained. An effect size, like η².

</div>
<div class="border-2 border-gray-300 rounded-lg p-2">

**Significance.** An *F* test for the whole model, a *t* test for each slope. With one predictor they're the same test (and the same *p* as the correlation).

</div>
<div class="border-2 border-gray-300 rounded-lg p-2">

**Multiple regression.** 2+ predictors; each slope holds the others constant. Overlapping predictors share variance, so slopes shrink when a correlated predictor is added.

</div>
<div class="border-2 border-gray-300 rounded-lg p-2">

**Standardized slopes (β).** Slopes in SD units, so predictors on different scales can be compared. With one predictor, β = *r*.

</div>
<div class="border-2 border-gray-300 rounded-lg p-2">

**Interactions.** Add the product X₁ × X₂. If its slope is significant, the effect of X₁ depends on X₂, the same idea as in two-way ANOVA.

</div>
</div>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Correlation vs. regression

:: left ::

<div class="text-[15px] leading-snug">

### Correlation
- Measures the **strength and direction** of a linear relationship: how X and Y vary together relative to how much each varies on its own
- **Symmetric:** *r*(X, Y) = *r*(Y, X)
- Ranges from −1 to +1; **unitless**
- Describes the association; no prediction

</div>

:: right ::

<div class="text-[15px] leading-snug">

<div v-click>

### Regression
- **Predicts Y from X** with the line that minimizes squared prediction errors
- **Asymmetric:** predicting Y from X gives a different line than predicting X from Y
- The slope can be any number; **units matter**. A slope can be tiny even when *r* is strong, if X is measured in big units.
- Used for prediction

</div>

<div v-click>

**Both** detect a linear relationship if there is one, and both are tested against H₀: no linear association (*r* = 0, slope = 0). The test statistic depends on the **effect size** and the **sample size**: larger samples have more power to detect smaller effects.

</div>

</div>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# ANOVA and regression: the same idea

:: content ::

- ANOVA is a special case of regression in which the predictor is ==categorical== (group membership).
- ANOVA asks: is the variance **between** group means large compared with the variance **within** groups? In regression terms: does knowing someone's **group** help **predict** their score?

<p v-click>

- Both split the outcome's variance into ==the part the predictors explain== and the part left over (error). η² and R² are the same kind of number: explained ÷ total.

</p>

<p v-click>

- Both can handle several predictors (factors in ANOVA, variables in regression), interactions, and designs that mix within- and between-subjects variables.

</p>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Where we are: the last lecture

:: content ::

That finishes regression. The rest of today is the last new material of the course, in three parts:

<div class="grid grid-cols-3 gap-3 mt-4 text-sm">
<div class="border-2 border-gray-300 rounded-lg p-3"><b>1. The core idea, one more time</b><br/>Every test statistic is a signal-to-noise ratio. Why that is the thing to remember.</div>
<div class="border-2 border-indigo-400 bg-indigo-50 rounded-lg p-3"><b>2. One last family of tests</b><br/>Outcomes that are categories, not numbers: chi-square and other non-parametric tests.</div>
<div class="border-2 border-gray-300 rounded-lg p-3"><b>3. When the machinery is misused</b><br/>p-hacking, the replication crisis, and what honest science looks like now. The most important part of today.</div>
</div>

<p v-click>

<div class="flex items-center gap-4 mt-6">
<IceCream :size="80" mood="excited" color="#FDA7DC" />
<SpeechBubble color="amber-light" shape="round" position="l" maxWidth="36rem">Tuesday is the Exam 4 review and Wednesday's Discussion 13 is Exam 4 practice, so part 2 stays light. Part 3 is the one to take with you.</SpeechBubble>
</div>

</p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Review: why do we need inferential statistics?

:: left ::

- We almost always observe **samples**, not whole populations. A sample is a subset of the population we care about.
- We want to make **inferences** about the population. When we test a treatment for depression, we want to know whether it works for people with depression in general, not just for the people in our study.

:: right ::

<div v-click>

**Samples vary**, for many reasons:
- **Sampling error:** random differences from one sample to the next
- **Measurement error:** imprecision in our measures
- **Individual differences:** real variability among people
- **True population effects:** the differences we actually care about!

</div>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Review: the core idea

::content::

- We use inferential statistics to evaluate whether the patterns we see in our sample data are likely to reflect ==true effects in the population==, or if they could have arisen just by chance due to variability.

<p v-click>

- We can think of all statistical tests as comparing **signal** to **noise**:
    - Signal: the meaningful effect we are trying to detect (e.g., difference between groups, association between variables)
    - Noise: the random variability that obscures the signal (e.g., individual differences, measurement error)

</p>

<p v-click>

- The key question: **Is the signal strong enough relative to the noise to conclude that there is a real effect in the population?**
- Our ==test statistics== quantify this signal-to-noise ratio.

</p>

<p v-click>

<div class="flex items-center gap-4 mt-1">
<IceCream :size="60" mood="excited" color="#FDA7DC" />
<SpeechBubble color="amber-light" shape="round" position="l" maxWidth="40rem">If you remember one thing from this course, let it be this: every test statistic we've covered — <i>z</i>, <i>t</i>, <i>F</i>, even <i>r</i> — is a signal-to-noise ratio!</SpeechBubble>
</div>

</p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Signal and noise in practice

:: left ::

**How we quantify signal**
- Differences between group means (*t* tests, ANOVA)
- Strength of association (correlation, regression slopes)

:: right ::

**How we quantify noise**
- Standard deviation
- Standard error
- Within-group variance (MS<sub>Within</sub>)
- Residual error in regression

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Tests we've covered: means

:: content ::

<div class="grid grid-cols-2 gap-3 text-[13px] leading-snug">
<div class="border-2 border-gray-300 rounded-lg p-2">

**z test**<br/><span class="text-indigo-600 italic">Does our sample mean come from a population with a known mean?</span>

- Population SD (σ) must be **known** (rare in practice)
- Null world: the standard normal distribution
- e.g., a new teaching method vs. test scores from prior years with known μ and σ

</div>
<div class="border-2 border-gray-300 rounded-lg p-2">

**Single-sample t test**<br/><span class="text-indigo-600 italic">Same question, but σ is unknown</span>

- σ is **estimated** from the sample SD (s)
- Null world: the *t* distribution, with wider tails than z
- e.g., does average sleep in a sample differ from the recommended 8 hours?

</div>
<div class="border-2 border-gray-300 rounded-lg p-2">

**Paired-samples t test**<br/><span class="text-indigo-600 italic">Do two related measurements differ?</span>

- Two measurements from the **same people**
- Works on **difference scores** (e.g., post − pre) and tests whether their mean differs from 0
- e.g., fitness before vs. after a training program

</div>
<div class="border-2 border-gray-300 rounded-lg p-2">

**Independent-samples t test**<br/><span class="text-indigo-600 italic">Do the means of two separate groups differ?</span>

- Two **different groups** of people
- Pools the variance from both groups
- e.g., blood pressure on a new drug vs. placebo

</div>
</div>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Tests we've covered: ANOVA

:: content ::

<div class="grid grid-cols-3 gap-3 text-[13px] leading-snug">
<div class="border-2 border-gray-300 rounded-lg p-2">

**One-way between-groups ANOVA**<br/><span class="text-indigo-600 italic">Do the means of 3+ independent groups differ?</span>

- *F* = between-group variance (signal) ÷ within-group variance (noise)
- A significant *F* says some means differ; **post-hoc tests** (e.g., Tukey) say which
- e.g., do three teaching methods produce different average scores?

</div>
<div class="border-2 border-gray-300 rounded-lg p-2">

**One-way repeated-measures ANOVA**<br/><span class="text-indigo-600 italic">Do the means of 3+ related measurements differ?</span>

- 3+ conditions in the **same people**
- Removes each person's overall level (subject variability) from the noise, so it is more powerful
- e.g., reaction times to three kinds of stimuli in the same participants

</div>
<div class="border-2 border-gray-300 rounded-lg p-2">

**Factorial (two-way) ANOVA**<br/><span class="text-indigo-600 italic">Do groups defined by 2+ IVs differ?</span>

- Tests each **main effect** and the **interaction**
- An interaction: the effect of one IV **depends on** the level of the other
- e.g., effects of drug type and dosage on symptoms

</div>
</div>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Tests we've covered: relationships

:: content ::

<div class="grid grid-cols-3 gap-3 text-[13px] leading-snug">
<div class="border-2 border-gray-300 rounded-lg p-2">

**Correlation**<br/><span class="text-indigo-600 italic">Are two numeric variables linearly related?</span>

- Pearson's *r*: **strength** and **direction** of the association
- Tested by converting *r* to a *t* statistic; significance depends on *r* **and** N
- e.g., study time and exam scores

</div>
<div class="border-2 border-gray-300 rounded-lg p-2">

**Simple linear regression**<br/><span class="text-indigo-600 italic">Can we predict Y from X?</span>

- Best-fit line Ŷ = bX + a, found by minimizing squared errors
- Gives the slope, intercept and residuals; unstandardized (b) or standardized (β) slopes
- Model fit (R²) and a significance test for the slope

</div>
<div class="border-2 border-gray-300 rounded-lg p-2">

**Multiple regression**<br/><span class="text-indigo-600 italic">Can we predict Y from several Xs at once?</span>

- Tests each predictor's **unique** contribution, holding the others constant
- Can include interaction terms
- Extensions handle categorical predictors (dummy coding) and within-subjects variables (mixed-effects models)

</div>
</div>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Every test so far

:: content ::

<table class="compact-table text-[11px] leading-tight">
<thead><tr><th>Test</th><th>Question</th><th>IV / predictor</th><th>DV / outcome</th><th>Test statistic</th><th>Effect size</th><th>R</th></tr></thead>
<tbody>
<tr><td><b>z test</b></td><td>Is a sample mean different from a known μ (σ known)?</td><td>—</td><td>Numeric</td><td>z = (M − μ) / σ<sub>M</sub></td><td>d</td><td><code>pnorm()</code></td></tr>
<tr><td><b>Single-sample <i>t</i></b></td><td>Same, but σ estimated from the sample</td><td>—</td><td>Numeric</td><td><i>t</i>, df = n − 1</td><td>d</td><td><code>t.test(x, mu = )</code></td></tr>
<tr><td><b>Paired-samples <i>t</i></b></td><td>Do two conditions differ, same people?</td><td>Categorical, 2 levels (within)</td><td>Numeric</td><td><i>t</i>, df = n<sub>pairs</sub> − 1</td><td>d</td><td><code>t.test(paired = TRUE)</code></td></tr>
<tr><td><b>Independent-samples <i>t</i></b></td><td>Do two separate groups differ?</td><td>Categorical, 2 levels (between)</td><td>Numeric</td><td><i>t</i>, df = n₁ + n₂ − 2</td><td>d</td><td><code>t.test(var.equal = TRUE)</code></td></tr>
<tr><td><b>One-way ANOVA</b></td><td>Do 3+ separate groups differ?</td><td>Categorical, 3+ levels (between)</td><td>Numeric</td><td><i>F</i>(k − 1, N − k)</td><td>η²</td><td><code>aov(dv ~ group)</code></td></tr>
<tr><td><b>Repeated-measures ANOVA</b></td><td>Do 3+ conditions differ, same people?</td><td>Categorical, 3+ levels (within)</td><td>Numeric</td><td><i>F</i>(k − 1, (k − 1)(n − 1))</td><td>partial η²</td><td><code>aov(+ Error())</code></td></tr>
<tr><td><b>Two-way ANOVA</b></td><td>Two main effects and an interaction</td><td>2 categorical IVs</td><td>Numeric</td><td>3 <i>F</i>s, shared MS<sub>Within</sub></td><td>η² per effect</td><td><code>aov(dv ~ a * b)</code></td></tr>
<tr><td><b>Correlation</b></td><td>Do two numeric variables go together?</td><td>Numeric</td><td>Numeric</td><td><i>r</i>, tested with <i>t</i>, df = N − 2</td><td><i>r</i>, <i>r</i>²</td><td><code>cor.test()</code></td></tr>
<tr><td><b>Regression</b></td><td>Can X (or several Xs) predict Y?</td><td>Numeric (1 or more)</td><td>Numeric</td><td><i>t</i> per slope; <i>F</i> for the model</td><td>R², β</td><td><code>lm()</code></td></tr>
<tr class="text-gray-400"><td><b>χ² goodness-of-fit</b></td><td>Do counts match what H₀ predicts?</td><td>—</td><td>Categorical (1 variable)</td><td colspan="3"><i>today</i></td></tr>
<tr class="text-gray-400"><td><b>χ² test of independence</b></td><td>Are two categorical variables related?</td><td>Categorical</td><td>Categorical</td><td colspan="3"><i>today</i></td></tr>
</tbody>
</table>

<div class="text-[14px] mt-2">

Every row: a numeric outcome, and a test statistic that is **signal ÷ noise**. The last two rows are what's left: outcomes that are **categories**, so there are no means to compare.

</div>

---
layout: section
color: indigo-light
align: lt
---

Part 2. One last family of tests...
# Categorical outcomes: chi-square and non-parametric tests

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::

# Assumptions of Parametric Tests

:: content ::
The tests we have discussed so far assume that:
- Data are randomly sampled
- Observations are independent
- Distribution of scores (or residuals) in the population is **approximately normal**
- Outcome variable is ==numeric==
    - Interval or ratio scale
    - Not ordinal or categorical

<p v-click>

- When assumptions hold: parametric tests are powerful.
- When badly violated: results can be biased.

</p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-5-7
---

:: title ::
# Non-parametric tests

:: left ::

- Make **no assumption** that scores follow a normal (or any particular) distribution. They work with **ranks** (which score was biggest, second biggest...) or **counts** instead of raw scores.
- Reach for them when the sample is small and clearly skewed, the outcome is ordinal (rankings, Likert items), there are extreme outliers, or the outcome is a **category** rather than a number.

<p v-click><StickyNote color="amber-light" title="The trade" width="100%">Fewer assumptions, less power. When a parametric test's assumptions hold, use it.</StickyNote></p>

:: right ::

<div class="text-sm">

**Rank-based twins of the tests you know** (do not memorize; just know they exist)

- Independent-samples *t* → Mann–Whitney *U*; paired-samples *t* → Wilcoxon signed-rank
- One-way ANOVA → Kruskal–Wallis; repeated-measures ANOVA → Friedman
- Pearson *r* → Spearman's ρ

**For categorical outcomes** (next)

| Question | Test |
|---|---|
| One categorical variable: do the counts match a prediction? | **Chi-square goodness-of-fit** |
| Two categorical variables: are they related? | **Chi-square test of independence** |

</div>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Chi-square tests: counts instead of means

:: content ::

<div class="text-[15px] leading-snug">

- Used when the **outcome is a category**: which dining hall, which hand, yes or no. The data are **counts** in each category, not scores.
- They play the role for categorical outcomes that *t* tests and ANOVA play for numeric ones.
- Two main types: **goodness-of-fit** (one categorical variable) and the **test of independence** (two categorical variables).
- The test compares the counts we **observed** with the counts we would **expect** if $H_0$ were true:

$$\chi^2 = \sum \frac{(\text{observed} - \text{expected})^2}{\text{expected}}$$

<p v-click>

- Same shape as every test so far: a **signal** (how far the observed counts are from $H_0$'s prediction) over **noise** (how big the expected counts are). Big discrepancies give a big $\chi^2$ and a small p.
- The null world is the **chi-square distribution**; its df come from the number of categories, not the number of people.

</p>

</div>

<p v-click><StickyNote color="green-light" title="Six steps, again" width="60%">State hypotheses, choose α, find the null world, compute the statistic, compare, decide. Only the arithmetic changed.</StickyNote></p>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Chi-square goodness-of-fit test

:: content ::

- Used with **one categorical variable**: do the counts in each category match an expected distribution?
- Compares the **observed** count in each category with the count **expected** from a theory, often that every category is equally common (a uniform distribution).

<p v-click>

- **H₀:** the observed frequencies match the expected frequencies. **H₁:** they don't.
- Large discrepancies between observed and expected → a large χ² → reject H₀.
- **Null world:** the chi-square distribution with **df = k − 1** (k = number of categories).
- In R: `chisq.test()`

</p>

<p v-click><StickyNote color="green-light" title="Examples" width="70%">Are the colors in a bag of Skittles really equally common? Count each color and compare with equal expected counts. Or: are your top 5 Spotify artists played equally often?</StickyNote></p>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Chi-square test of independence

:: content ::

- Used with **two categorical variables**: are they **associated**?
- The counts go in a table with one variable's categories as rows and the other's as columns.

<p v-click>

- **H₀:** the two variables are independent (no association): the proportions in each column are the same in every row.
- **H₁:** the variables are associated.
- The **expected** counts are what each cell would hold if H₀ were true, based on the row and column totals.
- **Null world:** chi-square distribution with **df = (rows − 1) × (columns − 1)**. In R: `chisq.test(table(x, y))`

</p>

<p v-click><StickyNote color="green-light" title="Example" width="70%">Is voting preference (Democrat, Republican, Independent) associated with age group (18–29, 30–44, 45–60, 60+)?</StickyNote></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-6-6
---

:: title ::
# Goodness-of-fit: which hand ends up on top?

:: left ::

Clap your hands. Which hand is on top: left, right, or neither?

**Real data:** 236 statistics students at the University of Adelaide were asked exactly this (Venables & Ripley; R's `MASS::survey`).

| | Left | Neither | Right |
|---|:---:|:---:|:---:|
| Observed | 39 | 50 | 147 |
| Expected if $H_0$ (all equal) | 78.7 | 78.7 | 78.7 |

<Admonition title="Question" color="teal-light" width="100%">

$H_0$: the three answers are equally common. Before running it: does the table look like $H_0$?

</Admonition>

:: right ::

<p v-click>

```r
chisq.test(table(survey$Clap))
#>  Chi-squared test for given probabilities
#> X-squared = 89.805, df = 2, p-value < 2.2e-16
```

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

Reject $H_0$: the counts are nowhere near equal, $\chi^2(2) = 89.8$, $p < .001$. Most people put the right hand on top. df = 3 categories − 1.

</Admonition></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-6-6
---

:: title ::
# Independence: does your writing hand predict it?

:: left ::

Same students, two categorical variables: **writing hand** and **hand on top**.

| | Left on top | Neither | Right on top |
|---|:---:|:---:|:---:|
| Left-handed (18) | 9 | 5 | 4 |
| Right-handed (217) | 29 | 45 | 143 |

$H_0$: which hand ends up on top is **unrelated** to which hand you write with. If so, the two rows should have the same *proportions*.

:: right ::

<p v-click>

```r
chisq.test(table(survey$W.Hnd, survey$Clap))
#>  Pearson's Chi-squared test
#> X-squared = 19.252, df = 2, p-value = 6.598e-05
#> Warning: Chi-squared approximation may be incorrect
```

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

Reject $H_0$: $\chi^2(2) = 19.3$, $p < .001$. Half of the left-handers put the left hand on top; one in eight right-handers do. df = (rows − 1) × (columns − 1).

</Admonition></p>

<p v-click><StickyNote color="amber-light" title="About that warning" width="100%">Only 18 left-handers, so two <i>expected</i> counts are below 5 and R warns that the approximation may be off. Here χ² is so far past the cutoff that the conclusion is safe; in a borderline case, it wouldn't be.</StickyNote></p>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# A puzzle from the news: twins in the Senate

:: content ::

<img src="/images/lecture15/senate_twins.png" alt="WAPT News graphic: Senate Democrats Scott Colom, Mark Kelly, Patty Murray, and Brian Schatz, each of whom has an identical twin" class="w-7/12 mx-auto rounded"/>

<div class="text-center mt-3">

With Scott Colom's win in Mississippi, **4 of the 56 Democratic senators are identical twins**. About **1 in 200 people** is an identical twin.<br/>Are identical twins more likely to become Democratic senators? The outcome is a **category** (twin or not), so we count.

</div>

<div class="text-xs text-gray-500 text-center mt-2">Image and story: Ware (2026, Nov. 12), "Scott Colom's win adds a fourth identical twin to Senate Democrats," WAPT News.</div>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-6-6
---

:: title ::
# Twins in the Senate: goodness-of-fit

:: left ::

| | Twin | Not a twin |
|---|:---:|:---:|
| Observed | 4 | 52 |
| Expected if $H_0$ (1 in 200) | 0.28 | 55.72 |

```r
chisq.test(c(4, 52), p = c(1/200, 199/200))
#> X-squared = 49.671, df = 1, p-value = 1.818e-12
#> Warning: Chi-squared approximation may be incorrect
```

:: right ::

<p v-click>

**Reject H₀:** 4 twins is far more than the 0.28 we'd expect by chance, χ²(1) = 49.7, *p* < .001.

</p>

<p v-click>

Why twins win elections is another question: this is observational data, so the test can't tell us.

</p>

<div v-click class="text-xs text-gray-500 mt-4">

**Aside:** R's warning is because the expected count (0.28) is below 5, so this *p* value is only approximate. With a result this extreme, the conclusion doesn't change.

</div>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Limitations of Non-Parametric Tests

:: left ::

### Disadvantages
- Lower power
- Cannot model complex designs easily
- Harder to interpret effect sizes


::right::

### Advantages
- Fewer assumptions
- More robust to outliers
- Useful for ordinal or categorical variables
- Still allow valid inference in messy real-world data

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Every test in the course

:: content ::

<table class="compact-table text-[11px] leading-tight">
<thead><tr><th>Test</th><th>Question</th><th>IV / predictor</th><th>DV / outcome</th><th>Test statistic</th><th>Effect size</th><th>R</th></tr></thead>
<tbody>
<tr><td><b>z test</b></td><td>Is a sample mean different from a known μ (σ known)?</td><td>—</td><td>Numeric</td><td>z = (M − μ) / σ<sub>M</sub></td><td>d</td><td><code>pnorm()</code></td></tr>
<tr><td><b>Single-sample <i>t</i></b></td><td>Same, but σ estimated from the sample</td><td>—</td><td>Numeric</td><td><i>t</i>, df = n − 1</td><td>d</td><td><code>t.test(x, mu = )</code></td></tr>
<tr><td><b>Paired-samples <i>t</i></b></td><td>Do two conditions differ, same people?</td><td>Categorical, 2 levels (within)</td><td>Numeric</td><td><i>t</i>, df = n<sub>pairs</sub> − 1</td><td>d</td><td><code>t.test(paired = TRUE)</code></td></tr>
<tr><td><b>Independent-samples <i>t</i></b></td><td>Do two separate groups differ?</td><td>Categorical, 2 levels (between)</td><td>Numeric</td><td><i>t</i>, df = n₁ + n₂ − 2</td><td>d</td><td><code>t.test(var.equal = TRUE)</code></td></tr>
<tr><td><b>One-way ANOVA</b></td><td>Do 3+ separate groups differ?</td><td>Categorical, 3+ levels (between)</td><td>Numeric</td><td><i>F</i>(k − 1, N − k)</td><td>η²</td><td><code>aov(dv ~ group)</code></td></tr>
<tr><td><b>Repeated-measures ANOVA</b></td><td>Do 3+ conditions differ, same people?</td><td>Categorical, 3+ levels (within)</td><td>Numeric</td><td><i>F</i>(k − 1, (k − 1)(n − 1))</td><td>partial η²</td><td><code>aov(+ Error())</code></td></tr>
<tr><td><b>Two-way ANOVA</b></td><td>Two main effects and an interaction</td><td>2 categorical IVs</td><td>Numeric</td><td>3 <i>F</i>s, shared MS<sub>Within</sub></td><td>η² per effect</td><td><code>aov(dv ~ a * b)</code></td></tr>
<tr><td><b>Correlation</b></td><td>Do two numeric variables go together?</td><td>Numeric</td><td>Numeric</td><td><i>r</i>, tested with <i>t</i>, df = N − 2</td><td><i>r</i>, <i>r</i>²</td><td><code>cor.test()</code></td></tr>
<tr><td><b>Regression</b></td><td>Can X (or several Xs) predict Y?</td><td>Numeric (1 or more)</td><td>Numeric</td><td><i>t</i> per slope; <i>F</i> for the model</td><td>R², β</td><td><code>lm()</code></td></tr>
<tr class="bg-indigo-50"><td><b>χ² goodness-of-fit</b></td><td>Do counts match what H₀ predicts?</td><td>—</td><td>Categorical (1 variable)</td><td>χ², df = categories − 1</td><td>—</td><td><code>chisq.test(counts)</code></td></tr>
<tr class="bg-indigo-50"><td><b>χ² test of independence</b></td><td>Are two categorical variables related?</td><td>Categorical</td><td>Categorical</td><td>χ², df = (rows − 1)(cols − 1)</td><td>—</td><td><code>chisq.test(table)</code></td></tr>
</tbody>
</table>

<div class="text-[14px] mt-2">

Choosing a test: **what kind of outcome** (numeric or categorical)? **What kind of predictor**, and how many levels? **Same people or different people?**

</div>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Multiple choice practice: which test?

:: left ::

<Admonition title="Multiple choice 1" color="teal-light" width="100%">

A researcher asks 200 BU students which dining hall they prefer (Marciano, Warren, West) and wants to know whether the three are equally popular. Which test?

- **A)** Chi-square goodness-of-fit.
- **B)** One-way ANOVA.
- **C)** Independent-samples *t* test.
- **D)** Chi-square test of independence.

</Admonition>

<Admonition title="Answer" color="green-light" width="100%" v-click>

**A.** One categorical variable, counts in three categories, compared with a prediction (equal thirds). No means anywhere, so no *t* or *F*.

</Admonition>

:: right ::

<p v-click>

<Admonition title="Multiple choice 2" color="teal-light" width="100%">

She then asks whether dining-hall preference is related to whether the student lives on East or West Campus. Which test?

- **A)** Repeated-measures ANOVA.
- **B)** Pearson correlation.
- **C)** Chi-square goodness-of-fit.
- **D)** Chi-square test of independence.

</Admonition>

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**D.** Two categorical variables (preference, campus); the question is whether they are associated. Correlation needs two numeric variables.

</Admonition></p>

---
layout: section
color: indigo-light
align: lt
---

Part 3. When the machinery gets misused...
# Research ethics: p-hacking and the replication crisis

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Why ethics belongs in a statistics course

:: content ::

- Every test in this course rests on one promise: with α = .05, **if nothing is real, we get fooled only 5% of the time.**
- That promise holds for **one test, planned in advance**. (Lecture 15: running more *t* tests than planned is exactly why post-hoc corrections exist.)

<p v-click>

- Today: the ordinary, usually well-intentioned ways researchers break that promise, how much it costs, how common it is, and how the field is fixing it.
- None of it requires fraud. Most of it was standard practice until about 2011, and some of it still is.

</p>

<p v-click><StickyNote color="amber-light" title="Scope" width="80%">There are whole courses on research ethics: consent, deception, privacy, animal research. Today is only the data-analysis slice, the part a statistics course can do something about.</StickyNote></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-5-7
---

:: title ::
# Flexibility 1: testing many outcomes

:: left ::

- Suppose a study measures **ten** outcomes and there is no real effect on any of them.
- Each test is a separate ticket in the 5% lottery. The chance that *at least one* comes up p < .05 is $1 - 0.95^{10} = 40\%$.

<p v-click>

- Reporting only the winner, as if it had been the plan, is ==**p-hacking**==. Writing the paper as if that outcome was the hypothesis all along is ==**HARKing**== (Hypothesizing After the Results are Known).

</p>

:: right ::

<img src="/images/lecture19/many_outcomes.png" alt="Chance of at least one p below .05 as a function of the number of outcomes tested" class="w-full mx-auto"/>

<div class="text-xs text-gray-500 mt-1">Two groups of n = 20, no real effect; 20,000 fake studies per point. Same math as Lecture 15's multiple comparisons.</div>

<p v-click><StickyNote color="green-light" title="Sound familiar?" width="100%">Your Data Write-Ups had exactly one research question, one outcome and one test, chosen before you looked. That was not an accident.</StickyNote></p>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Flexibility 2: peeking at the data

:: content ::

<img src="/images/lecture19/optional_stopping.png" alt="p-value trajectories of fake studies with no real effect, and the false-positive rate as a function of the number of peeks" class="w-11/12 mx-auto"/>

<p v-click>

- **Left:** 12 fake studies, no real effect, checking p after every 5 participants per group. The red ones "found" something and stopped. Four of twelve.
- **Right:** peek 19 times and your 5% false-positive rate is 23%. This is ==**optional stopping**==: collecting data until p < .05, then stopping. The honest version is Lecture 11: choose n in advance with a power analysis, collect all of it, then look once.

</p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-7-5
---

:: title ::
# Researcher degrees of freedom

:: left ::

==**Researcher degrees of freedom**== are the choices made *during* a study that could reasonably go either way, and that change the result:

- Which outcome measure to report
- When to stop collecting data
- Which participants count as "outliers"
- Which covariates to control for
- Which conditions, or which subgroups, to report
- One-tailed or two-tailed

<p v-click>

- Alone, each looks like ordinary judgment. The problem is **who decides**: someone who knows which branch helps the hypothesis, deciding after seeing the data.

</p>

:: right ::

<p v-click><StickyNote color="amber-light" title="Why this matters" width="100%">Each choice seems harmless on its own. Together they inflate the false-positive rate dramatically: the same alpha-inflation problem as running many t tests (Lecture 15), hidden inside one study.</StickyNote></p>

<p v-click><SpeechBubble color="amber-light" shape="round" position="t" maxWidth="22rem">Gelman and Loken call this the <b>garden of forking paths</b>: you only walked one path, but you would have found a result on many of them.</SpeechBubble></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# p-hacking, by name

:: left ::

==**p-hacking**==: changing the data or the analysis until a result is statistically significant (p < .05). Common forms:

- **Cherry-picking:** reporting only the data points or analyses that support the conclusion
- **Data dredging:** running many analyses that weren't planned, which raises the chance of a false positive
- **Post-hoc hypothesizing (HARKing):** making up the hypothesis after seeing the data

:: right ::

<div v-click>

**Example.** A researcher tests a new anxiety drug on 20 people: p = .08. Then they:
- add 10 more participants → p = .04
- exclude 2 "outliers" → p = .03
- test several other outcome measures → one has p = .02

and report only the final, significant result.

</div>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-6-6
---

:: title ::
# A real example: can a song make you younger?

:: left ::

**The study** (Simmons, Nelson & Simonsohn, 2011). 20 Penn undergraduates listened to either the Beatles' *When I'm Sixty-Four* or *Kalimba* (the sample track that came with Windows 7). Afterward they reported their birth date. Controlling for their father's age, the people who had heard *When I'm Sixty-Four* were nearly 1.5 years **younger** (adjusted M = 20.1 vs. 21.5 years), $F(1, 17) = 4.92$, $p = .040$.

<Admonition title="Question" color="teal-light" width="100%">

Published in *Psychological Science*, with a real p value. What is wrong with it?

</Admonition>

<Admonition title="Answer" color="green-light" width="100%" v-click>

Everything. A song cannot change your birth date. The authors ran it on purpose, using only choices that were normal at the time, to show how easily they produce an impossible finding.

</Admonition>

:: right ::

<p v-click>

**How the authors got this result.** Later in the same paper, Simmons and colleagues revealed everything they had done while running this study:

- Ran a **third song condition** and dropped it.
- Measured **many** other outcomes.
- Checked the result after every few participants and **stopped when it worked**.
- Chose the covariate (father's age) **after** looking at the data.

</p>

<p v-click><StickyNote color="amber-light" title="The point" width="100%">Nothing here was fraud. Every step was a researcher degree of freedom. Simmons, Nelson & Simonsohn (2011), <i>Psychological Science</i>.</StickyNote></p>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# How much does flexibility cost?

:: content ::

<img src="/images/lecture19/simmons_table1.png" alt="False-positive rates for four researcher degrees of freedom and their combination, from Simmons et al. 2011" class="w-9/12 mx-auto"/>

<p v-click>

- Simmons et al. simulated each practice on pure noise. Alone, each one roughly **doubles** the false-positive rate. All four together: **61%**. A coin flip, weighted toward a result that is not there.

</p>

<div class="text-xs text-gray-500 mt-1">Simmons, Nelson & Simonsohn (2011), Table 1. Two-sample comparisons, n = 20 per group, α = .05 two-tailed.</div>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-5-7
---

:: title ::
# How common is this?

:: left ::

In 2012, John, Loewenstein and Prelec surveyed **2,155 academic psychologists** in the U.S. and asked whether they had ever done each of these things.

<Admonition title="Guess" color="teal-light" width="100%">

What fraction admitted to *not reporting all of a study's outcome measures*?

</Admonition>

<p v-click><StickyNote color="amber-light" title="The real problem" width="100%">Fraud is rare. The everyday practices are not, and in 2012 most researchers did not think of them as cheating.</StickyNote></p>

:: right ::

<p v-click>

<div class="text-sm">

| Practice | Admitted it |
|---|:---:|
| Not reporting all of a study's outcome measures | **63%** |
| Collecting more data after checking whether p < .05 | **56%** |
| Reporting only the studies that "worked" | **46%** |
| Excluding data after seeing the effect of doing so | **38%** |
| Presenting an unexpected finding as predicted (HARKing) | **27%** |
| Rounding p (e.g., .054 reported as "< .05") | **22%** |
| Falsifying data | **0.6%** |

</div>

<div class="text-xs text-gray-500 mt-1">John, Loewenstein & Prelec (2012), <i>Psychological Science</i>; self-admission rates, control condition.</div>

</p>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Why is p-hacking a problem?

:: content ::

- It **increases false positives** (Type I errors): the 5% promise becomes 20%, 40%, 60%.
- It undermines the **credibility** of research findings.
- It leads to wrong conclusions and **wasted resources**: other labs build on effects that aren't there.
- It erodes **public trust** in science.

<p v-click>

- It is a major contributor to the =="replication crisis"== in psychology and other fields.

</p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-6-6
---

:: title ::
# The replication crisis

:: left ::

- In 2015, **270 researchers** redid **100 published psychology studies** from 2008, using the original materials and usually larger samples.
- Originals: **97%** significant. Replications: **36%**.
- The replication effect sizes were, on average, **half** the size of the originals.

<p v-click>

- Not all of this is p-hacking: some originals were real but small, some replications differed in details. But a field where a third of its findings hold up has a problem, and the practices on the last few slides are the leading explanation.

</p>

<div class="text-xs text-gray-500 mt-2">Open Science Collaboration (2015), <i>Science</i>.</div>

:: right ::

<img src="/images/lecture19/osc2015.png" alt="Percent significant and mean effect size for original studies versus replications" class="w-full mx-auto"/>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Findings you may have heard of

:: content ::

<div class="grid grid-cols-3 gap-4 text-sm">
<div class="border-2 border-gray-300 rounded-lg p-3">
<b>Power posing</b><br/>
Two minutes in an expansive pose raised testosterone and risk-taking (Carney, Cuddy & Yap, 2010; n = 42).<br/><br/>
<span class="text-red-700"><b>Then:</b></span> a replication with n = 200 found no hormonal or behavioral effects; only "feeling more powerful" survived (Ranehill et al., 2015).
</div>
<div class="border-2 border-gray-300 rounded-lg p-3">
<b>Elderly priming</b><br/>
Unscrambling sentences containing words like <i>Florida</i> and <i>bingo</i> made students walk more slowly to the elevator (Bargh, Chen & Burrows, 1996).<br/><br/>
<span class="text-red-700"><b>Then:</b></span> the effect appeared only when experimenters expected it and timed with stopwatches; with automatic timing it vanished (Doyen et al., 2012).
</div>
<div class="border-2 border-gray-300 rounded-lg p-3">
<b>Neonatal imitation</b><br/>
Newborns imitate tongue protrusion and other gestures (Meltzoff & Moore, 1977), a staple of every developmental textbook.<br/><br/>
<span class="text-red-700"><b>Then:</b></span> 106 infants tested at 1, 3, 6 and 9 weeks on 11 gestures showed no imitation (Oostenbroek et al., 2016).
</div>
</div>

<p v-click><StickyNote color="amber-light" title="Small samples, big claims" width="80%">Notice the pattern: tiny original samples, striking findings, large replications that find nothing. Lecture 11 told you why: with low power, a significant result is more likely to be a fluke than a discovery.</StickyNote></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-5-7
---

:: title ::
# Let's p-hack: a fake study, step by step

:: left ::

**The study.** 50 students, randomly assigned to study with lo-fi music or in silence. Ten outcome measures: quiz score, recall, focus, mood, reaction time, creativity, enjoyment, stress, confidence, attention.

<StickyNote color="amber-light" title="The catch" width="100%">Every number was made by a random number generator. There is <b>no real effect of anything on anything</b>. Watch what a researcher who badly wants a result can do with it.</StickyNote>

<p v-click><div class="text-sm text-gray-600 mt-2">Script and data: <code>r_demos/p_hacking_class_demo_2026.R</code>. Run it yourself.</div></p>

:: right ::

```r
# Step 1: the planned test (n = 20 per group)
t.test(quiz_score ~ group, data = first40, var.equal = TRUE)
#> t = -0.4876, df = 38, p-value = 0.6286
```

<p v-click>

Nothing. The honest move: stop here, report it.

```r
# Step 2: "but we measured ten things..."
round(sort(p_values), 2)
#>  creativity reaction_time   stress  confidence   recall
#>        0.08          0.16     0.34        0.37     0.38
#>        mood     attention quiz_score enjoyment    focus
#>        0.40          0.50       0.63      0.67     0.75
```

</p>

<p v-click><Admonition title="Question" color="teal-light" width="100%">

Creativity is at p = .08. Nobody planned to look at creativity. What does a motivated researcher do next?

</Admonition></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-6-6
---

:: title ::
# Let's p-hack: steps 3 and 4, and the write-up

:: left ::

```r
# Step 3: "so close!" Recruit 10 more
# students (5 per group) and look again.
t.test(creativity ~ group, data = d, var.equal = TRUE)
#> t = 2.0324, df = 48, p-value = 0.04767
```

<p v-click>

Significant! Ten random participants ago it was .08.

```r
# Step 4: one silence student scored 31.7 on
# creativity, far above the rest. "An outlier."
cleaned <- filter(d, id != 29)
t.test(creativity ~ group, data = cleaned, var.equal = TRUE)
#> t = 2.5325, df = 47, p-value = 0.01473
```

</p>

:: right ::

<p v-click><Admonition title="The published version" color="red-light" width="100%">

"Students who studied with lo-fi music generated more creative uses (M = 21.9, SD = 5.6) than students who studied in silence (M = 18.5, SD = 3.7), t(47) = 2.53, p = .015, d = 0.72."

</Admonition></p>

<p v-click><Admonition title="The honest version" color="green-light" width="100%">

"As preregistered, we tested whether music affected quiz scores; it did not, t(38) = −0.49, p = .63. Exploratory tests of nine other measures found no significant differences (all p > .08)."

</Admonition></p>

<p v-click><StickyNote color="amber-light" title="Every number in the first version is true" width="100%">The finding is not. Ten outcomes, peeking, and a convenient outlier turned noise into p = .015.</StickyNote></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-7-5
---

:: title ::
# Now p-hack real data: the song studies

:: left ::

The authors posted their raw data. First, the honest analyses: **every song, nothing added**.

```r
# Study 1 (Lecture 15): how old do you feel?
summary(aov(feel_old ~ song, data = study1))
#> song: F(2, 41) = 2.48, p = .096
# Study 2: actual age, from birth date
summary(aov(age ~ song, data = study2))
#> song: F(2, 31) = 0.45, p = .643
```

<p v-click>

The published versions: **drop one song** and **add father's age**.

```r
anova(lm(feel_old ~ dad_age + song, data = study1_two_songs))
#> song: F(1, 27) = 5.06, p = .033
anova(lm(age ~ dad_age + song, data = study2_two_songs))
#> song: F(1, 17) = 4.92, p = .040
```

</p>

:: right ::

<Admonition title="Question" color="teal-light" width="100%">

Neither study found anything with all three songs. Which two choices turned them into significant, published findings?

</Admonition>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

Reporting only two of the three songs, and adding a covariate (father's age) chosen after looking. Without the covariate, Study 2 gives *t*(18) = 1.00, *p* = .33.

</Admonition></p>

<p v-click><StickyNote color="amber-light" title="Sharing data is part of the fix" width="100%">Because the data are public, anyone can rerun both versions. Simmons, Nelson & Simonsohn (2014), <i>Journal of Open Psychology Data</i>; R package <code>ds4psy</code>.</StickyNote></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-7-5
---

:: title ::
# The fix: decide before you look

:: left ::

<div class="text-[15px] leading-snug">

- ==**Preregistration**==: write down the hypothesis, sample size, outcome, exclusion rules and analysis *before* collecting data, on a public registry (OSF, AsPredicted). Every fork in the garden is now closed.
- ==**Registered reports**==: journals review and accept the plan before the results exist, so "it didn't work" gets published too.
- **Report everything**: all conditions, measures and exclusions. Exploratory analyses are fine, labeled as exploratory.
- **Effect sizes and confidence intervals**, not just p (Lecture 11).
- **Correct for multiple comparisons** when you do run many tests (Lecture 15).
- **Share data and code**, so anyone can rerun the analysis.

</div>

:: right ::

<div class="text-[15px] leading-snug">

<p v-click>

**Why it works**

- Transparency: readers can see the forks.
- Reproducibility: the analysis can be checked.
- Honest null results enter the literature.
- Researcher degrees of freedom are spent *before* the data can influence them.
- Findings build on each other: cumulative knowledge, fewer questionable research practices.

</p>

</div>

<p v-click><StickyNote color="green-light" title="You already did this" width="100%">In Discussion 4 you wrote a research question and a hypothesis before running a single test, and you reported one planned test. That is a small preregistration.</StickyNote></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Multiple choice practice: research ethics

:: left ::

<Admonition title="Multiple choice 3" color="teal-light" width="100%">

A researcher measures eight outcomes, finds that one differs between groups at $p = .03$, and writes the paper as if that outcome had been the hypothesis from the start. What is the main problem?

- **A)** The test should have been one-tailed.
- **B)** With eight outcomes, the chance of at least one $p < .05$ by luck alone is about 34%, so this is weak evidence, and presenting it as the planned test hides that (HARKing).
- **C)** $p = .03$ is not below $.01$, so the result is not significant.
- **D)** There is no problem as long as the statistics were computed correctly.

</Admonition>

<Admonition title="Answer" color="green-light" width="100%" v-click>

**B.** $1 - 0.95^8 = 0.34$. The numbers are all correct; the *story* about them is not.

</Admonition>

:: right ::

<p v-click>

<Admonition title="Multiple choice 4" color="teal-light" width="100%">

Which of these would **not** help reduce false positives?

- **A)** Preregistering the analysis plan.
- **B)** Reporting all of the outcomes that were measured.
- **C)** Collecting data until $p$ drops below $.05$, then stopping.
- **D)** Deciding the sample size in advance with a power analysis.

</Admonition>

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**C.** That is optional stopping; it raises the false-positive rate. (A), (B) and (D) are the fixes.

</Admonition></p>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Key terms from today

:: content ::

<div class="grid grid-cols-2 gap-x-8 gap-y-3 text-base">
<div>

**Non-parametric test** — a test that does not assume a normal distribution; uses ranks or counts. Fewer assumptions, less power.

</div>
<div>

**Chi-square tests** — observed vs. expected *counts*. Goodness-of-fit: one categorical variable. Test of independence: are two categorical variables related?

</div>
<div>

**p-hacking** — trying analyses until one gives p < .05 and reporting only that one. Breaks the 5% promise.

</div>
<div>

**Researcher degrees of freedom** — the choices made during a study (outcomes, stopping, outliers, covariates) that can each nudge the result.

</div>
<div>

**HARKing and optional stopping** — presenting a post-hoc hypothesis as the original one; collecting data until p < .05.

</div>
<div>

**Replication crisis** — most published psychology findings tested in 2015 did not replicate (36 of 100). Preregistration, registered reports and open data are the response.

</div>
</div>

<p v-click><StickyNote color="green-light" title="Next" width="70%">Tuesday: Exam 4 review (Lectures 15–19). Bring your laptop for course evaluations.</StickyNote></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::

# Statistical Tests: Recap

:: left ::
- We have covered a variety of parametric inferential tests.
    - *z*-tests, *t*-tests, ANOVA, correlation, regression
- We have also discussed non-parametric alternatives.

<p v-click>

- And you have now seen how the toolkit gets misused, and what honest use looks like: decide first, report everything, share the data.

</p>

<div class="flex items-center gap-4 mt-4">
<IceCream :size="80" mood="blissful" color="#FDA7DC" v-click/>
<SpeechBubble color="amber-light" shape="round" position="l" maxWidth="20rem" v-click>You now have a full statistical toolkit — from histograms all the way to regression. That's the whole course!</SpeechBubble>
</div>


:: right ::

<p v-click>

<img src="/images/lecture18/power_responsibility.jpg" class="w-3/4  rounded-lg mx-auto"/>


</p>

---
layout: cover
color: indigo-light
---

# That's all for today!
See you Tuesday for Exam 4 Review!
