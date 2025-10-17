# Example Usage of Forensic Metascience Analysis Skill

## Quick Start Examples

### Example 1: Basic Analysis Request
```
I'd like you to analyze this paper: https://pubmed.ncbi.nlm.nih.gov/38325238/

Please perform a complete forensic metascience analysis.
```

### Example 2: Focused Analysis
```
This paper seems to have some odd baseline comparisons in Table 1. 
Can you check the statistical tests and apply the CSF test?

[Paper URL or upload PDF]
```

### Example 3: Follow-up After Finding Issues
```
You found some GRIM test failures. Can you:
1. Try to reconstruct what the actual sample sizes might have been
2. Check if there are similar issues in other tables
3. Look at the cited papers to see if they have the same problems
```

## Sample Output Format

Here's what you can expect from an analysis:

```markdown
# FORENSIC METASCIENCE ANALYSIS
## Paper: [Title]
## Analysis Date: [Date]

---

### EXECUTIVE SUMMARY

This paper shows moderate concerns for trustworthiness due to multiple 
statistical inconsistencies in reported p-values and a GRIM test failure 
in Table 2. While these may represent honest errors, they affect the 
reliability of the conclusions.

---

### 📊 STATISTICAL FINDINGS

1. **Independent t-tests (Table 3)**
   - Row 1: Reported p=0.311, Recalculated p=0.627
   - Row 2: Reported p=0.048, Recalculated p=0.051
   - Status: INCONSISTENT
   
2. **GRIM Test (Table 2, percentage data)**
   - Reported: 49.1% of n=161
   - Test Result: FAIL
   - Issue: No integer value from 1-161 produces 49.1%
   
3. **STALT Test (Table 1, baseline comparison)**
   - Reported: p<0.001
   - Actual: p=3.7e-13
   - Status: FLAG (extremely small hidden p-value for baseline)

4. **Sample Size Tracking**
   - Introduction: n=203
   - Methods: n=198 (5 excluded)
   - Table 1: Total n=195
   - Table 2: Sum of groups = 201
   - Status: INCONSISTENT (unexplained discrepancies)

---

### 🚩 RED FLAGS IDENTIFIED

**CRITICAL:**
- GRIM test failure indicates impossible reported mean
- Sample size inconsistencies suggest unreported exclusions

**MAJOR:**
- Multiple p-value recalculation errors
- STALT finding of hidden extreme p-value in Table 1

**MODERATE:**
- Poor reporting of statistical methods (t-test type not specified)
- Missing confidence intervals

**MINOR:**
- Percentages sum to 101% in one location (likely rounding)

---

### ✓ TESTS PASSED

1. ✓ ANOVA calculations (Table 4) - all F-statistics and p-values correct
2. ✓ Chi-squared tests (Table 5) - consistent with reported values
3. ✓ Within-subjects correlations retrievable and plausible
4. ✓ Clinical trial registration timeline is logical
5. ✓ Primary outcomes match registration

---

### 💭 INTERPRETATION

**Pattern of Findings:**
The combination of GRIM failures, p-value inconsistencies, and sample size 
discrepancies suggests either:
1. Significant data entry/transcription errors throughout
2. Use of different datasets than reported
3. Post-hoc modifications without updating all values

**Likely vs. Unlikely Scenarios:**
- Likely: Authors made calculation errors when transcribing from 
  statistical software
- Likely: Sample exclusions occurred but weren't fully documented
- Unlikely but possible: Different analysis was performed than described

**Impact on Conclusions:**
- The core treatment effect (primary outcome) appears unaffected by errors
- However, secondary analyses and subgroup comparisons are not reliable
- Baseline comparability (Table 1) is questionable due to STALT finding

---

### ⚠️ LIMITATIONS OF THIS ANALYSIS

**Could Not Check:**
1. Raw data distributions (would verify SPRITE reconstructions)
2. Individual patient data (would resolve sample size mysteries)
3. Original statistical output files (would clarify which tests were used)
4. Images/plots (paper contains no extractable visual data)

**Assumptions Made:**
- Assumed parametric tests used (Student's t-test vs. Welch's unclear)
- Assumed data is normally distributed for STALT interpretation
- Could not verify correction for multiple comparisons

**Tests Not Applicable:**
- GRIMMER (no SDs for integer-based scales reported)
- DEBIT (no binary variables in regression tables)
- Image analysis (no relevant images)
- Between-paper comparison (no related papers found)

---

### 🎯 RECOMMENDED ACTIONS

**Immediate Actions:**
1. ❌ **Do NOT use for policy decisions** until errors are clarified
2. ⚠️ **Request raw data** from authors to resolve inconsistencies
3. 📧 **Contact journal** with detailed list of identified issues

**For the Journal:**
- Correction needed for: p-values in Table 3, mean in Table 2
- Clarification needed for: sample size evolution, excluded participants
- Consider: Statistical review before publishing correction

**For Meta-Analysts:**
- Exclude from meta-analysis until corrected
- If including, conduct sensitivity analysis without this paper
- Flag as high risk of bias

**For Policymakers/Practitioners:**
- Treat findings as preliminary/unreliable
- Seek replication or alternative evidence
- Do not base decisions solely on this paper

**For Researchers:**
- This paper should not be cited as strong evidence
- Consider replication study with proper reporting
- Use as cautionary example of reporting standards

---

### ANALYSIS METADATA

**Tests Applied:**
- Simple numerical checks (summation, consistency)
- Independent t-test recalculation (n=6 tests)
- GRIM test (n=3 means)
- STALT test (n=1 p-value)
- Sample size tracking
- Clinical trial registration check

**Tools Used:**
- R statistical software
- Online t-test calculators (verification)
- scrutiny R package (GRIM)

**Reference Standards:**
- Heathers, J. (2025). Introduction to Forensic Metascience
- Current best practices in statistical reporting

**Analyst Notes:**
Analysis conducted systematically following established protocols. 
All calculations available for review. Second opinion recommended 
before public disclosure due to severity of findings.

---

**DISCLAIMER:** This analysis evaluates internal consistency and does not 
determine intent or establish misconduct. Many inconsistencies result from 
honest errors. Raw data access would resolve most questions definitively.
```

## Tips for Effective Use

1. **Start Broad, Then Focus**
   - First request: "Analyze this paper"
   - Follow-ups: "Can you check [specific aspect] more carefully?"

2. **Provide Context When Available**
   - "This is a key paper cited in our grant application"
   - "Domain experts flagged the sample sizes as suspicious"
   - "This paper has been controversial in the field"

3. **Ask for Explanations**
   - "Can you explain how the GRIM test works?"
   - "Why is that STALT value problematic?"
   - "What would make this finding more/less concerning?"

4. **Request Specific Tests**
   - "Please apply GRIMMER to the standard deviations"
   - "Check the clinical trial registration"
   - "Digitize the scatter plot and recalculate the correlation"

5. **Follow Citation Trails Strategically**
   - "The authors cite Paper X for their methods - can you check if those match?"
   - "Three of their citations are by the same author - any flags there?"

## Common Questions

**Q: How long does analysis take?**
A: Varies by paper complexity. Simple checks: 5-10 minutes. Full analysis: 20-60 minutes.

**Q: Can this prove fraud?**
A: No. This identifies inconsistencies that affect trustworthiness. Determining intent requires investigation.

**Q: What if I disagree with findings?**
A: Ask for clarification, request alternative interpretations, or seek second opinion. All calculations are transparent.

**Q: Should I share results publicly?**
A: Consider contacting authors/journal first for serious issues. Public disclosure is appropriate for transparency but follow professional norms.

**Q: What papers can't be analyzed?**
A: Qualitative research, systematic reviews (partially), opinion pieces, papers with insufficient numerical detail.

**Q: How accurate is this?**
A: Tests are mathematically precise. Interpretation requires judgment. Most findings are definitive inconsistencies, not probabilistic assessments.

## Advanced Usage

### Request Specific Reporting Format
```
Please analyze this paper and format the output as:
1. A one-page executive summary for administrators
2. A detailed technical appendix
3. A list of specific correction requests for the journal
```

### Comparative Analysis
```
These three papers use the same dataset. Can you check if the 
reported statistics are consistent across all three?
```

### Educational Use
```
I'm teaching a research methods class. Can you analyze this paper 
and explain each test you perform, step by step, as you go?
```

### Integration with Other Work
```
I'm doing a meta-analysis. Can you evaluate the risk of bias for 
these 5 studies using forensic metascience criteria?
```

## Getting the Most Value

✅ **DO:**
- Provide clear paper identifiers (DOI, PMID, or URL)
- Share relevant context about why you're analyzing
- Ask follow-up questions for clarification
- Request specific tests if you have concerns
- Use findings to make informed trust decisions

❌ **DON'T:**
- Expect proof of fraud (that's not the goal)
- Use as a weapon against authors you dislike
- Ignore limitations of the analysis
- Make accusations based solely on inconsistencies
- Skip reading the actual paper yourself

---

Remember: The goal is **informed skepticism**, not **unfounded cynicism**. 
Most scientists are honest. Most errors are mistakes. But errors still 
matter for trustworthiness, regardless of intent.
