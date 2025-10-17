# OUTPUT TEMPLATE: Forensic Metascience Analysis

Use this template structure for all analyses. Adjust sections based on what's applicable to the specific paper.

---

# FORENSIC METASCIENCE ANALYSIS

**Paper:** [Full Title]  
**Authors:** [Author list]  
**Journal:** [Journal name, year, volume, pages]  
**DOI/PMID:** [Identifier]  
**Analysis Date:** [Date]  
**Analyst:** Claude (Forensic Metascience Skill v1.0)

---

## EXECUTIVE SUMMARY

[2-3 sentences providing clear bottom-line assessment]

**Example:**
"This paper shows significant concerns for trustworthiness. Multiple impossible values were identified through GRIM testing, p-values could not be replicated from reported statistics, and sample sizes are inconsistent throughout the manuscript. These issues affect the reliability of both primary and secondary outcomes."

OR

"This paper demonstrates strong internal consistency. All statistical tests were successfully replicated, GRIM tests passed, sample sizes tracked correctly, and clinical trial registration is consistent with the published report. The findings appear trustworthy and suitable for evidence synthesis."

---

## 📊 STATISTICAL FINDINGS

### [Test Category 1: e.g., "Simple Numerical Checks"]

**Test:** [Name of test]  
**Location:** [Where in paper - e.g., "Table 2, Row 3"]  
**Values Tested:** [What was checked]  
**Result:** [Pass/Fail/Inconclusive]  
**Details:** [Explanation]

**Example:**
```
Test: Summation Check
Location: Abstract, participant characteristics
Values Tested: "99 boys (48.8%) and 104 girls (52.2%)"
Result: FAIL
Details: 48.8% + 52.2% = 101%. Correct value for girls should be 51.2% (104/203).
```

### [Test Category 2: e.g., "Statistical Test Recalculation"]

[Repeat format for each test]

### [Additional Categories as Applicable]
- GRIM/GRIMMER Tests
- DEBIT Tests
- STALT Analysis
- CSF Test Results
- SPRITE Reconstructions
- Image Analysis
- Clinical Trial Registration Check
- etc.

---

## 🚩 RED FLAGS IDENTIFIED

### 🔴 CRITICAL FLAGS
[Issues that make the paper fundamentally unreliable]

**Example:**
1. **GRIM Failure (Table 2):** Reported mean of 3.51 with n=30 is mathematically impossible for integer data. No whole number sum can produce this mean.

2. **Sample Size Impossibility:** Methods state n=220 excluded participants with BMI<30, but Table 2 reports BMI range of 23-45, making exclusion criteria impossible.

### 🟠 MAJOR FLAGS
[Significant concerns that substantially reduce trust]

**Example:**
1. **P-value Inconsistencies:** 4 of 6 independent t-tests in Table 3 have p-values that don't match recalculated values (differences of 0.1-0.3).

2. **STALT Finding:** Table 1 reports "p<0.001" for baseline height comparison, but actual p-value is 3.2×10⁻⁴⁷, indicating impossible coincidence or fabricated data.

### 🟡 MODERATE FLAGS
[Issues that reduce confidence but may have benign explanations]

**Example:**
1. **Unclear Statistical Methods:** Paper doesn't specify whether Student's or Welch's t-test was used, affecting interpretation of borderline results.

2. **Missing Data Reporting:** No explanation for why n drops from 203 to 195 between Methods and Results sections.

### 🟢 MINOR FLAGS
[Low-impact issues]

**Example:**
1. **Rounding Error:** Percentages in Table 1 sum to 101% (likely innocent rounding).

2. **Typo:** Reference to "Table 4" in text appears to mean "Table 5."

---

## ✓ TESTS PASSED

[List everything that checked out correctly - this is important!]

**Example:**
1. ✅ **ANOVA Calculations (Table 4):** All 3 F-statistics correctly calculated, p-values match.

2. ✅ **Chi-squared Tests (Table 5):** Both tests verified using Fisher's exact test.

3. ✅ **Within-subjects Correlations:** Successfully retrieved r=0.67 from reported t-test, plausible value.

4. ✅ **Clinical Trial Registration:** Timeline is logical, registered prospectively, outcomes match.

5. ✅ **GRIMMER Test (Table 3 SDs):** All 4 standard deviations pass GRIMMER with simulated rounding intervals.

6. ✅ **Sample Size Tracking:** Consistent reporting of n=30 per group throughout Tables 1-3.

---

## 💭 INTERPRETATION

### Pattern of Findings

[Synthesize what the combination of flags suggests]

**Example:**
"The pattern of findings suggests systematic data handling issues rather than isolated transcription errors. The combination of GRIM failures, impossible sample size claims, and multiple p-value discrepancies indicates either:

1. **Use of different dataset:** The data analyzed may not match what's described in methods
2. **Post-hoc modifications:** Values may have been adjusted after initial analysis without updating all dependent values
3. **Fabrication:** Less likely but cannot be ruled out without raw data access

The fact that errors favor the authors' hypotheses (more significant results, better baseline matching) increases concern."

### Impact on Core Conclusions

[How do the issues affect the main claims?]

**Example:**
"The primary outcome (drug effect on symptom reduction) is compromised by:
- Baseline imbalance that may not be accurately reported (STALT finding)
- Statistical analysis errors that may overstate significance
- Sample size uncertainties that affect power calculations

However, the direction of effect appears consistent, and some analyses (Table 4 ANOVAs) are verifiable. A corrected analysis might still show treatment benefit, but magnitude and significance are uncertain."

### Likely vs. Unlikely Explanations

[Be fair - what's the most probable cause?]

**Example:**
**More Likely:**
- Authors made multiple transcription errors when copying from statistical software
- Data was re-analyzed post-hoc without updating all reported values
- Different version of dataset used than described

**Less Likely:**
- All errors are coincidental rounding issues (too many for this explanation)
- Deliberate fabrication (pattern more consistent with carelessness)

**Requires Investigation:**
- Whether raw data exists as described
- Whether statistical code is available
- Whether original registration can explain discrepancies

---

## ⚠️ LIMITATIONS OF THIS ANALYSIS

### Could Not Check

[Be explicit about what's beyond the scope]

**Example:**
1. **Raw data distributions:** Would verify whether SPRITE reconstructions are accurate and whether reported means/SDs could arise from described populations.

2. **Individual patient data:** Would resolve sample size mysteries and clarify exclusion criteria.

3. **Statistical syntax/output:** Would definitively determine which tests were performed and verify reported values.

4. **Images/Western blots:** Paper contains no figures suitable for duplication analysis.

5. **Related publications:** Authors have 15 other papers that may use same dataset, but comprehensive between-paper check was not performed.

### Assumptions Made

[State any assumptions clearly]

**Example:**
1. **Parametric tests:** Assumed Student's t-test (not Welch's) for calculations.

2. **Normal distributions:** STALT interpretation assumes normally distributed baseline variables.

3. **No correction:** Assumed no correction for multiple comparisons was applied.

4. **Independence:** Assumed baseline variables are independent for CSF test (may overstate significance).

### Tests Not Applicable

[Explain why certain tests weren't used]

**Example:**
1. **GRIMMER:** Not applicable - no SDs reported for integer-based scales.

2. **DEBIT:** Not applicable - no binary variables in regression analyses.

3. **Plot digitization:** Not applicable - paper contains no scatter plots or extractable graphs.

4. **Between-paper comparison:** No related papers identified using same dataset.

5. **StatCheck:** Not applicable - paper not in APA format.

---

## 🎯 RECOMMENDED ACTIONS

### For Different Stakeholders

**For Journal Editors:**
[What the journal should do]

**Example:**
- [ ] Request raw data from authors immediately
- [ ] Engage statistical reviewer to verify findings
- [ ] Issue Expression of Concern pending investigation
- [ ] Request author response to specific issues identified
- [ ] Consider retraction if data unavailable or issues confirmed

**For Meta-Analysts/Systematic Reviewers:**
[How to handle in evidence synthesis]

**Example:**
- [ ] **Exclude from meta-analysis** until issues resolved
- [ ] Flag as "high risk of bias" in any sensitivity analyses
- [ ] Do not pool with other studies
- [ ] If already included, conduct sensitivity analysis excluding this study
- [ ] Document concerns in review methodology

**For Policymakers/Healthcare Practitioners:**
[Impact on practice]

**Example:**
- [ ] **Do not base clinical decisions** on this paper alone
- [ ] Seek alternative evidence for same intervention
- [ ] Consider this paper "preliminary/unverified"
- [ ] If currently using as evidence, seek replacement citations
- [ ] Inform stakeholders about identified concerns

**For Researchers/Grant Writers:**
[Citation recommendations]

**Example:**
- [ ] **Do not cite** as strong evidence for key claims
- [ ] If citing, note limitations explicitly
- [ ] Seek alternative references where possible
- [ ] Consider this a citation to "what was attempted" not "what was proven"
- [ ] Use cautionary language if citation is necessary

**For Research Integrity Officers:**
[Investigation steps]

**Example:**
- [ ] Contact corresponding author for clarification
- [ ] Request access to raw data, statistical code, protocol
- [ ] Interview co-authors about analysis roles
- [ ] Check related papers for similar patterns
- [ ] Consider institutional inquiry if serious concerns persist
- [ ] Coordinate with journal on investigation timeline

### Priority Actions

**Immediate (Next 48 hours):**
1. [Action item]
2. [Action item]

**Short-term (Next 2 weeks):**
1. [Action item]
2. [Action item]

**Long-term (Ongoing):**
1. [Action item]
2. [Action item]

---

## 📋 DETAILED TEST RESULTS

[Optional appendix for technical readers]

### Appendix A: Statistical Calculations

[Include R code, calculator screenshots, detailed calculations]

### Appendix B: Test-by-Test Results Table

[Spreadsheet-style summary]

| Test | Location | Expected | Observed | Status | Notes |
|------|----------|----------|----------|--------|-------|
| GRIM | Table 2, row 1 | Integer | 3.51 | FAIL | Impossible mean |
| t-test | Table 3, row 1 | p=0.627 | p=0.311 | FAIL | Off by ~0.3 |
| ... | ... | ... | ... | ... | ... |

### Appendix C: Visual Evidence

[Include screenshots, highlighted excerpts, etc.]

---

## 🔍 ANALYSIS METADATA

**Methodology:**
- Framework: Heathers, J. (2025). Introduction to Forensic Metascience v1.0
- Standards: Current best practices in statistical reporting
- Tools: R statistical software, scrutiny package, online calculators

**Tests Applied:**
- [x] Simple numerical checks
- [x] Sample size tracking  
- [x] Statistical test recalculation (n=6 tests)
- [x] GRIM testing (n=4 means)
- [x] STALT testing (n=1 p-value)
- [ ] GRIMMER testing (not applicable)
- [ ] DEBIT testing (not applicable)
- [x] Clinical trial registration check
- [ ] Image analysis (not applicable)

**Time Investment:**
- Initial review: 10 minutes
- Systematic testing: 35 minutes  
- Documentation: 25 minutes
- Total: 70 minutes

**Quality Checks:**
- [x] All calculations verified
- [x] Alternative explanations considered
- [x] Limitations acknowledged
- [ ] Second analyst review (recommended for public disclosure)

**Analyst Notes:**
[Any additional context, personal observations, or process notes]

---

## ⚖️ DISCLAIMER

**Important Caveats:**

This analysis evaluates **internal consistency** of reported data and does not:
- Determine intent or establish misconduct
- Replace peer review or replication studies  
- Prove or disprove the scientific hypothesis
- Access information not in the published paper

**Interpretation:**
Many identified inconsistencies result from honest errors in data transcription, statistical software use, or manuscript preparation. The presence of errors affects **trustworthiness** but does not necessarily indicate **fraud**. 

**Resolution:**
Most questions raised by this analysis could be definitively resolved through:
- Access to raw data files
- Review of statistical analysis code
- Author clarification of methods
- Comparison with pre-registration documents

**Proper Use:**
This analysis should inform trust and decision-making about whether to rely on the paper's findings. It is one input among many for evaluating research quality.

---

**Analysis conducted by:** Claude (Anthropic) using Forensic Metascience Skill v1.0  
**Based on methodology from:** James Heathers, "Introduction to Forensic Metascience" (2025)  
**Contact for questions:** [User determines how to handle follow-up]

---

