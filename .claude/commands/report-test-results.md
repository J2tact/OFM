# A/B Test Results Analysis

Analyze A/B test results and recommend next steps. Provide the test data as arguments.

## Usage
```
/report-test-results [paste test data or describe the test]
```

## Instructions

1. Read `CLAUDE.md` and `cro-agent-reference.md` for conversion targets
2. Parse the provided test data from $ARGUMENTS

## Analysis Framework

### 1. Test Summary
- **Test name:** What was tested
- **Variation A (Control):** Description
- **Variation B (Treatment):** Description
- **Duration:** How long the test ran
- **Sample size:** Total visitors per variation

### 2. Statistical Significance Check

Calculate or evaluate:
- **Conversion rate A:** X%
- **Conversion rate B:** X%
- **Relative lift:** +X%
- **Confidence level:** X% (need 95%+ to declare winner)
- **Sample size adequate?** Rule of thumb: 100+ conversions per variation minimum

### 3. Verdict

| Result | Action |
|--------|--------|
| Statistically significant winner | Roll out winner to 100% |
| Trending but not significant | Continue test for 1 more week |
| No difference | Neither version matters — test something else |
| Significant loser | Revert immediately, analyze why |

### 4. Insights
- Why did the winner win? (hypothesis)
- What does this tell us about our audience?
- What should we test next based on this learning?

### 5. Next Test Recommendation
Based on the results, suggest the next highest-impact test from:
- CTA copy/color/position
- Hero image style
- Price positioning
- Trust signal placement
- Urgency messaging
- Review display format

## If No Data Provided
If $ARGUMENTS is empty, explain what data is needed:
- Visitors per variation
- Conversions per variation
- Test duration
- What was changed between variations
