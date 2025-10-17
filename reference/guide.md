A Guide to Forensic Metascience Analysis_v2

## 1. Core Concepts and Principles

### What is Forensic Metascience?
Forensic metascience is the practice of using digital tools, statistical observations, or human faculties to assess the consistency of empirical features within scientific statements, typically found in formal scientific papers. An analysis presents observations about a paper's numerical, visual, or textual features.

**The primary goal is to modify trust by evaluating research consistency.** This is not solely about "finding fraud," although that can be a consequence. Inconsistencies, whether intentional deceptions or honest mistakes, alter the trustworthiness of a scientific claim. Conversely, confirming the internal consistency of a paper's elements should increase its trustworthiness.

### Guiding Principles for Analysts
1.  **It’s OK to get help.** Work in small teams to check observations, collaborate on code, or blindly re-create analyses. Teamwork is the best protection against raising unfounded points of inconsistency.
2.  **It’s OK to be frustrated.** Many papers cannot be analyzed due to poor reporting. Raw data is often unavailable. Journals or institutions may show no interest in your findings. This is an unavoidable part of the work.
3.  **Indeterminate answers are common.** You may not be able to definitively prove or disprove an inaccuracy. The data may be impossible, incredibly unlikely, or just strange. You may also be unable to determine the cause of a confirmed inaccuracy.
4.  **Present findings professionally.** Forensic metascience can be perceived as confrontational. Present data and findings straightforwardly with clear explanations. Avoid inflammatory language; if you act like a crank, you will be treated as one.

## 2. The Forensic Analysis Workflow

### Step 1: Identifying a "Flag"
Analysis typically begins when a **flag**—any visible incongruity—is identified in a **target paper**.

**Examples of Flags:**
*   **Statistically Unlikely Data:** An effect size of d=4.0 in a field where effects are typically small.
*   **Missing Data:** A total sample size is given, but group or cell sizes are missing.
*   **Contextual Oddities:** An anemia rate of 40% reported in a wealthy country.
*   **Unusual Methods:** Using median [IQR] for data that is universally treated as normally distributed in similar papers.
*   **Scientometric/Language Issues:** A block of irrelevant citations to the same author group; text containing an AI prompt like "Generate response."
*   **Obvious Errors:** Spelling or referencing mistakes in a critical section of the paper.

### Step 2: Triage - Protecting Your Time
Choosing what to work on is as important as the analysis itself. A formal triage system protects your time and focuses your efforts.

**A Four-Stage Triage System:**
1.  **Reading:** General reading of scientific literature to identify flags.
2.  **Initial Analysis:** The first application of forensic techniques to a target paper. This stage is often exploratory and does not require formal note-taking. If significant problems are found, it proceeds to the next stage.
3.  **Formal Analysis:** A comprehensive documentation of *all* analyzable elements within a target paper, including trustworthy and untrustworthy findings. This involves presenting all code, techniques, and results in a separate document. This is often the final stage for a single-paper investigation.
4.  **Scouring:** Meticulous analysis of all relevant materials beyond a single paper, such as an author's entire publication record, a whole journal issue, or a grant application. This is time-consuming, expensive, and reserved for cases with exceptionally strong justification.

## 3. Data Techniques: Quantitative Analysis

### 3.1. Simple Numerical Errors

#### Summation
Check if reported percentages and subtotals add up correctly.
**Example:** Khadilkar et al. (2024)
*   **Paper states:** "A total of 203 participants were enrolled in the study, including 99 boys (48.8 %) and 104 girls (52.2 %)."
*   **Analysis:** 48.8% + 52.2% = 101%.
*   **Correction:** The percentage for girls should be 104 / 203 = 51.2%.
*   **Conclusion:** This is a simple typo, but it is also a flag.

#### Consistency
Check for contradictory numerical statements within the same paper.
**Example:** Alalfy et al. (2019)
*   **Paper states (Methods):** "The age of patients included in this research was between 25 and 35 years, with BMI > 30... The following patients were excluded women with BMI < 30"
*   **Paper states (Table 2):** BMI: **range 23.0–45.0**, mean=34.5 ± 3.6
*   **Conclusion:** These two statements cannot both be true. This is a significant consistency error.

#### Sample and Cell Size Mysteries
Track all reported sample (N) and cell (n) sizes throughout a paper. Discrepancies often indicate unreported data exclusions.
**Example:** Ballot et al. (1989)
An initial analysis of the paper revealed numerous inconsistencies in reported numbers:
```text
264 families comprising 984 individuals
Children aged < 10 y were excluded
Forty-five individuals with a hemoglobin (Hb) of 90 g/L were … excluded from the study.
(JH: ie. n=939)

Power calculation: “This gives a sample size of 142 in each group and sex with a total sample size of 568.”

After 2 y of fortification, 672 subjects remained in the study.
A total of 267 subjects dropped out of the study...
(JH: 672+267 = 939, OK)

Table 2 n's: 161+164+139+134 = 598 (JH: ?)
Table 3 n's: 127+139+124+115 = 505 (JH: ?)

Table 4 (female fortified, above n=139):
Adding up the various subgroups
70+29+15+32 = 146 (+7)
...
What's going on??
```
**Conclusion:** The paper has many unreported exclusions and haphazardly reported data, making it difficult to trust the results.

#### Confusing Standard Deviation (SD) and Standard Error (SE)
This is a common reporting error. Use the relationship **SE = SD / √n** to check for inconsistencies.
**Example:** Heydendael et al. (2003) reports Mean (SE) for age.
*   **Group 1:** n=43, reported SE=13
*   **Group 2:** n=42, reported SE=12.4
*   **Analysis:** Calculate the implied SD from the reported SE.
    ```r
    n1 <- 43
    n2 <- 42
    listed_SE1 <- 13
    listed_SE2 <- 12.4

    # Calculate the implied SDs
    SD1 <- sqrt(n1) * listed_SE1
    SD2 <- sqrt(n2) * listed_SE2

    # SD1 -> 85.2
    # SD2 -> 80.4
    ```
*   **Conclusion:** An SD of 80-85 for human age is impossible. The authors almost certainly reported SD but mislabeled it as SE.

#### The 'Quick' SD Check
A simple heuristic: **the standard deviation of any sample cannot exceed half its range.** As sample size increases, the maximum possible SD gets closer to exactly half the range. This allows for quick, at-a-glance checks.
**Example:** If a study of adult ages reports a range of 20-60 years (range=40) and an SD of 25, this is a major flag, as the maximum possible SD is approximately 20.

### 3.2. Recalculation of Statistical Tests

#### Independent-Samples t-tests
Recalculate the p-value from the reported means, SDs, and sample sizes.
**Example:** Afsharpour et al. (2019), first row of a table.
*   **Group 1:** M=2060.1, SD=411.4, n=30
*   **Group 2:** M=2115.03, SD=457.96, n=30
*   **Reported p-value:** 0.311
*   **Analysis (R Code):**
    ```r
    mean1 <- 2060.1; sd1 <- 411.4; n1 <- 30
    mean2 <- 2115.03; sd2 <- 457.96; n2 <- 30

    t_stat <- (mean1 - mean2) / sqrt((sd1^2 / n1) + (sd2^2 / n2))
    df <- n1 + n2 - 2
    p_value <- 2 * pt(-abs(t_stat), df)

    # p_value -> 0.62688
    ```
*   **Conclusion:** The reported p-value (0.311) is inconsistent with the descriptive statistics. Remember to check for both Student's and Welch's t-tests if the method isn't specified.

#### Within-Subjects t-tests
It is possible to reconstruct the key hidden variable—the pre-post correlation (r)—from the reported summary statistics and p-value.
**Example:** Afsharpour et al. (2019), within-subjects comparison.
*   **Time 1:** M=2060.10, SD=411.40, n=30
*   **Time 2:** M=2089.85, SD=724.97, n=30
*   **Reported p-value:** 0.604
*   **Analysis (R Code to retrieve correlation):**
    ```r
    mean_pre <- 2060.10; sd_pre <- 411.40
    mean_post <- 2089.85; sd_post <- 724.97
    pval <- 0.604; n <- 30

    paired_t <- qt(pval/2, n-1, lower.tail = FALSE)
    r <- (paired_t^2*(sd_pre^2 + sd_post^2)-n*(mean_post-mean_pre)^2) /
        (2*paired_t^2*sd_pre*sd_post)

    # r -> 1.002958
    ```
*   **Conclusion:** The calculation returns an impossible correlation coefficient (r > 1.0). The reported statistics are inconsistent.

#### One-Way ANOVA
Recalculate the F-statistic and p-value from group means, SDs, and sample sizes.
*   **Analysis (R Code):**
    ```r
    means <- c(1.52, 1.86, 1.33)
    SDs <- c(2.5, 2.1, 0.94)
    n <- c(20, 21, 19)

    k  <- length(means)
    o.mean  <- sum(n*means)/sum(n)

    dfb <- k - 1
    dfw   <- sum(n) - k

    MSb <- sum(n * (means - o.mean)^2)/(k-1)
    MSw <-  sum((n-1)*SDs^2)/dfw

    F_value <- MSb/MSw
    p_value <- pf(F_value, dfb, dfw, lower.tail = FALSE)

    # F_value -> 0.3716
    # p_value -> 0.6912
    ```

#### N-Way ANOVAs and Other F-tests
While N-way ANOVAs cannot be fully reproduced from summary statistics, the conversion from the F-value and degrees of freedom to the p-value can always be checked.
*   **Example:** Paper reports F(1, 23) = 6.193, p = .021
*   **Analysis (R Code):**
    ```r
    pf(6.193, 1, 23, lower.tail = FALSE)
    # p_value -> 0.0205
    ```
*   **Conclusion:** The p-value is consistent.

#### Chi-Squared Tests
Recalculate from the contingency table. Be aware that authors may use Pearson's χ², Pearson's with Yates' correction, or Fisher's Exact Test, often without specifying which. Test all possibilities.
*   **Example:** 57/382 infected from Source A, 9/126 infected from bottled water. Reported p=0.02.
*   **Analysis (R Code):**
    ```r
    test_mat <- matrix(c(9, 117, 57, 325), nrow = 2)

    # With Yates' correction
    chisq.test(test_mat, correct=TRUE) # p = 0.0358
    # Without Yates' correction
    chisq.test(test_mat, correct=FALSE) # p = 0.0243
    # Fisher's Exact Test
    fisher.test(test_mat) # p = 0.0225
    ```
*   **Conclusion:** The reported p-value is plausible under two of the three common calculation methods.

### 3.3. Automated Recalculation: StatCheck
**StatCheck** is a tool that automates the recalculation of t, F, χ², Z, and Q values directly from a PDF file.
*   **How to use:**
    *   Web app: [statcheck-web](https://michelenuijten.shinyapps.io/statcheck-web/)
    *   R package:
        ```r
        install.packages('statcheck')
        library(statcheck)
        checkPDF("path/to/your/paper.pdf")
        ```
*   **Limitation:** It only works reliably on papers formatted in the American Psychological Association (APA) style.

### 3.4. Granularity-Based Tests

#### GRIM (Granularity-Related Inconsistency of Means)
**Principle:** For a mean derived from the sum of integers (e.g., Likert scale items), the mean multiplied by the sample size (M * N) must result in a whole number.
*   **Example:** A paper reports a mean of 3.51 on a 7-point integer scale with N=30.
*   **Analysis:** 3.51 * 30 = 105.3. This is not a whole number, so the sum of integer responses cannot equal this. The result fails the GRIM test.
*   **R Package `scrutiny`:**
    ```r
    install.packages("scrutiny")
    library(scrutiny)
    grim("3.51", n=30)
    # Returns: FALSE
    ```

#### GRIM for Percentages and Reconstructing Cell Sizes
Percentages derived from counts are also subject to GRIM and are often more powerful due to higher precision (more decimal places). This can be used to reconstruct unknown cell sizes.
*   **Principle:** For a reported percentage (e.g., 49.1%) from an unknown cell size `n` (out of a reported total N=161), test all possible `n` from 1 to 161 to see which values of `n` could produce that percentage.
*   **Example:** Ballot et al. (1989) reports three percentages for a group with a stated N=161: 49.1%, 16.2%, and 17.4%.
*   **Analysis:** Use GRIM to find all possible sample sizes for each percentage.
    ```r
    library(scrutiny)
    # Test for 49.1%
    results1 <- sapply(1:161, function(x) grim("0.491", x))
    possible_n1 <- which(results1 == TRUE) # -> 53, 55, 57, 106, ... 161

    # Test for 16.2%
    results2 <- sapply(1:161, function(x) grim("0.162", x))
    possible_n2 <- which(results2 == TRUE) # -> 37, 68, 74, ... 160

    # Test for 17.4%
    results3 <- sapply(1:161, function(x) grim("0.174", x))
    possible_n3 <- which(results3 == TRUE) # -> 23, 46, 69, ... 161
    ```
*   **Conclusion:** There is no single sample size `n` that is a possible solution for all three percentages simultaneously. This indicates that the reported N=161 is incorrect and that data is missing haphazardly.

#### GRIMMER (GRIM Mapped to Error Repeats)
**Principle:** For data composed of integers, the following equation must result in a whole number:
`(n-1) * SD² + n * M²`
*   **Challenge:** Reported means and SDs are rounded, creating a range of possible true values.
*   **Method:** Simulate thousands of possible "true" means and SDs from within their rounding intervals (e.g., a reported M of 0.90 could be anything from 0.895 to 0.905). Calculate the GRIMMER formula for each simulation. If the resulting range of values contains one or more integers, the result is plausible.
*   **Example:** Zhong & Liljenquist (2006), M=0.90, SD=1.88, n=30.
*   **Analysis (R Code for simulation):**
    ```r
    n <- 30; SD <- 1.88; mean <- 0.9
    results <- numeric(1000)

    for (i in 1:1000) {
      random_SD <- SD + runif(1, -0.005, 0.005)
      random_mean <- mean + runif(1, -0.005, 0.005)
      results[i] <- (n - 1) * random_SD^2 + n * random_mean^2
    }

    # Plotting `results` shows a range from ~126.3 to ~127.3
    ```
*   **Conclusion:** The range of possible outcomes contains the integer 127, making the reported values plausible under GRIMMER.

### 3.5. Tests for p-values (especially in "Table 1")

#### STALT (Smaller Than A Lowest Threshold)
**Principle:** Authors sometimes report p-values opaquely (e.g., "p < 0.05" or "p < 0.001") when the actual p-value is astronomically small (e.g., p = 1e-50). Such extreme values can be a flag for impossible data, especially for baseline comparisons in an RCT.
*   **Method:** Recalculate the exact p-value from the reported statistics. Use R or an online calculator that provides high precision.
*   **Example:** Mohammedi et al. (2021) reports a treatment effect on gestation time.
    *   **Group 1:** M=16.17, SD=5.14, n=66
    *   **Group 2:** M=9.98, SD=3.50, n=66
    *   **Reported p-value:** < 0.001
    *   **Analysis (R Code):**
        ```r
        # Using t-test code from section 3.2
        # ...
        p_value # -> 3.734e-13
        ```
*   **Conclusion:** The actual p-value is far smaller than reported and represents an extremely large effect, which warrants further scrutiny.

#### Carlisle-Stouffer-Fisher (CSF) Test
**Principle:** This is an omnibus test that combines multiple independent p-values from a "Table 1" to test if the set of p-values is more or less randomly distributed than expected by chance. An extremely homogenous set of baseline variables (all p-values are very high) can be a flag.
*   **Method:**
    1.  Recalculate the p-value for each baseline comparison in Table 1.
    2.  Combine these p-values using a method like Stouffer's Z-score test.
*   **Example:** Fujii and Shiga (2005), a retracted paper with visibly homogenous baseline data.
    *   **Recalculated p-values:** 0.9842, 0.9875, 0.77, 0.8335, 0.7251
    *   **Analysis (R Code for Stouffer's Test):**
        ```r
        library(meta)
        p_values <- c(0.9842, 0.9875, 0.77, 0.8335, 0.7251)
        z_scores <- qnorm(1 - p_values)
        stouffer_test <- sum(z_scores) / sqrt(length(z_scores))
        combined_p_value <- 2 * (1 - pnorm(abs(stouffer_test)))
        # combined_p_value -> 0.0027
        ```
*   **Conclusion:** The combined p-value is very small, indicating the baseline variables are far more similar than expected by chance. **Caution:** This test is sensitive to non-independent variables (e.g., height, weight, BMI) and must be interpreted with care. It is a flag, not definitive proof.

## 4. Data Reconstruction Techniques

### SPRITE (Sample Parameter Reconstruction via Iterative TEchniques)
**Principle:** Reconstructs plausible integer-based sample distributions from a reported mean, SD, sample size, and range (min/max values). This helps visualize if the underlying data would have to be strangely distributed to produce the reported statistics.
*   **Method:** An algorithm starts with a random distribution and iteratively shuffles values to converge on the target mean and SD.
*   **Example:** Two survey items (1-7 scale, n=30).
    1.  M=5.33, SD=1.12 -> SPRITE produces plausible, centrally-clustered distributions.
    2.  M=4.5, SD=2.81 -> SPRITE produces highly bimodal distributions (all 1s and 7s), which is statistically unusual and a flag.
*   **R Package `rsprite2`:**
    ```r
    library(rsprite2)
    sprite_parameters <- set_parameters(mean = 4.5, sd = 2.81, n_obs = 30, min_val = 1, max_val = 7)
    find_possible_distribution(sprite_parameters)
    ```

### DEBIT (DEtection of Binary Inconsistencies in Tables)
**Principle:** For binary (0/1) data, the mean and standard deviation have a fixed mathematical relationship. Any deviation from this relationship indicates an error.
*   **Formula:** `SD = sqrt(M * (1 - M) * (n / (n - 1)))`
*   **Example:** Regnerus (2012) reports binary variables in a table. One variable has M=0.01 and SD=0.75.
*   **Analysis:** An SD of 0.75 is impossible for any binary data (the maximum possible SD is ~0.5). We don't even need the full formula to spot this error.
*   **R Package `scrutiny`:** The `debit()` function can test and visualize multiple binary variables at once.

### Reconstructing Correlation Tables
**Principle:** Use a multivariate normal simulation to generate a dataset that matches a reported correlation matrix, along with means and SDs.
*   **Method:** Use the `mvrnorm` function from the `MASS` package in R.
*   **R Code:**
    ```r
    library(MASS)
    # Define means, sds, and correlation matrix
    mu <- c(...)
    stddev <- c(...)
    cormat <- matrix(c(...), ncol = ...)

    # Convert to covariance matrix
    covmat <- stddev %*% t(stddev) * cormat

    # Simulate data
    sim_data <- mvrnorm(n = 301, mu = mu, Sigma = covmat, empirical = TRUE)
    ```
*   **Use:** This is an exploratory technique to see what the underlying data might look like.

## 5. Visual Techniques

### Extracting Data from Plots
Use plot digitizer tools to extract XY data points from scatter plots, line graphs, or bar charts. This allows you to recalculate summary statistics, correlations, or regressions.
*   **Tools:** WebPlotDigitizer, Plot Digitizer, metaDigitize (R package).
*   **Method:**
    1.  Upload an image of the plot to the tool.
    2.  Calibrate the X and Y axes by marking known points (e.g., 0 and 100).
    3.  Manually or automatically click on each data point to extract its coordinates.
    4.  Export the data for re-analysis.

### Image Duplication and Manipulation
Human eyes are excellent at spotting duplicated or manipulated images. This is especially common in life sciences (Western blots, micrographs, photos of animals) and material sciences.

**Typology of Image Duplication (by Dr. Elisabeth Bik):**
*   **Category 1: Simple Duplication.** An identical image is used twice, representing different experiments or conditions.
*   **Category 2: Duplication with Repositioning.** An image is flipped, rotated, or shifted and re-used.
*   **Category 3: Duplication of Internal Elements.** Parts of one image are copied and pasted within the same or another image (e.g., duplicating a cell cluster in a micrograph).

Category 1 could be an honest mistake; Category 3 is almost certainly intentional deception.

### Hand-Drawn or Manual Features
Look for inconsistencies that would not be produced by standard graphing software.
*   **Examples:**
    *   Data points in a scatter plot are all different sizes.
    *   Error bars are hand-drawn (e.g., using the letter "T") and are not uniform.
    *   Axis markings are irregularly spaced.
    *   Lines connecting points are not straight or have inconsistent thickness.

## 6. Pursuing Internal Consistency

### Between Papers
When authors use the same dataset or sample in multiple papers, the descriptive statistics for that sample should be identical across all publications. Any discrepancy is a flag.

### Within Papers: Continuous-to-Categorical Transforms
When a paper reports both a continuous variable (e.g., mean BMI) and a categorical variable derived from it (e.g., % obese, where obese is BMI > 30), you can check for consistency.
*   **Method:**
    1.  Assume the continuous data is normally distributed (this is a key assumption).
    2.  Generate a large number of random samples using the reported mean and SD.
    3.  For each sample, calculate the proportion that falls into the category (e.g., proportion with values > 30).
    4.  Compare the distribution of these simulated proportions to the proportion reported in the paper.
*   **Example:** A paper reports WAZ scores of M=-1.67, SD=0.89 (n=172) and states that 35.5% of the sample is "underweight" (defined as WAZ < -2).
*   **Analysis (R Code):**
    ```r
    paper_value <- 35.5; n <- 172; mean <- -1.67; sd <- 0.89
    proportion <- numeric(1000)

    for (x in 1:1000) {
      weight_data <- rnorm(n, mean, sd)
      proportion[x] <- sum(weight_data < -2) / n
    }

    hist(proportion * 100) # Plot histogram of percentages
    abline(v = paper_value, col="red")
    ```
*   **Conclusion:** The simulation shows that 35.5% is a very plausible outcome for a normal distribution with the given parameters. The data is internally consistent.

### Clinical Trial Registration
Compare the published paper to its pre-registered protocol (e.g., on clinicaltrials.gov).
*   **Strange Timelines:** Check if the registration dates are logical. A trial registered *after* it was completed is a major red flag. Look for impossible changes, like a study finishing, then later having its completion date moved to an earlier time with more participants.
*   **Outcome Switching:** Check if the primary and secondary outcomes reported in the paper are the same as those listed in the original registration. Promoting a secondary outcome to a primary outcome post-hoc is a common way to cherry-pick significant results.

## 7. Other Important Considerations

*   **Context and Domain Expertise:** While many techniques are universal, subject-matter expertise is invaluable for spotting flags that are context-specific (e.g., a clinical procedure that is described as taking an impossibly short amount of time).
*   **Big, Round Sample Sizes:** Be suspicious of studies with perfectly round sample sizes (e.g., N=100, N=200, N=500). While not an error in itself, it is a heuristic flag observed by many analysts in fabricated papers.
*   **Impossible Procedures:** If a study's methods seem logistically, ethically, or physically impossible, treat it as a flag.
*   **Releasing Findings:**
    *   Public disclosure (e.g., on PubPeer) promotes transparency and is often necessary when journals are unresponsive.
    *   Contacting authors/journals first may be prudent if there are legal concerns, if raw data is needed to resolve the issue, or if you believe the parties will act in good faith.
*   **Repeating Analysis:** For significant findings, have another analyst check your work.
    1.  **Editing/Sanity-Checking:** A peer review of your completed analysis.
    2.  **Specific Reproduction:** Asking another analyst to check one specific calculation.
    3.  **Blind Re-analysis:** For the most serious cases, have another analyst attempt to reproduce your findings from scratch without seeing your work. This provides the strongest confirmation.
