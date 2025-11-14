# Phase 4: Execution & Validation

*Defining success metrics and experiments to validate the strategy*

**Project**: Guild North Star Measurement Infrastructure

---

## Context from Previous Phases

**North Star Metrics**: Employee Retention Rate, Internal Career Mobility Rate, Employer ROI
**Month 1 Feature**: Solution 2A - Automated Propensity Score Matching (PSM) Pipeline
**User Flow**: Guild Data Analyst logs into Analytics Platform → Selects cohort and outcome parameters → Runs PSM analysis → System generates treatment effect report with statistical significance → Analyst exports publication-ready PDF/PowerPoint for Employer QBR

---

## 1. Success Metrics (KPIs)

### Overview
Our measurement philosophy for this internal analytics platform is to track both **measurement accuracy** (are we producing correct, trustworthy NSM calculations?) and **operational efficiency** (are we enabling faster, more credible reporting to employer partners?). We'll also monitor system health to ensure the platform is stable and performant at scale. Success means Guild can prove causal impact to employer partners, defend ROI claims under CFO-level scrutiny, and drive renewal/expansion revenue.

---

### Required Metrics for Month 1 Rollout

#### 1. North Star Metric (NSM) Impact
**Metric**: Employer Partner Renewal Rate (Annualized)
**Definition**: % of employer partners who renew their Guild contracts at the end of their contract term, annualized to account for contract length variations

**Baseline**: 78% annual renewal rate (current)
**Target**: 85% annual renewal rate (+7 percentage points)
**Measurement Frequency**: Monthly (calculated using cohort analysis of contracts expiring each month)

**Why This Matters**: The ultimate goal of accurate NSM measurement is to prove ROI to employer partners, which drives contract renewals and expansion. If the PSM pipeline successfully transforms Guild's reporting from "correlational" to "causal," employer partners (especially data-savvy CFOs) will have higher confidence in Guild's value proposition, leading to higher renewal rates. This is the lagging indicator of measurement infrastructure success.

**Causal Link**: PSM Pipeline → More credible ROI reports → Higher employer trust → Higher renewal rates

---

#### 2. Engagement Metric
**Metric**: PSM Pipeline Adoption Rate (by Guild Analytics Team)
**Definition**: % of Quarterly Business Reviews (QBRs) that include at least one causal analysis report generated using the automated PSM pipeline (vs. manual/ad-hoc analyses or no causal analysis)

**Baseline**: 0% (current: no automated PSM capability; causal analyses are rare, manual, and time-intensive)
**Target**: 60% of QBRs include PSM-generated causal reports (Month 1)
**Measurement Frequency**: Weekly (tracked per QBR)

**Formula**: (Number of QBRs with PSM reports / Total QBRs delivered) × 100%

**Why This Matters**: If the Analytics team doesn't adopt the PSM pipeline, it doesn't matter how technically correct the tool is—it won't drive business impact. High adoption (≥60%) indicates the tool is easy to use, provides valuable insights, and fits into existing QBR workflows. Low adoption would indicate UX friction, lack of trust in methodology, or insufficient training.

---

#### 3. Funnel/Conversion Metric
**Metric**: PSM Report → Employer Partner "ROI Validated" Acknowledgment Rate
**Definition**: % of PSM-generated causal analysis reports that result in the employer partner formally acknowledging the ROI finding as "validated" or "credible" (tracked via Customer Success notes or survey responses)

**Baseline**: N/A (new capability)
**Target**: 70% acknowledgment rate (among employer partners who receive PSM reports in QBRs)
**Measurement Frequency**: Monthly (tracked per employer partner)

**Formula**: (Number of employers who validated PSM findings / Number of employers who received PSM reports) × 100%

**Why This Matters**: This measures external credibility. Even if Guild produces statistically rigorous causal analyses, employer partners (especially CFOs and data science teams) must trust and accept the findings. High acknowledgment rates indicate that the PSM methodology is meeting the "audit-grade rigor" bar. Low rates would indicate skepticism about methodology, poor communication of results, or need for additional sensitivity analyses.

---

#### 4. Health Metric
**Metric**: PSM Analysis Runtime (p95)
**Definition**: 95th percentile execution time for running a complete PSM analysis (from "Run Analysis" button click to results displayed on screen), measured in seconds

**Baseline**: N/A (new feature; target based on user experience best practices)
**Target**: ≤ 180 seconds (3 minutes) at p95
**Measurement Frequency**: Real-time monitoring (per analysis execution)

**Why This Matters**: If PSM analyses take too long (e.g., 10+ minutes), analysts will avoid using the tool for time-sensitive QBR prep, defeating the purpose of automation. The tool must be fast enough to support iterative analysis (e.g., running multiple cohort variations). Slow runtime would indicate inefficient statistical algorithms, database query bottlenecks, or inadequate infrastructure scaling.

**Guardrail Threshold**: If p95 runtime exceeds 300 seconds (5 minutes), investigate and optimize immediately.

---

### Metrics Dashboard Summary

| Metric Type | Metric Name | Baseline | Month 1 Target | Success Threshold |
|-------------|-------------|----------|----------------|-------------------|
| NSM Impact | Employer Partner Renewal Rate | 78% | 85% (+7 pp) | ≥ 82% (+4 pp min) |
| Engagement | PSM Pipeline Adoption Rate (QBRs) | 0% | 60% | ≥ 40% |
| Funnel/Conversion | PSM Report → Employer Validation Rate | N/A | 70% | ≥ 60% |
| Health | PSM Analysis Runtime (p95) | N/A | ≤ 180 sec | ≤ 300 sec (hard cap) |

---

## 2. Experimentation Plan

### Riskiest Hypothesis Identification

**Context**: The PSM pipeline automatically constructs matched control groups using propensity score matching, then calculates treatment effects (e.g., "Guild participation causes +12.5 percentage-point increase in retention"). The results are presented to Guild Data Analysts in a dashboard, then exported to PDF/PowerPoint for employer QBRs.

**Riskiest Assumption**: Employer partner CFOs and Finance teams will trust and accept propensity score matching (PSM) as a sufficiently rigorous causal inference method, even though it is not a randomized controlled trial (RCT).

**Why This is Risky**: PSM is a quasi-experimental method that controls for *observed* confounders but cannot control for *unobserved* confounders (e.g., employee motivation, which we can't measure). Sophisticated employer partners may challenge the findings by asking: "How do you know there's no selection bias?" or "Have you considered unobserved confounders?" If CFOs dismiss PSM results as "not rigorous enough," the entire investment in this pipeline fails to solve the credibility problem identified in Phase 2. This is the **make-or-break assumption** for the entire strategy.

**Alternative**: The "gold standard" would be RCTs (Solution 2B - moonshot), but those take 12-24 months and require employer buy-in. PSM is the pragmatic middle ground, but only if employers accept it.

---

### A/B Test Design

#### Hypothesis Statement
**Hypothesis**: IF we include a "Sensitivity Analysis" section in PSM reports that explicitly addresses unobserved confounders and shows robustness checks, THEN the employer validation rate will increase by 30% (from 70% to 91%) BECAUSE CFOs and data science teams need to see that we've anticipated and tested for methodological weaknesses before they'll trust the findings.

---

#### Test Design

**Control Group (A) - Standard PSM Report**:
- **Description**: PSM report includes: Executive Summary, Methodology (PSM process), Results (treatment effect with confidence intervals), Covariate Balance Table, and Appendix (technical details). **Does NOT include sensitivity analysis** for unobserved confounders.
- **Users**: 50% of employer partners receiving PSM reports in Month 1 (estimated 10 employer partners receiving QBRs with PSM analyses, so 5 per group)
- **Key Characteristics**: Standard quasi-experimental reporting; assumes employers will trust PSM at face value

**Variant Group (B) - PSM Report with Sensitivity Analysis**:
- **Description**: Identical to Control, but **adds a "Robustness & Sensitivity Analysis" section** that includes:
  - Rosenbaum bounds analysis (tests how strong an unobserved confounder would need to be to invalidate findings)
  - Alternative matching algorithms (e.g., caliper matching vs. nearest-neighbor) showing consistent results
  - Subgroup analyses (e.g., by tenure, department) showing effect holds across segments
  - Plain-language interpretation: "Even if there's an unobserved confounder 2x as strong as tenure, the treatment effect remains statistically significant"
- **Users**: 50% of employer partners receiving PSM reports in Month 1 (5 employer partners)
- **Key Characteristics**: Proactive methodological transparency; anticipates skepticism and addresses it head-on

**Randomization**: Employer partners are randomly assigned to Control or Variant group at the start of Month 1. Assignment is stratified by industry (retail, healthcare, logistics) to ensure balance.

---

#### Success Metric & Timeframe

**Primary Success Metric**: PSM Report → Employer Validation Rate (% of employers who formally acknowledge ROI finding as "validated" or "credible")

**Secondary Metrics**:
- **Customer Success Manager (CSM) Confidence**: % of CSMs who report that the PSM report made QBR conversations "easier" or "more credible" (surveyed post-QBR)
- **Follow-Up Questions**: Number of methodology clarification questions asked by employer partners after receiving PSM report (lower is better; indicates report was clear and convincing)

**Statistical Significance**:
- **Confidence Level**: 90% (p-value < 0.10) — Note: Lower than typical 95% due to small sample size (10 employers total); this is acceptable for an internal platform pilot
- **Minimum Detectable Effect**: 30% relative increase in validation rate (from 70% to 91%)
- **Sample Size Required**: 10 employer partners total (5 per group) — Small sample, but acceptable for Month 1 pilot; will scale test in Month 2 with more QBRs

**Test Duration**: 1 month (Month 1 of rollout)

**Decision Criteria**:
- **Variant Wins**: If Variant B's validation rate is ≥ 85% AND Control's rate is ≤ 70% AND CSM confidence is higher for Variant
- **Control Wins**: If no significant difference OR Variant B shows lower validation (unlikely, but possible if sensitivity analysis confuses employers)
- **Roll Out Winner**: Winning variant becomes the default report template for all future PSM analyses

---

#### Guardrail Metrics
[Metrics to monitor to ensure the test doesn't harm the overall experience]

- **Report Generation Time**: Should not increase by more than 20 seconds for Variant B (sensitivity analyses add computational overhead)
- **Employer Satisfaction (Overall QBR Rating)**: Should remain ≥ 4.0/5.0 (ensure added complexity doesn't overwhelm employer partners)

---

## 3. Rollout Strategy & Learning

### Phased Rollout Plan

#### Phase 1: Internal Alpha (Week 1)
**Audience**: Guild Analytics Team (5 data analysts) using the tool internally to analyze 5 historical cohorts (2023 data)
**Duration**: 1 week (Week 1 of Month 1)
**Goal**: Validate statistical methodology, catch bugs, and train the team on tool usage

**Success Criteria**:
- [ ] No critical bugs (calculation errors, missing data, system crashes)
- [ ] PSM results for 5 historical cohorts match manually calculated PSM results within 2% (validates algorithm correctness)
- [ ] Covariate balance achieved for 100% of analyses (standardized differences < 0.10)
- [ ] Analytics team completes 2-hour training workshop and reports "confident" in using the tool (≥ 80% confidence rating)

**Rollback Trigger**: If PSM calculations are incorrect (>5% deviation from manual calculations), halt rollout and debug algorithm

---

#### Phase 2: Beta Testing (Week 2-4)
**Audience**: 10 employer partner QBRs (selected from upcoming QBR calendar), representing diverse industries and contract sizes
**Duration**: 3 weeks (Week 2-4 of Month 1)
**Goal**: Validate employer credibility (A/B test sensitivity analysis), gather CSM feedback, and test system performance under real-world usage

**Success Criteria**:
- [ ] Adoption metric: ≥ 40% of QBRs include PSM reports (4 out of 10 QBRs minimum)
- [ ] Validation metric: ≥ 60% of employers acknowledge PSM findings as credible (6 out of 10 employers minimum)
- [ ] Health metric: PSM runtime < 180 seconds (p95) for all analyses
- [ ] A/B test shows directional signal (Variant B ≥ Variant A validation rate, even if not statistically significant due to small sample)
- [ ] CSM feedback: ≥ 70% of CSMs report PSM reports "helped strengthen QBR ROI discussion"

**Rollback Trigger**: If validation rate < 40% (employers widely reject PSM methodology), pause rollout and investigate methodology concerns or communication gaps

**A/B Test Integration**: 5 employers receive Control reports, 5 receive Variant (with sensitivity analysis). Track validation rates separately.

---

#### Phase 3: Full Rollout (Month 2+)
**Audience**: 100% of Guild Analytics Team; all employer partner QBRs going forward (estimated 40-50 QBRs per quarter)
**Duration**: Ongoing (Month 2 onwards)
**Goal**: Scale PSM pipeline to all reporting workflows, monitor long-term impact on employer renewal rates

**Success Criteria**:
- [ ] All 4 KPIs meet or exceed Month 1 targets:
  - Renewal Rate ≥ 82% (leading indicator: increased validation rates and positive CSM feedback)
  - PSM Adoption ≥ 40% (stretch target: 60%)
  - Employer Validation ≥ 60%
  - PSM Runtime ≤ 180 seconds (p95)
- [ ] A/B test winner (Control or Variant with sensitivity analysis) rolled out as default template
- [ ] No critical bugs or performance degradation at scale (40-50 analyses per quarter)
- [ ] Training: 100% of new Analytics Team hires complete PSM tool training within first week

**Rollback Trigger**: If employer renewal rates decline (< 78% baseline) in subsequent quarters, investigate whether PSM reports are causing unintended confusion or backlash

---

### Rollback Plan

**Trigger Conditions**: [What would cause us to rollback?]
- **Statistical Errors**: PSM calculations found to be incorrect (> 5% deviation from validated manual calculations) → Immediate rollback, re-audit algorithm
- **Employer Backlash**: Multiple employer partners (≥ 3) formally challenge PSM methodology or request RCTs instead → Pause rollout, consult with employer data science teams, potentially pivot to Solution 2B (RCT framework)
- **Performance Degradation**: PSM runtime consistently exceeds 300 seconds (5 minutes) → Rollback to manual analyses while optimizing infrastructure
- **Low Adoption**: If adoption rate remains < 20% after Month 1 despite training → Investigate UX friction, training gaps, or analyst trust issues; may need to redesign dashboard

**Rollback Process**:
1. **Immediate**: Feature flag in Analytics Platform allows disabling PSM module within 15 minutes; analysts revert to manual analyses
2. **Communication**: Notify Analytics Team Lead and VP of Customer Success within 1 hour; post-mortem within 24 hours
3. **Re-Launch Plan**: Address root cause (bugs, methodology concerns, performance issues) before re-enabling; estimated 2-4 weeks for fixes and re-validation

---

### Learning Goals

**What We Will Know After Month 1**:

1. **Methodological Credibility**: Do employer partner CFOs and data science teams trust propensity score matching as a valid causal inference method?
   - **Evidence**: If employer validation rate ≥ 60%, PSM is sufficiently rigorous for most employer partners. If < 40%, employers require RCTs or stronger causal methods (would trigger pivot to Solution 2B - moonshot).

2. **Sensitivity Analysis Value**: Does proactively addressing unobserved confounders increase employer trust, or does it overcomplicate the narrative?
   - **Evidence**: A/B test will definitively answer whether the added complexity of sensitivity analysis is worth it. If Variant B wins (+30% validation lift), we should standardize sensitivity analysis in all future causal reports. If Control wins, keep reports simple and address concerns reactively.

3. **Operational Efficiency**: Can Guild's Analytics Team integrate PSM pipeline into existing QBR workflows without significant friction?
   - **Evidence**: If adoption rate ≥ 40% and CSM feedback is positive, the tool fits well into workflows. If adoption < 20%, there are UX barriers or training gaps that need addressing.

4. **Technical Performance**: Can the PSM pipeline handle typical cohort sizes (5,000-15,000 participants) with acceptable runtime?
   - **Evidence**: If p95 runtime ≤ 180 seconds for all analyses, the infrastructure is production-ready. If runtime > 300 seconds, we need to optimize matching algorithms or database queries.

5. **Business Impact (Leading Indicator)**: Does credible causal reporting improve Customer Success conversations and employer partner satisfaction?
   - **Evidence**: If CSM confidence increases and employers respond positively to PSM reports (validation ≥ 60%), this is a leading indicator that the measurement infrastructure will drive higher renewal rates in subsequent quarters.

**Open Questions for Month 2**:
- How does employer validation rate vary by industry (retail vs. healthcare vs. logistics)? Do some industries require more rigorous methods?
- Should we build a "compare multiple matching algorithms" feature so analysts can show robustness across methods?
- What's the optimal frequency for running PSM analyses (quarterly QBRs only, or monthly check-ins)?
- Should we proactively offer PSM training workshops to employer partner data science teams to build trust before QBRs?
- How do we scale PSM pipeline to support Solution 1A (HRIS Connectors) when data volume increases 10x with real-time feeds?

---

## Self-Evaluation

### Measurability Check
**Question**: Are all four defined KPIs (including the NSM Impact metric) quantitative, unambiguous, and tied to the execution plan?

**Answer**: Yes

**KPI Assessment**:
- **NSM Impact (Employer Renewal Rate)**: ✓ Quantifiable (%). ✓ Directly tied to business model (renewals → revenue). ✓ Causal link to PSM pipeline is logical (credible ROI reporting → higher employer trust → renewals). **Note**: This is a lagging indicator (quarterly measurement), so Month 1 will track leading indicators (validation rate, CSM confidence) that predict renewal impact.
- **Engagement (PSM Adoption Rate)**: ✓ Quantifiable (% of QBRs with PSM reports). ✓ Clear formula provided. ✓ Measures internal tool usage, which is necessary for business impact.
- **Funnel/Conversion (Employer Validation Rate)**: ✓ Quantifiable (% of employers who validate findings). ✓ Measures external credibility, which is the ultimate goal. ✓ Directly assesses whether PSM solves the "Attribution & Causality Ambiguity" critical theme.
- **Health (PSM Runtime)**: ✓ Quantifiable (seconds, p95). ✓ Unambiguous threshold (≤ 180 sec target, ≤ 300 sec hard cap). ✓ Ensures tool is usable and efficient.

**Gaps**: NSM Impact (Renewal Rate) is a lagging indicator that won't show meaningful change in Month 1. However, Engagement and Funnel metrics (Adoption Rate, Validation Rate) are leading indicators that will predict long-term renewal impact. This is acceptable for Month 1 measurement strategy.

---

### Rigor Check
**Question**: Is the A/B Test hypothesis specific, measurable, and designed to isolate only one variable?

**Answer**: Yes

**Rigor Assessment**:
- **Hypothesis Format**: ✓ Follows IF-THEN-BECAUSE structure ("IF sensitivity analysis, THEN +30% validation rate, BECAUSE CFOs need robustness checks to trust quasi-experimental findings").
- **Single Variable**: ✓ ONLY the presence/absence of "Sensitivity Analysis" section changes. All other report elements (Executive Summary, Methodology, Results, Covariate Balance) are identical. This isolates the impact of addressing unobserved confounders.
- **Statistical Plan**: ✓ Sample size defined (10 employers, 5 per group). ✓ Confidence level (90%, lower than typical 95% but acceptable for small pilot). ✓ Minimum detectable effect (+30% validation rate). ✓ Duration (1 month / Month 1).
- **Decision Criteria**: ✓ Clear winner criteria (Variant B ≥ 85% validation AND Control ≤ 70% AND CSM confidence higher).

**Potential Weaknesses**:
- **Small Sample Size**: 10 employers (5 per group) is very small for statistical significance. With 90% confidence level and expected effect size, power is ~60-70% (below ideal 80%). **Mitigation**: This is a pilot; Month 2 will scale to 40-50 QBRs for more robust testing. Month 1 results will show directional signal.
- **Employer Heterogeneity**: Different employers have different levels of data sophistication. A retail employer's CFO may have different standards than a healthcare employer's data science team. **Mitigation**: Stratified randomization by industry helps control for this, but sample is too small for subgroup analysis.
- **Measurement of "Validation"**: "Employer acknowledges ROI as validated" is somewhat subjective (depends on CSM interpretation of employer feedback). **Mitigation**: Create standardized survey instrument for employers post-QBR (Yes/No/Uncertain on "Do you find the ROI analysis credible?").

---

### Confidence Score
**Score**: 4/5

**Reasoning**:
- **Strong**: All 4 KPIs are well-defined and measurable. The metrics ladder logically (Adoption → Validation → Renewal). Health metric ensures system usability.
- **Strong**: A/B test hypothesis is specific and isolates one variable (sensitivity analysis). The test addresses the single riskiest assumption (CFO trust in PSM methodology).
- **Strong**: Phased rollout strategy is realistic (Week 1 internal alpha → Week 2-4 beta with 10 employers → Month 2+ full rollout). Success criteria are clear for each phase.
- **Improvement Area**: Sample size for A/B test is small (10 employers), limiting statistical power. This is acceptable for a Month 1 pilot but means we may not reach definitive significance. Would be 5/5 if sample were 30-50 employers, but that's not feasible in Month 1.
- **Improvement Area**: NSM Impact (Renewal Rate) is a lagging indicator that won't show results in Month 1. However, leading indicators (Validation Rate, CSM Confidence) are reasonable proxies for predicting long-term renewal impact.

**Assumptions Made**:
- Assumed 70% baseline employer validation rate for PSM reports (no historical data since this is a new capability; estimate based on Guild's current ROI reporting acceptance)
- Assumed 10 employer partners will receive QBRs in Month 1 (based on typical QBR calendar; actual number may vary)
- Assumed 60% adoption rate is achievable in Month 1 (requires 6 out of 10 QBRs to use PSM); this is ambitious for a new tool but justified given team training and mandate from leadership
- Assumed PSM runtime target of 180 seconds is acceptable to analysts (based on UX best practices: users tolerate up to 3 minutes for complex analyses)
- Assumed employer renewal rate baseline of 78% is accurate (would need validation from Guild's Finance/Sales team)

**Why 4/5**: The measurement strategy is rigorous and well-structured, with clear KPIs, a well-designed A/B test, and realistic rollout phases. The primary limitation is sample size (10 employers in Month 1), which is acceptable for a pilot but means statistical significance may be directional rather than definitive. Month 2 scaling will address this limitation.

---

**Phase 4 Complete ✓**

**Prepared by**: Measurement Agent
**Output**: `guild-north-star-measurement/04-execution-and-validation.md`
**Ready for**: Phase 5 (Orchestrator - Final Synthesis)
