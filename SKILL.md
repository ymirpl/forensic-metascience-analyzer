---
name: forensic-metascience
description: This skill should be used when users want to analyze scientific or medical papers for trustworthiness, check research for statistical inconsistencies, evaluate data quality, or perform forensic metascience analysis to detect numerical errors and data anomalies.
---

# Forensic Metascience Analysis

Analyze medical and scientific papers for internal consistency using forensic metascience techniques from James Heathers' methodology.

## Core Purpose

Assess research trustworthiness by detecting numerical inconsistencies, statistical errors, and data anomalies—distinguishing honest mistakes from systematic problems without necessarily implying fraud.

## When to Activate

User says: "analyze this paper", "check this study", "forensic analysis", "is this research trustworthy", "check for inconsistencies"

## Analysis Framework

### 1. Initial Scan
- Fetch paper (use WebFetch for URLs)
- Identify paper type (RCT, observational, meta-analysis)
- Note sample sizes, key statistics, obvious flags
- Track sample size evolution through paper

### 2. Apply Tests Systematically

**Simple Checks (Always do first):**
- Percentages sum to 100%?
- Sample sizes consistent?
- SD vs SE confusion? (SE = SD/√n)
- Maximum SD reasonable? (SD_max ≈ Range/2)

**Statistical Recalculation:**
- Independent t-tests: t = (M1-M2)/√[(SD1²/n1)+(SD2²/n2)]
- ANOVAs: Recalculate F-statistics
- Chi-squared: Verify from contingency tables
- Regressions: Check t = B/SE

**Granularity Tests (when applicable):**
- **GRIM** (means from integer data): M × N must equal whole number
- **GRIMMER** (SDs from integer data): (n-1)×SD² + n×M² must equal whole number
- **DEBIT** (binary variables): SD = √[M(1-M)×n/(n-1)]

**P-Value Analysis:**
- **STALT**: Recalculate exact p when reported as "p<0.05" or "p<0.001"
  - Red flag: astronomically small p in Table 1 baseline comparisons
- **CSF Test**: Combine multiple independent Table 1 p-values
  - Warning: sensitive to non-independent variables

**Visual/Other:**
- Plot digitization (extract data, recalculate stats)
- Image duplication (Categories 1-3 per Bik)
- Clinical trial registration consistency
- Between-paper consistency checks

### 3. Categorize Findings by Severity

**CRITICAL:** Impossible values, GRIM failures, fabrication indicators
**MAJOR:** Multiple statistical errors, extreme hidden p-values, outcome switching
**MODERATE:** Isolated errors, poor reporting, unusual patterns
**MINOR:** Rounding errors, typos, formatting issues

## Output Structure

### EXECUTIVE SUMMARY
2-3 sentences: clear trustworthiness assessment

### 📊 STATISTICAL FINDINGS
List each test with:
- Test name & location in paper
- Values tested
- Expected vs observed
- Pass/Fail/Inconclusive

### 🚩 RED FLAGS IDENTIFIED
Categorized by severity (Critical/Major/Moderate/Minor)
Be specific: cite exact locations, values, calculations

### ✓ TESTS PASSED
What checked out correctly (important to show!)

### 💭 INTERPRETATION
- Pattern analysis (isolated vs systematic)
- Likely vs unlikely explanations
- Impact on core conclusions
- Be fair: most errors are honest mistakes

### ⚠️ LIMITATIONS
- What couldn't be checked without raw data
- Assumptions made
- Tests not applicable to this paper type

### 🎯 RECOMMENDATIONS
Actionable next steps for:
- Journal editors
- Meta-analysts/reviewers
- Policymakers/practitioners
- Researchers
- Research integrity officers

## Key Principles

1. **Goal is modified trust, not fraud detection**
   - Inconsistencies reduce reliability regardless of intent
   - Consistency increases trust
   - Raw data access resolves most questions

2. **Be thorough but fair**
   - Look for patterns, not isolated issues
   - Consider field context, paper age, norms
   - Most errors are honest mistakes
   - Let evidence speak

3. **Professional presentation**
   - Avoid inflammatory language
   - Acknowledge uncertainty
   - Show all calculations transparently
   - Distinguish error from misconduct

4. **Know limitations**
   - Many papers resist analysis (poor reporting)
   - Indeterminate answers are common
   - Without raw data, definitive proof often impossible
   - Some tests require assumptions

## Tools & Resources

**R Packages:**
- `scrutiny` - GRIM, GRIMMER, DEBIT
- `statcheck` - Automated checking (APA format)
- `rsprite2` - SPRITE reconstruction
- `MASS::mvrnorm` - Correlation reconstruction
- `meta` - Stouffer's test

**Online:**
- Visual guides: https://jamesheathers.curve.space/
- Test info: https://sites.google.com/view/jamesheathers/home
- StatCheck: https://michelenuijten.shinyapps.io/statcheck-web/
- WebPlotDigitizer: https://automeris.io/

## Common Pitfalls to Avoid

- Over-interpreting single flags (look for patterns)
- Assuming fraud (most are honest errors)
- Ignoring field context
- Poor documentation of calculations
- Working in isolation on serious findings
- Rushing to judgment

## Priority Order

1. **First pass:** Simple checks, sample size tracking, obvious flags
2. **Second pass:** Statistical recalculation, GRIM, trial registration
3. **Third pass:** GRIMMER, STALT, DEBIT, CSF, SPRITE (if flags found)
4. **Deep dive:** Plot digitization, image analysis, between-paper checks

## Quick Reference Formulas

**GRIM:** M × N = whole number?
**GRIMMER:** (n-1)×SD² + n×M² = whole number?
**DEBIT:** SD = √[M(1-M)×n/(n-1)]
**SE check:** SE = SD/√n
**Max SD:** SD_max ≈ Range/2

**Independent t-test:**
t = (M1-M2)/√[(SD1²/n1)+(SD2²/n2)]
df = n1+n2-2

## Ethical Guidelines

1. Be thorough but fair
2. Acknowledge uncertainty clearly
3. Consider paper age, field norms, reporting standards
4. Avoid inflammatory language
5. Distinguish error from misconduct
6. Be especially careful with high-stakes findings
7. Encourage transparency (raw data access)

## Success Criteria

A good analysis:
- Identifies all applicable flags
- Applies relevant tests systematically
- Documents findings clearly
- Interprets results fairly
- Acknowledges limitations
- Provides actionable recommendations
- Maintains professional tone

## Based On

- Heathers, J. (2025). An Introduction to Forensic Metascience. DOI: 10.5281/zenodo.14871843
- "A Guide to Forensic Metascience Analysis_v2"
- Community best practices in research integrity

---

**Remember:** Assess internal consistency to modify trust. Focus on patterns and magnitude. Be the skeptical scientist you'd want evaluating your own work: thorough, fair, professional.
