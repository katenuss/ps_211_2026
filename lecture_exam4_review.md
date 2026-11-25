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
- ==Course evaluations== are open. We'll leave time today to complete them, so bring your computer.
- We will post Exam 4 grades and course grades on Thursday afternoon *if* everyone takes the exam on time.

</div>

---
layout: top-title
color: indigo-light
align: lt
---

:: title ::
# Plan for today

:: content ::

<div class="grid grid-cols-3 gap-4 mt-2">

<StickyNote color="indigo-light" title="Part 1: Comparing means with ANOVA" width="100%">
Lectures 15, 16, and 17<br><br>
One-way ANOVA, the source table, η², post-hoc tests, repeated-measures ANOVA, two-way ANOVA: main effects and interactions
</StickyNote>

<StickyNote color="teal-light" title="Part 2: Relationships and ethics" width="100%">
Lectures 17, 18, and 19<br><br>
Correlation, regression, p-hacking and the replication crisis, chi-square and non-parametric tests
</StickyNote>

<StickyNote color="amber-light" title="Part 3: Practice" width="100%">
14 slides of exam-style questions<br><br>
New scenarios, same kinds of questions as the exam. If we run out of time, work through the rest on your own; every answer is on the slide.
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

</div>

:: right ::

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

<p v-click><Admonition title="Quick check" color="teal-light" width="100%">

A paper reports *F*(4, 95). How many groups, and how many people?

</Admonition></p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

k − 1 = 4, so **5 groups**. N − k = 95, so **N = 100**.

</Admonition></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# After the *F*: effect size, post-hoc tests, APA

:: left ::

<div class="text-[15px] leading-snug">

- **η²**: the proportion of all the variability in the DV explained by group membership. Small ≈ .01, medium ≈ .06, large ≈ .14.
- **A significant *F* says only "not all equal."** Post-hoc tests say *which* groups differ:
  - **Tukey HSD**: all pairs, one adjusted cutoff (most common)
  - **Bonferroni**: α ÷ number of comparisons (3 pairs → .05 / 3 = .0167)
- **Only after a significant *F*.** Not significant → stop.
- **Assumptions**: numeric DV, independent observations, roughly normal groups, similar SDs. If one SD is much larger, say so and interpret with caution.

</div>

:: right ::

<div v-click class="border-l-4 border-indigo-400 pl-4 text-[15px] leading-snug">

**APA:** A one-way between-groups ANOVA compared reading comprehension across three teaching methods. Comprehension differed by method, *F*(2, 63) = 4.48, *p* = .015, η² = .12. Tukey HSD comparisons showed that children taught with DRTA (*M* = 46.7, *SD* = 7.4) scored higher than children taught with the basal method (*M* = 41.0, *SD* = 5.6), *p* = .011.

</div>

<p v-click><StickyNote color="amber-light" title="Checklist" width="100%">Type of ANOVA · <i>F</i>(df<sub>Between</sub>, df<sub>Within</sub>) · <i>p</i> · η² · which post-hoc test and what it showed · <i>M</i> and <i>SD</i> · italic symbols · no leading zero on <i>p</i> or η².</StickyNote></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
columns: is-6-6
---

:: title ::
# Repeated-measures ANOVA: same people, every condition

:: left ::

<div class="text-[15px] leading-snug">

- People differ a lot in baseline (Person II tapped fastest under every drug). A repeated-measures ANOVA **removes those stable differences** (SS<sub>Subjects</sub>) from the noise.
- Tapping study, same 12 scores: as 3 separate groups, *F*(2, 9) = 0.68, *p* = .53. As repeated measures, *F*(2, 6) = 7.88, *p* = .021.
- **df** = (k − 1, (k − 1)(n − 1)): k conditions, n people.
- **Effect size: partial η²** = SS<sub>IV</sub> / (SS<sub>IV</sub> + SS<sub>Residuals</sub>), leaving the people out.
- **Follow-ups: paired *t* tests with a correction** (not Tukey).

</div>

:: right ::

```text
Error: person
          Df Sum Sq Mean Sq F value Pr(>F)
Residuals  3   5478    1826

Error: person:drug
          Df Sum Sq Mean Sq F value Pr(>F)
drug       2    872   436.0    7.88  0.021 *
Residuals  6    332    55.3
```

<p v-click><Admonition title="Quick check" color="teal-light" width="100%">

Which numbers go in the APA report, and what is partial η²?

</Admonition></p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

The **lower** block: *F*(2, 6) = 7.88, *p* = .021. Partial η² = 872 / (872 + 332) = **.72**. The upper block (people) is set aside, not tested.

</Admonition></p>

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

# Part 2: Relationships and ethics
### Lectures 17, 18, and 19

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Correlation

:: left ::

<div class="text-[15px] leading-snug">

- **Pearson's *r***, −1 to +1. **Sign = direction**; **size = strength** (small .10, medium .30, large .50).
- Built from how X and Y **move together** (products of deviations), divided by how much each varies on its own.
- ***r*²**: the proportion of variance the two variables share.
- **Significance**: H₀: ρ = 0, df = N − 2. With a big N, even a tiny *r* is significant.
- Drinks and GPA: *r*(251) = −.27, *p* < .001; *r*² = .07.

</div>

:: right ::

<div class="text-[15px] leading-snug">

**Four ways to misread *r***

- **Causation**: correlations are usually observational. A third variable could drive both, and the direction is unknown.
- **Non-linear patterns**: *r* only measures straight-line relationships. An inverted U can give *r* ≈ 0.
- **Outliers** can create or hide a correlation. Plot first.
- **Restricted range** (everyone rated their intelligence 8–10) makes *r* small.

</div>

<p v-click><StickyNote color="amber-light" title="Partial correlation" width="100%">The correlation between X and Y after removing a third variable from both. It asks whether the relationship survives the third variable.</StickyNote></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Regression

:: left ::

<div class="text-[15px] leading-snug">

Predict college GPA from high-school GPA (219 first-years):

$$\hat{Y} = bX + a = 0.555X + 1.18$$

- **Slope b**: each extra point of HS GPA predicts 0.555 more points of college GPA.
- **Intercept a**: predicted Y when X = 0. Often meaningless (no one has a 0.0 HS GPA).
- **R² = .20**: HS GPA explains 20% of the variance in college GPA.
- **Standard error of the estimate = 0.42**: the typical size of a prediction error.
- **Predictor and outcome**, not IV and DV: regression alone is not causal.

</div>

:: right ::

<p v-click><Admonition title="Quick check" color="teal-light" width="100%">

Predict the college GPA of a student with a 3.5 HS GPA.

</Admonition></p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

0.555 × 3.5 + 1.18 ≈ **3.12**. A typical prediction is off by about 0.42.

</Admonition></p>

<div v-click class="text-[15px] leading-snug">

- **Multiple regression**: 2+ predictors; each slope holds the others constant. **β** (standardized slope) compares predictors in SD units. Overlapping predictors share variance, so a slope can shrink when another predictor is added.
- **Regression to the mean**: extreme scores tend to be followed by less extreme ones (Galton's tall parents had shorter children). Statistics, not biology.

</div>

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

- Measuring many outcomes and reporting the one that worked
- **Optional stopping**: checking *p* as you go and stopping when it's significant
- Removing "outliers" after looking at the result
- Adding a covariate, or dropping a condition, after looking
- **HARKing**: presenting a post-hoc hypothesis as the original one

Together they can push the false-positive rate from 5% to 61% (Simmons et al., 2011).

</div>

:: right ::

<div class="text-[15px] leading-snug">

**The song studies:** with all three songs, neither study found anything (*p* = .096, *p* = .64). Dropping one song and adding father's age made both "significant" and publishable.

**The replication crisis:** of 100 published psychology findings, about a third replicated (Open Science Collaboration, 2015).

</div>

<p v-click><StickyNote color="green-light" title="The fixes" width="100%"><b>Preregistration</b> (hypothesis, n, outcome and analysis written down first) · <b>registered reports</b> · report every condition and measure · effect sizes and CIs · share data and code.</StickyNote></p>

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
<tr><td>Example</td><td>Which hand ends up on top when you clap?</td><td>Does writing hand predict it?</td></tr>
</tbody>
</table>

<p v-click><StickyNote color="amber-light" title="Expected counts below 5" width="100%">The chi-square approximation gets shaky (R warns you). Twins in the Senate: chance predicts 0.28 twins out of 56, so use an exact test instead (<code>binom.test</code>, <code>fisher.test</code>).</StickyNote></p>

---
layout: cover
color: indigo-light
---

# Part 3: Practice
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

60 students are randomly assigned to study with lo-fi music, white noise, or silence, then take a quiz.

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

The same 25 participants rate how trustworthy faces look under warm, neutral, and cool lighting.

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

A researcher records 200 students' daily social-media hours and sleep quality (0–100) and wants to **predict** sleep quality from social-media use.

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

Do students who live on campus and off campus differ in whether they own a car (yes / no)?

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
# Practice 3: Reading an ANOVA table

:: left ::

```text
            Df Sum Sq Mean Sq F value  Pr(>F)
condition    3   90.0    30.0    5.00  0.0038 **
Residuals   56  336.0     6.0
```

<Admonition title="Multiple choice" color="teal-light" width="100%">

How many groups and how many participants?

- **A)** 3 groups, 56 participants
- **B)** 3 groups, 59 participants
- **C)** 4 groups, 59 participants
- **D)** 4 groups, 60 participants

</Admonition>

<Admonition title="Answer" color="green-light" width="100%" v-click>

**D.** df<sub>Between</sub> = k − 1 = 3, so k = 4. df<sub>Within</sub> = N − k = 56, so N = 60.

</Admonition>

:: right ::

<p v-click>

<Admonition title="Multiple choice" color="teal-light" width="100%">

What is η², and what does it mean?

- **A)** 90 / 336 = .27: 27% of the people differ
- **B)** 90 / 426 = .21: condition explains about 21% of the variability in the DV
- **C)** 30 / 6 = 5.00: a large effect
- **D)** .0038: a tiny effect

</Admonition>

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**B.** η² = SS<sub>Between</sub> / SS<sub>Total</sub> = 90 / (90 + 336). (A) uses SS<sub>Within</sub> as the total; \(C) is *F*; (D) is the *p* value, which is not an effect size.

</Admonition></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 4: After the *F*

:: left ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

A one-way ANOVA comparing four diets is significant, *p* = .004. What should the researcher do next?

- **A)** Run post-hoc tests (e.g., Tukey) to find which diets differ
- **B)** Conclude that all four diets differ from each other
- **C)** Run six uncorrected *t* tests
- **D)** Nothing; the ANOVA already says which diet is best

</Admonition>

<Admonition title="Answer" color="green-light" width="100%" v-click>

**A.** *F* says only "not all equal" (B, D). Uncorrected tests \(C) bring back the alpha inflation ANOVA was built to avoid.

</Admonition>

:: right ::

<p v-click>

<Admonition title="Multiple choice" color="teal-light" width="100%">

With four groups there are 6 pairs. Using a Bonferroni correction, what *p* value must each comparison beat?

- **A)** .05
- **B)** .0125
- **C)** .0083
- **D)** .30

</Admonition>

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**C.** .05 / 6 comparisons ≈ .0083. (B) divides by the number of groups, not comparisons. (D) multiplies instead of dividing.

</Admonition></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 5: Repeated-measures ANOVA

:: left ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

Why can a repeated-measures ANOVA find an effect that a between-groups ANOVA on the same scores misses?

- **A)** It uses a two-tailed test
- **B)** It removes stable differences between people from the noise
- **C)** It has more degrees of freedom
- **D)** It doesn't need the *F* distribution

</Admonition>

<Admonition title="Answer" color="green-light" width="100%" v-click>

**B.** SS<sub>Subjects</sub> comes out of the denominator, so *F* gets bigger. It actually has **fewer** error df \(C).

</Admonition>

:: right ::

<p v-click>

<Admonition title="Multiple choice" color="teal-light" width="100%">

15 participants each complete a task under 4 noise levels. What are the df for the *F* test?

- **A)** (3, 56)
- **B)** (4, 15)
- **C)** (3, 14)
- **D)** (3, 42)

</Admonition>

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**D.** k − 1 = 3 and (k − 1)(n − 1) = 3 × 14 = 42. (A) is the between-groups df for 60 *separate* people.

</Admonition></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 6: Two-way designs

:: left ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

A study crosses caffeine (yes / no) with time of day (morning, afternoon, evening). How many cells, and how many *F* tests?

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

Which is H₀ for the **interaction** in that study?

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
# Practice 7: Main effects and interactions

:: left ::

Mean accuracy (%) on a task, with or without a phone on the desk:

<table class="compact-table text-base">
<thead><tr><th></th><th>No phone</th><th>Phone</th></tr></thead>
<tbody>
<tr><td><b>Easy task</b></td><td>90</td><td>88</td></tr>
<tr><td><b>Hard task</b></td><td>80</td><td>62</td></tr>
</tbody>
</table>

<Admonition title="Multiple choice" color="teal-light" width="100%">

Which effects does the pattern suggest?

- **A)** Main effects of phone and task, and an interaction
- **B)** A main effect of task only
- **C)** An interaction only
- **D)** Main effects only, no interaction

</Admonition>

<Admonition title="Answer" color="green-light" width="100%" v-click>

**A.** Phone margins: 85 vs. 75. Task margins: 89 vs. 71. Phone effect: −2 on the easy task, −18 on the hard one, so it depends on the task.

</Admonition>

:: right ::

<p v-click>

<Admonition title="Multiple choice" color="teal-light" width="100%">

Which sentence describes the interaction?

- **A)** The hard task was harder than the easy task.
- **B)** Having a phone lowered accuracy overall.
- **C)** The phone hurt accuracy much more on the hard task than on the easy task.
- **D)** The phone caused the hard task to be hard.

</Admonition>

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**C.** An interaction says how one IV's effect changes across the other's levels. (A) and (B) describe main effects.

</Admonition></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 8: Interpreting *r*

:: left ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

Among 100 students, hours of TV per week and GPA correlate *r* = −.40, *p* < .001. Which conclusion is justified?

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

What proportion of the variance in GPA is shared with TV hours?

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
# Practice 9: When *r* misleads

:: left ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

Performance rises with stress up to a point, then falls (an inverted U). The correlation is *r* = .02. What should you conclude?

- **A)** Stress and performance are unrelated.
- **B)** The study had too few participants.
- **C)** There is a strong positive relationship.
- **D)** There may be a strong relationship, but it isn't linear, so *r* misses it.

</Admonition>

<Admonition title="Answer" color="green-light" width="100%" v-click>

**D.** *r* measures only straight-line relationships. Always look at the scatterplot.

</Admonition>

:: right ::

<p v-click>

<Admonition title="Multiple choice" color="teal-light" width="100%">

In a sample of 12, one person far from the others produces *r* = .60. Without that person, *r* = .05. What is the best response?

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
# Practice 10: Regression

:: left ::

Predicting final exam score (%) from midterm score (%): **Ŷ = 0.8X + 20**

<Admonition title="Multiple choice" color="teal-light" width="100%">

What final exam score do we predict for a student who scored 70 on the midterm?

- **A)** 70
- **B)** 76
- **C)** 56
- **D)** 90

</Admonition>

<Admonition title="Answer" color="green-light" width="100%" v-click>

**B.** 0.8 × 70 + 20 = 76. \(C) forgets the intercept.

</Admonition>

:: right ::

<p v-click>

<Admonition title="Multiple choice" color="teal-light" width="100%">

What does the slope, 0.8, mean?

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
# Practice 11: R² and regression to the mean

:: left ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

A regression of anxiety on hours of sleep gives R² = .25. What does that mean?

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

The 10 students with the highest Exam 1 scores averaged lower on Exam 2, though still above the class mean. What is the most likely explanation?

- **A)** They stopped studying.
- **B)** Exam 2 was harder for everyone.
- **C)** Regression to the mean: part of each extreme score was luck, which doesn't repeat.
- **D)** The exams measured different things.

</Admonition>

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**C.** Any two imperfectly correlated measures do this. No change in the students is needed to explain it.

</Admonition></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 12: Research ethics

:: left ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

A researcher checks the *p* value after every 10 participants and stops as soon as *p* < .05. What is this called?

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

Which practice best protects against p-hacking?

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
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 13: Chi-square

:: left ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

120 students pick their favorite of 3 dining halls. If H₀ says all three are equally popular, what are the expected counts and df?

- **A)** 120 each, df = 3
- **B)** 40 each, df = 3
- **C)** 40 each, df = 2
- **D)** 60 each, df = 1

</Admonition>

<Admonition title="Answer" color="green-light" width="100%" v-click>

**C.** 120 / 3 = 40 per hall; df = categories − 1 = 2.

</Admonition>

:: right ::

<p v-click>

<Admonition title="Multiple choice" color="teal-light" width="100%">

In a test of independence, R warns "Chi-squared approximation may be incorrect" because one expected count is 2. What should you do?

- **A)** Ignore it; the *p* value is fine
- **B)** Delete that row of the table
- **C)** Run a *t* test instead
- **D)** Use an exact test (e.g., Fisher's exact test)

</Admonition>

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**D.** Expected counts below 5 make the chi-square approximation unreliable. A *t* test \(C) needs a numeric outcome.

</Admonition></p>

---
layout: top-title-two-cols
color: indigo-light
align: lt-lt-lt
---

:: title ::
# Practice 14: APA style

:: left ::

<Admonition title="Multiple choice" color="teal-light" width="100%">

Which sentence reports a one-way ANOVA correctly?

- **A)** Mood differed by condition, F = 6.21, p = 0.003.
- **B)** Mood differed by condition, *F*(2, 57) = 6.21, *p* = .003, η² = .18.
- **C)** Mood differed by condition, *F*(57, 2) = 6.21, *p* = .003, η² = .18.
- **D)** Mood differed by condition (*p* < .05).

</Admonition>

<Admonition title="Answer" color="green-light" width="100%" v-click>

**B.** Italic symbols, both dfs in order (between, then within: not C), exact *p* with no leading zero, and an effect size. (A) and (D) leave things out.

</Admonition>

:: right ::

<p v-click>

<Admonition title="Multiple choice" color="teal-light" width="100%">

R prints `p-value < 2.2e-16` for a correlation of *r* = .52 with N = 300. How do you report it?

- **A)** *r*(298) = .52, *p* < .001
- **B)** *r*(300) = .52, *p* = 2.2e-16
- **C)** *r*(298) = 0.52, *p* = .000
- **D)** *r* = .52, *p* = 0

</Admonition>

</p>

<p v-click><Admonition title="Answer" color="green-light" width="100%">

**A.** df = N − 2 = 298. Very small *p* values are reported as *p* < .001, never as 0 or in R's scientific notation; *r* has no leading zero.

</Admonition></p>

---
layout: cover
color: indigo-light
---

# That's all for today!
Discussion 13 tomorrow is more Exam 4 practice. Good luck on Thursday!
