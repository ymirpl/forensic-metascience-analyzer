# Forensic Metascience Analyzer

A Claude Code skill for analyzing scientific papers to assess trustworthiness through systematic evaluation of internal consistency.

## What It Does

Applies forensic metascience techniques to detect:
- Numerical inconsistencies and impossible values
- Statistical test errors
- Data anomalies and reporting issues
- Visual/image problems

Based on methodology by James Heathers (2025).

## Usage

Invoke the skill naturally:
```
Analyze this medical paper: [URL]
```

Or:
```
Check this study for statistical inconsistencies [upload PDF]
```

## What You Get

- **Executive Summary** - Clear trustworthiness assessment
- **Statistical Findings** - Detailed test results
- **Red Flags** - Issues by severity
- **Tests Passed** - What checked out
- **Interpretation** - What findings suggest
- **Recommendations** - Actionable next steps

## File Structure

```
.claude/skills/forensic-metascience.md  # Main skill
examples/                                # Usage examples & templates
reference/                               # Source papers
README.md                                # This file
```

## Examples

See `examples/` folder for:
- Detailed usage examples
- Output template
- Sample analyses

## Reference Materials

Based on:
- Heathers, J. (2025). "An Introduction to Forensic Metascience" - DOI: 10.5281/zenodo.14871843
- "A Guide to Forensic Metascience Analysis_v2"

Visual guides: https://jamesheathers.curve.space/

## Key Principle

**Goal: Modify trust through consistency evaluation**

Not about "catching fraud" - inconsistencies (whether mistakes or intentional) affect reliability. Focus is professional assessment, not accusations.
