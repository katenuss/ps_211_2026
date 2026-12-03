---
colorSchema: light
routerMode: hash
layout: cover
color: indigo-light
theme: neversink
mdc: true
neversink_slug: PS 211 - Exam 4 Review Session
exportFilename: ps211_fall2026_exam4_review
---

# PS 211: Introduction to Experimental Design
## Fall 2026 · Section C1
### Exam 4 Review Session (Lectures 15–19)

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Updates and reminders

:: content ::

<div class="text-[15px]">

- ==Data Write-Up #2== is due **TONIGHT (Tuesday, December 8) at 11:59 p.m.** Each group submits once: no resends.
- ==Exam 4== is on **Thursday, December 10** during class, the last day of classes. **There will be no make-ups.**
    - It covers **Lectures 15–19**: one-way, repeated-measures, and two-way ANOVA; correlation; regression; research ethics; chi-square.
    - In class, multiple choice, scenario-based. **No calculator** is needed.
    - You will *not* be tested on R code, but you should be able to read R output (an ANOVA table, `cor.test()`, `lm()`, `chisq.test()`).
    - You will have the entire class period (75 minutes). Please bring a pencil.
- ==Discussion 13== (Wed. 12/9): course wrap-up & Exam 4 practice.
- **Grades timeline:** we will try to grade Data Write-Up #2 on Wednesday, post Data Write-Up and discussion grades by Thursday, and post Exam 4 and course grades by Friday.

</div>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Course evaluations

:: content ::

<div class="flex flex-col items-center justify-center h-80 text-center">

<div class="text-5xl font-bold text-indigo-600 mb-6">Now: 15 minutes for course evaluations</div>

<div class="text-xl">Please fill them out for the course and for your TA. Your feedback is important for my future and will also shape how this course is taught in subsequent years.</div>

<div class="flex items-center gap-4 mt-8">
<IceCream :size="70" mood="excited" color="#FDA7DC" />
<SpeechBubble color="amber-light" shape="round" position="l" maxWidth="28rem">Thank you! We'll start the review when the 15 minutes are up.</SpeechBubble>
</div>

</div>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Plan for today

:: content ::

<div class="grid grid-cols-5 gap-3 mt-2 text-[13px]">

<StickyNote color="indigo-light" title="1. ANOVA" width="100%">
Lectures 15–17<br><br>
One-way ANOVA, the source table, η², post-hoc tests, repeated-measures ANOVA, two-way ANOVA
</StickyNote>

<StickyNote color="teal-light" title="2. Correlation and regression" width="100%">
Lectures 17–19<br><br>
<i>r</i>, simple and multiple regression, reading <code>lm()</code> output
</StickyNote>

<StickyNote color="sky-light" title="3. Chi-square" width="100%">
Lecture 19<br><br>
Non-parametric tests, goodness-of-fit, test of independence
</StickyNote>

<StickyNote color="pink-light" title="4. Research ethics" width="100%">
Lecture 19<br><br>
p-hacking, the replication crisis, and the fixes
</StickyNote>

<StickyNote color="amber-light" title="5. Practice" width="100%">
22 slides of exam-style questions<br><br>
If we run out of time, finish on your own; every answer is on the slide.
</StickyNote>

</div>

<div v-click class="flex items-center gap-4 mt-6">
<IceCream :size="70" mood="excited" color="#FDA7DC" />
<SpeechBubble color="amber-light" shape="round" position="l" maxWidth="36rem">The exam asks you to <i>recognize which situation you are in</i> and to <i>read a result correctly</i>. Very little arithmetic. That is what today is for.</SpeechBubble>
</div>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Which test? The whole map

:: content ::

<table class="compact-table text-sm">
<thead><tr><th>Predictor (IV)</th><th>Outcome (DV)</th><th>Same people in every condition?</th><th>Test</th><th>Effect size</th><th>Lecture</th></tr></thead>
<tbody>
<tr class="text-gray-400"><td>Categorical, 2 levels</td><td>Numeric</td><td>No / Yes</td><td>Independent / paired <i>t</i></td><td><i>d</i></td><td>13–14</td></tr>
<tr><td>Categorical, 3+ levels</td><td>Numeric</td><td>No</td><td><b>One-way between-groups ANOVA</b></td><td>η²</td><td>15</td></tr>
<tr><td>Categorical, 3+ levels</td><td>Numeric</td><td>Yes</td><td><b>Repeated-measures ANOVA</b></td><td>partial η²</td><td>16</td></tr>
<tr><td>Two categorical IVs</td><td>Numeric</td><td>No (here)</td><td><b>Two-way ANOVA</b></td><td>η² per effect</td><td>17</td></tr>
<tr><td>Numeric</td><td>Numeric</td><td>—</td><td><b>Correlation</b> (do they go together?)</td><td><i>r</i>, <i>r</i>²</td><td>17</td></tr>
<tr><td>Numeric (1 or more)</td><td>Numeric</td><td>—</td><td><b>Regression</b> (predict Y from X)</td><td>R²</td><td>18</td></tr>
<tr><td>Categorical</td><td>Categorical</td><td>—</td><td><b>Chi-square</b></td><td>—</td><td>19</td></tr>
</tbody>
</table>

<div class="grid grid-cols-2 gap-6 mt-2">
<div>

<p v-click><Admonition title="Quick check" color="teal-light" width="100%">

The same 30 students rate their stress in September, October, and November. Which test?

</Admonition></p>

</div>
<div>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**Repeated-measures ANOVA**: a numeric outcome, 3 conditions (months), and the same people in all of them.

</Admonition></p>

</div>
</div>

---
layout: cover
color: indigo-light
---

# Part 1: Comparing means with ANOVA
### Lectures 15, 16, and 17

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-5-7
---

:: title ::
# One-way ANOVA: one test for 3+ groups

:: left ::

<div class="text-[15px] leading-snug">

- **Why not many *t* tests?** Each is another 5% chance of a false positive. Three tests: 1 − .95³ ≈ **14%**.
- **H₀**: μ₁ = μ₂ = μ₃. **H₁**: at least one mean differs (not "all differ").
- ***F* = signal ÷ noise**: how spread out the group means are (between) vs. how spread out scores are inside the groups (within).
- *F* is never negative; every *F* test is **one-tailed**.
- ***p***: if H₀ were true, how often would we get an *F* this big? With the same df, a **bigger *F* → smaller *p***.

</div>

:: right ::

<div v-click="1">


Reading study (Lecture 15): 3 teaching methods, 22 children each.

<table class="compact-table text-sm">
<thead><tr><th>Source</th><th>SS</th><th>df</th><th>MS = SS / df</th><th><i>F</i></th></tr></thead>
<tbody>
<tr><td>Between (method)</td><td>357.3</td><td>k − 1 = 2</td><td>178.65</td><td>178.65 / 39.87 = <b>4.48</b></td></tr>
<tr><td>Within (Residuals)</td><td>2,511.7</td><td>N − k = 63</td><td>39.87</td><td></td></tr>
<tr><td>Total</td><td>2,869.0</td><td>N − 1 = 65</td><td></td><td></td></tr>
</tbody>
</table>

<div class="text-[15px] mt-2">

*p* = .015 → reject H₀. η² = SS<sub>Between</sub> / SS<sub>Total</sub> = 357.3 / 2,869.0 = **.12**.

</div>

</div>

<p v-click="2"><Admonition title="Quick check" color="teal-light" width="100%">

*F*(2, 63) = 4.48, *p* = .015. Does this tell us that all three teaching methods differ from each other?

</Admonition></p>

<p v-click="3"><Admonition title="Answer" color="green-light" width="100%">

**No.** It says only that **at least one** method's mean differs. Post-hoc tests (next slide) say which ones.

</Admonition></p>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# After the *F*: effect size and post-hoc tests

:: content ::


<div class="text-[15px] leading-snug">

- **η²**: the proportion of all the variability in the DV explained by group membership. Small ≈ .01, medium ≈ .06, large ≈ .14.
- **A significant *F* says only "not all equal."** Post-hoc tests say *which* groups differ:
  - **Tukey HSD**: all pairs, one adjusted cutoff (most common)
  - **Bonferroni**: α ÷ number of comparisons (3 pairs → .05 / 3 = .0167)
- **Only after a significant *F*.** Not significant → stop.
- **Assumptions**: numeric DV, independent observations, roughly normal groups, similar SDs.

</div>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-7-5
---

:: title ::
# Repeated-measures ANOVA: same people, every condition

:: left ::

<div class="text-[15px] leading-snug">

- **Why it's more powerful:** some people score high (or low) in **every** condition, just because of who they are. In the tapping study, Person II tapped fastest under every drug. In a between-groups design, those stable differences between people count as noise. When the same people are in every condition, we can measure each person's overall level (SS<sub>Subjects</sub>) and **remove it from the noise**, so the same effect gives a bigger *F*.

<div v-click>

- **Same data, two analyses.** The tapping study had 4 people, each tested under all 3 drugs (12 scores). Analyzed as if they were 12 different people in 3 groups, the person-to-person differences stay in the noise: *F*(2, 9) = 0.68, *p* = .53, not significant. Analyzed as repeated measures, with those differences removed: *F*(2, 6) = 7.88, *p* = .021.

</div>

</div>

:: right ::

<div v-click>

```text
Error: person
          Df Sum Sq Mean Sq F value Pr(>F)
Residuals  3   5478    1826

Error: person:drug
          Df Sum Sq Mean Sq F value Pr(>F)
drug       2    872   436.0    7.88  0.021 *
Residuals  6    332    55.3
```

<div class="text-[13px] mt-1">The upper block (people) is set aside, not tested. The <i>F</i> test is in the lower block.</div>

</div>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Repeated-measures ANOVA: the details

:: content ::

<div class="text-[16px] leading-snug">

- **df** = (k − 1, (k − 1)(n − 1)): k conditions, n people.
- **Effect size: partial η²** = SS<sub>IV</sub> / (SS<sub>IV</sub> + SS<sub>Residuals</sub>), leaving the people out. Here: 872 / (872 + 332) = **.72**.
- **Follow-ups: paired *t* tests with a correction** (not Tukey).
- **Order effects**: practice (better with familiarity), fatigue (worse over time), carryover (one condition lingers). Fix: **counterbalance** the order across participants.

</div>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-5-7
---

:: title ::
# Two-way ANOVA: three questions, three *F* tests

:: left ::

<div class="text-[15px] leading-snug">

Conformity study (Lecture 17): partner status (physician vs. postal clerk) × participant's authoritarianism (low, medium, high). A **2 × 3** design, **6 cells**.

1. **Main effect of status**: compare the 2 status **marginal means** (14.2 vs. 10.0). *p* = .003.
2. **Main effect of authoritarianism**: compare its 3 marginal means (11.7, 12.4, 12.3). *p* = .76.
3. **Interaction**: does the effect of status **depend on** authoritarianism? Use the **cell means**. *p* = .023.

All three *F*s share one denominator: MS<sub>Within</sub>, scores around their own cell's mean.

</div>

:: right ::

<img src="/images/lecture16/tw_q3_cells.png" alt="Mean conforming responses for all six combinations of partner status and authoritarianism" class="w-3/5 mx-auto"/>

<p v-click><Admonition title="Quick check" color="teal-light" width="100%">

Status effect (high − low) at each level: +8.5, +7.1, −0.7. What does that tell you?

</Admonition></p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

An **interaction**: the status effect differs across levels and disappears for high-authoritarian people.

</Admonition></p>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Reading main effects and interactions from a plot

:: content ::

<div class="grid grid-cols-3 gap-3 text-[14px] leading-snug">
<div class="border-2 border-gray-300 rounded-lg p-2"><b>Main effect of the lines:</b> is one line higher than the other <i>on average</i>? Compare the midpoints of the lines.</div>
<div class="border-2 border-gray-300 rounded-lg p-2"><b>Main effect of the x-axis:</b> average the points above each x-axis level. Do those averages differ?</div>
<div class="border-2 border-indigo-400 bg-indigo-50 rounded-lg p-2"><b>Interaction:</b> are the lines <b>parallel</b>? If not, the effect of one IV depends on the level of the other.</div>
</div>

<img src="/images/lecture16/int_read.png" alt="Four example plots of exam scores by caffeine and sleep: main effect of sleep only, main effect of caffeine only, both main effects with parallel lines, and an interaction only where the lines cross" class="w-5/6 mx-auto mt-2"/>

<div v-click class="text-[14px] text-gray-600">Each of the three can be present or absent on its own. A plot shows the pattern; the ANOVA says whether it is bigger than chance.</div>

---
layout: cover
color: indigo-light
---

# Part 2: Correlation and regression
### Lectures 17, 18, and 19

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-5-7
---

:: title ::
# Correlation: what *r* tells you

:: left ::

<div class="text-[15px] leading-snug">

<v-clicks>

- **Pearson's *r*** runs from −1 to +1.
- **Sign = direction**: positive (both go up together) or negative (one goes up as the other goes down).
- **Size = strength**: how tightly the points hug a straight line. Small ≈ .10, medium ≈ .30, large ≈ .50.
- ***r*²**: the proportion of variance the two variables share.
- **Significance**: H₀: ρ = 0, df = N − 2. *p* depends on *r* **and** N: with a big N, even a tiny *r* is significant. ***r* is the effect size**, so compare *r*s, not *p*s.

</v-clicks>

</div>

:: right ::

<img src="/images/lecture17/guess_r_reveal.png" alt="Six scatterplots with their correlations, from r = -0.27 to r = 0.87" class="w-full mx-auto"/>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-6-6
---

:: title ::
# Three ways to misread *r*

:: left ::

<div class="text-[15px] leading-snug">

<v-clicks>

- **Causation**: correlations are usually observational. A third variable could drive both, and the direction is unknown.
- **Non-linear patterns**: *r* only measures straight-line relationships. A U-shape can be a strong relationship with *r* ≈ 0.
- **Outliers** can create or hide a correlation. Plot first.

</v-clicks>

</div>

<p v-click><StickyNote color="amber-light" title="Partial correlation" width="100%">The correlation between X and Y after removing a third variable from both. It asks whether the relationship survives the third variable.</StickyNote></p>

:: right ::

<div class="flex flex-col items-center gap-2">
<img v-click="2" src="/images/lecture16/nonlinear.png" alt="U-shaped scatterplot: a strong relationship with r near 0" class="h-50 w-auto"/>
<img v-click="3" src="/images/lecture16/outlier.png" alt="One outlier changes r from .81 to .40" class="h-50 w-auto"/>
</div>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-5-7
---

:: title ::
# Regression: do better-looking instructors get better evaluations?

:: left ::

<div class="text-[15px] leading-snug">

463 courses at UT Austin. Six undergraduates rated photos of the 94 instructors' attractiveness; the evaluations came from the students in each course (Hamermesh & Parker, 2005).

$$\widehat{\text{Evaluation}} = 0.13 \times \text{Beauty} + 4.00$$

<v-clicks>

- **Slope b = 0.13**: instructors rated 1 unit more attractive get evaluations predicted to be 0.13 points higher (on a 1–5 scale).
- **Intercept a = 4.00**: predicted evaluation when beauty = 0. Here 0 is the **average** rating, so the intercept means something: an average-looking instructor is predicted to get 4.00.
- **Predictor and outcome**, not IV and DV: nobody assigned instructors their looks, so this is not causal.

</v-clicks>

</div>

:: right ::

<img src="/images/lecture_exam4_review/eval_beauty.png" alt="Scatterplot of course evaluation against instructor beauty rating with a gently rising regression line" class="w-full mx-auto"/>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-7-5
---

:: title ::
# How good is the prediction?

:: left ::

<img src="/images/lecture_exam4_review/eval_pre.png" alt="Left: errors when predicting the mean evaluation for everyone, SSE 142. Right: errors from the regression line, SSE 137" class="w-full mx-auto"/>

<div class="text-xs text-gray-500">60 of the 463 courses shown; SSE uses all 463.</div>

<div class="text-[15px] leading-snug mt-1">

<v-clicks>

- **R² (PRE)** = (142 − 137) / 142 = **.036**: beauty cuts prediction error by about 4%.
- **Significant?** *t*(461) = 4.13, *p* < .001. A **small** effect, detected because N is large.
- **Standard error of the estimate = 0.55**: a typical prediction is off by about half a point.

</v-clicks>

</div>

:: right ::

<p v-click><Admonition title="Quick check" color="teal-light" width="100%">

Predict the evaluation for an instructor rated 1 unit above average in beauty.

</Admonition></p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

0.13 × 1 + 4.00 = **4.13**, give or take about 0.55.

</Admonition></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-7-5
---

:: title ::
# Multiple regression: reading the output

:: left ::

Add the instructor's age as a second predictor:

```text
lm(eval ~ beauty + age)
             Estimate Std. Error t value Pr(>|t|)
(Intercept) 3.9844013  0.1337296  29.794  < 2e-16 ***
beauty      0.1340634  0.0337441   3.973 8.24e-05 ***
age         0.0002868  0.0027148   0.106    0.916
Multiple R-squared:  0.03576
F-statistic:  8.53 on 2 and 460 DF,  p-value: 0.0002305
```

<div class="text-[14px] leading-snug">

<v-clicks>

- **Each row's *t* test**: H₀: that slope is 0 in the population, **holding the other predictors constant**.
- **`beauty`**: holding age constant, beauty still predicts evaluations (*p* < .001).
- **`age`**: holding beauty constant, no evidence age predicts evaluations (*p* = .92). "No evidence," not "no effect."
- **Bottom line**: the *F* test of the whole model (do the predictors together beat the mean? yes) and R² (together they explain about 4% of the variance).

</v-clicks>

</div>

:: right ::

<div class="text-[14px] leading-snug">

<v-clicks>

- ***p*** for a slope: if the true slope were 0, how often would a sample give one this far from 0?
- **Not significant** → R² (PRE) near 0 for that predictor's contribution: it doesn't improve the predictions.
- **β (standardized slopes)** put predictors in SD units so you can compare them; the b's here are in different units (beauty points vs. years).
- **Intercept**: predicted Y when **every** predictor is 0 (here, an average-looking instructor aged 0, which is meaningless).

</v-clicks>

</div>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Two predictors of job prestige

:: content ::

<div class="text-[15px]">

Prestige ratings of 102 occupations (Canada, 1971). Each job's average income and average education, one at a time:

</div>

<img src="/images/lecture_exam4_review/prestige_scatter.png" alt="Left: prestige rises with average income, r = .71. Right: prestige rises with average education, r = .85" class="w-4/5 mx-auto"/>

<div class="text-[14px] leading-snug">

<v-clicks>

- **Income alone**: each extra $1,000 predicts **2.90** more prestige points; income explains 51% of the variance.
- **Education alone**: explains 72% of the variance.
- **Both together**: R² = .80, **not** .51 + .72 = 1.23. Much of what each one explains is the **same** variance. Next slide: why.

</v-clicks>

</div>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Overlapping predictors: why a slope shrinks

:: content ::

<div class="text-[15px]">

Same 102 occupations, now with income **and** education in one model.

</div>

<img src="/images/lecture_exam4_review/overlap_prestige.png" alt="Left: average income rises with average education across occupations, r = .58. Right: the income slope is 2.90 prestige points per $1,000 alone but 1.36 holding education constant" class="w-3/5 mx-auto"/>

<div class="text-[13px] leading-snug">

<v-clicks>

- **On its own**, each extra $1,000 of income predicts 2.90 more prestige points.
- **But income and education overlap** (left, *r* = .58): better-paid jobs also tend to need more schooling. So on its own, income gets credit for part of what education explains.
- **Holding education constant** compares jobs with the **same** education. Only income's own contribution is left: 1.36 points per $1,000. Still significant, so income adds something over and above education.
- If two predictors overlap **almost completely**, a slope can drop to near 0 and stop being significant. That means the predictors explain the **same** variance, not that the first one is unrelated to Y.

</v-clicks>

</div>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Where does "1 SD" come from?

:: content ::

<div class="text-[15px]">

To compare income and education, we need a unit that means the same thing for both. Each predictor's **standard deviation** gives us one.

</div>

<img src="/images/lecture_exam4_review/prestige_sd.png" alt="Histograms of average income (mean $6,798, SD $4,246) and average education (mean 10.7 years, SD 2.7 years) across 102 occupations, with the region within 1 SD of the mean shaded" class="w-3/4 mx-auto"/>

<div class="text-[14px] leading-snug">

<v-clicks>

- The **SD** is the typical distance of an occupation from the mean: about **$4,246** for income and **2.7 years** for education.
- **Standardizing** (z-scoring) measures every variable in its own SDs: z = (X − mean) / SD. A 1-unit change in z is a 1-SD change.
- So "1 SD more income" means about $4,246 more, and "1 SD more education" means about 2.7 more years. Those are comparable steps, which is what β uses.

</v-clicks>

</div>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Standardized slopes (β): comparing predictors

:: content ::

<div class="text-[15px]">

Same occupations: prestige predicted from income **and** education together. Which predictor matters more?

</div>

<img src="/images/lecture_exam4_review/beta_prestige.png" alt="Left: unstandardized slopes, 0.0014 prestige points per dollar of income versus 4.14 per year of education. Middle: one SD is $4,246 of income and 2.7 years of education. Right: standardized slopes, 0.34 for income and 0.66 for education" class="w-4/5 mx-auto"/>

<div class="text-[14px] leading-snug">

<v-clicks>

- **The b's can't be compared**: income's slope is per **$1**, education's is per **year**. On the b's alone, education looks 3,000 times stronger.
- **Standardizing** puts every variable in SD units (z-scores), so "1 unit" means **1 SD** for both predictors.
- **β = 0.66 vs. 0.34**: a 1-SD increase in education predicts a 0.66-SD increase in prestige, holding income constant. Education is about **twice** as strong a predictor, not 3,000 times.

</v-clicks>

</div>

---
layout: cover
color: indigo-light
---

# Part 3: Chi-square and non-parametric tests
### Lecture 19

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Chi-square and non-parametric tests

:: left ::

<div class="text-[15px] leading-snug">

**Non-parametric tests** don't assume a normal distribution. They use ranks or counts. Use them for small, skewed samples, ordinal outcomes, extreme outliers, or categories. **Fewer assumptions, less power.**

**Chi-square** compares observed **counts** with the counts H₀ predicts:

$$\chi^2 = \sum \frac{(\text{observed} - \text{expected})^2}{\text{expected}}$$

</div>

:: right ::

<table class="compact-table text-sm">
<thead><tr><th></th><th>Goodness-of-fit</th><th>Test of independence</th></tr></thead>
<tbody>
<tr><td>Variables</td><td>One categorical</td><td>Two categorical</td></tr>
<tr><td>Question</td><td>Do the counts match a prediction?</td><td>Are the two variables related?</td></tr>
<tr><td>df</td><td>categories − 1</td><td>(rows − 1)(columns − 1)</td></tr>
<tr><td>Example</td><td>Are the 3 dining halls equally popular?</td><td>Does favorite hall depend on class year?</td></tr>
</tbody>
</table>

<div class="text-[14px] mt-2">A significant test of independence means the <b>proportions differ across groups</b>: the two variables are related. As always, not causal.</div>

<div class="text-xs text-gray-500 mt-3"><b>Aside:</b> if an expected count is below 5, R warns "Chi-squared approximation may be incorrect": the <i>p</i> value is only approximate.</div>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Chi-square example: BU dining halls

:: content ::

<div class="text-[15px]">

150 students (75 first-years, 75 seniors) name their favorite dining hall. *(Made-up data.)*

</div>

<img src="/images/lecture_exam4_review/dining_chisq.png" alt="Left: observed favorites 65 Marciano, 55 Warren, 30 West versus 50 each expected. Right: most first-years prefer Marciano; seniors most often prefer Warren" class="w-4/5 mx-auto"/>

<div class="grid grid-cols-2 gap-6 text-[14px] leading-snug">
<div v-click>

**Goodness-of-fit** (one variable). H₀: all 3 halls equally popular, so 50 each expected. χ²(2) = 13.0, *p* = .002 → the halls are **not** equally popular (West is least popular). df = 3 − 1.

</div>
<div v-click>

**Test of independence** (two variables). H₀: favorite hall doesn't depend on class year. χ²(2) = 17.0, *p* < .001 → the **proportions differ** by year: 60% of first-years pick Marciano, while seniors most often pick Warren. df = (2 − 1)(3 − 1).

</div>
</div>

---
layout: cover
color: indigo-light
---

# Part 4: Research ethics
### Lecture 19

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Research ethics: p-hacking and the replication crisis

:: left ::

<div class="text-[15px] leading-snug">

**Researcher degrees of freedom**: choices that can each nudge a result below .05.

<v-clicks>

- Measuring many outcomes and reporting the one that worked
- **Optional stopping**: checking *p* as you go and stopping when it's significant
- Removing "outliers" after looking at the result
- Adding a covariate, or dropping a condition, after looking
- **HARKing**: presenting a post-hoc hypothesis as the original one

</v-clicks>

<div v-click>

Together they can push the false-positive rate from 5% to 61% (Simmons et al., 2011).

</div>

</div>

:: right ::

<div class="text-[15px] leading-snug">

<div v-click>

**The song studies:** with all three songs, neither study found anything (*p* = .096, *p* = .64). Dropping one song and adding father's age made both "significant" and publishable.

</div>

<div v-click>

**The replication crisis:** of 100 published psychology findings, about a third replicated (Open Science Collaboration, 2015).

</div>

<div v-click>

**Excluding data** is fine for impossible values (a typo, an equipment error), by a rule set in advance and reported. Dropping points because of how they change the result is p-hacking.

</div>


</div>

<p v-click><StickyNote color="green-light" title="The fixes" width="100%"><b>Preregistration</b> (hypothesis, n, outcome and analysis written down first) · <b>registered reports</b> · report every condition and measure · effect sizes and CIs · share data and code.</StickyNote></p>

---
layout: cover
color: indigo-light
---

# Part 5: Practice
### Exam-style questions. If we run out of time, finish these on your own.

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 1: Which test?

:: left ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

A researcher wants to know whether background sound affects learning. 60 students are randomly assigned to study with lo-fi music, white noise, or silence, then take a quiz (scored 0–100). Which test should she use?

- **A)** Independent-samples *t* test
- **B)** One-way between-groups ANOVA
- **C)** Repeated-measures ANOVA
- **D)** Chi-square test of independence

</Admonition>

<Admonition title="Answer" color="green-light" width="100%" v-click>

**B.** Three separate groups, numeric outcome. A *t* test handles only two groups (A); different people in each condition rules out \(C).

</Admonition>

:: right ::

<p v-click>

<Admonition title="Multiple choice" color="teal-light" width="100%">

A researcher wants to know whether lighting changes how trustworthy faces look. The same 25 participants rate faces (1–7) under warm, neutral, and cool lighting. Which test should he use?

- **A)** One-way between-groups ANOVA
- **B)** Two-way ANOVA
- **C)** Repeated-measures ANOVA
- **D)** Paired-samples *t* test

</Admonition>

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**C.** One IV with 3 levels, the same people in every condition. A paired *t* (D) handles only two conditions; there is only one IV (B).

</Admonition></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 2: Which test? (continued)

:: left ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

A researcher records 200 students' daily social-media use (hours) and their sleep quality (rated 0–100). She wants an equation that **predicts** a student's sleep quality from their social-media use. Which test should she use?

- **A)** Chi-square goodness-of-fit
- **B)** Regression
- **C)** One-way ANOVA
- **D)** Independent-samples *t* test

</Admonition>

<Admonition title="Answer" color="green-light" width="100%" v-click>

**B.** Two numeric variables, and the goal is prediction. Correlation would describe how strongly they go together; regression gives the prediction equation.

</Admonition>

:: right ::

<p v-click>

<Admonition title="Multiple choice" color="teal-light" width="100%">

A researcher surveys 300 students about where they live (on or off campus) and whether they own a car (yes or no). She wants to know whether car ownership is related to where students live. Which test should she use?

- **A)** Independent-samples *t* test
- **B)** Correlation
- **C)** Two-way ANOVA
- **D)** Chi-square test of independence

</Admonition>

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**D.** Both variables are categories (where you live; car or no car), so the data are counts. There is no numeric outcome with a mean (A, C) and nothing to correlate (B).

</Admonition></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 3: Which test? (one more round)

:: left ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

A sports scientist wants an equation that predicts college swimmers' race times (seconds) from three numeric measures: training hours per week, arm span (cm), and resting heart rate. Which test should she use?

- **A)** Multiple regression
- **B)** Correlation
- **C)** Two-way ANOVA
- **D)** Chi-square goodness-of-fit

</Admonition>

<Admonition title="Answer" color="green-light" width="100%" v-click>

**A.** A numeric outcome predicted from several numeric predictors. A correlation (B) relates only two variables and gives no prediction equation.

</Admonition>

:: right ::

<p v-click>

<Admonition title="Multiple choice" color="teal-light" width="100%">

A researcher asks whether the effect of a tutoring program (tutoring vs. none) on students' math scores is different for students from public vs. private high schools. Each student is in only one group. Which test should he use?

- **A)** One-way between-groups ANOVA
- **B)** Paired-samples *t* test
- **C)** Two-way (factorial) ANOVA
- **D)** Correlation

</Admonition>

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**C.** Two categorical IVs and a numeric DV, and the question ("is the effect different for...") is about their **interaction**.

</Admonition></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 4: Reading an ANOVA table

:: left ::

Students were randomly assigned to stress-reduction programs; the DV is anxiety (0–20).

```text
            Df Sum Sq Mean Sq F value  Pr(>F)
condition    3   90.0    30.0    5.00  0.0038 **
Residuals   56  336.0     6.0
```

<Admonition title="Multiple choice" color="teal-light" width="100%">

What does *F* = 5.00 mean here?

- **A)** The program means differ by 5 anxiety points.
- **B)** MS<sub>Between</sub> / MS<sub>Within</sub> = 30 / 6: the variability **between** program means is 5 times the variability **within** programs (the noise).
- **C)** There is a 5% chance that H₀ is true.
- **D)** Each program has 5 students.

</Admonition>

<Admonition title="Answer" color="green-light" width="100%" v-click>

**B.** *F* = signal ÷ noise. If H₀ were true, *F* would be around 1; 5 is well above that, so *p* is small (.0038).

</Admonition>

:: right ::

<p v-click>

<Admonition title="Multiple choice" color="teal-light" width="100%">

How would you compute η² from this table, and what does it mean?

- **A)** SS<sub>Between</sub> / SS<sub>Within</sub> = 90 / 336 = .27
- **B)** SS<sub>Between</sub> / SS<sub>Total</sub> = 90 / (90 + 336) = 90 / 426 = .21: program explains about 21% of the variability in anxiety
- **C)** MS<sub>Between</sub> / MS<sub>Within</sub> = 30 / 6 = 5.00
- **D)** 1 − *p* = 1 − .0038 = .996

</Admonition>

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**B.** η² = SS<sub>Between</sub> / SS<sub>Total</sub>. R doesn't print SS<sub>Total</sub>, but the SS column adds up to it: all the variability in anxiety (90 + 336 = **426**) splits into the part between programs (90) and the part within them (336). (A) divides by only the within part; \(C) is *F*; (D) isn't a statistic.

</Admonition></p>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Practice 5: After the *F*

:: content ::

<div class="w-3/4">

<Admonition title="Multiple choice" color="teal-light" width="100%">

A nutrition researcher randomly assigns 80 adults to one of four diets (low-carb, low-fat, Mediterranean, or vegetarian) and measures how much weight each person loses in 12 weeks (pounds). A one-way ANOVA is significant, *F*(3, 76) = 4.85, *p* = .004. What should she do next?

- **A)** Run post-hoc tests (e.g., Tukey) to find which diets differ
- **B)** Conclude that all four diets differ from each other
- **C)** Run six uncorrected *t* tests
- **D)** Nothing; the ANOVA already says which diet is best

</Admonition>

<Admonition title="Answer" color="green-light" width="100%" v-click>

**A.** *F* says only "not all equal" (B, D). Uncorrected tests \(C) bring back the alpha inflation ANOVA was built to avoid.

</Admonition>

</div>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 6: Repeated-measures designs

:: left ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

A researcher measures 10 participants' reaction times under three caffeine doses (each person gets all three). She analyzes the same 30 scores two ways: as if they came from 30 different people (between-groups ANOVA, *p* = .40), and as repeated measures (*p* = .01). Why can the repeated-measures ANOVA find an effect the between-groups ANOVA missed?

- **A)** It uses a two-tailed test
- **B)** It removes stable differences between people from the noise
- **C)** It has more degrees of freedom
- **D)** It doesn't need the *F* distribution

</Admonition>

:: right ::

<Admonition title="Answer" color="green-light" width="100%" v-click>

**B.** *F* = signal ÷ noise. The denominator is the **noise**: how much scores vary for reasons other than the caffeine dose. Analyzed as separate groups, that noise includes the fact that some people are simply faster than others. With repeated measures we know each person's overall speed, so those stable person-to-person differences (SS<sub>Subjects</sub>) are taken **out** of the noise. Same signal, less noise → bigger *F*, smaller *p*. It actually has **fewer** error df \(C).

</Admonition>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 7: Order effects

:: left ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

In a within-subjects study, 30 participants rate their mood after each of three playlists (pop, jazz, classical). Everyone hears them in the same order: pop, then jazz, then classical. Mood is lowest after classical, but participants say they were tired and bored by the end. What problem does this design have, and how should it be fixed?

- **A)** A practice effect; recruit more participants
- **B)** A fatigue effect: classical always came last, so its low ratings could be tiredness, not the music. Counterbalance the order so each playlist comes last equally often
- **C)** A carryover effect; tell participants to forget the earlier playlists
- **D)** Individual differences; switch to a between-groups ANOVA

</Admonition>

:: right ::

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**B.** Getting worse with time or boredom is a fatigue effect. With a fixed order it is confounded with the playlist; counterbalancing spreads it evenly over the three playlists.

</Admonition></p>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Practice 8: *F* and *p*

:: content ::

<div class="w-3/4">

<Admonition title="Multiple choice" color="teal-light" width="100%">

Two labs each compare 4 study techniques on exam scores with a one-way between-groups ANOVA, with 64 students each, so both report *F*(3, 60). Lab A finds *F* = 1.9; Lab B finds *F* = 7.4. Which lab's result has the smaller *p* value, and why?

- **A)** Lab A: a smaller *F* is more significant
- **B)** Lab B: its group means are more spread out relative to the noise within groups, so data like these would be rarer if H₀ were true
- **C)** Neither: with the same df, the *p* values must be equal
- **D)** You can't tell without the effect sizes

</Admonition>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**B.** *F* = between ÷ within. With the same df, a larger *F* sits farther in the tail of the null world, so *p* is smaller.

</Admonition></p>

</div>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 9: Two-way designs

:: left ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

A researcher tests whether caffeine (yes or no) and time of day (morning, afternoon, or evening) affect students' scores on an attention test. Each combination is a separate group of students. How many cells does the design have, and how many *F* tests does the two-way ANOVA run?

- **A)** 6 cells, 3 *F* tests
- **B)** 5 cells, 2 *F* tests
- **C)** 6 cells, 2 *F* tests
- **D)** 2 cells, 3 *F* tests

</Admonition>

<Admonition title="Answer" color="green-light" width="100%" v-click>

**A.** 2 × 3 = 6 cells. Three *F*s: two main effects and one interaction. (B) adds the levels instead of multiplying.

</Admonition>

:: right ::

<p v-click>

<Admonition title="Multiple choice" color="teal-light" width="100%">

In that study, what is the null hypothesis (H₀) for the **interaction**?

- **A)** Caffeine has no effect
- **B)** Time of day has no effect
- **C)** The effect of caffeine is the same at every time of day
- **D)** All six cell means are equal

</Admonition>

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**C.** An interaction is about whether one IV's effect *depends on* the other. (A) and (B) are the two main effects. (D) is not one of the three tests.

</Admonition></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 10: Main effects and interactions

:: left ::

Accuracy (% correct) on an easy or hard puzzle, with or without a phone on the desk. Cell means:

<table class="compact-table text-base">
<thead><tr><th></th><th>No phone</th><th>Phone</th></tr></thead>
<tbody>
<tr><td><b>Easy task</b></td><td>90</td><td>88</td></tr>
<tr><td><b>Hard task</b></td><td>80</td><td>62</td></tr>
</tbody>
</table>

<Admonition title="Multiple choice" color="teal-light" width="100%">

Which effects does this pattern of means suggest?

- **A)** Main effects of phone and task, and an interaction
- **B)** A main effect of task only
- **C)** An interaction only
- **D)** Main effects only, no interaction

</Admonition>

:: right ::

<Admonition title="Answer" color="green-light" width="100%" v-click>

**A.** **Marginal means** for phone (average each column): no phone (90 + 80) / 2 = 85 vs. phone (88 + 62) / 2 = 75, so the pattern suggests a main effect of phone. Marginal means for task (average each row): easy 89 vs. hard 71, a main effect of task. **Interaction**: the phone effect is −2 on the easy task but −18 on the hard one, so it depends on the task. These are patterns in the means; only the ANOVA tells us which are **significant**.

</Admonition>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 11: Describing the interaction

:: left ::



Accuracy (% correct) on an easy or hard puzzle, with or without a phone on the desk. Cell means:

<table class="compact-table text-base">
<thead><tr><th></th><th>No phone</th><th>Phone</th></tr></thead>
<tbody>
<tr><td><b>Easy task</b></td><td>90</td><td>88</td></tr>
<tr><td><b>Hard task</b></td><td>80</td><td>62</td></tr>
</tbody>
</table>

:: right ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

Which sentence describes the interaction in words?

- **A)** The hard task was harder than the easy task.
- **B)** Having a phone lowered accuracy overall.
- **C)** The phone hurt accuracy much more on the hard task than on the easy task.
- **D)** The phone caused the hard task to be hard.

</Admonition>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**C.** An interaction says how one IV's effect changes across the other's levels. (A) and (B) describe main effects.

</Admonition></p>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Practice 12: Reading plots

:: content ::

A researcher measures students' focus scores (0–100) while they study with no music or with lo-fi music, in a quiet or a noisy room. The four plots show four possible patterns of results.

<img src="/images/lecture_exam4_review/review_interaction_plots.png" alt="Four plots of mean focus score by room, with lines for no music and lo-fi music" class="w-3/5 mx-auto"/>

<div class="grid grid-cols-2 gap-4 text-[14px]">
<div>

<Admonition title="Multiple choice" color="teal-light" width="100%">

Which plot shows an **interaction** between music and room? **A)** Plot A &nbsp; **B)** Plot B &nbsp; **C)** Plot C &nbsp; **D)** Plot D

</Admonition>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**Plot B** (option B): the lines aren't parallel. Lo-fi barely matters in a quiet room but helps a lot in a noisy one.

</Admonition></p>

</div>
<div>

<p v-click><Admonition title="Multiple choice" color="teal-light" width="100%">

Which plot shows **no main effects and no interaction**? **A)** Plot A &nbsp; **B)** Plot B &nbsp; **C)** Plot C &nbsp; **D)** Plot D

</Admonition></p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**Plot C** (option C): flat, overlapping lines.

</Admonition></p>

</div>
</div>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 13: Interpreting *r*

:: left ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

A researcher surveys 100 students about how many hours of TV they watch per week and records their GPA. TV hours and GPA correlate *r* = −.40, *p* < .001. Which conclusion is justified?

- **A)** Watching TV lowers GPA.
- **B)** Students who watch more TV tend to have lower GPAs: a moderate negative relationship.
- **C)** 40% of students who watch TV have low GPAs.
- **D)** The relationship is weak because *r* is negative.

</Admonition>

<Admonition title="Answer" color="green-light" width="100%" v-click>

**B.** Observational data, so no cause (A). *r* isn't a percentage of people \(C). The sign gives direction, not strength (D).

</Admonition>

:: right ::

<p v-click>

<Admonition title="Multiple choice" color="teal-light" width="100%">

In that study, what proportion of the variance in GPA is shared with TV hours?

- **A)** 40%
- **B)** −40%
- **C)** 60%
- **D)** 16%

</Admonition>

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**D.** *r*² = (−.40)² = .16. Squaring removes the sign, so a proportion is never negative (B).

</Admonition></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 14: When *r* misleads

:: left ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

A researcher computes Pearson's *r* to test whether two variables are related. In which of these scatterplot patterns would *r* be close to 0 even though X and Y are **strongly** related?

- **A)** Points tightly along a rising straight line
- **B)** Points tightly along a falling straight line
- **C)** Points tightly along an upside-down U
- **D)** A loose cloud tilted slightly upward

</Admonition>

<Admonition title="Answer" color="green-light" width="100%" v-click>

**C.** *r* measures only straight-line relationships. A U-shape can be a strong relationship with *r* ≈ 0. (A) and (B) give *r* near ±1; (D) gives a small positive *r*. Always plot first.

</Admonition>

:: right ::

<p v-click>

<Admonition title="Multiple choice" color="teal-light" width="100%">

A researcher correlates hours of exercise per week with happiness in 12 people and gets *r* = .60. The scatterplot shows one person, who exercises 30 hours a week, far from everyone else. Without that person, *r* = .05. What should the researcher do?

- **A)** Report *r* = .60; it was significant
- **B)** Report *r* = .05 and don't mention the outlier
- **C)** Show the scatterplot, report both, and decide how to handle outliers by a rule chosen before seeing the results
- **D)** Collect data until *r* is significant again

</Admonition>

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**C.** One point is creating the correlation. Hiding it (A, B) or collecting until it works (D) is p-hacking.

</Admonition></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 15: Regression

:: left ::

An instructor uses last year's class to build a regression that predicts final exam score (%) from midterm score (%): **Ŷ = 0.8X + 20**

<Admonition title="Multiple choice" color="teal-light" width="100%">

Which calculation correctly predicts the final exam score for a student who scored 70 on the midterm? (The arithmetic is done for you; check the logic.)

- **A)** Ŷ = 70: the final is predicted to equal the midterm
- **B)** Ŷ = 0.8 × 70 + 20 = 56 + 20 = 76
- **C)** Ŷ = 0.8 × 70 = 56
- **D)** Ŷ = 0.8 × (70 + 20) = 0.8 × 90 = 72

</Admonition>

<Admonition title="Answer" color="green-light" width="100%" v-click>

**B.** Plug X = 70 into Ŷ = bX + a: multiply by the slope, then add the intercept. \(C) forgets the intercept; (D) adds the intercept before multiplying.

</Admonition>

:: right ::

<p v-click>

<Admonition title="Multiple choice" color="teal-light" width="100%">

What does the slope, 0.8, mean in words?

- **A)** Each extra point on the midterm predicts 0.8 more points on the final.
- **B)** 80% of students improved from the midterm to the final.
- **C)** The midterm explains 80% of the variance in final scores.
- **D)** A student who scored 0 on the midterm is predicted to score 0.8.

</Admonition>

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**A.** The slope is the change in predicted Y per 1-unit increase in X. \(C) describes R², and (D) confuses the slope with the intercept (20).

</Admonition></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 16: R² and standardized slopes

:: left ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

A researcher measures 150 adults' average hours of sleep per night and their anxiety scores (0–40), and runs a regression predicting anxiety from sleep. R² = .25. What does that mean?

- **A)** 25% of people are anxious.
- **B)** Each hour of sleep lowers anxiety by .25 points.
- **C)** Sleep causes 25% of anxiety.
- **D)** Sleep explains 25% of the variance in anxiety; 75% is due to other things.

</Admonition>

<Admonition title="Answer" color="green-light" width="100%" v-click>

**D.** R² is a proportion of variance explained. (B) describes a slope; \(C) claims a cause that regression can't show.

</Admonition>

:: right ::

<p v-click>

<Admonition title="Multiple choice" color="teal-light" width="100%">

A researcher predicts students' exam scores (0–100) from two predictors: hours studied per week (b = 0.5, β = .45) and hours slept per night (b = 2.0, β = .20). Holding the other predictor constant, which one has the stronger relationship with exam score?

- **A)** Hours slept, because its b is larger
- **B)** Hours studied, because its standardized slope (β) is larger
- **C)** They are equally strong
- **D)** You can't compare predictors in a multiple regression

</Admonition>

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**B.** β puts both predictors in SD units, so they can be compared. The b's depend on each predictor's units (A): an hour per week of studying and an hour per night of sleep aren't the same size of change.

</Admonition></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 17: Testing a slope

:: left ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

A researcher asks 50 students how many hours of video games they play per week and measures their reaction time (ms) on a computer task. A regression predicting reaction time from gaming hours gives b = 0.3, *t*(48) = 0.40, *p* = .69, R² = .003. Which conclusion is correct?

- **A)** Video games have no effect on reaction time.
- **B)** Using the line predicts reaction time barely better than using the mean (PRE ≈ 0); there's no evidence the population slope differs from 0.
- **C)** The slope must be negative because R² is small.
- **D)** The intercept is 0.

</Admonition>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**B.** A non-significant slope means a failure to reject H₀: slope = 0, not proof of no effect (A).

</Admonition></p>

:: right ::

<p v-click>

<Admonition title="Multiple choice" color="teal-light" width="100%">

In a different study, a regression predicting happiness from hours spent outdoors per week gives a slope with *p* = .04. What does *p* = .04 mean?

- **A)** There is a 4% chance that H₀ is true.
- **B)** There is a 96% chance the effect is real.
- **C)** If the population slope were 0, a sample slope at least this far from 0 would turn up about 4% of the time.
- **D)** The slope is 0.04.

</Admonition>

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**C.** *p* is computed assuming H₀ is true; it is not the probability that H₀ (A) or H₁ (B) is true.

</Admonition></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 18: Multiple regression output

:: left ::

A sleep researcher surveys 197 students and predicts their sleep quality (0–100) from daily caffeine (mg), exercise (minutes), and screen time (hours):

```text
lm(sleep_quality ~ caffeine + exercise + screen_time)
             Estimate Std. Error t value Pr(>|t|)
(Intercept)    71.40       4.12   17.33  < 2e-16 ***
caffeine       -0.06       0.02   -3.00   0.0031 **
exercise        0.11       0.05    2.20   0.0291 *
screen_time    -0.85       1.03   -0.83   0.4083
Multiple R-squared:  0.118
F-statistic: 8.6 on 3 and 193 DF,  p-value: 2.2e-05
```

<div class="text-xs text-gray-500">Hypothetical data.</div>

:: right ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

What does the `screen_time` row tell you about screen time and sleep quality?

- **A)** Each extra hour of screen time reliably lowers sleep quality by 0.85.
- **B)** Holding caffeine and exercise constant, no evidence that screen time predicts sleep quality (*p* = .41); not proof of no effect.
- **C)** Screen time matters most: its estimate is the largest.
- **D)** The whole model is not significant.

</Admonition>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**B.** Each row tests one slope, holding the others constant. \(C): estimates are in different units, so their sizes can't be compared directly.

</Admonition></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 19: Multiple regression output, continued

:: left ::

Same study: sleep quality (0–100) predicted from caffeine, exercise, and screen time.

```text
lm(sleep_quality ~ caffeine + exercise + screen_time)
             Estimate Std. Error t value Pr(>|t|)
(Intercept)    71.40       4.12   17.33  < 2e-16 ***
caffeine       -0.06       0.02   -3.00   0.0031 **
exercise        0.11       0.05    2.20   0.0291 *
screen_time    -0.85       1.03   -0.83   0.4083
Multiple R-squared:  0.118
F-statistic: 8.6 on 3 and 193 DF,  p-value: 2.2e-05
```

<div class="text-xs text-gray-500">Hypothetical data.</div>

:: right ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

Which statement about the **whole model** is correct?

- **A)** It explains 88% of the variance in sleep quality.
- **B)** Together the predictors reliably predict sleep quality, but they explain only about 12% of its variance.
- **C)** Because *p* is tiny, it predicts each person's sleep quality almost exactly.
- **D)** Because the model is significant, every predictor is significant.

</Admonition>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**B.** The bottom *F* test asks whether the predictors together beat the mean (*p* < .001); R² = .118 says how much they explain: about 12%. (A) flips it: 1 − .118 = .88 is the share of variance left **unexplained**. (D): screen time isn't significant.

</Admonition></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 20: Chi-square

:: left ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

A researcher asks 90 students to name their favorite place to study: Mugar Library, the GSU, or their dorm room. She wants to test whether the three spots are equally popular. Under H₀, how many students would you expect to pick each spot?

- **A)** 90 each
- **B)** 30 each
- **C)** 45 each
- **D)** It depends on which spot is most popular

</Admonition>

<Admonition title="Answer" color="green-light" width="100%" v-click>

**B.** If all three are equally popular, the 90 students split evenly: 90 / 3 = 30 per spot. (D): expected counts come from H₀, not from the data.

</Admonition>

:: right ::

<p v-click>

<Admonition title="Multiple choice" color="teal-light" width="100%">

She also records each student's school (CAS, Questrom, ENG, or Sargent) and wants to know whether favorite study spot is related to school. Which test should she use?

- **A)** Chi-square goodness-of-fit
- **B)** Chi-square test of independence
- **C)** Two-way ANOVA
- **D)** Correlation

</Admonition>

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**B.** Two categorical variables (school and favorite spot), and the question is whether they're related. Goodness-of-fit (A) is for one variable; two-way ANOVA (C) and correlation (D) need a numeric outcome.

</Admonition></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 21: Effect size and a chi-square result

:: left ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

Two studies test whether time spent outdoors is related to mood. Study A: 12 people, *r* = .45, *p* = .14. Study B: 400 people, *r* = .18, *p* < .001. Which statement is correct?

- **A)** Study B shows the larger effect, because it is significant.
- **B)** Study A shows the larger effect size; Study B's effect is smaller but estimated with far more people, so it is significant.
- **C)** The effects are the same size.
- **D)** Study A shows there is no relationship.

</Admonition>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**B.** *r* is the effect size; *p* depends on *r* **and** N. A small sample can miss a large effect (D).

</Admonition></p>

:: right ::

<p v-click>

<Admonition title="Multiple choice" color="teal-light" width="100%">

A researcher records whether students in 3 BU dorms recycle (yes or no) and runs a chi-square test of independence: χ²(2) = 9.4, *p* = .009. What should she conclude?

- **A)** The three dorms have unequal numbers of students.
- **B)** The proportion of students who recycle differs across dorms.
- **C)** Living in a particular dorm causes students to recycle.
- **D)** Every dorm's recycling rate differs from every other dorm's.

</Admonition>

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**B.** A test of independence says the two variables are related. It doesn't say which dorms differ (D) or why \(C); (A) would be a goodness-of-fit question.

</Admonition></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 22: Research ethics

:: left ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

A researcher is testing whether a mindfulness app reduces stress. She checks the *p* value after every 10 participants and plans to stop as soon as *p* < .05. What is this practice called?

- **A)** HARKing
- **B)** Optional stopping
- **C)** Preregistration
- **D)** A power analysis

</Admonition>

<Admonition title="Answer" color="green-light" width="100%" v-click>

**B.** Each peek is another chance at a false positive. The honest version is to choose n in advance with a power analysis (D) and look once.

</Admonition>

:: right ::

<p v-click>

<Admonition title="Multiple choice" color="teal-light" width="100%">

Which practice would best protect her study against p-hacking?

- **A)** Measuring as many outcomes as possible
- **B)** Removing outliers after seeing which ones change the result
- **C)** Writing down the hypothesis, sample size, outcome, and analysis before collecting data
- **D)** Reporting only the significant results

</Admonition>

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**C.** Preregistration closes the forks before the data can influence them. (A), (B), and (D) are the forks.

</Admonition></p>

---
layout: cover
color: indigo-light
---

# That's all for today!
Discussion 13 tomorrow is more Exam 4 practice. Good luck on Thursday!
